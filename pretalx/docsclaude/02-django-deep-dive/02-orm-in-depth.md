# Django ORM In Depth

**Reference:** [Django QuerySet API](https://docs.djangoproject.com/en/6.0/ref/models/querysets/)

The Django ORM is a large abstraction. Juniors use it as a black box. Seniors know which operations generate which SQL, where the N+1 trap lives, and when to step outside the ORM entirely.

---

## QuerySets Are Lazy

A QuerySet is not a list of results. It is a description of a query that has not yet run:

```python
# Illustrative — not from the repo
qs = Submission.objects.filter(event=event, state="submitted")
# No SQL yet. qs is a QuerySet object.

for submission in qs:  # SQL runs here — SELECT executed
    print(submission.title)
```

SQL runs only when the QuerySet is evaluated: iteration, `list()`, `bool()`, slicing, or calling `.count()`, `.exists()`, `.first()`, `.last()`, `get()`.

This laziness is useful: you can chain `.filter()`, `.exclude()`, `.select_related()`, `.prefetch_related()`, and `.order_by()` before the query runs, building up the final query efficiently. Evaluating early (e.g., `list(qs)` before chaining more filters) forces a database round-trip and then filters the result in Python — which is both slower and returns a list that can't be further chained.

---

## `select_related` vs `prefetch_related`

These are the two primary tools for avoiding N+1 queries.

**N+1 problem:** You query for 100 submissions, then access `submission.event` on each one. Without optimization, that's 100 separate queries for the event (1 + 100 = 101 queries).

**`select_related`** (for ForeignKey and OneToOne):
```python
# Illustrative — not from the repo
# Without: 1 query for submissions + 100 queries for events
submissions = Submission.objects.filter(...)
for s in submissions:
    print(s.event.name)  # hits DB for each submission

# With: 1 query with JOIN
submissions = Submission.objects.select_related("event").filter(...)
for s in submissions:
    print(s.event.name)  # no additional queries
```

`select_related` does a SQL `JOIN`. It works for single-valued relationships (ForeignKey, OneToOne). It does not work for ManyToMany or reverse ForeignKey (many side).

**`prefetch_related`** (for ManyToMany and reverse FK):
```python
# Illustrative — not from the repo
# Without: 1 query for submissions + 100 queries for speakers
submissions = Submission.objects.filter(...)
for s in submissions:
    print(s.speakers.all())  # hits DB for each submission

# With: 2 queries total (submissions + all speakers in one query)
submissions = Submission.objects.prefetch_related("speakers").filter(...)
for s in submissions:
    print(s.speakers.all())  # uses prefetch cache, no additional queries
```

`prefetch_related` runs a second query for the related objects and Python-joins them. It is not a JOIN in SQL — it is two queries, but two queries beat N+1 queries.

---

## `Prefetch` Objects for Complex Prefetches

When you need to filter or annotate the prefetched objects, use the `Prefetch` class:

```python
# from src/pretalx/submission/models/submission.py:47-52
class SubmissionQuerySet(models.QuerySet):
    def with_sorted_speakers(self):
        from pretalx.submission.domain.queries.submission import (
            sorted_speakers_prefetch,
        )
        return self.prefetch_related(sorted_speakers_prefetch())
```

The `sorted_speakers_prefetch()` function (in `submission/domain/queries/`) returns a `Prefetch` object that configures how speakers are prefetched — including ordering by the `SpeakerRole.position` field. This is something plain `prefetch_related("speakers")` cannot do, because `prefetch_related` does not preserve M2M ordering by default.

---

## Two Managers: `objects` vs `all_objects`

```python
# from src/pretalx/submission/models/submission.py:55-61
class SubmissionManager(models.Manager.from_queryset(SubmissionQuerySet)):
    def get_queryset(self):
        return super().get_queryset().exclude(state=SubmissionStates.DRAFT)

class AllSubmissionManager(models.Manager.from_queryset(SubmissionQuerySet)):
    pass
```

`Submission.objects` excludes DRAFTs. `Submission.all_objects` does not.

This is a deliberate design: drafts are work-in-progress submissions that have not been officially submitted. They should not appear in list views, review dashboards, or public pages. But some operations (viewing your own draft, the CfP wizard continuing a draft) need to access them.

The pattern prevents a common bug: forgetting to filter out drafts in a new view and accidentally exposing them. The default is safe; you must opt in to including drafts.

> **Senior aside:** *Custom managers that modify `get_queryset` are a double-edged sword. They make common cases correct by default, but they hide the filter from code readers who don't know the manager exists. A new developer seeing `Submission.objects.filter(event=event)` doesn't know drafts are excluded unless they read the manager definition. Always document non-obvious manager filters in the manager's docstring.*

---

## `ScopedManager` and Multi-Tenancy

`django-scopes` provides `ScopedManager`, which adds an automatic filter based on the current scope:

```python
# from src/pretalx/common/models/mixins.py:251-252
class PretalxModel(...):
    objects = ScopedManager(event="event")
```

When `scope(event=event)` is active (set by `EventPermissionMiddleware`), `Model.objects.all()` automatically adds `.filter(event=current_scope_event)`. This makes cross-event data leaks nearly impossible in view code.

When scopes are disabled (with `scopes_disabled()`), the filter is not applied. Domain functions that need cross-event access (creating a new event, administrative functions) use `with scopes_disabled()`:

```python
# from src/pretalx/common/middleware/event.py:64
with scopes_disabled():
    request.event = get_object_or_404(queryset, slug__iexact=event_slug)
```

The middleware must load the event before the scope is set, so it uses `scopes_disabled()`.

---

## Annotations and `F()` Expressions

Django's ORM can compute values at the database level:

```python
# Illustrative of the pattern
from django.db.models import Count, Avg

reviews = Submission.objects.annotate(
    review_count=Count("reviews"),
    average_score=Avg("reviews__score"),
)
```

`annotate()` adds a computed column to each result row. The computation happens in SQL, not Python — it is fast even for large datasets. Annotated values are available as attributes: `submission.review_count`.

`F()` expressions reference a model field in a database operation:

```python
# Illustrative — not from the repo
# This computes the comparison in SQL, not in Python:
Submission.objects.filter(slot_count__gt=F("reviews__count"))
```

Using Python to compare ORM fields pulls data to Python memory. `F()` keeps it in the database, which scales.

---

## `Subquery` and `OuterRef`

The middleware uses a sophisticated annotation:

```python
# from src/pretalx/common/middleware/event.py:69-76
latest_schedule_subquery = (
    Schedule.objects.filter(
        event=OuterRef("pk"), published__isnull=False
    )
    .order_by("-published")
    .values("pk")[:1]
)
annotations = {
    "_current_schedule_pk": Subquery(latest_schedule_subquery)
}
```

`OuterRef("pk")` refers to the `pk` of the outer query's current row (the Event). `Subquery(...)` embeds this as a correlated subquery in the SQL. The result: for each event, the middleware fetches the most recent published schedule's pk in the same query as the event itself.

Without this: one query per event to find its current schedule.

---

## `bulk_create` and `bulk_update`

The schedule release function uses `bulk_create`:

```python
# from src/pretalx/schedule/domain/release.py:67-71
talks = [
    copy_slot(talk, schedule=wip_schedule, save=False)
    for talk in schedule.talks.select_related("submission", "room").all()
]
TalkSlot.objects.bulk_create(talks)
```

`bulk_create` inserts all objects in a single `INSERT` statement (or a few batched `INSERT`s for large lists). Without it, each `copy_slot(..., save=True)` would be a separate `INSERT`. For a schedule with 100 talks, that is 100 round-trips vs 1.

Caveats:
- `bulk_create` does not call `save()` on each instance, so `post_save` signals do not fire.
- `bulk_create` does not trigger `FileCleanupMixin` or other save-override logic.
- Returned instances may not have their `pk` set (database-dependent).

---

## `update()` vs Instance `.save()`

```python
# Illustrative — not from the repo
# Instance save: one query per row
for talk in talks:
    talk.is_visible = True
    talk.save()

# Bulk update: one query for all rows
talks.update(is_visible=True)
```

`QuerySet.update()` is a single `UPDATE` SQL statement. Instance `.save()` is one `UPDATE` per instance. For a queryset of 100 objects, this is 100x the database traffic.

Pretalx uses `.update()` in [src/pretalx/schedule/domain/release.py:60-65](src/pretalx/schedule/domain/release.py#L60-L65):

```python
schedule.talks.all().update(is_visible=False)
schedule.talks.filter(
    models.Q(submission__state=SubmissionStates.CONFIRMED)
    | models.Q(slot_type=SlotType.BREAK),
    start__isnull=False,
).update(is_visible=True)
```

Caveats:
- `.update()` bypasses model `.save()` and signals. Custom `save()` logic (like `FileCleanupMixin`) does not run.
- `.update()` does not update `auto_now` fields (like `updated`).
- Use `.update()` when you need performance; use instance `.save()` when you need signals and save-override logic.

---

## Pitfall Checklist

- Accessing a ForeignKey relation in a loop without `select_related`. Each access is a separate query.
- Using `prefetch_related` on a ForeignKey (one-to-one). `select_related` is more efficient because it uses JOIN.
- Filtering a prefetched queryset in Python (`submission.speakers.filter(...)`). This re-queries the DB and discards the prefetch.
- Calling `.count()` on a queryset that has already been evaluated. Django will re-run the query.
- Calling `list(qs)` to materialize a queryset, then calling `.filter()` on it. `.filter()` on a list raises `AttributeError`; `.filter()` on a queryset is fine.
- Forgetting that `bulk_create` doesn't call `post_save` signals. Email notifications and log actions will not fire.
- Using `.update()` on a model with custom `save()` logic (e.g., file cleanup). The custom logic does not run.
- Assuming `annotate()` values are available on instances fetched without the annotation. They are computed per-queryset, not stored.
- Cross-scope query: calling `Model.objects.all()` inside a view that does not expect scoping, then getting zero results because the scope filtered everything out.
- Using `len(queryset)` instead of `queryset.count()`. `len()` fetches all objects into Python memory; `count()` runs `SELECT COUNT(*)`.

---

## Drills

1. In the Django shell, run `Submission.objects.all().query` to see the SQL. Then add `.select_related("event")` and compare the SQL.

2. Find a view in `src/pretalx/agenda/views/` that calls `submissions.all()` or `talks.all()`. Identify whether it uses `select_related` or `prefetch_related`. If it doesn't, is that an N+1 bug?

3. Read [src/pretalx/schedule/domain/release.py:60-71](src/pretalx/schedule/domain/release.py#L60-L71). Count how many SQL queries are executed. (Answer: 3 — two `UPDATE`s and one `bulk_create`.)

4. In the Django shell, use `django.db.connection.queries` to count queries for loading an event's submission list. Enable `DEBUG = True` first.

5. Find the `ScopedManager` usage in `Submission` and verify in the shell: inside a `scope(event=event)`, `Submission.objects.all()` and `Submission.all_objects.all()` return different results if there are submissions for multiple events.
