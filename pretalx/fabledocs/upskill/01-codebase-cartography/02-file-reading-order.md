# File Reading Order

28 files in an order that respects dependencies: infrastructure → data → write paths → surfaces → tests. Per file: why, what to look for, what to skip. Junior path = 1-14. Mid path adds 15-22. Senior path adds 23-28 and reads everything with the "what does this commit us to?" question.

| # | File | Why now | Look for | Ignore |
| --- | --- | --- | --- | --- |
| 1 | [pyproject.toml](../../../pyproject.toml) | the stack in one page | Django 6, django-scopes, rules, celery, drf; dev extras | classifiers, build config |
| 2 | [justfile](../../../justfile) | how humans operate the repo | `run`, `test`, `worker`, `ci` targets | deps-bump scripting |
| 3 | [src/pretalx/urls.py](../../../src/pretalx/urls.py) | total surface area | namespace per app; catch-all event routes last | — |
| 4 | [src/pretalx/settings.py](../../../src/pretalx/settings.py) | wiring | middleware order, DB/cache/celery config style | the long i18n tables |
| 5 | [common/middleware/event.py](../../../src/pretalx/common/middleware/event.py) | the tenancy boundary | `scope()` activation; annotations; CORS exemptions | locale negotiation details on first pass |
| 6 | [common/models/mixins.py](../../../src/pretalx/common/models/mixins.py) | every model inherits this | LogMixin, FileCleanupMixin, GenerateCode, PretalxModel | OrderedModel first pass |
| 7 | [common/models/log.py](../../../src/pretalx/common/models/log.py) | the audit spine | generic FK; the honesty warning in the docstring | display resolution |
| 8 | [event/models/event.py](../../../src/pretalx/event/models/event.py) | the tenant root | feature_flags, wip/current_schedule, teams, cached properties | the settings-ish fields |
| 9 | [submission/enums.py](../../../src/pretalx/submission/enums.py) | the lifecycle vocabulary | state groups, log_actions map | icons |
| 10 | [submission/models/submission.py](../../../src/pretalx/submission/models/submission.py) | the central aggregate | dual managers; rules_permissions; editable | integer_uuid trivia |
| 11 | [submission/domain/submission.py](../../../src/pretalx/submission/domain/submission.py) | the write path | set_submission_state; create_submission; on_commit mail | mail placeholder builders |
| 12 | [submission/rules.py](../../../src/pretalx/submission/rules.py) | authorization grammar | predicate composition; review-phase gates | — |
| 13 | [cfp/views/wizard.py](../../../src/pretalx/cfp/views/wizard.py) | the speaker UI flow | atomic dispatch; step walking; draft path | — |
| 14 | [src/tests/conftest.py](../../../src/tests/conftest.py) | how to test here | scope hooks; autouse fixtures | widget stub |
| 15 | [cfp/flow/steps.py](../../../src/pretalx/cfp/flow/steps.py) | step contract | is_applicable/is_completed/done triad | form field plumbing |
| 16 | [schedule/models/schedule.py](../../../src/pretalx/schedule/models/schedule.py) + [slot.py](../../../src/pretalx/schedule/models/slot.py) | the versioned aggregate | version/published semantics | ical helpers |
| 17 | [schedule/domain/release.py](../../../src/pretalx/schedule/domain/release.py) | freeze/unfreeze | ordering inside the transaction | — |
| 18 | [mail/models/queued_mail.py](../../../src/pretalx/mail/models/queued_mail.py) | the outbox row | state machine; mark_sent/mark_failed | rendering fields detail |
| 19 | [mail/domain/send.py](../../../src/pretalx/mail/domain/send.py) | three send paths | the dispatch-outside-atomic comment | — |
| 20 | [mail/tasks.py](../../../src/pretalx/mail/tasks.py) | worker semantics | retryable_smtp; Retry passthrough | legacy shim |
| 21 | [api/permissions.py](../../../src/pretalx/api/permissions.py) | API gatekeeping | 4-layer check; anonymisation guard | — |
| 22 | [api/views/submission.py](../../../src/pretalx/api/views/submission.py) | DRF in anger | per-action serializers; domain calls in actions | OpenAPI decorators |
| 23 | [person/models/user.py](../../../src/pretalx/person/models/user.py) | identity + permission caching | per-request caches; team resolution | avatar plumbing |
| 24 | [event/models/organiser.py](../../../src/pretalx/event/models/organiser.py) | teams = authz source of truth | permission_set; all_events vs limit_events | — |
| 25 | [submission/models/review.py](../../../src/pretalx/submission/models/review.py) + [submission/domain/review.py](../../../src/pretalx/submission/domain/review.py) | the review subsystem | phases; score aggregation | — |
| 26 | [schedule/domain/changes.py](../../../src/pretalx/schedule/domain/changes.py) | version diffing | how new/canceled/moved are computed | — |
| 27 | [common/plugins.py](../../../src/pretalx/common/plugins.py) | the extension system | plugin meta, discovery | — |
| 28 | [agenda/views/schedule.py](../../../src/pretalx/agenda/views/schedule.py) + [widget.py](../../../src/pretalx/agenda/views/widget.py) | the public read path | caching posture; version URLs | ascii art view |

Method per file (20-40 min each): read top-to-bottom once fast; write a 3-line summary (owns / depends on / risks); answer "what would break if this file were deleted?" If you can't answer, read again.

Pause-and-predict checkpoints:
- After #10: predict what `submission.accept()` does before opening #11. Grade yourself against [models/submission.py L410-L417](../../../src/pretalx/submission/models/submission.py#L410-L417).
- After #17: predict how the *diff* between two schedule versions could be computed; check against #26.
- After #21: predict where a reviewer's API request for speaker names gets refused; check [api/permissions.py L40-L47](../../../src/pretalx/api/permissions.py#L40-L47).

Senior-noticing notes (carry these questions through all 28): where is hidden coupling (signals, cached properties)? which invariants are enforced only by convention? which files have no obvious owner-tests? where do shapes transform (form → model → serializer → mail placeholder)?
