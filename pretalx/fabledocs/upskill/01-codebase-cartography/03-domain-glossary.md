# Domain Glossary

Product nouns, their code homes, and the near-synonym traps that bite newcomers. The domain is conference organizing; the vocabulary is opinionated (pretalx deliberately says "proposal", "session type", "team").

| Term | Meaning | Code home |
| --- | --- | --- |
| **Organiser** | Top-level tenant owner (an org running one or more events) | [event/models/organiser.py](../../../src/pretalx/event/models/organiser.py) |
| **Event** | One conference edition; *the* tenancy scope | [event/models/event.py](../../../src/pretalx/event/models/event.py) |
| **Team** | Permission group under an organiser, possibly limited to specific events; grants `can_change_submissions`, `is_reviewer`, … | [event/models/organiser.py](../../../src/pretalx/event/models/organiser.py); consumed in [user.py L316-L351](../../../src/pretalx/person/models/user.py#L316-L351) |
| **CfP** (Call for Participation) | The configured submission process: deadline, fields, custom questions | [submission/models/cfp.py](../../../src/pretalx/submission/models/cfp.py), editor flow in [cfp/flow/](../../../src/pretalx/cfp/flow/) |
| **Submission / Proposal** | A submitted talk. UI says "proposal"; code says `Submission` | [submission/models/submission.py](../../../src/pretalx/submission/models/submission.py) |
| **Draft** | A submission the speaker hasn't finalized; hidden from default managers and from the audit log | manager: [submission.py L55-L57](../../../src/pretalx/submission/models/submission.py#L55-L57) |
| **Submission type / Session type** | "30-min talk", "workshop" — controls default duration, per-type deadlines | [submission/models/type.py](../../../src/pretalx/submission/models/type.py) |
| **Track** | Thematic grouping (e.g. "Security"), can be access-code-gated and can limit reviewer teams | [submission/models/track.py](../../../src/pretalx/submission/models/track.py) |
| **Question / Answer** | Organiser-defined custom CfP fields (per submission or per speaker) | [submission/models/question.py](../../../src/pretalx/submission/models/question.py) |
| **Access code** | Token letting someone submit past the deadline or into gated tracks/types | [submission/models/access_code.py](../../../src/pretalx/submission/models/access_code.py), redemption in [domain/access_code.py](../../../src/pretalx/submission/domain/access_code.py) |
| **Review / Review phase** | Scored evaluation; phases gate who may review/see what when (visibility, tagging, state changes) | [submission/models/review.py](../../../src/pretalx/submission/models/review.py); phase gates in [rules.py L101-L162](../../../src/pretalx/submission/rules.py#L101-L162) |
| **Pending state** | A staged accept/reject decision not yet applied/visible | [domain/submission.py L376-L401](../../../src/pretalx/submission/domain/submission.py#L376-L401) |
| **Speaker / SpeakerProfile** | Per-event profile of a global User — "speaker" is always event-relative | [person/models/profile.py](../../../src/pretalx/person/models/profile.py) |
| **User** | Global account (login, locale, tokens) | [person/models/user.py](../../../src/pretalx/person/models/user.py) |
| **Schedule** | A snapshot of the timetable; `version=NULL` = WIP, else released | [schedule/models/schedule.py](../../../src/pretalx/schedule/models/schedule.py) |
| **TalkSlot** | One placement (talk/break/blocker × room × time) in one schedule | [schedule/models/slot.py](../../../src/pretalx/schedule/models/slot.py) |
| **WIP schedule** | The single mutable working copy | [event.py L583-L601](../../../src/pretalx/event/models/event.py#L583-L601) |
| **Release / freeze** | Publishing the WIP as an immutable version | [schedule/domain/release.py](../../../src/pretalx/schedule/domain/release.py) |
| **Break / Blocker** | Non-talk slots; breaks are public, blockers are WIP-only planning aids (deleted on release) | [release.py L59-L74](../../../src/pretalx/schedule/domain/release.py#L59-L74) |
| **Availability** | Time windows (speaker or room); intersected for scheduling | [schedule/models/availability.py](../../../src/pretalx/schedule/models/availability.py), [Submission.availabilities](../../../src/pretalx/submission/models/submission.py#L610-L620) |
| **Agenda** | The public-facing schedule app (pages, feeds, widget, export) | [agenda/](../../../src/pretalx/agenda/) |
| **Widget** | Embeddable JS schedule for external conference sites | [agenda/views/widget.py](../../../src/pretalx/agenda/views/widget.py), Vue source in [frontend/schedule](../../../src/pretalx/frontend/schedule/) |
| **QueuedMail / Outbox** | Persistent mail rows; drafts wait for organiser send | [mail/models/queued_mail.py](../../../src/pretalx/mail/models/queued_mail.py) |
| **Mail template / role** | Organiser-editable templates; roles bind them to system moments (accept, reject, new submission) | [mail/models/templates.py](../../../src/pretalx/mail/models/templates.py), [mail/enums.py](../../../src/pretalx/mail/enums.py) |
| **Placeholder** | `{name}`-style variables available in mail templates | [mail/domain/placeholders.py](../../../src/pretalx/mail/domain/placeholders.py) |
| **Plugin** | In-process extension package hooking signals | [common/plugins.py](../../../src/pretalx/common/plugins.py) |
| **Feature flag** | Per-event behavior toggle in JSON | [event.py L734-L737](../../../src/pretalx/event/models/event.py#L734-L737) |
| **ActivityLog** | Per-event action trail | [common/models/log.py](../../../src/pretalx/common/models/log.py) |

## Near-synonym traps

- **Submission vs. Talk vs. Session**: `Submission` is the model; a "talk" usually means an *accepted, scheduled* submission (`event.talks` filters to the current released schedule — [event.py L680-L691](../../../src/pretalx/event/models/event.py#L680-L691)); UI copy says "session". Don't say "talk" in code discussions when you mean any proposal.
- **Speaker vs. User**: a `SpeakerProfile` exists per (user, event). "The speaker's name" is profile-level, not account-level — the middleware even annotates `request_speaker_name` per event ([middleware L79-L84](../../../src/pretalx/common/middleware/event.py#L79-L84)).
- **Schedule vs. Agenda**: `Schedule` is data (a snapshot); "agenda" is the public presentation app.
- **State vs. pending state vs. user_state**: three different fields/properties on Submission — actual, staged, and display-adjusted ([user_state, submission.py L593-L599](../../../src/pretalx/submission/models/submission.py#L593-L599)).
- **Organiser (tenant) vs. organiser (person)**: the model `Organiser` is an org; humans are "team members".
- **Draft (submission)** vs. **DRAFT (mail state)**: unrelated lifecycles that share a word — a mail in DRAFT is normal outbox flow, a submission in DRAFT is pre-submission.
- **version (schedule)** vs. **API version**: unrelated ([schedule.py L38](../../../src/pretalx/schedule/models/schedule.py#L38) vs [api/versions.py](../../../src/pretalx/api/versions.py)).

Drill: write one sentence for each trap pair that uses *both* terms correctly. Then explain "why are speakers per-event?" (privacy + different bios per conference + the reviewer-anonymisation boundary) — a real data-modeling interview question.
