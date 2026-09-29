# Writing Tests Here — Six Recipes

Concrete, copyable shapes using this repo's actual helpers. Commands are **inferred** from the justfile. Every snippet is written fresh for this doc (labeled illustrative) but uses the real factories/fixtures — verify imports against [src/tests/factories/\_\_init\_\_.py](../../../src/tests/factories/__init__.py) before relying on a name.

Run: `just test src/tests/<path>` · parallel: `just test-parallel` · coverage: `just test-coverage` ([justfile L244-L257](../../../justfile#L244-L257)).

## Recipe 1: Happy-path domain operation (state change queues mail)

```python
# Illustrative fake code: not from this repo (a test you might write)
import pytest
from django_scopes import scopes_disabled
from pretalx.mail.enums import QueuedMailStates
from pretalx.submission.domain.submission import set_submission_state
from pretalx.submission.enums import SubmissionStates
from tests.factories import SpeakerFactory, SubmissionFactory

@pytest.mark.django_db
def test_accept_drafts_decision_mail_per_speaker():
    submission = SubmissionFactory()           # factory handles scopes itself
    with scopes_disabled():
        speaker = SpeakerFactory(event=submission.event)
        submission.speakers.add(speaker)
        set_submission_state(submission, SubmissionStates.ACCEPTED, orga=True)
        mails = submission.event.queued_mails.filter(state=QueuedMailStates.DRAFT)
        assert mails.count() == 1              # one speaker, one outbox draft
        assert submission.state == SubmissionStates.ACCEPTED
```
Points of style: no mocks; assert the *outbox row* (the contract), not internals; `scopes_disabled()` because this is a domain test with no request. (Check how existing tests in [src/tests/submission/domain/test_submission.py](../../../src/tests/submission/domain/test_submission.py) structure the same thing and mirror them over this sketch.)

## Recipe 2: Validation failure (domain guard)

```python
# Illustrative fake code: not from this repo
import pytest
from pretalx.schedule.domain.release import freeze_schedule

@pytest.mark.django_db
def test_freeze_rejects_reserved_names(event_with_wip):   # build via EventFactory
    with pytest.raises(ValueError, match="reserved name"):
        freeze_schedule(event_with_wip.wip_schedule, "wip")
```
Guard tests pin messages loosely (`match=` on the stable fragment) — exact-string asserts break on copy edits.

## Recipe 3: Permission failure (integration, both surfaces)

Shape: create an orga user for event A (helper: [tests/utils.py make_orga_user](../../../src/tests/utils.py)), log the client in, request event B's orga URL → expect 404/302, **not** 200; then the API twin with a token scoped to event A hitting event B → 403. The pair (HTML + API) is the point: permission changes must be tested on *both* surfaces because they share predicates but not plumbing. Steal setup from [src/tests/api/test_permissions.py](../../../src/tests/api/test_permissions.py) and the api conftest ([src/tests/api/conftest.py](../../../src/tests/api/conftest.py)).

## Recipe 4: Cross-tenant rejection (the scope test)

```python
# Illustrative fake code: not from this repo
import pytest
from django_scopes import scope
from pretalx.submission.models import Submission
from tests.factories import EventFactory, SubmissionFactory

@pytest.mark.django_db
def test_scope_hides_other_events_rows():
    sub_a = SubmissionFactory()
    event_b = EventFactory()
    with scope(event=event_b):
        assert Submission.objects.count() == 0          # A's row invisible
    with scope(event=sub_a.event):
        assert Submission.objects.filter(pk=sub_a.pk).exists()
```
This test looks trivial; it exists to fail loudly the day someone swaps a manager. Cheap insurance on every new scoped model.

## Recipe 5: Async side effect (Celery task, no broker)

Eager mode (test settings run tasks synchronously — the settings module is [pretalx.common.settings.test_settings](../../../src/pretalx/common/settings/test_settings.py); verify its `CELERY_TASK_ALWAYS_EAGER`): call the *entry point* (`send_draft`), then assert terminal row state (`SENT` or back-to-`DRAFT` with `error_data`), mocking only the true boundary — `pretalx.mail.domain.smtp.deliver_persisted` — with `pytest-mock`'s `mocker.patch`. To test *retry classification*, call `task_send_draft` directly with the mock raising `SMTPResponseException(452, b"slow down")` and assert `self.retry` was attempted (mock `.retry` or run with `max_retries=0` and assert failure path). Mirror the established shapes in [src/tests/mail/test_tasks.py](../../../src/tests/mail/test_tasks.py) — they exist; read before writing.

## Recipe 6: Cache behavior (opt-in real cache)

```python
# Illustrative fake code: not from this repo
import pytest

@pytest.mark.django_db
@pytest.mark.usefixtures("locmem_cache")     # conftest.py L101-L118 — real cache, cleared per test
def test_expensive_thing_cached(...):
    ...  # first call warms; second call must not re-query (capture queries to prove it)
```
Without the fixture the default DummyCache makes "did it cache?" tests silently vacuous — a classic false-green. Rule: caching tests must *fail when caching is off*; prove yours does by removing the fixture once.

---

## The house checklist for any new test

- [ ] Right layer (unit marker? integration tree?) and right scope handling
- [ ] Factories, not hand-rolled ORM setup; add missing factory fields upstream in [factories/](../../../src/tests/factories/) instead of kwargs-soup in your test
- [ ] Mocks only at true externals (SMTP, storage, network) — never at domain boundaries
- [ ] Time frozen if deadlines involved; no `sleep`
- [ ] Parallel-safe (no shared files/ports/globals); run it twice under `just test-parallel`
- [ ] Asserts contracts (rows, states, headers), not implementation details (call counts on internals)

Interview angle: "how do you test async/side-effectful code?" → Recipe 5's boundary-mocking rule and Recipe 1's assert-the-outbox principle are the answer; "how do you prevent vacuous tests?" → Recipe 6's remove-the-fixture check. Cross-link: [08/05 debugging & review rounds](../08-interview-prep/05-debugging-and-code-review-rounds.md).
