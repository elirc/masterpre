# Data Model and Persistence

## Key entities

- `Event`, `Organiser`, `Team`: ownership and permissions (`src/pretalx/event/models/organiser.py:27-177`)
- `Submission`: proposal/session lifecycle (`src/pretalx/submission/models/submission.py`)
- `Review`, `ReviewPhase`, `ReviewScoreCategory`: evaluation system (`src/pretalx/submission/models/review.py:31-267`)
- `QueuedMail`: async mail outbox (`src/pretalx/mail/models/queued_mail.py:49-199`)

## Persistence expectations

- Schedule publication uses a transaction because consistency matters across related rows (`src/pretalx/schedule/domain/release.py:52-89`).
- Review scores are derived and persisted, so callers must recompute intentionally (`src/pretalx/submission/domain/review.py:11-33`).

## Safe schema change checklist

1. Find all read and write paths first.
2. Add or migrate with backward compatibility if a public contract is involved.
3. Update factories and test helpers.
4. Add at least one integration test around the changed invariant.
5. Consider schedule/API/export compatibility, not just organizer UI.

