# Testing Strategy

**Reference:** [pytest-django](https://pytest-django.readthedocs.io/), [factory_boy](https://factoryboy.readthedocs.io/)

Pretalx has 100% coverage as a stated target (see `pyproject.toml`). This is not a badge — it's a constraint that means every code path must be reachable by at least one test. Understanding the testing infrastructure is necessary for adding new features without breaking the build.

---

## Test Pyramid

Pretalx tests fall into three layers:

**Unit tests** (`@pytest.mark.unit`): Test a single function or class in isolation, with django-scopes disabled. Fast. No network. May or may not hit the DB.

**Integration tests** (unmarked): Test multiple components together — typically a domain function that involves ORM operations, signals, and side effects. Django-scopes is active (middleware-like behavior).

**End-to-end tests** (rare): Test full HTTP request/response cycles via Django's test client. Slow. Used for critical paths like form submission and API authentication.

The majority of tests are integration tests. The architecture (domain layer decoupled from HTTP) makes it possible to test business logic without HTTP overhead.

---

## `factory_boy`: Declarative Test Data

Factories replace fixture files and manual model construction. They create realistic objects with sensible defaults, customizable per-test.

```python
# from src/tests/factories/__init__.py (illustrative)
class SubmissionFactory(DjangoModelFactory):
    class Meta:
        model = Submission

    title = factory.Faker("sentence", nb_words=4)
    abstract = factory.Faker("paragraph")
    event = factory.SubFactory(EventFactory)
    submission_type = factory.LazyAttribute(lambda obj: obj.event.submission_types.first())
    state = SubmissionStates.SUBMITTED
```

`SubFactory` creates a related object if one isn't provided. `LazyAttribute` computes a value based on the factory's other attributes. `Faker` generates realistic fake data.

**Overriding defaults:**
```python
SubmissionFactory(state=SubmissionStates.ACCEPTED, event=my_event)
```

Any kwarg overrides the default. Pass `event=` to prevent a second event from being created.

**`build()` vs `create()`:** `create()` saves to the DB. `build()` constructs the Python object without saving. Use `build()` when testing code that doesn't need a DB row.

---

## `pytest-django` Integration

Pretalx's test suite uses `pytest-django`. Key conventions:

```python
@pytest.mark.django_db
def test_submission_count(event):
    ...
```

`@pytest.mark.django_db` allows DB access. Without it, any ORM call raises an error. This prevents accidental DB access in tests that should be pure unit tests.

Tests run in transactions that roll back at the end of each test. No data persists between tests. This is faster than truncating tables and more reliable than trying to clean up manually.

**The `conftest.py` scope hooks:**

```python
# from src/tests/conftest.py:46-59
@pytest.hookimpl(hookwrapper=True)
def pytest_fixture_setup(fixturedef, request):
    with scopes_disabled():
        yield

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_call(item):
    if item.get_closest_marker("unit"):
        with scopes_disabled():
            yield
    else:
        yield
```

Fixture setup always runs with django-scopes disabled. This allows fixtures to create objects across events without scope filtering interfering. Unit tests (`@pytest.mark.unit`) also run with scopes disabled. Integration tests do not — they run with whatever scope the test sets.

---

## The `make_request` and `make_api_request` Helpers

Creating requests in tests requires bypassing Django's full middleware stack:

```python
# from src/tests/utils.py:34-49
def make_request(event, user=None, method="get", path="/", headers=None, **attrs):
    request = getattr(_rf, method)(path, ...)
    request.event = event
    request.user = user if user is not None else AnonymousUser()
    if "session" not in attrs:
        request.session = SimpleSession()
    for key, value in attrs.items():
        setattr(request, key, value)
    return request
```

`RequestFactory` creates a request without running middleware. The helper sets `event`, `user`, and `session` — the attributes that middleware would normally set. Tests that call views directly use `make_request`.

For API tests:
```python
# from src/tests/utils.py:52-70
def make_api_request(event=None, user=None, auth=None, ...):
    django_request = _api_rf.get(path, data or {})
    ...
    drf_request.auth = auth   # Set before user to prevent DRF from overwriting
    if user is not None:
        drf_request.user = user
    return drf_request
```

**The auth ordering comment:** DRF's lazy authentication (`_authenticate()`) runs on first access to `.auth` or `.user` and overwrites both. Setting `auth` explicitly before `user` prevents this. This is a real footgun that the comment documents.

---

## `freezegun`: Deterministic Time

Tests that check time-sensitive behavior use `freezegun`:

```python
from freezegun import freeze_time

@freeze_time("2025-06-01 10:00:00")
def test_expired_token():
    token = UserApiToken(expires=dt.datetime(2025, 5, 31, tzinfo=dt.timezone.utc))
    assert not token.is_active
```

`@freeze_time` patches `datetime.now()`, `datetime.utcnow()`, and Django's `timezone.now()`. All time reads inside the decorated function return the frozen time.

Without `freeze_time`, tests that involve expiry, scheduling, or time-based filtering are flaky — they pass when run at certain times and fail at others.

---

## `CELERY_TASK_ALWAYS_EAGER`: Synchronous Task Execution

In test settings, Celery tasks run synchronously:

```python
# In test settings (approximate)
CELERY_TASK_ALWAYS_EAGER = True
```

With this setting, `task.apply_async(...)` executes the task immediately in the same process and thread, rather than enqueueing it. Tests can verify that tasks run and produce the correct results without a running Celery worker.

**What this misses:** Actual broker failures, task serialization errors, and retry behavior. Tests with `ALWAYS_EAGER` don't cover the enqueue path — only the task body.

---

## Coverage: What 100% Actually Means

100% coverage means every executable line is reached by at least one test. It does NOT mean:
- Every bug is caught
- Every edge case is tested
- The code is correct

Coverage is a lower bound. A line covered by a test that doesn't assert anything is "covered" but not tested.

**How to check coverage locally:**
```bash
pytest --cov=src/pretalx --cov-report=html
```

**What to do with coverage gaps:** Coverage gaps often indicate untested error paths. "What happens if this raises?" is often the uncovered case.

---

## Pitfall Checklist

- Using `SubmissionFactory()` without passing `event=` in a test that already has an event. This creates a second event, and the submission belongs to the wrong one.
- Writing `@pytest.mark.django_db(transaction=True)` when you only need rollback behavior. Transaction tests are slower and less isolated.
- Not mocking `timezone.now()` in tests that check time-based filtering. The test passes today and fails next week when dates cross a boundary.
- Using `django.test.Client` for view unit tests when `make_request` + `view.dispatch()` is sufficient. The full test client runs middleware; view unit tests don't need it.
- Testing implementation details (specific SQL queries) instead of observable behavior. Tests that assert on query count are fragile when code is optimized.
- Creating factory objects in `class` scope (as class attributes) rather than function scope. Class-scoped DB objects survive across tests in the same class, causing state leakage.
