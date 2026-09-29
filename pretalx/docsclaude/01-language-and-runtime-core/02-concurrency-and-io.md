# Concurrency and I/O in Python

**Reference:** [Python GIL documentation](https://docs.python.org/3/glossary.html#term-global-interpreter-lock), [Celery docs](https://docs.celeryq.dev/en/stable/)

Python's concurrency model is unusual compared to Go or Java. Understanding it prevents an entire class of performance mistakes and explains every design decision pretalx makes around blocking I/O.

---

## The GIL

CPython has a Global Interpreter Lock (GIL): a mutex that allows only one thread to execute Python bytecode at a time. This means:

- Python threads do not achieve true CPU parallelism for CPU-bound work.
- Python threads DO achieve I/O parallelism, because the GIL is released during blocking I/O calls (file reads, network sockets, database queries).
- The standard answer to CPU parallelism in Python is multiprocessing, not threading.

**Why the GIL exists:** It simplifies CPython's memory management. Reference counting (Python's primary garbage collection mechanism) would require atomic operations on every reference if the GIL didn't exist — which would be slower for single-threaded code.

**What this means for pretalx:** Pretalx runs under a WSGI server (typically gunicorn) with multiple worker processes. Each process has its own GIL. Database queries are I/O operations — so a thread waiting on a DB query releases the GIL and lets other threads run. The concurrency model is: **multiple processes, each potentially multi-threaded, I/O-overlapping fine, CPU parallelism via processes.**

> **Senior aside:** *Python 3.13 introduces the "no-GIL" experimental build (PEP 703). It is not used in production pretalx yet, and the pyproject.toml requires Python 3.13+ but does not opt into the no-GIL variant. This will matter once the no-GIL build becomes the default; code that relies on GIL-mediated atomicity (e.g., reading a shared dict without a lock) will have races.*

---

## Django and WSGI: Synchronous by Default

Django's request/response cycle is synchronous. A Django view function runs to completion on a single thread before the next request is handled on that thread. Under gunicorn's sync workers, each worker process handles one request at a time per thread.

```
Browser → gunicorn worker → Django URL routing → Middleware → View → DB → Response
```

Everything in this chain is synchronous. The view blocks on the database query. If the query takes 2 seconds, that worker is occupied for 2 seconds.

Django also supports ASGI (async views, async middleware) but pretalx does not use async views. The codebase is entirely synchronous Django. This is not a flaw; it is a deliberate simplicity choice. Pretalx does not serve millions of requests per second.

---

## Celery: Async Without Async

The way pretalx handles long-running work is not async/await — it is Celery tasks dispatched to a background worker process.

The Celery app is configured in [src/pretalx/celery_app.py](src/pretalx/celery_app.py):

```python
# from src/pretalx/celery_app.py:17-19
app = Celery("pretalx")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

`autodiscover_tasks()` imports `tasks.py` from every installed Django app and registers `@app.task` decorated functions.

**The pattern for using Celery:**

```python
# from src/pretalx/submission/domain/submission.py:163-168
def queue_initial_mails(submission, *, person):
    transaction.on_commit(
        lambda: task_send_initial_mails.apply_async(
            kwargs={"submission_id": submission.pk, "person_id": person.pk},
            countdown=60,
        )
    )
```

Three things to notice:
1. `task_send_initial_mails.apply_async(kwargs=...)` enqueues a job to Celery's broker (Redis or similar). It does not run the task. It returns immediately.
2. `transaction.on_commit(...)` delays the enqueue until the current DB transaction commits. This prevents the race condition where the Celery worker picks up the job before the DB row it depends on is committed.
3. `countdown=60` delays the task by 60 seconds. This gives the user time to correct any submission errors before the confirmation email goes out.

> **Senior aside:** *The `transaction.on_commit` pattern is load-bearing. Without it, a Celery task that fetches `QueuedMail.objects.get(pk=queued_mail_id)` can raise `DoesNotExist` if the enqueue happens before the outer transaction commits. This is a distributed system problem, not a Python problem.*

---

## Celery Task Design: Retry Logic

The mail sending tasks in [src/pretalx/mail/tasks.py](src/pretalx/mail/tasks.py) show production-grade Celery task design:

```python
# from src/pretalx/mail/tasks.py:27-55
@contextmanager
def retryable_smtp(task):
    try:
        yield
    except SMTPResponseException as exception:
        if exception.smtp_code in _RETRYABLE_SMTP_CODES:
            with suppress(task.MaxRetriesExceededError):
                task.retry(max_retries=5, countdown=2 ** (task.request.retries * 2))
        logger.exception("Error sending email")
        raise
    except Exception:
        logger.exception("Error sending email")
        raise
```

Key patterns:
- `task.retry(countdown=2**retries*2)` is exponential backoff. First retry: 1 second, second: 4, third: 16, fourth: 64, fifth: 256. Prevents hammering a misbehaving SMTP server.
- `suppress(task.MaxRetriesExceededError)` allows the code to fall through to logging and re-raising the original SMTP exception when the retry budget is exhausted.
- `Retry` exceptions (raised by `task.retry`) must propagate out — catching them silently would prevent rescheduling.

```python
# from src/pretalx/mail/tasks.py:58-86
@app.task(bind=True, name="pretalx.mail.send_draft")
def task_send_draft(self, queued_mail_id):
    ...
    try:
        with retryable_smtp(self):
            smtp.deliver_persisted(mail)
    except Retry:
        raise  # task.retry rescheduled us; let Celery handle it.
    except Exception:
        mail.mark_failed(exception)
    else:
        mail.mark_sent()
