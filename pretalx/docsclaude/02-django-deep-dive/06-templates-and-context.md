# Templates and Context

**Reference:** [Django template language](https://docs.djangoproject.com/en/6.0/topics/templates/)

Django's template language is intentionally limited. It cannot execute arbitrary Python, cannot import modules, and has restricted access to object methods. This is not a bug — it is the design: templates handle presentation, views handle logic.

---

## Template Inheritance

Pretalx uses deep template inheritance. The typical structure:

```
base.html
└── agenda/base.html         ← adds agenda nav
    └── agenda/schedule.html ← overrides content block

orga/base.html               ← adds orga nav
└── orga/submission.html     ← overrides content block
```

Django's `{% block %}` and `{% extends %}` implement this. A child template `{% extends "parent.html" %}` and then overrides named blocks. Blocks not overridden use the parent's content.

Understanding template inheritance tells you where to add a new template variable: if you need it on every page of the orga interface, add it to `orga/base.html`'s context processor or view. If you only need it on one page, add it to that page's view.

---

## Context Processors

Context processors run on every request that produces a `TemplateResponse`. They receive the request and return a dict merged into the template context.

Pretalx defines event-specific context processors in `src/pretalx/agenda/context_processors.py` and `src/pretalx/common/context_processors.py`. Common patterns:

```python
# Typical context processor pattern
def event_context(request):
    if not hasattr(request, "event") or not request.event:
        return {}
    return {
        "event": request.event,
        "event_name": request.event.name,
    }
```

The `return {}` guard for missing `request.event` is important: context processors run on ALL requests, including those not associated with an event (like the login page). Failing to guard raises `AttributeError`.

---

## Template Tags and Filters

Custom template tags extend the template language. Pretalx defines them in `src/pretalx/common/templatetags/`:

```
templatetags/
  rich_text.py       ← render markdown as HTML
  safelink.py        ← safe URL generation
  thumbnail.py       ← image resizing
  event_tags.py      ← event-specific helpers
  times.py           ← time formatting
  vite.py            ← Vite asset URL resolution
```

Template tags come in three forms:
1. **Simple tags** (`@register.simple_tag`): Return a value, optionally taking context variables.
2. **Inclusion tags** (`@register.inclusion_tag`): Render a sub-template and return the result.
3. **Block tags** (`{% tag %}...{% endtag %}`): Wrap template content.

The `rich_text.py` tag renders Markdown as sanitized HTML — the `bleach` sanitizer strips dangerous tags. This is where the `bleach` import is deferred (it is slow to load):

```python
# Pattern in rich_text.py
def rich_text(value):
    import bleach  # noqa: PLC0415 -- slow import, deferred
    ...
```

The `vite.py` tag resolves Vite asset URLs from a manifest file, converting source paths to cache-busted production paths. This is the bridge between pretalx's JavaScript assets (built with Vite) and Django's template rendering.

---

## `MarkdownField` and Content Safety

```python
# from src/pretalx/submission/models/submission.py:140
abstract = MarkdownField(null=True, blank=True, verbose_name=_("Abstract"))
```

`MarkdownField` is a custom field defined in `src/pretalx/common/models/fields.py`. It stores Markdown text in the database and renders it as HTML on display. The rendering uses `bleach` to strip any HTML tags the submitter might have injected.

This is a content security pattern: user-entered Markdown is stored as-is (raw text), but rendered through a sanitizer before display. If you store HTML and sanitize at render time, you catch any future bypass by re-sanitizing. If you sanitize at store time and serve raw, a bypass requires database editing to fix.

> **Senior aside:** *Storing raw user input and sanitizing at render time is the more secure pattern because it gives you the option to re-sanitize everything if a sanitizer bypass is discovered. Storing "already sanitized" HTML means you can't recover from a past sanitizer vulnerability without re-processing all historical content.*

---

## The `@context` Decorator Pattern

As mentioned in `01-request-lifecycle.md`, the `@context` decorator from `django-context-decorator` exposes view methods as template context variables:

```python
# Illustrative of the pattern
from django_context_decorator import context

class SubmissionListView(ListView):
    @context
    def has_proposals(self):
        return self.request.user.is_authenticated and \
               Submission.objects.filter(speakers__user=self.request.user).exists()
```

The `has_proposals` method's return value is available as `{{ has_proposals }}` in the template. The decorator wraps the method as a `cached_property` in the template context.

Compare to the alternative: manually adding it in `get_context_data`:

```python
def get_context_data(self, **kwargs):
    ctx = super().get_context_data(**kwargs)
    ctx["has_proposals"] = ...
    return ctx
```

For views with 10+ context variables, `@context` is substantially cleaner. The tradeoff: `@context` methods are only accessible via the template context, not as `self.has_proposals` in the view code.

---

## Static Files and Vite Integration

Pretalx uses Vite (a JavaScript build tool) for its JavaScript assets. In development, the Vite dev server serves JS/CSS assets directly. In production, Vite builds a manifest that maps source file paths to content-hashed output paths.

The `vite` template tag reads this manifest:

```python
# src/pretalx/common/templatetags/vite.py (typical implementation)
@register.simple_tag
def vite_asset(path):
    manifest = _load_manifest()
    return manifest[path]["file"]
```

In templates:
```html
<script src="{% vite_asset 'src/main.js' %}"></script>
```

This produces either the dev server URL or the content-hashed production URL, depending on the environment. `whitenoise` serves the static files in production.

---

## Template Security

Django's template language escapes HTML by default in `{{ variable }}` output. To render raw HTML, you use `{{ value|safe }}` or `{% autoescape off %}` — both of which are security risks if applied to user input.

Pretalx uses the pattern of sanitizing before marking safe:

```python
# from src/pretalx/common/templatetags/rich_text.py (typical)
from django.utils.safestring import mark_safe

def rich_text(value):
    import bleach
    cleaned = bleach.clean(markdown(value), tags=ALLOWED_TAGS, ...)
    return mark_safe(cleaned)
```

`mark_safe` tells Django "I have already handled escaping; do not escape this again." Only call `mark_safe` on strings you have sanitized yourself.

---

## Pitfall Checklist

- Using `{{ variable|safe }}` on user input without sanitization. This is an XSS vulnerability.
- Calling `mark_safe` in a place where the input is not sanitized. The name is misleading — it doesn't make the content safe, it marks it as already-safe.
- Putting business logic in templates. Template tags that run queries or modify state are an anti-pattern.
- Not guarding context processors against missing request attributes. They run on all requests; `request.event` may not exist.
- Forgetting `{% load templatetag_module %}` in a template. The tag is silently not available.
- Using template inheritance deeper than 3–4 levels. Deep inheritance trees are hard to navigate and debug.
- Using `{% include %}` in a loop with no caching. Each `{% include %}` re-parses the included template.
- Accessing model methods in templates that trigger DB queries. Each call is a round-trip.
- Relying on `{{ variable }}` output being escaped by a template filter other than the default. Chaining filters can produce unescaped output.
- Rendering user-provided CSS or HTML outside a sanitized context.

---

## Drills

1. Find a template in `src/pretalx/agenda/templates/` that extends another template. Trace the inheritance chain to the root. How many levels deep is it?

2. Find one use of `{% load rich_text %}` and `{% rich_text variable %}`. Read the `rich_text.py` tag implementation. Confirm it calls `bleach.clean`.

3. Read `src/pretalx/common/templatetags/vite.py`. In development mode, does it read the Vite manifest file or use the dev server URL? How does it know which mode it's in?

4. Add a `@context` method to a view in `src/pretalx/orga/` that you are studying. Verify the value is available in the template without changing `get_context_data`.

5. Find a `{{ variable|safe }}` usage in a pretalx template. Trace where that variable comes from and confirm it is sanitized before being marked safe.
