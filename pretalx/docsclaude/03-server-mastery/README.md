# Module 03 — Server Mastery

This module covers the server runtime — WSGI, Celery, Django REST Framework, and the authentication and multi-tenancy systems that enforce security at every API call.

After this module, you can explain: how a request reaches Django from the network, how background jobs are scheduled and executed, how the REST API authenticates and authorizes callers, and what prevents one event's data from appearing in another event's API response.

## Files in This Module

| File | Topic |
|------|-------|
| [01-runtimes-explained.md](01-runtimes-explained.md) | WSGI, gunicorn workers, Celery worker processes, and the production topology |
| [02-http-handlers.md](02-http-handlers.md) | DRF ViewSets, the request lifecycle for API calls, error boundary |
| [03-databases-and-data-layer.md](03-databases-and-data-layer.md) | Indexes, query plans, transactions, connection management |
| [04-api-internals.md](04-api-internals.md) | DRF serializers, versioning, field expansion, pagination |
| [05-auth-and-multi-tenancy.md](05-auth-and-multi-tenancy.md) | Token auth, session auth, `rules` permissions, event scoping, IDOR prevention |
| [exercises.md](exercises.md) | Runtime identification, auth traces, query counting |

## Estimated Time

1 week (week 5 in the overall plan).

## Entry Assumption

You have completed Modules 01 and 02. You understand Django middleware, the ORM, and Django's request lifecycle.
