# Risk Register

| Risk | Evidence | File anchors | Impact | Likelihood | Suggested test | Suggested fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Reviewer API privacy leak if expand rules weaken | explicit special-case restriction exists | `src/pretalx/api/permissions.py:41-47` | high | medium | reviewer token expansion tests | keep anti-leak tests and narrow serializers | high |
| Schedule release race or partial publish | transaction and WIP-before-publish ordering are deliberate | `src/pretalx/schedule/domain/release.py:52-89` | high | medium | release invariant tests | preserve transaction boundary | high |
| `common/` ownership sprawl | architecture doc calls it out | `doc/developer/architecture/structure.rst:46-48` | medium | high | design review, module-move tests | split responsibilities gradually | medium |
| Organizer schedule endpoint security assumptions may be implicit | `csrf_exempt` on JSON endpoints | `src/pretalx/orga/views/schedule.py:343-345,417-419` | high | unknown | authz/CSRF tests | investigate and document threat model | medium |
| Async mail failures may be missed if worker visibility degrades | failure reporting is explicit | `src/pretalx/celery_app.py:22-49`, `src/pretalx/mail/tasks.py:21-55` | medium | medium | task failure tests and ops checks | improve observability | high |

