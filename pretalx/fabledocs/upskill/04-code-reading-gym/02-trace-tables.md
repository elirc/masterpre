# Trace Tables

Five traces. Fill in each table yourself first (columns: step, file/line, value shape, owner, transformation, risk); reference rows follow. Do them in a shell/debugger where possible.

## Trace 1 (UI → API boundary): orga clicks "Accept" on proposal `ABC123`

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL `…/submissions/ABC123/accept` → [orga/views/submission.py L196-L198](../../../src/pretalx/orga/views/submission.py#L196-L198) | url_name string | routing | `"…accept"` → `_action="accept"` | naming coupling: URL name suffix *is* the action |
| 2 | [L185-L192](../../../src/pretalx/orga/views/submission.py#L185-L192) | `SubmissionStates.ACCEPTED` | view | TARGETS lookup | — |
| 3 | permission `submission.state_change_submission` | bool | rules | predicates over (user, submission) | reviewer allowed only in permitting phase |
| 4 | [form_valid, L217+](../../../src/pretalx/orga/views/submission.py#L217-L230) | form.cleaned_data `{pending: bool}` | view | POST → typed | no-op guard is message-only |
| 5 | [set_submission_state](../../../src/pretalx/submission/domain/submission.py#L193-L261) | submission row | domain | SUBMITTED→ACCEPTED; pending cleared | veto may raise |
| 6 | [update_talk_slots L264-L297](../../../src/pretalx/submission/domain/submission.py#L264-L297) | TalkSlot rows on WIP | domain | count reconciled to slot_count | touches WIP only |
| 7 | [send_state_mail L354-L373](../../../src/pretalx/submission/domain/submission.py#L354-L373) | QueuedMail DRAFT per speaker | mail domain | template+context → rendered row | outbox, not sent |
| 8 | ActivityLog `.accept` | log row | LogMixin | previous state into data JSON | drafts never log |

## Trace 2 (persistence): what exactly hits the DB during `freeze_schedule("1.0")`

Fill rows for: version/published UPDATE, WIP INSERT, log INSERT, two visibility UPDATEs, N slot INSERTs (bulk), blocker DELETE, then post-commit: notification QueuedMail INSERTs, unreleased-changes recompute. Key columns to get right: which statements are inside the single `transaction.atomic()` ([release.py L48-L74](../../../src/pretalx/schedule/domain/release.py#L48-L74) — all of them) and which run after ([L76-L87](../../../src/pretalx/schedule/domain/release.py#L76-L87)). Risk column highlights: crash-after-commit (released, unnotified); `bulk_create` bypassing save hooks (fine: slots have none — verify).

## Trace 3 (auth): reviewer with track restrictions requests `GET /api/events/demo/submissions/`

| Step | File/line | What's decided | Risk |
| --- | --- | --- | --- |
| 1 | [api/auth.py L13-L25](../../../src/pretalx/api/auth.py#L13-L25) | token → (user, token); expired tokens 401 | — |
| 2 | [middleware L134-L138](../../../src/pretalx/common/middleware/event.py#L134-L138) | scope(event) active for the whole view | — |
| 3 | [ApiPermission L36-L47](../../../src/pretalx/api/permissions.py#L36-L47) | token includes event? reviewer allowed to see speaker names? | anonymisation guard: full refusal, not field filtering |
| 4 | [L49-L55](../../../src/pretalx/api/permissions.py#L49-L55) | token's endpoint×method grant | view must declare `endpoint` |
| 5 | queryset via `submissions_for_user` | rows narrowed to reviewer visibility + tracks ([user.get_reviewer_tracks](../../../src/pretalx/person/models/user.py#L352-L365)) | list narrowing must mirror object rules |
| 6 | serializer family selection | reviewer serializer (not orga) | field exposure = contract |

## Trace 4 (error path): SMTP returns 452 mid-bulk-send

Trace `task_send_draft` for one mail: SENDING row → [deliver_persisted raises SMTPResponseException(452)](../../../src/pretalx/mail/tasks.py#L79-L80) → [retryable_smtp L42-L50](../../../src/pretalx/mail/tasks.py#L42-L50): code in retryable set → `task.retry(countdown=2^(0*2)=1s)` raises `Retry` → escapes contextmanager → [except Retry: raise L81-L82](../../../src/pretalx/mail/tasks.py#L81-L82) → Celery reschedules. Attempts 2-5: countdowns 4s, 16s, 64s, 256s. Budget exhausted: `MaxRetriesExceededError` suppressed ([L49-L50](../../../src/pretalx/mail/tasks.py#L49-L50)) → original 452 re-raised → `mark_failed` → row back to DRAFT with error JSON ([queued_mail.py L186-L190](../../../src/pretalx/mail/models/queued_mail.py#L186-L190)). Value-shape column: exception types at each hop — that's the lesson (`SMTPResponseException` → `Retry` → `SMTPResponseException` → row state).

## Trace 5 (state divergence): the same proposal seen by four viewers

Not a call trace — a *visibility* trace; fill one row per viewer for proposal in state ACCEPTED, pending_state=None, is_featured=True, agenda not yet public:

| Viewer | Sees it where? | Governing code |
| --- | --- | --- |
| Anonymous attendee | not on agenda (not public yet); maybe on featured list? — check [are_featured_submissions_visible](../../../src/pretalx/agenda/rules.py) | [Meta list_featured](../../../src/pretalx/submission/models/submission.py#L223-L224) |
| The speaker | own submissions page; sees ACCEPTED + confirm button | [user_state](../../../src/pretalx/submission/models/submission.py#L593-L599), `can_be_confirmed` |
| A reviewer (phase: can_see_other_reviews="after_review", no assignment model) | list yes/no per [has_reviewer_access](../../../src/pretalx/submission/rules.py#L147-L162) | proposal_visibility setting |
| Orga team member | everywhere incl. reviews | orga_can_change_submissions |

Verify each cell by reading the anchor, not guessing. The exercise's point: "who can see what" is a *join* over state × phase × role × feature flags — being able to build this table quickly is exactly what debugging permission bugs (and interview role-play) demands.

Self-grading for all five — Basic: correct sequence/owners. Solid: value shapes and transformations right (exception types in Trace 4, queryset narrowing in Trace 3). Strong: every risk cell filled with something non-obvious, and you can defend it aloud in one sentence each.
