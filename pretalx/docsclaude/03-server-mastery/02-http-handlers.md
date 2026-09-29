# HTTP Handlers: DRF ViewSets and the API Request Lifecycle

**Reference:** [Django REST Framework docs](https://www.django-rest-framework.org/)

Pretalx has two web interfaces: the browser interface (Django views + templates, covered in Module 02) and the REST API (Django REST Framework). The API has its own request lifecycle, authentication system, serializer layer, and error boundary.

---

## DRF ViewSet Dispatch

DRF `ViewSet`s replace Django's `View.dispatch()` with a more action-oriented dispatch:

```
GET /api/events/{event}/submissions/        → action="list"
POST /api/events/{event}/submissions/       → action="create"
GET /api/events/{event}/submissions/{code}/ → action="retrieve"
PATCH /api/events/{event}/submissions/{code}/ → action="partial_update"
DELETE /api/events/{event}/submissions/{code}/ → action="destroy"
```

The routing is set up in `urls.py` using DRF's `Router`:

```python
# Illustrative of DRF router pattern
from rest_framework.routers import DefaultRouter
router = DefaultRouter()
router.register("submissions", SubmissionViewSet)
```

`ViewSet.as_view({"get": "list"})` maps HTTP methods to ViewSet actions. The action name drives the permission check (via `ApiPermission._has_permission`).

---

## `PretalxViewSetMixin`

```python
# from src/pretalx/api/views/mixins.py:20-84
class PretalxViewSetMixin:
    endpoint = None

    @cached_property
    def api_version(self):
        return get_api_version_from_request(self.request)

    def get_serializer_class(self):
        base_class = self.serializer_class
        return self.get_versioned_serializer(base_class.__name__)

    def perform_create(self, serializer):
        super().perform_create(serializer)
        serializer.instance.log_action(".create", person=self.request.user, orga=True)

    def perform_update(self, serializer):
        old_data = serializer.instance.get_instance_data()
        super().perform_update(serializer)
        new_data = serializer.instance.get_instance_data()
        serializer.instance.log_action(".update", ...)
```

Three important behaviors:
1. **API versioning:** `get_serializer_class()` selects the serializer based on the API version in the request header. The same ViewSet can serve multiple API versions by returning different serializer classes.
2. **Automatic audit logging:** `perform_create` and `perform_update` call `log_action` automatically. Every API write is logged without each ViewSet explicitly calling it.
3. **Change tracking:** `perform_update` captures `old_data` before the update and `new_data` after, passing both to `log_action` so the log records what changed.

> **Senior aside:** *Automatically logging all API writes in the mixin is a correctness guarantee — no ViewSet can "forget" to log. But it also means the log action is always `.update` for any partial update, regardless of which fields changed. The `log_action` method uses `compute_log_changes(old_data, new_data)` to diff them, but the action type is generic. A more sophisticated audit trail would have semantic action types per field change.*

---

## `ApiPermission`

```python
# from src/pretalx/api/permissions.py:18-72
class ApiPermission(BasePermission):
    def _has_permission(self, view, obj, request):
        event = getattr(request, "event", None)
        if request.auth:
            if event:
                if event not in request.auth.events.all():
                    return False
                if is_only_reviewer(request.user, event) and not can_view_speaker_names(
                    request.user, event
                ):
                    return False
            endpoint = getattr(view, "endpoint", None)
            if endpoint:
                if not request.auth.has_endpoint_permission(endpoint, permission_action):
                    return False

        permission_required = permission_map.get(permission_action) or model_perm
        return request.user.has_perm(permission_required, permission_object)
```

The permission check runs in layers:
1. **Token event access:** Does the API token have access to this event? Tokens are scoped to events.
2. **Reviewer data protection:** A reviewer with no speaker name visibility cannot use the API for that event — `?expand=` queries could leak speaker data.
3. **Endpoint permission:** Does the token have permission for this endpoint + HTTP method?
4. **Object permission:** Does the user have the `rules` permission for the specific object?

If any check fails, the request gets 403. This is defense-in-depth: four independent checks, any one of which blocks unauthorized access.

---

## Error Handling in the API

DRF translates exceptions to JSON responses. Pretalx customizes this in `src/pretalx/api/exceptions.py`:

```python
# from src/pretalx/api/exceptions.py (approximate pattern)
from rest_framework.views import exception_handler

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if response is None:
        # Unhandled exception — DRF doesn't know what to do
        return Response(
            {"detail": "Internal server error"},
            status=500,
        )
    return response
```

In DRF, `ValidationError` from a serializer becomes a 400 response with field-level errors. `PermissionDenied` becomes 403. `NotFound` becomes 404. Unhandled Python exceptions (not DRF exceptions) would normally return HTML 500 pages — the custom handler converts them to JSON.

---

## The `log` Action: Object Changelog Endpoint

```python
# from src/pretalx/api/views/mixins.py:87-106
class ActivityLogMixin:
    @action(detail=True, methods=["GET"], url_path="log")
    def log(self, request, **kwargs):
        if request.user.is_anonymous or not request.user.has_perm(
            Event.get_perm("orga_access"), self.event
        ):
            raise exceptions.PermissionDenied
        obj = self.get_object()
        logs = obj.logged_actions().select_related("person", "event")
        page = self.paginate_queryset(logs)
        serializer = ActivityLogSerializer(page, many=True, ...)
        return self.get_paginated_response(serializer.data)
```

Any ViewSet that inherits `ActivityLogMixin` gets a `/log/` endpoint that returns the object's audit trail. This is a reusable mixin — one implementation, many endpoints.

The permission check here is a hard permission check independent of the ViewSet's regular permission map: only users with `orga_access` can see logs. This is correct — logs may contain sensitive data (reviewer identities, state change history) that should not be exposed to non-orga users.

---

## Pitfall Checklist

- Returning 200 from a failed operation. DRF's `Response({"error": "..."}, status=200)` is a common mistake; use `400` for client errors.
- Not setting `permission_classes` on a ViewSet. DRF's default may be too permissive or too restrictive depending on settings.
- Using `serializer.save()` without calling `perform_create`/`perform_update`. The audit log calls in the mixin are bypassed.
- Accessing `self.event` before the DRF authentication middleware sets `request.auth`. The `@cached_property` is safe, but calling it from `__init__` is not.
- Forgetting that DRF's `ValidationError` takes a `detail` argument, not `message`. `raise ValidationError("message")` works, but `raise ValidationError(message="message")` raises `TypeError`.
- Returning a non-serializable object from a DRF view. DRF's response renderer will fail with a confusing error.
- Not checking `is_only_reviewer` before exposing speaker data. The API permission does this, but custom views must replicate it.
- Using `list()` on a queryset before paginating. Pagination works on querysets; converting to a list forces full evaluation before pagination.
- Not handling `DoesNotExist` in `retrieve()`. Raise `NotFound` instead; an unhandled exception produces 500.
- Ignoring the `perform_create`/`perform_update` hooks when overriding behavior. The audit log is there for a reason.

---

## Drills

1. Read [src/pretalx/api/permissions.py](src/pretalx/api/permissions.py). What happens if `request.auth` is `None` (unauthenticated request)? Does it still check object-level permissions?

2. Trace an API request for `GET /api/events/{event}/submissions/?expand=speakers`. What permission checks run? Where does the `expand` expansion happen?

3. Read `perform_update` in [src/pretalx/api/views/mixins.py:59-69](src/pretalx/api/views/mixins.py#L59-L69). What happens to the audit log if the update fails (serializer raises `ValidationError`)? Is `log_action` called?

4. Find a ViewSet that has a custom `permission_map`. What actions does it differentiate from the default?

5. Run `GET /api/events/{event}/submissions/{code}/log/` in the API. Examine the JSON response. What fields does `ActivityLogSerializer` return?