```

`bind=True` gives the task access to `self` (the task instance), which provides `self.retry`, `self.request.retries`, and `self.MaxRetriesExceededError`.

---

## Thread Safety in Django Views

Django's ORM is not thread-safe in the sense that a single connection cannot be shared across threads. Django manages connections per-thread; each thread gets its own connection from the pool. This is handled transparently by Django — you do not need to manage connections manually.

What is not thread-safe: shared module-level state. Pretalx avoids mutable module-level globals almost entirely. The one area to watch is `@cached_property` on request objects or per-instance state — Django creates a new view instance per request, so this is fine, but test code that reuses view instances can be surprised.

The conftest hook demonstrates awareness of thread-safety in tests:

```python
# from src/tests/conftest.py:71-80 (approximately)
@pytest.fixture(autouse=True)
def _reset_translation_state():
    """Snapshot and restore the active translation/timezone after each test."""
    previous_language = translation.get_language()
    ...
```

Django's active translation is thread-local. If a test sets a language and the fixture doesn't restore it, the next test on the same thread/worker gets the previous test's language. This is a test isolation problem caused by thread-local state, not a production concurrency problem.

---

## The Most Common Concurrency Bug in This Model

Race condition: two web requests both read a model, both make a decision based on the current state, both write.

```python
# Illustrative — not from the repo
# BAD: read-modify-write without a transaction lock
def accept_submission(submission, user):
    if submission.state == "submitted":      # read
        submission.state = "accepted"        # modify
        submission.save()                    # write
```

If two requests hit this simultaneously, both read `"submitted"`, both write `"accepted"`. One overwrites the other's update. Django's ORM does not lock by default.

Pretalx avoids this with `select_for_update()` in critical paths and by routing all state changes through `set_submission_state` in the domain layer, which can be wrapped in `transaction.atomic()`. The lock is at the DB level.

```python
# Illustrative — not from the repo
# Better: acquire a row-level lock
with transaction.atomic():
    submission = Submission.objects.select_for_update().get(pk=submission_id)
    set_submission_state(submission, "accepted", person=user)
```

Pretalx does not always do this — the current `set_submission_state` function in [src/pretalx/submission/domain/submission.py:193-261](src/pretalx/submission/domain/submission.py#L193-L261) does not acquire a `select_for_update` lock. For a conference management system with low concurrent state changes, this is an acceptable risk. At high volume, it would be a bug.

---

## Pitfall Checklist

- Expecting threads to achieve CPU parallelism in CPython. They do not. Use multiprocessing or Celery.
- Calling `task.apply_async()` inside a `transaction.atomic()` block without `on_commit`. The worker may run before the row exists.
- Catching `celery.exceptions.Retry` silently. It will prevent rescheduling and the task appears to succeed while doing nothing.
- Using mutable module-level state in Celery tasks. Workers are long-lived processes; the state persists across task executions.
- Forgetting that `select_for_update()` requires an active transaction. Use `with transaction.atomic()`.
- Thread-local state (translations, timezones) leaking between tests when the fixture doesn't restore it.
- Relying on Celery `apply_async` to succeed. It can fail if the broker is unavailable; the caller should handle `OperationalError` from kombu.
- Using exponential backoff without a cap. `2**10 = 1024` seconds per retry is unusual; always check `max_retries`.
- Assuming Celery `countdown` is precise. It is a minimum delay, not a guaranteed delivery time.
- Expecting `@app.task` functions to run synchronously in tests. Use `task_always_eager=True` in test settings, or call the inner function directly.
- Passing Django model instances as Celery task arguments. Serialization will fail or produce stale data. Pass PKs and re-fetch inside the task.

---

## Drills

1. Read [src/pretalx/mail/tasks.py:58-86](src/pretalx/mail/tasks.py#L58-L86). Trace what happens if the broker is unavailable at the moment `task_send_draft.apply_async()` is called in `send_draft`. Which exception is raised? Where is it caught?

2. Find every `transaction.on_commit` call in the codebase (`grep -r "on_commit" src/pretalx --include="*.py"`). For each one, identify: (a) what task is being enqueued, (b) why it must wait until commit rather than being called immediately.

3. Open [src/pretalx/celery_app.py](src/pretalx/celery_app.py). Read the `send_exception_email` handler. What is `WorkerLostError` and why is it silently skipped?

4. In the Django shell, import `from pretalx.mail.tasks import task_send_draft` and inspect `task_send_draft.name`. Where does this name come from? What happens if two tasks accidentally share the same name?

5. Read the comment in [src/pretalx/mail/tasks.py:89-108](src/pretalx/mail/tasks.py#L89-L108) (`mail_send_task`). This is a backward-compatibility shim for an old task name. What does "in-flight tasks" mean in the context of a deploy? Why can't you just remove the old name immediately?
