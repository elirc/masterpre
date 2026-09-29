# Language and Runtime Model

## Python runtime in this repo

Concept:
Python code here is mostly request/response Django code plus asynchronous task execution in Celery.

Why it matters:
You need to know when code is running in a request, in a background worker, or in a test harness with scopes disabled.

Repo anchors:
- Request path: `src/pretalx/cfp/views/wizard.py:46-123`
- Async path: `src/pretalx/mail/tasks.py:21-220`
- Test harness behavior: `src/tests/conftest.py:38-60`

Failure modes:
- Assuming request globals exist inside tasks.
- Forgetting transaction boundaries before triggering side effects.
- Misunderstanding when queryset scopes are active in tests.

Drill:
Pick one helper from `src/pretalx/submission/domain/` and state whether it is safe to call from a Celery task, a request, or both.

## JavaScript runtime in this repo

Concept:
JavaScript here enhances schedule-related experiences. It is not the system of record for permissions or validation.

Why it matters:
Mid-level engineers often over-credit frontend code with ownership it does not have.

Repo anchors:
- Schedule editor boot: `src/pretalx/frontend/schedule-editor/src/main.js:1-15`
- Frontend workspace commands: `src/pretalx/frontend/package.json:6-19`

Failure modes:
- Assuming client checks are sufficient.
- Forgetting locale/gettext boot wiring.
- Breaking a Vite bundle while only testing Python paths.

Interview note:
If asked about “where async bugs happen,” use both Python tasks and browser-side requests as examples from this repo.

