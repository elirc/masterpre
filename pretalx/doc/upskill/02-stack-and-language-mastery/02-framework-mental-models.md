# Framework Mental Models

## Django

- URL layer chooses entry points, not business policy: `src/pretalx/urls.py:15-35`, `src/pretalx/cfp/urls.py:10-104`.
- Middleware shapes request context before views run: `src/pretalx/common/middleware/domains.py:30-150`, `src/pretalx/common/middleware/security.py:8-37`.
- Views coordinate forms, domain helpers, and responses: `src/pretalx/cfp/views/wizard.py:46-123`, `src/pretalx/orga/views/review.py:108-134`.
- Models hold persistence and some invariants, but the repo also uses domain modules to avoid shoving everything into models: `doc/developer/architecture/structure.rst:72-141`.

Pitfall checklist:
- Do not put every rule in a view because “it already has the request.”
- Do not put request-specific behavior into a model.
- Do not bypass domain helpers from API actions unless you have proven they are the wrong abstraction.

## Django REST Framework

- Auth and permission are layered: `src/pretalx/api/auth.py:10-25`, `src/pretalx/api/permissions.py:18-72`.
- Viewsets here are contract and orchestration layers, not domain centers: `src/pretalx/api/views/submission.py:171-482`.

## Vue + Vite

- The schedule editor is mounted as a bounded frontend app, not a full SPA replacing Django: `src/pretalx/frontend/schedule-editor/src/main.js:1-15`.
- Build and lint run from the frontend workspace root: `src/pretalx/frontend/package.json:6-19`.

Pitfall checklist:
- Avoid putting server-derived invariants exclusively in JS.
- Remember gettext/localization is part of app boot.

