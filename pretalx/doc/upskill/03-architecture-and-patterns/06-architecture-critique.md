# Architecture Critique

## Strong design choices

- Clear documented layering inside apps (`doc/developer/architecture/structure.rst:72-141`).
- Strong testing culture, including N+1 awareness and strict coverage (`doc/developer/architecture/testing.rst:231-248`, `pyproject.toml:161-190`).
- Multi-stage permission checks in the API to reduce privacy leaks (`src/pretalx/api/permissions.py:18-72`).
- Schedule release modeled as a domain transaction instead of a view convenience method (`src/pretalx/schedule/domain/release.py:36-89`).

## Confirmed tradeoffs and risks

- `common/` is useful but structurally risky as a catch-all (`doc/developer/architecture/structure.rst:46-48`).
- Some behavior depends on middleware-established context, which increases hidden coupling (`src/pretalx/common/middleware/domains.py:30-150`).
- The API maintains compatibility shims and legacy paths, which is healthy for users but adds maintenance surface (`src/pretalx/api/urls.py:26-37`, `src/pretalx/mail/tasks.py:89-109`).

## Hypotheses to investigate further

- `Investigate`: whether `csrf_exempt` organizer schedule JSON endpoints are fully justified by their deployment and auth model (`src/pretalx/orga/views/schedule.py:343-345`, `417-419`).
- `Investigate`: whether review dashboard query complexity is approaching a maintainability threshold as features grow (`src/pretalx/orga/views/review.py:108-134`).

## If I owned the repo for 3 months

1. Audit organizer JSON mutation endpoints and document their threat model.
2. Add a short “boundary contract” doc for `request.event`, scopes, and cross-event isolation.
3. Identify any high-traffic query paths still lacking explicit N+1 tests.
4. Review whether `common/` modules should be split by responsibility over time.

## Migration ideas

| Recommendation | Migration path | Test strategy |
| --- | --- | --- |
| Document and possibly tighten schedule editor security boundary | add tests first, then change endpoint protections incrementally | request authz tests + regression browser/API checks |
| Reduce `common/` sprawl | move one responsibility at a time with import shims if needed | import-level smoke tests + targeted integration tests |
| Strengthen API privacy contracts | add explicit anti-leak tests around expansions and reviewer scopes | API tests for forbidden expansions |

