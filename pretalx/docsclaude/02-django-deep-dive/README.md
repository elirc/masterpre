# Module 02 — Django Deep Dive

**Reference:** [Django 6.0 documentation](https://docs.djangoproject.com/en/6.0/)

Pretalx is a Django application. Not Django REST Framework — not Next.js calling a Django backend — Django with templates, forms, class-based views, the ORM, signals, middleware, and management commands. Understanding Django deeply is prerequisite to contributing meaningfully to pretalx.

This module does not repeat the Django docs. It uses pretalx's specific code as the worked example and focuses on the parts that a junior developer misunderstands or takes on faith.

## Files in This Module

| File | Topic |
|------|-------|
| [01-request-lifecycle.md](01-request-lifecycle.md) | From socket to template: how Django processes a request |
| [02-orm-in-depth.md](02-orm-in-depth.md) | QuerySets, lazy evaluation, N+1, select_related, prefetch_related |
| [03-forms-and-validation.md](03-forms-and-validation.md) | Django forms, ModelForms, clean methods, and where validation happens |
| [04-signals-and-receivers.md](04-signals-and-receivers.md) | Django's signal system, how pretalx uses it, and when NOT to use signals |
| [05-class-based-views.md](05-class-based-views.md) | CBV internals, mixins, and the view hierarchy in pretalx |
| [06-templates-and-context.md](06-templates-and-context.md) | Django templates, context processors, template tags, and pretalx's patterns |
| [exercises.md](exercises.md) | ORM queries, form validation traces, view dispatch exercises |

## Estimated Time

2 weeks (part of weeks 3–4 in the overall plan).

## Entry Assumption

You have built something with Django before. You know what a model is and have used the admin. You have not necessarily read how `QuerySet.filter()` generates SQL or how Django's form validation pipeline works.
