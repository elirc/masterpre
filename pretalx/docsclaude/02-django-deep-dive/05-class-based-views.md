# Class-Based Views: The Pretalx View Layer

**Reference:** [Django CBV documentation](https://docs.djangoproject.com/en/6.0/topics/class-based-views/)

Django's class-based views (CBVs) are one of the most misunderstood parts of the framework. The mixin hierarchy is deep, and the `as_view()` dispatch mechanism is non-obvious. Pretalx's views build on this heavily, adding its own mixins. Understanding the dispatch mechanism first makes everything else readable.

---

## How CBV Dispatch Works

When Django routes a URL to a CBV, it calls `View.as_view()(**initkwargs)`. `as_view()` returns a closure:

```python
# Illustrative — simplified from Django source
@classmethod
def as_view(cls, **initkwargs):
    def view(request, *args, **kwargs):
        self = cls(**initkwargs)
        self.setup(request, *args, **kwargs)
        return self.dispatch(request, *args, **kwargs)
    return view
```

A new instance is created for each request. `setup()` sets `self.request`, `self.args`, `self.kwargs`. Then `dispatch()` routes by HTTP method:

```python
# Illustrative — simplified from Django source
def dispatch(self, request, *args, **kwargs):
    handler = getattr(self, request.method.lower(), self.http_method_not_allowed)
    return handler(request, *args, **kwargs)
```

So `self.get()` handles GET requests, `self.post()` handles POST requests, etc.

---

## `PermissionRequiredMixin` from `rules`

Pretalx uses `rules.contrib.views.PermissionRequiredMixin`:

```python
# Typical view in src/pretalx/orga/
from rules.contrib.views import PermissionRequiredMixin

class SubmissionDetailView(PermissionRequiredMixin, DetailView):
    permission_required = "submission.view_submission"

    def get_permission_object(self):
        return self.object
```

`PermissionRequiredMixin` calls `request.user.has_perm(permission_required, object)` before dispatching. If the check fails, it returns 403 or redirects to login.

The `get_permission_object()` method provides the object to test the permission against. Without it, the permission is tested against `None`, which works for event-level permissions but not for object-level permissions.

**Critical:** The mixin calls `get_object()` to get the object for permission checking. If `get_permission_object()` calls `self.object`, you must ensure `self.object` is set before the permission check runs. In `DetailView`, `get_object()` is called by `dispatch()`, which runs after `PermissionRequiredMixin.dispatch()` — so `self.object` may not be set yet. This is why `get_permission_object()` typically calls `self.get_object()` directly.

---

## Common View Mixins in Pretalx

```python
# from src/pretalx/common/views/mixins.py:39-58
class Filterable:
    filter_fields = []
    default_filters = []

    def filter_queryset(self, qs):
        if self.filter_fields:
            qs = self._handle_filter(qs)
        if "q" in self.request.GET:
            query = urllib.parse.unquote(self.request.GET["q"])
            qs = self.handle_search(qs, query, self.get_default_filters())
        ...
        return qs
```

`Filterable` adds URL parameter filtering to list views. The `filter_fields` class attribute lists which URL params can be used as filters. The mixin reads `request.GET` and applies `.filter(**kwargs)` to the queryset.

The mixin also handles OR lookups by parsing values with double-underscore separators — an extension to Django's ORM lookup syntax that is specific to pretalx.

`PaginationMixin` (later in the same file) adds pagination using Django's `Paginator` class.

---

## `FormSignalMixin`: Plugin Form Extension

```python
# from src/pretalx/common/views/generic.py:43-63
class FormSignalMixin:
    extra_forms_signal = None

    @cached_property
    def extra_forms(self):
        signal = import_string(self.extra_forms_signal)
        ...
        for _receiver, response in signal.send_robust(
            sender=sender, request=self.request, **kwargs
        ):
            if isinstance(response, list):
                forms.extend(response)
        return forms
```

`FormSignalMixin` allows plugins to inject additional forms into a view. The view emits a signal; plugins respond with form instances. The mixin saves all extra forms alongside the main form.

This is the plugin extension pattern applied to forms. An event registration plugin might add extra fields to the speaker profile form by responding to its signal.

---

## The Wizard: `CfPFlow` as a Custom CBV

The CfP submission flow (`src/pretalx/cfp/flow/`) is a custom wizard pattern, not a standard Django CBV. It maintains state across multiple HTTP requests by storing step data in the session. The view layer (likely in `src/pretalx/cfp/views/`) instantiates `CfPFlow` for each request and calls `step.render()` or `step.post()` based on which step the user is on.

Understanding this requires tracing from the URL pattern through the view to the flow class to the step class. This is Module 06's primary feature thread trace.

---

## Template-Response Subclasses

Pretalx uses `TemplateResponse` as the primary response type. For HTMX partial responses (when a request comes with the `HX-Request` header), some views return a different template:

```python
# from src/pretalx/common/views/helpers.py (illustrative)
def is_htmx(request):
    return request.headers.get("HX-Request") == "true"

def get_htmx_target(request):
    return request.headers.get("HX-Target")
```

HTMX is a JavaScript library that makes partial page updates via HTML fragments. When an HTMX request comes in, the view can render just the changed fragment instead of the full page. Pretalx uses this in the orga interface for inline updates.

---

## CBV vs FBV: When Each Is Appropriate

Django supports both. Pretalx uses almost exclusively CBVs. The tradeoffs:

| | CBVs | FBVs |
|---|---|---|
| Reuse | Mixin composition | Function composition |
| Readability | Dispatch is implicit | Dispatch is explicit |
| Testing | Test the class | Test the function |
| Overhead | One instance per request | None |

The mixin composition in CBVs is why pretalx uses them: `ReadListView(PermissionRequiredMixin, Filterable, PaginationMixin, SingleTableMixin, ListView)` combines five behaviors cleanly. Implementing the same with FBV decorators is possible but verbose.

The downside: the MRO for a deeply-mixed CBV is non-obvious. When `save()` is called, which mixin's `save()` runs first? Understanding `View.__mro__` is essential for debugging.

---

## Pitfall Checklist

- Accessing `self.object` in a method that runs before `dispatch()` has set it. Call `self.get_object()` explicitly if you need it early.
- Forgetting to call `super().dispatch()` in a mixin. The chain breaks and neither the view nor subsequent mixins run.
- Using class-level mutable attributes (lists, dicts) on a CBV. They persist across requests because Python class attributes are shared.
- Not setting `permission_required` when using `PermissionRequiredMixin`. The mixin silently passes without checking permissions.
- Returning `None` from `get()` or `post()`. Django expects an `HttpResponse`; `None` causes an internal server error.
- Mixing `SingleObjectMixin` and `MultipleObjectMixin` in one view. They have conflicting `get_queryset()` contracts.
- Using `get_context_data()` without calling `super().get_context_data(**kwargs)`. Upstream context (template name, form object) is lost.
- Forgetting that `as_view()` creates a new instance per request. If you set `self.foo` in `__init__`, it must also be set via `as_view(foo=...)` or `setup()`.
- Using `LoginRequiredMixin` when `PermissionRequiredMixin` is already checking authentication. Double middleware is harmless but redundant.
- Raising `PermissionDenied` in a test without setting `request.user`. The permission mixin will raise `AttributeError` instead of the expected 403.

---

## Drills

1. Find a CBV in `src/pretalx/orga/` that inherits from `PermissionRequiredMixin`. Identify: what `permission_required` is set? What object does `get_permission_object()` return?

2. Print `SubmissionDetailView.__mro__` in the shell. Identify the order in which `get_context_data` would be resolved across all the base classes.

3. Write a unit test for one view using `make_request` and `make_view` from [src/tests/utils.py](src/tests/utils.py). Call `view.get(request)` and verify the response status code.

4. Find where `FormSignalMixin` is used. Identify: what signal does it use? Write a test receiver that injects a simple form. Does the injected form's `save()` get called?

5. Read `src/pretalx/common/views/generic.py:43-63`. If a plugin receiver returns a form that fails validation (`.is_valid()` returns `False`), what happens? Does the main form still save?
