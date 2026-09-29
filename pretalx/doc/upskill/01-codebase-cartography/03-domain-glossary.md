# Domain Glossary

| Term | Meaning in pretalx | Where to inspect |
| --- | --- | --- |
| Event | A conference or similar unit of operation. Many permissions, URLs, and scopes are event-bound. | `src/pretalx/event/models/event.py`, `src/pretalx/common/middleware/domains.py:30-150` |
| Organiser | Top-level owner of one or more events. | `src/pretalx/event/models/organiser.py:27-57` |
| Team | Group of organizer users with permissions and optional event limits. | `src/pretalx/event/models/organiser.py:76-177` |
| Submission | A proposal/session record with state, speakers, answers, resources, and schedule slots. | `src/pretalx/submission/models/submission.py`, `src/pretalx/submission/rules.py:37-162` |
| Draft | A not-yet-submitted submission created during the CFP wizard. | `src/pretalx/cfp/flow/steps.py:196-262` |
| Review phase | Time-boxed or open-ended window controlling review behavior. | `src/pretalx/submission/models/review.py:177-267`, `src/pretalx/submission/domain/review.py:36-87` |
| WIP schedule | Working schedule version used by organizers before release. | `src/pretalx/event/models/event.py:575-612` |
| Current schedule | Publicly visible released schedule. | `src/pretalx/event/models/event.py:575-612`, `src/pretalx/agenda/views/schedule.py:46-83` |
| Resource | A submission attachment/link such as slides. | `src/pretalx/api/views/submission.py:404-432`, `src/tests/cfp/views/integration/test_wizard.py:413-486` |
| Token | API auth token with event and endpoint permission scoping. | `src/pretalx/api/auth.py:10-25`, `src/pretalx/person/models/auth_token.py:26-152` |
| Scope | Query/event isolation concept enforced in tests and app code through `django-scopes`. | `src/tests/conftest.py:38-60` |

Confusing near-synonyms:

- Submission vs talk vs session:
  - Public agenda routes still use `talk` in places (`src/pretalx/agenda/urls.py:77-90`).
  - API has a compatibility redirect from `/talks/` to `/submissions/` (`src/pretalx/api/urls.py:26-37`).
- Reviewer vs team member:
  - A reviewer may be individual or team-scoped depending on assignments and permissions (`src/pretalx/orga/views/review.py:909-945`).

