# Testing Strategy

## The shape of the suite

`src/tests/` mirrors `src/pretalx/` app-for-app (443 test files), with shared machinery at the top:
- [conftest.py](../../../src/tests/conftest.py) — global fixtures and the **scope policy** (below).
- [factories/](../../../src/tests/factories/) — factory_boy factories per app; every factory's `_create` wraps itself in `scopes_disabled()` ([SubmissionFactory](../../../src/tests/factories/submission.py#L40-L52)) so fixtures build freely across scopes.
- Config in [pyproject.toml `[tool.pytest.ini_options]`](../../../pyproject.toml#L142-L154): dedicated test settings module, `src/tests` as testpath, and — read this twice — **all unfiltered warnings are errors** (L146-L148). Deprecation debt cannot silently accumulate; every ignore is dated and justified inline. Steal this policy.

## The layer model (and this repo's markers)

| Layer | Marker/location | Scope handling | What belongs |
| --- | --- | --- | --- |
| Unit | `@pytest.mark.unit` | scopes **disabled** for the body ([conftest L53-L60](../../../src/tests/conftest.py#L53-L60)) | pure domain logic, model properties, predicates |
| Integration | default; e.g. [api/views/integration/](../../../src/tests/api/views/integration/) | scopes **active**; middleware does its real job; assertions need `scopes_disabled()` | views, API endpoints, permission stacks |
| E2E-ish | [cfp/views/e2e/](../../../src/tests/cfp/views/e2e/) | full request flows (wizard!) | multi-step user journeys |

The split is *by what breaks the test*: unit tests fail on logic; integration tests fail on wiring (middleware, permissions, serialization). The API suite keeps parallel `unit/` and `integration/` trees for the same viewsets — compare [api/views/unit/test_submission.py](../../../src/tests/api/views/unit/test_submission.py) with its [integration twin](../../../src/tests/api/views/integration/test_submission.py) to internalize the boundary.

What deliberately *isn't* tested: the Vue frontend has no Python-side tests (the widget JS is stubbed — [conftest L86-L98](../../../src/tests/conftest.py#L86-L98)); don't add browser automation here without a maintainer conversation.

## Fixtures and isolation — the four traps this suite already solved

1. **Tenancy in tests**: fixture setup always scopes-disabled ([conftest L46-L51](../../../src/tests/conftest.py#L46-L51)); test bodies follow the layer policy. When your integration test crashes with a ScopeError *in the assertion*, wrap the assertion, not the request.
2. **State leaking between tests on one xdist worker**: translations/timezones are process-global; [_reset_translation_state](../../../src/tests/conftest.py#L71-L83) snapshots and restores. Lesson: any `activate()`-style global needs a paired autouse reset fixture.
3. **Query-count stability**: one-time global setup (instance identifier) is pre-warmed ([conftest L63-L68](../../../src/tests/conftest.py#L63-L68)) so `assertNumQueries`-style tests don't flake on ordering. Lesson: query-count tests need deterministic warm state.
4. **Cache reality**: tests default to DummyCache; opt into a real LocMemCache via the [locmem_cache fixture](../../../src/tests/conftest.py#L101-L118) when the *behavior under test is caching* — cleared per test.

Time and randomness: `freezegun` is in dev deps ([pyproject.toml](../../../pyproject.toml)) for deadline logic (CfP open/closed is time-arithmetic everywhere); codes are random but constraint-guarded, so tests assert *properties* (uniqueness, charset), not values.

## What to test at which layer — worked examples

- `guess_schedule_version` string logic → unit, parametrized, no DB beyond a stub.
- "reviewer can't see speaker names via API expand" → integration in `api/views/integration/` — the *stack* is the subject ([the guard](../../../src/pretalx/api/permissions.py#L40-L47)).
- "accept queues one outbox mail per speaker" → domain-level integration: call `set_submission_state`, assert `QueuedMail` rows; do **not** mock `save_draft` (you'd be testing your mock).
- "wizard resumes a draft" → e2e tree; drive HTTP.
Anti-pattern to reject in review: mocking the domain layer inside a view test — the view *is* glue; a glue test with mocked glue tests nothing.

## Flake prevention rules distilled

Deterministic warm-up for anything counted; paired reset for anything global; scopes explicit at every layer; frozen time for deadline math; parallel-safe by default (`just test-parallel` uses xdist — state must be per-test). If a test needs ordering, it's wrong.

## Interview angle

- "How do you structure tests for a Django app?" — the three-layer table with the scope policy as the twist interviewers haven't heard before.
- "How do you fight flaky tests?" — the four solved traps, each with its fixture. Concrete beats "we retried them."
- "Warnings-as-errors: good idea?" — argue both sides; this repo's dated-ignores pattern is the strong version.

Drill: classify these five hypothetical tests into layers and name the fixture(s) each needs: (a) `editable` deadline matrix; (b) CORS header on widget endpoint; (c) mail dedup in `bulk_create_drafts`; (d) schedule-version URL resolution; (e) feature-flag default fallback. Answers should mention: (a) unit+freezegun, (b) integration, (c) unit-ish domain with factories, (d) integration, (e) unit, no fixtures. Solid = 4/5 with reasons.
