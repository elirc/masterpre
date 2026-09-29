# Derived Data and Caching

Pretalx computes several values that are expensive to recompute on every request. This file covers where derived data lives, how it's cached, and what invalidates the cache.

---

## `@cached_property`: Request-Level Cache

`cached_property` (from `functools` or `django.utils.functional`) computes a value once on first access and stores it on the instance. Because instances are typically created per request, this is effectively a request-level cache.

```python
# Illustrative
class User(AbstractBaseUser):
    @cached_property
    def get_permissions_for_event(self):
        # DB query here, runs once per (user, request) pair
        return self._compute_permissions()
```

`cached_property` stores the result in `instance.__dict__`. Subsequent accesses retrieve from `__dict__` without calling the function. This means:

1. The cache is per-instance (per request, in practice).
2. Serialization (`pickle`, deepcopy) may or may not include the cached value depending on how `__dict__` is handled.
3. The cache is cleared if the instance is replaced, but not if the underlying DB data changes during the request — stale reads within a single request are possible.

**When to use:** Values that are expensive to compute and rarely change during a request (permission sets, event configuration, rendered markdown).

**When NOT to use:** Values that must reflect the most recent DB state (stock counts, seat counts for workshops). For these, use a fresh DB query or accept the staleness risk explicitly.

---

## ORM Annotations: Database-Computed Derived Data

Some derived data is computed in the database as part of the query:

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
queryset = queryset.annotate(**annotations)
```

`_current_schedule_pk` is computed in SQL as a subquery. It's attached to the `Event` object as an attribute when the queryset is evaluated. Every request that loads an event gets the current schedule's PK without a separate query.

This is more efficient than `cached_property` for data that is always needed: it's fetched in one query rather than two.

**When to annotate vs. when to use `cached_property`:**
- Use annotation when the value is needed for most instances in a list (e.g., every event needs its current schedule pk).
- Use `cached_property` when the value is needed only occasionally (e.g., permission sets are computed per user, not per event queryset).

---

## Signals for Derived State Invalidation

Some derived values are cached in the database (denormalized) and must be invalidated when their sources change.

**Example:** `Submission.slot_count` might be a denormalized count that is updated when `TalkSlot` objects are created or deleted. Signals handle this:

```python
# Illustrative pattern
@receiver(post_save, sender=TalkSlot)
def update_slot_count(sender, instance, **kwargs):
    instance.submission.slot_count = instance.submission.slots.count()
    instance.submission.save(update_fields=["slot_count"])
```

This pattern has a race condition: two concurrent TalkSlot saves could both read the same count, both write the same value, and one increment is lost. For low-concurrency conference management, this is acceptable. For high-concurrency systems, this would need `F()` expressions or `update()` with atomic increments.

**Pretalx's actual signal use:** Pretalx uses signals primarily for plugin extension points (the `cfp_steps` signal, `activitylog_display` signal) rather than for cache invalidation. Cache invalidation is mostly handled through fresh queries.

---

## `hierarkey`: Tiered Settings Cache

Pretalx uses `django-hierarkey` for settings that can be set at three levels: global (Django settings), organiser, and event.

```python
# Illustrative
event.settings.mail_from  # reads event's setting, falls back to organiser's, falls back to global
event.settings.mail_from = "custom@example.com"  # writes to event level
```

`hierarkey` caches settings on the settings object. The cache is per-request (the settings object is attached to the event, which is loaded per request). Writes invalidate the cache and write to the DB. Reads from the DB are prefetched into the cache on first access.

The tiered lookup (event → organiser → global) means changing an organiser setting automatically affects all events that haven't overridden it, without any invalidation logic.

---

## The `_current_schedule` Pattern

The `Event` object does not have a `current_schedule` FK — that would require a write to `Event` every time a schedule is released. Instead, the current schedule is found by query:

```python
# The subquery in EventPermissionMiddleware annotates events with their current schedule pk
# Views access it as: event._current_schedule_pk
```

This avoids a design problem: if `Event.current_schedule` were a FK, releasing a new schedule would require updating the `Event` row, which could cause lock contention during schedule release. The subquery approach reads the current schedule without locking `Event`.

---

## Derived Data in Serializers

DRF serializers can include `SerializerMethodField` for derived data:

```python
# Illustrative
class SubmissionSerializer(FlexFieldsModelSerializer):
    speaker_count = serializers.SerializerMethodField()

    def get_speaker_count(self, obj):
        return obj.speakers.count()
```

`SerializerMethodField` calls the method for each object in the serialized queryset. For a list of 100 submissions, this produces 100 queries. The solution is to annotate the queryset before serialization:

```python
queryset = Submission.objects.annotate(speaker_count=Count("speakers"))
```

The serializer then reads `obj.speaker_count` (the annotation) instead of calling `obj.speakers.count()` (a new query).

This is a concrete instance of the N+1 problem in serializers — watch for `get_*` methods in serializers that make ORM calls.

---

## Pitfall Checklist

- Using `@cached_property` on a model instance that is long-lived (stored in a module-level variable or a class attribute). The cache will never be invalidated and will serve stale data indefinitely.
- Relying on signal receivers to maintain denormalized counts without making them atomic. `F()` expressions prevent race conditions: `Submission.objects.filter(pk=pk).update(count=F("count") + 1)`.
- Annotating a queryset with an expensive subquery when only one object is needed. If you're fetching a single object with `.get()`, annotations add overhead. Use a second query or `cached_property` instead.
- Forgetting that `hierarkey` settings are cached: modifying settings in a test without clearing the cache will cause test isolation failures.
- Using `prefetch_related` on a queryset and then filtering the prefetched results in Python. The filter happens after the prefetch — all rows are fetched, then Python discards some. This is correct for small sets but wasteful for large ones.
- Calling `obj.related_set.count()` instead of `len(obj.related_set.all())` when the related set is already prefetched. `count()` issues a new SQL `COUNT` query even if the data is cached in `_prefetched_objects_cache`.
