# Validation, Auth, and Permissions

## Validation layers

- Early malformed-input rejection: `src/pretalx/common/middleware/security.py:8-37`
- Form validation in wizard and organizer flows: `src/pretalx/cfp/views/wizard.py:86-103`, `src/pretalx/submission/interfaces/forms/submission.py:584-638`
- API serializer validation and delete guards: `src/pretalx/api/views/submission.py:528-570`
- Domain-level invariant checks: `src/pretalx/submission/models/review.py:31-71`, `src/pretalx/schedule/domain/release.py:36-50`

## Authentication

- Django session auth in browser flows.
- DRF token auth for external API consumers: `src/pretalx/api/auth.py:10-25`

## Authorization

- Object and role rules for submissions: `src/pretalx/submission/rules.py:37-162`
- API permission layering with token event scope and anti-leak reviewer logic: `src/pretalx/api/permissions.py:18-72`
- Team/event scoping on organizer permissions: `src/pretalx/event/models/organiser.py:76-177`

## What a junior might miss

- Validation success does not imply authorization success.
- “Reviewer can see submissions” is not the same as “reviewer can see speaker identity.”

## What a senior checks

- Cross-event and cross-submission leakage.
- Session-auth endpoints inside API namespaces.
- Any exception paths that bypass object permissions.

