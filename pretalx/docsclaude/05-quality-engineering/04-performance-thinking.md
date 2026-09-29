# Performance Thinking

Performance problems in Django web applications follow predictable patterns. Most production slowness is query-related — too many, or queries that scan too many rows.

---

## The N+1 Pattern: How It Happens

```python
# In a view
submissions = event.submissions.filter(state="submitted")
for submission in submissions:
    print(submission.submission_type.name)  # N queries
```

This runs 1 query for submissions and N queries for submission types — one per submission. With 500 submissions, this is 501 queries. Each extra query is a roundtrip to the database.

**How to find it:** Enable SQL logging:
```python
import logging
logging.getLogger('django.db.backends').setLevel(logging.DEBUG)
```

Or use `connection.queries` in the Django shell:
```python
from django.db import connection, reset_queries
reset_queries()
list(event.submissions.all())
for s in event.submissions.all():
    s.submission_type.name
print(len(connection.queries))  # Should be 2, not 501
```

**How to fix it:**
```python
# select_related for ForeignKey/OneToOne
submissions = event.submissions.select_related("submission_type")

# prefetch_related for ManyToMany or reverse FK
submissions = event.submissions.prefetch_related("speakers")
```

---

## `select_related` vs `prefetch_related`

`select_related` uses a SQL JOIN. One query fetches both the submission and its related type. Use for ForeignKey and OneToOne relations.

`prefetch_related` runs two separate queries and joins them in Python. Use for ManyToMany, reverse ForeignKey, and complex relations. Use `Prefetch()` when you need filtering or ordering on the related queryset.

```python
# select_related — SQL JOIN
Submission.objects.select_related("submission_type", "event")

# prefetch_related — two queries, joined in Python
Submission.objects.prefetch_related("speakers", "tags")

# Prefetch — controlled relation fetch
from django.db.models import Prefetch
Submission.objects.prefetch_related(
    Prefetch("speakers", queryset=User.objects.only("name", "email"))
)
```

**The trap:** Calling `submission.speakers.filter(...)` after a `prefetch_related("speakers")` does NOT use the prefetch cache — it issues a new query. Use `submission.speakers.all()` to use the cache.

---

## `only()` and `defer()`: Reducing Column Reads

When you need a subset of fields:

```python
# Fetch only name and email — fewer bytes transferred
User.objects.only("name", "email")

# Fetch everything except large text fields
Submission.objects.defer("abstract", "notes")
```

`only()` is worth using when fetching many rows of wide tables. For small tables or small result sets, the overhead of field selection rarely matters.

**The trap:** Accessing a deferred field later issues a query per object. `submission.abstract` on a `defer("abstract")`-ed instance runs a new `SELECT` for that one field.

---

## Database Indexes: When They Matter

An index makes `WHERE field = value` and `ORDER BY field` fast. Without an index on a column, the database reads every row (sequential scan).

**When indexes help:**
- `filter(field=value)` on large tables
- `order_by("field")` on large tables
- `distinct("field")` on large tables

**When indexes don't help:**
- Small tables (< ~10,000 rows) — sequential scan is often faster
- Low-cardinality columns (e.g., `state` with 5 possible values) — the optimizer may choose a sequential scan anyway
- Write-heavy tables — indexes slow down writes

**Reading query plans:**
```sql
-- In psql
EXPLAIN ANALYZE
SELECT * FROM submission_submission
WHERE event_id = 1 AND state = 'submitted';
```

Look for `Seq Scan` on large tables — this is a red flag. `Index Scan` means the index is being used.

---

## Pagination: The Hidden Memory Problem

Returning all objects in a queryset without pagination:
```python
return Response(SubmissionSerializer(event.submissions.all(), many=True).data)
```

For an event with 10,000 submissions, this loads all 10,000 into memory, serializes them all, and sends them all in one response. For 100,000 submissions, this causes an OOM kill.

Pretalx's API uses `PageNumberPagination` with `page_size=25`. Every list endpoint paginates. If you're adding a new list endpoint, inherit from the existing ViewSet or explicitly set pagination.

**The `count` field:** Django's paginator runs a `SELECT COUNT(*)` for the `count` field in the response. On large tables with complex filters, this count query can be slow. This is sometimes optimized with an estimated count from PostgreSQL's `pg_class`, but pretalx doesn't do this currently.

---

## `update()` vs `save()`: Bulk Updates

```python
# This runs N UPDATE queries
for submission in submissions:
    submission.state = "rejected"
    submission.save()

# This runs 1 UPDATE query
submissions.update(state="rejected")
```

`queryset.update()` generates a single SQL UPDATE. For any bulk state change, prefer `update()` over looping.

**What `update()` skips:** Django signals (`pre_save`, `post_save`), model `save()` overrides (including `FileCleanupMixin`), and audit logging. Use it only when you explicitly don't need these. The schedule release uses `talks.all().update(is_visible=False)` for exactly this reason — it needs speed, and the visibility flag doesn't need audit logging.

---

## `bulk_create()`: Batch Inserts

```python
# N INSERT queries
for slot in slots:
    slot.save()

# 1 INSERT with many rows
TalkSlot.objects.bulk_create(slots)
```

`bulk_create` generates one SQL INSERT with multiple value tuples. For creating many objects at once (schedule release creates all talk slots in one call), this is dramatically faster.

**What `bulk_create()` skips:** `post_save` signals, `save()` overrides, `pk` assignment on some DB backends (not PostgreSQL). PostgreSQL supports `returning_fields` so PKs are populated; other backends may not.

---

## Measuring: `django-silk` and Query Assertions

For profiling a request in development, `django-silk` can be installed to capture detailed performance data per request.

For test-level performance assertions:
```python
from django.test.utils import CaptureQueriesContext
from django.db import connection

with CaptureQueriesContext(connection) as ctx:
    response = client.get(url)
assert len(ctx) <= 5, f"Expected ≤5 queries, got {len(ctx)}"
```

This fails the test if the response requires more queries than expected. It's a regression guard — once you've fixed an N+1, this prevents it from coming back.

---

## Pitfall Checklist

- Adding `select_related("relation")` when `relation` is already fetched by a `prefetch_related`. They do different things and don't compose for the same relation.
- Calling `.count()` on a prefetched queryset. This issues a new SQL COUNT instead of using the cached list.
- Using `list(queryset)` before passing to a paginator. The paginator operates on querysets; converting to a list forces full evaluation before pagination can limit the result.
- Adding an index to every column "just in case." Indexes slow down writes and consume disk. Add them only when a slow query is confirmed.
- Not measuring after "fixing" an N+1. Sometimes the fix introduces a different problem (e.g., `prefetch_related` fetches 100,000 related objects when only 10 are needed).
- Using `annotate(Count(...))` in a queryset that is paginated. The count annotation runs for every row, but you only display `page_size` rows. If you only need counts for the displayed page, compute them on the slice.
