# The Django Request Lifecycle

**Reference:** [Django: How the request/response cycle works](https://docs.djangoproject.com/en/6.0/topics/http/middleware/)

Understanding this lifecycle is the prerequisite to debugging anything in Django. When a request behaves unexpectedly, you need to know which layer is responsible.

---

## The Full Stack

```
Browser sends HTTP request
  → WSGI server (gunicorn/uwsgi)
    → Django's WSGIHandler
      → SecurityMiddleware
      → SessionMiddleware
      → ... (middleware stack)
      → EventPermissionMiddleware  ← pretalx-specific
      → URL resolver
        → View (CBV or function)
          → Form validation (if POST)
          → Domain logic
          → DB queries
          → Template rendering
      → Response flows back through middleware (in reverse)
← Browser receives HTTP response
```

This is not an abstraction — Django processes every request through this exact sequence.

---

## Middleware: The Request Pipeline

Django middleware is a stack of classes, each with an `__init__(self, get_response)` and a `__call__(self, request)`. The stack is configured in `settings.MIDDLEWARE`. Each middleware wraps the next one:

```python
# Illustrative — not from the repo
class SimpleMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response  # next middleware or view

    def __call__(self, request):
        # Before view
        response = self.get_response(request)  # call the rest of the stack
        # After view
        return response
```

The pretalx-specific middleware is `EventPermissionMiddleware`:

```python
# from src/pretalx/common/middleware/event.py:28-142
class EventPermissionMiddleware:
    def __call__(self, request):
        url = resolve(request.path_info)

        event_slug = url.kwargs.get("event")
        if event_slug:
            with scopes_disabled():
                request.event = get_object_or_404(queryset, slug__iexact=event_slug)

        self._select_locale(request)

        if event:
            with scope(event=event):
                response = self.get_response(request)
        else:
            response = self.get_response(request)

        return response
```

Three things happen here:
1. The event is loaded from the URL slug and attached to `request.event`. Every view handler can access `self.request.event`.
2. The locale is set based on the event's language settings (or the user's preference).
3. `scope(event=event)` wraps the entire downstream chain. All ORM queries inside the view automatically filter by this event.

**Why do this in middleware?** Because every view that handles event-scoped data needs the event object. Loading it once in middleware and attaching it to `request` is DRY and ensures consistent loading (including the prefetch of related data like `schedules`).

> **Senior aside:** *The middleware annotates the event queryset with the current schedule pk and the user's speaker name as SQL subqueries, not Python. This means the DB does one round-trip for the event, with those annotations computed in the same query. A naive implementation would make separate queries for these pieces of data on every request.*

---

## URL Routing

Pretalx's URL configuration lives in [src/pretalx/urls.py](src/pretalx/urls.py):

```python
# from src/pretalx/urls.py:24-38
urlpatterns = [
    path("orga/", include("pretalx.orga.urls", namespace="orga")),
    path("api/", include("pretalx.api.urls", namespace="api")),
    path("redirect/", redirect_view, name="redirect"),
    path("", include("pretalx.agenda.urls", namespace="agenda")),
    path("", include("pretalx.cfp.urls", namespace="cfp")),
    path("", include((plugin_patterns, "plugins"))),
]
```

The namespaces (`"orga"`, `"api"`, `"agenda"`) allow `reverse()` to be unambiguous: `reverse("orga:submission.list", kwargs={"event": event.slug})` vs `reverse("cfp:submission.confirm", ...)`.

Plugins add their URL patterns dynamically at startup by iterating all installed Django apps and importing their `urls.urlpatterns`. This is how the plugin system works — a plugin is a Django app with a `PretalxPluginMeta` class on its `AppConfig`.

**URL matching is first-match:** The `urlpatterns` list is checked in order. The empty string `""` includes for both agenda and cfp. Both can define patterns like `/<event>/`. Which one wins? The one listed first, unless the specific pattern inside one is more specific. Test your URL patterns if you add new routes.

---

## `resolve()` and URL Inspection

The middleware calls `url = resolve(request.path_info)` to get the resolved URL pattern before dispatching to the view. This gives access to:
- `url.url_name`: the named pattern, e.g., `"submission.list"`
- `url.namespaces`: the list of namespaces, e.g., `["orga"]`
- `url.kwargs`: URL keyword arguments, e.g., `{"event": "pycon-2024"}`

This is used for routing decisions in middleware without needing to dispatch to a view first.

---

## View Dispatch

Django routes to either a function-based view (FBV) or a class-based view (CBV). Pretalx uses CBVs almost exclusively.

