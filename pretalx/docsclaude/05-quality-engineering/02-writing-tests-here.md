# Writing Tests in This Codebase

This file covers the mechanics of writing tests in pretalx — conventions, helpers, and common patterns you'll repeat.

---

## Anatomy of a Pretalx Test

```python
import pytest
from django_scopes import scope

from tests.factories import EventFactory, SubmissionFactory, UserFactory
from tests.utils import make_request


@pytest.mark.django_db
def test_submission_can_be_accepted(event, orga_user):
    submission = SubmissionFactory(event=event, state="submitted")

    with scope(event=event):
        from pretalx.submission.domain.submission import set_submission_state
        from pretalx.submission.enums import SubmissionStates

        set_submission_state(submission, SubmissionStates.ACCEPTED, person=orga_user)
        submission.refresh_from_db()

    assert submission.state == SubmissionStates.ACCEPTED
```

Key elements:
1. `@pytest.mark.django_db` — enables DB access
2. `event` and `orga_user` — fixtures from conftest
3. `SubmissionFactory(event=event, ...)` — factory creating data
4. `with scope(event=event)` — activates scope for the test body
5. `refresh_from_db()` — reloads the object after a domain function changes it
6. `assert` — single assertion per behavior

---

## When to Use `scope` in Tests

Integration tests (unmarked) don't automatically have scope active. If the code you're testing uses the scoped manager internally, you must wrap it:

```python
with scope(event=event):
    result = Submission.objects.filter(state="submitted").count()
```

Without the scope, `Submission.objects.filter(...)` raises a `ScopeError` (or returns wrong results, depending on `django-scopes` configuration).

Unit tests (`@pytest.mark.unit`) run with `scopes_disabled()` automatically via the `conftest.py` hook — no explicit scope needed.

---

## Testing Domain Functions

Domain functions are the most important things to test. They're pure Python, don't require HTTP, and contain the business logic.

```python
@pytest.mark.django_db
def test_submit_draft_redeems_access_code(event):
    with scopes_disabled():
        from pretalx.submission.models import AccessCode
        code = AccessCode.objects.create(event=event, maximum_uses=1)

    submission = SubmissionFactory(event=event, state="draft", access_code=code)

    with scope(event=event):
        from pretalx.submission.domain.submission import submit_draft
        submit_draft(submission, user=submission.speakers.first())

        code.refresh_from_db()

    assert code.redeemed == 1
    assert submission.state == "submitted"
```

**What to assert:** The observable outputs of the domain function. Not which internal methods were called — the behavior.

---

## Testing API Endpoints

API endpoint tests use the full Django test client or DRF's `APIClient`:

```python
@pytest.mark.django_db
def test_api_requires_auth(client, event):
    url = f"/api/events/{event.slug}/submissions/"
    response = client.get(url, HTTP_AUTHORIZATION="")
    assert response.status_code == 401
```

For authenticated API tests:
```python
@pytest.mark.django_db
def test_api_returns_submissions(orga_user, event, client):
    token = UserApiToken.objects.create(user=orga_user, ...)
    token.events.add(event)

    SubmissionFactory(event=event, state="submitted")

    response = client.get(
        f"/api/events/{event.slug}/submissions/",
        HTTP_AUTHORIZATION=f"Token {token.token}",
    )
    assert response.status_code == 200
    assert response.json()["count"] == 1
```

**What to test:** Status codes, response structure, that the right data is returned (not that the SQL is efficient).

---

## Testing View Permissions

Views that check permissions need an authenticated request with the right attributes:

```python
@pytest.mark.django_db
def test_orga_view_requires_auth(event):
    request = make_request(event, user=None)  # anonymous
    view = SomeOrgaView.as_view()

    response = view(request, event=event.slug)
    assert response.status_code == 302  # redirect to login
```

For orga users:
```python
@pytest.mark.django_db
def test_orga_view_renders(event, orga_user):
    request = make_request(event, user=orga_user)
    view = SomeOrgaView.as_view()

    with scope(event=event):
        response = view(request, event=event.slug)

    assert response.status_code == 200
```

---

## Testing Signal Handlers

Signals in pretalx are usually tested by verifying their effects, not by inspecting signal calls directly:

```python
@pytest.mark.django_db
def test_state_change_sends_email(event, submission, mailoutbox):
    with scope(event=event):
        from pretalx.submission.domain.submission import set_submission_state
        from pretalx.submission.enums import SubmissionStates

        set_submission_state(submission, SubmissionStates.ACCEPTED, person=None)

    assert len(mailoutbox) == 1
    assert "accepted" in mailoutbox[0].subject.lower()
```

`mailoutbox` is a pytest-django fixture that captures outgoing emails. It's automatically available — no mocking needed.

---

## Testing with `freezegun`

```python
import datetime as dt
from freezegun import freeze_time


@freeze_time("2025-01-15 12:00:00")
@pytest.mark.django_db
def test_expired_token_is_inactive():
    token = UserApiTokenFactory(expires=dt.datetime(2025, 1, 14, tzinfo=dt.timezone.utc))
    assert not token.is_active
```

The decorator freezes time for the entire test function, including any DB reads that depend on `now()`.

---

## Testing Celery Tasks with `ALWAYS_EAGER`

With `CELERY_TASK_ALWAYS_EAGER = True`, tasks run synchronously:

```python
@pytest.mark.django_db
def test_mail_task_sends_email(event, submission, mailoutbox):
    from pretalx.submission.tasks import task_send_initial_mails

    task_send_initial_mails(
        submission_id=submission.pk,
        person_id=submission.speakers.first().pk,
    )

    assert len(mailoutbox) == 1
```

Call the task function directly with its kwargs — don't use `.apply_async()` in tests that need predictable behavior.

---

## What a Good Test Looks Like

A good test:
1. Tests one behavior
2. Sets up only what's needed for that behavior
3. Asserts on observable outcomes, not implementation details
4. Has a name that describes the behavior being tested: `test_expired_token_is_rejected_at_auth_layer`

A bad test:
1. Tests multiple unrelated behaviors
2. Creates a full event + 20 submissions when only 1 is needed
3. Asserts on internal state (`assert submission._state.adding == False`)
4. Is named `test_submission_1`

---

## Pitfall Checklist

- Not calling `refresh_from_db()` after a domain function updates an object. The Python object has stale data; the DB has the truth.
- Using `assert queryset` to check if a queryset is non-empty. This evaluates all results. Use `assert queryset.exists()` or `assert queryset.count() > 0`.
- Asserting on the number of emails sent when another test changed the mail queue. `mailoutbox` is cleared between tests — this is not usually a problem, but be aware that `len(mailoutbox)` is test-local.
- Not passing `event=` to factory functions that need it. Two events are created; the assertion checks the wrong one.
- Testing a view's permission check by asserting on the response status code without verifying what content is returned for authorized users. The permission check may be correct but the view may still be broken.
- Using `response.content` for JSON responses instead of `response.json()`. `response.content` is bytes; `.json()` parses it for you.
