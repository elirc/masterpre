# Runtimes: WSGI, Gunicorn, and Celery

**Reference:** [PEP 3333 — WSGI](https://peps.python.org/pep-3333/), [gunicorn docs](https://docs.gunicorn.org/), [Celery docs](https://docs.celeryq.dev/)

Understanding how pretalx runs in production explains why it is designed the way it is. The design decisions around Celery, `transaction.on_commit`, and synchronous views all make sense when you understand the process topology.

---

## WSGI: The Web Server Interface

Python web applications speak to web servers via the WSGI interface (or ASGI for async). WSGI defines a simple protocol: a web server calls `application(environ, start_response)`, and the app returns the response body as an iterable.

Django implements this in `src/pretalx/wsgi.py`:

```python
# from src/pretalx/wsgi.py (typical Django wsgi.py)
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

`get_wsgi_application()` returns Django's `WSGIHandler`, which runs the middleware stack and dispatches to views.

---

## Gunicorn: The Process Manager

In production, gunicorn sits between the network (nginx) and Django:

```
nginx (reverse proxy, TLS termination)
  → gunicorn (process manager)
    → worker process 1 (Django)
    → worker process 2 (Django)
    → worker process N (Django)
```

Each gunicorn worker is a separate Python process with its own GIL, its own memory space, and its own DB connection pool. Workers do not share state.

**Worker types:** Gunicorn offers sync workers (handle one request at a time) and async workers (gevent, eventlet — handle many concurrent requests via cooperative multitasking). Pretalx typically uses sync workers. With sync workers, the number of concurrent requests is the number of workers.

**Why this topology:** Nginx handles slow clients (it buffers request bodies before forwarding to gunicorn). Gunicorn manages worker lifecycle (kills and restarts crashed workers). Each Django worker processes one request at a time. This is simple, predictable, and scales by adding workers.

> **Senior aside:** *The sync worker model means a slow DB query blocks that worker for its duration. If you have 4 workers and 4 slow queries, no new requests can be served. This is why DB query optimization matters — not just for user experience, but for overall throughput.*

---

## Celery: The Background Worker

Celery is a separate process entirely. It does not handle HTTP requests. It picks up jobs from a message broker (Redis) and executes them.

In production:

```
Redis (broker)
  ← Web workers push tasks (apply_async)
  → Celery workers pull tasks (from queue)
    → Celery worker 1
    → Celery worker 2
    → Celery worker N
```

The Celery app is configured in `src/pretalx/celery_app.py`:

```python
# from src/pretalx/celery_app.py:17-19
app = Celery("pretalx")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

`namespace="CELERY"` means Celery reads all `CELERY_*` settings from Django's settings module. This allows Django's settings to configure both the web app and the task queue.

---

## What Happens When Redis Is Unavailable

```python
# from src/pretalx/mail/domain/send.py:86-90
try:
    task_send_draft.apply_async(args=[mail.pk], ignore_result=True)
except (OSError, OperationalError) as exc:
    mail.mark_failed(exc)
    return
```

If Redis is down, `apply_async` raises `OperationalError` (from kombu, Celery's messaging library) or `OSError`. Pretalx catches these and marks the mail as failed. The mail is not silently dropped — it transitions to a failed state, which the admin can retry.

This is the correct production pattern: never assume the broker is available. Always handle the failure case.

---

## Management Commands: Administrative Runtime

Pretalx's management commands run in a third context: a one-off process, not a web worker and not a Celery worker.

```
python -m pretalx migrate
python -m pretalx init
python -m pretalx runperiodic
```

`python -m pretalx` maps to `src/pretalx/__main__.py`, which sets up Django and delegates to `django-admin`. Management commands run with full Django context (same settings, same DB) but no HTTP request. They are useful for:
- Database migrations
- One-time data operations
- Scheduled periodic tasks (`runperiodic` runs periodic Celery beats)
- Admin operations

The key difference from views: no request object, no session, no CSRF. Code that accesses `self.request` will fail in a management command.

---

## The Static File Serving Chain

Pretalx uses `whitenoise` for static files:

```
nginx (in production)  OR  whitenoise (simpler deployments)
  → Django (for everything else)
```

`whitenoise` is a WSGI middleware that serves files from the `STATIC_ROOT` directory. It is configured in `settings.MIDDLEWARE` before Django's request handling. It adds cache headers and supports Brotli/gzip compression.

For production:
1. `python -m pretalx rebuild` (or equivalent) collects and builds static files.
2. `whitenoise` serves them from `STATIC_ROOT` with aggressive cache headers.
3. Nginx can optionally serve them even faster by proxying directly to the filesystem.

---

## Pitfall Checklist

- Running management commands without the correct `DJANGO_SETTINGS_MODULE`. Always verify before running migrations.
- Assuming gunicorn sync workers handle concurrent requests. They don't. One worker, one request at a time.
- Not handling broker unavailability in tasks that call `apply_async`. The broker can fail; the caller must be prepared.
- Starting Celery workers before running `migrate`. Tasks that reference new models will fail.
- Not setting `CELERY_TASK_ALWAYS_EAGER = True` in test settings. Tasks enqueued in tests will hit the broker (or fail) unless eager mode is on.
- Sharing state between gunicorn workers via module-level globals. Each worker is a separate process; globals are not shared.
- Forgetting that Celery workers need to be restarted after code changes (in production). Unlike gunicorn workers (which are reloaded by the process manager), Celery workers typically need a manual restart.
- Using `task.delay()` instead of `task.apply_async()`. `delay()` is a shorthand that does not accept `countdown`, `eta`, or `queue` parameters.
- Not setting `ignore_result=True` for tasks where the return value is not used. Results accumulate in the broker (or result backend) if not cleared.

---

## Drills

1. Read `src/pretalx/__main__.py`. How does `python -m pretalx` map to `django-admin` commands?

2. In development, what happens if you start the dev server without Redis? Does Celery work? Find where the fallback behavior is configured.

3. Read `src/pretalx/celery_app.py:22-49` (the `send_exception_email` function). Under what conditions does it NOT send an email? Why are those conditions excluded?

4. Run `python -m pretalx runperiodic` in the Django shell (or examine the command). What tasks does it trigger periodically?

5. Find where `CELERY_TASK_ALWAYS_EAGER` is set in the test settings. What does it do, and what would happen to task tests if it were removed?