For a CBV, Django calls `View.as_view()` which returns a function. When that function is called with the request, it:
1. Instantiates the view class
2. Calls `dispatch(request, *args, **kwargs)`
3. `dispatch` checks `request.method` and calls `self.get()`, `self.post()`, etc.

```python
# Illustrative — not from the repo
class SubmissionDetailView(View):
    def get(self, request, *args, **kwargs):
        submission = get_object_or_404(Submission, code=kwargs["code"])
        return TemplateResponse(request, "cfp/submission.html", {"submission": submission})
```

A fresh view instance is created for each request. This means it is safe to set attributes on `self` inside `dispatch` or `get`. There is no shared state between requests (unless you use class-level attributes, which are shared).

---

## Context Processors

Django context processors are functions that receive a request and return a dict of template variables. They run on every request for template responses. Pretalx adds event-specific context:

```python
# src/pretalx/agenda/context_processors.py (typical pattern)
def agenda_context(request):
    event = getattr(request, "event", None)
    if not event:
        return {}
    return {
        "event": event,
        "schedule": event.current_schedule,
    }
```

Context processors ensure that every template in the agenda namespace has `event` and `schedule` available without the view explicitly passing them. This is convenient but has a cost: the processor runs even for responses that don't need these values, and it must be defensive about missing attributes.

---

## `TemplateResponse` vs `HttpResponse`

Django provides two rendering paths:
- `HttpResponse(content="<html>...</html>")` — renders immediately
- `TemplateResponse(request, template_name, context)` — renders lazily (at the last moment before sending)

`TemplateResponse` is preferred in Django because:
1. Middleware can modify the context after the view returns (before rendering).
2. Template rendering errors are easier to catch if deferred.
3. Tests can inspect the context dict without parsing HTML.

Pretalx uses `TemplateResponse` in most views.

---

## The `@context` Decorator from `django-context-decorator`

Pretalx uses the `django-context-decorator` package which provides the `@context` decorator for CBVs:

```python
# Illustrative of the pattern used across pretalx orga views
from django_context_decorator import context

class EventDetailView(View):
    @context
    def event_name(self):
        return self.request.event.name
```

A method decorated with `@context` is automatically added to the template context by name. This replaces the boilerplate `get_context_data` override:

```python
# Without @context — verbose
def get_context_data(self, **kwargs):
    ctx = super().get_context_data(**kwargs)
    ctx["event_name"] = self.request.event.name
    return ctx
```

This is a genuine quality-of-life improvement for views with many context variables.

---

## Pitfall Checklist

- Forgetting that middleware modifies `request` in place. If middleware sets `request.event`, any code that runs before this middleware cannot access `request.event`.
- Mutating class-level attributes in a view. Class attributes are shared across requests; instance attributes are per-request.
- Using `HttpResponse` instead of `TemplateResponse` when you need middleware to modify the response context.
- Calling `resolve()` on a URL that doesn't match any pattern — it raises `Resolver404`.
- Assuming URL namespace prevents name collisions between apps. Namespaces must be unique, but patterns within them can shadow each other.
- Creating side effects (sending emails, writing to DB) in `__str__` or `__repr__`. These are called by Django internals, the debug toolbar, and the admin in unexpected contexts.
- Returning `None` from a view handler. Django expects an `HttpResponse` instance; returning `None` causes a confusing error.
- Using context processors for expensive operations. They run on every request for every template response.
- Not testing middleware in isolation. Middleware is easy to test by calling `__call__` directly with a fake request.
- Forgetting that `as_view()` is a classmethod that returns a function. The view class is not the function; you cannot pass CBV keyword arguments at URL registration time without using `as_view(kwarg=value)`.

---

## Drills

1. Set a breakpoint (or a `print`) in `EventPermissionMiddleware.__call__` and make a request to an event's schedule page. Confirm the order: middleware runs before the view.

2. Use `from django.urls import resolve` in the Django shell to resolve `/orga/events/` and `/<your-event>/submit/`. Print `url.url_name` and `url.namespaces` for each.

3. Find one view in `src/pretalx/orga/` that uses the `@context` decorator. Identify what template context variable it provides and where it is used in the template.

4. Write the minimal fake request needed to test `EventPermissionMiddleware._select_locale` in isolation. Read [src/tests/utils.py:34-48](src/tests/utils.py#L34-L48) for inspiration.

5. Find the `get_context_data` pattern in `src/pretalx/common/views/generic.py`. Compare it to the `@context` decorator approach. When would you prefer one over the other?
