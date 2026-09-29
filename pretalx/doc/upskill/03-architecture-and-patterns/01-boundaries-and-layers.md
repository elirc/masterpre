# Boundaries and Layers

The repository’s own architecture doc defines a layered shape inside each app: `models/`, `domain/`, `interfaces/`, then views or API surfaces (`doc/developer/architecture/structure.rst:72-141`).

## Layer ownership

| Layer | Owns | Must not own | Example |
| --- | --- | --- | --- |
| Middleware | request shaping, early rejects | event business policy | `src/pretalx/common/middleware/security.py:8-37` |
| Views/viewsets | orchestration, forms, response mapping | core invariants | `src/pretalx/cfp/views/wizard.py:46-123` |
| Domain helpers | business workflows and derived behavior | HTML concerns | `src/pretalx/schedule/domain/release.py:36-89` |
| Models | persistence, local invariants | full request-specific branching | `src/pretalx/submission/models/review.py:31-71` |
| Frontend | interaction and rendering | source-of-truth permissions | `src/pretalx/frontend/schedule-editor/src/main.js:1-15` |

## Good boundary examples

- API actions delegate to domain functions rather than mutating rows ad hoc (`src/pretalx/api/views/submission.py:54-59`, `317-432`).
- Schedule release logic sits in `schedule/domain`, not the public agenda views (`src/pretalx/schedule/domain/release.py:36-89`).

## Boundary leaks to watch

- `common/` can attract too much unrelated behavior (`doc/developer/architecture/structure.rst:46-48`).
- Organizer schedule editor endpoints mix JSON transport concerns with task triggering; that may be acceptable, but it is a place to inspect carefully before growing logic further (`src/pretalx/orga/views/schedule.py:346-429`).

