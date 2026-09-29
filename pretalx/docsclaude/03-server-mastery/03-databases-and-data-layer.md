# Databases and the Data Layer

**Reference:** [Django database documentation](https://docs.djangoproject.com/en/6.0/topics/db/), [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)

---

## Database Transactions in Pretalx

Django's default mode is `AUTOCOMMIT=True`: every ORM write is automatically wrapped in a transaction that commits immediately. To group multiple writes into one transaction, use `transaction.atomic()`:

```python
# from src/pretalx/schedule/domain/release.py:48-75
with transaction.atomic():
    schedule.version = name
    schedule.published = now()
    wip_schedule = schedule.event.schedules.create()
    schedule.save(update_fields=["published", "version", "comment"])
    schedule.log_action("pretalx.schedule.release", person=user, orga=True)
    schedule.talks.all().update(is_visible=False)
    schedule.talks.filter(...).update(is_visible=True)
    talks = [copy_slot(talk, ...) for talk in schedule.talks.all()]
    TalkSlot.objects.bulk_create(talks)
    schedule.talks.filter(slot_type=SlotType.BLOCKER).delete()
```

This is the schedule release transaction. All 7+ operations succeed or fail together. If `bulk_create` fails (disk full, constraint violation), the entire schedule release rolls back: the old WIP is unchanged, the version is not set, the log entry is not written.

**Nesting:** `transaction.atomic()` blocks can be nested. An inner `atomic()` inside an outer `atomic()` creates a savepoint. If the inner block fails, only the inner operations roll back; the outer transaction can continue.

**On commit hooks:** Code registered with `transaction.on_commit()` runs after the outermost `atomic()` commits. It does not run if the transaction rolls back. This is how Celery tasks are safely enqueued after their data is committed.

---

## Database Indexes

Indexes are defined on Django model fields and tell the database which columns to index for fast lookups.

**Automatic indexes:**
- Primary keys are always indexed.
- ForeignKey fields are automatically indexed.
- `unique=True` creates a unique index.

**Manual indexes:** Pretalx adds manual indexes via `Meta.indexes`:

```python
# Illustrative of the pattern
class Submission(GenerateCode, PretalxModel):
    code = models.CharField(max_length=16, unique=True)  # auto-indexed (unique)
    state = models.CharField(...)  # NOT indexed
    event = models.ForeignKey(...)  # auto-indexed (FK)
```

`state` is commonly used in `Submission.objects.filter(state="submitted")`. Without an index, this is a full table scan. For events with thousands of submissions, this is slow.

**When to add indexes:** When a field appears in `filter()`, `order_by()`, or `distinct()` frequently and the table is large. The Django `--check` flag warns about some cases. Query plan inspection (with PostgreSQL's `EXPLAIN ANALYZE`) reveals others.

---

## `select_for_update`: Row-Level Locking

```python
# Illustrative — not from the repo
with transaction.atomic():
    submission = Submission.objects.select_for_update().get(pk=pk)
    if submission.state == SubmissionStates.SUBMITTED:
        submission.state = SubmissionStates.ACCEPTED
        submission.save()
```

`select_for_update()` adds `FOR UPDATE` to the SQL `SELECT`. The database acquires a row-level write lock on that row. Other transactions that attempt `select_for_update()` on the same row block until this transaction commits.

This prevents the race condition where two concurrent requests both read `state="submitted"`, both decide to accept, and both write — the second write overwrites the first.

**Pretalx's use:** Pretalx does NOT use `select_for_update()` in `set_submission_state`. For a conference management system with low concurrent state changes per event, this is an acceptable simplification. At high volume (mass accept/reject operations), it could produce duplicated state transitions. This is a known fragility.

> **Senior aside:** *The decision to omit `select_for_update()` in state transitions is a pragmatic tradeoff: it simplifies the code and avoids lock contention for the common case (orga manually accepts one submission at a time). The failure mode (two concurrent requests accept the same submission) produces duplicate acceptance emails — annoying but not catastrophic. A stricter system would use optimistic locking (version field) or `select_for_update` on every state change.*

---

## Connection Management

Django manages database connections per thread. Each thread gets its own connection from the `CONN_MAX_AGE` pool. With gunicorn sync workers (one thread per worker), each worker has at most one connection to the database at a time.

Implications:
- In tests with `@pytest.mark.django_db`, each test runs in a transaction that is rolled back at the end. This provides test isolation without truncating tables.
- In async code (if ever added), Django's ORM is not async-safe — each coroutine would need its own connection.

---

## Reading Query Plans

When a query is slow, read its execution plan:

```python
# In Django shell
from django.db import connection
connection.queries_log.clear()
list(Submission.objects.filter(event=event, state="submitted"))
print(connection.queries[-1]["sql"])
```

Then run that SQL in `psql` with `EXPLAIN ANALYZE` prepended:

```sql
EXPLAIN ANALYZE
SELECT * FROM submission_submission
WHERE event_id = 1 AND state = 'submitted';
```

The output shows whether the query used an index (`Index Scan`) or a full table scan (`Seq Scan`), and how many rows were examined. A `Seq Scan` on a large table is a performance red flag.

---

## The N+1 in Submission Speaker Loading

The schedule release and several list views need to load submissions with their speakers. Without optimization:

```python
# N+1 pattern — each submission generates one extra query
for submission in submissions:
    print(submission.speakers.all())  # N queries
```

Pretalx solves this with a custom `Prefetch` object:

```python
# from src/pretalx/submission/models/submission.py:47-52
class SubmissionQuerySet(models.QuerySet):
    def with_sorted_speakers(self):
        from pretalx.submission.domain.queries.submission import sorted_speakers_prefetch
        return self.prefetch_related(sorted_speakers_prefetch())
```

`sorted_speakers_prefetch()` returns a `Prefetch` object configured to fetch speakers ordered by `SpeakerRole.position`. The ordering is done in the prefetch query, not in Python — this is important because Python-sorting a prefetched queryset would require iterating all speakers for all submissions before sorting.

---

## Pitfall Checklist

- Using `transaction.atomic()` for reads only. Transactions have overhead; don't wrap read-only operations unless you need consistency guarantees.
- Calling `connection.close()` manually in a web request. Django manages connection lifecycle.
- Assuming `transaction.on_commit()` runs immediately. It runs after the outermost `atomic()` commits — which may not be until the view function returns.
- Adding a ForeignKey without checking if the referenced table is large. ForeignKey indexes are added automatically, but the index on the foreign key column may be insufficient if the column cardinality is low.
- Using `.exists()` when you need the object. `.exists()` returns a boolean; you need another query to fetch the object.
- Forgetting that `bulk_create` does not call `post_save` signals. Any logic in signal receivers is skipped.
- Using `filter(field__in=queryset)` with a large queryset. Django may evaluate the inner queryset and pass the values as a parameter list; for large lists, use a subquery or paginated processing.
- Opening a long-running transaction that holds locks. Lock contention blocks other workers on the same rows.
- Not using `update_fields` on model saves when only a few fields changed. Without `update_fields`, Django writes all columns, which is wasteful and can cause race conditions on concurrent partial writes.

---

## Drills

1. In the Django shell, run `from django.db import connection; connection.queries_log.clear()`, then list all submissions for an event. Print `len(connection.queries)`. Add `select_related("event")` and repeat. How many queries are saved?

2. Find a model that has `db_index=True` on a field. Verify the index exists in the database by connecting with `psql` and running `\d+ submission_submission`.

3. Read [src/pretalx/schedule/domain/release.py:48-75](src/pretalx/schedule/domain/release.py#L48-L75). Identify every SQL operation inside the `transaction.atomic()`. What happens to the WIP schedule if `bulk_create` raises an `IntegrityError`?

4. Find a place in pretalx where `update_fields` is used. What columns are explicitly listed? Why are not all fields updated?

5. Enable Django's database logging (`logging.getLogger('django.db.backends').setLevel(logging.DEBUG)`) and load the submission list view. Count the SQL queries. Are there any N+1 patterns?
