# Pattern Catalog

Sixteen patterns this codebase actually uses, as recognition training. For each: the problem, the shape, two real anchors, failure modes, and when *not* to use it. The goal is that you can spot the same pattern in any repo and name it in an interview without name-dropping.

---

## Pattern 1: Scoped Manager (multi-tenancy by construction)

Problem it solves: in a multi-tenant app, one forgotten `filter(event=…)` is a data breach.
General shape: a thread-local "current tenant" is activated once per request; every manager auto-filters by it and *raises* when no tenant is active (fail closed).
Real example: [common/middleware/event.py L134-L138](../../../src/pretalx/common/middleware/event.py#L134-L138) activates `scope(event=event)`.
Second example: [submission/models/submission.py L209-L210](../../../src/pretalx/submission/models/submission.py#L209-L210) — `objects = ScopedManager(event="event")`.
Why this implementation works: the failure mode of forgetting becomes an exception in tests, not silent cross-tenant reads in production.
Failure modes: code that legitimately spans tenants (workers, admin) needs `scopes_disabled()` — each such site is an audit point ([mail/tasks.py L71](../../../src/pretalx/mail/tasks.py#L71)); models that forget `ScopedManager` bypass the fence entirely.
Use it when: tenancy is per-row and pervasive. Avoid it when: you have two tenants and three tables — a filter and a code review are cheaper than thread-local magic.
Interview angle: "How do you prevent cross-tenant leaks?" — describe fail-closed scoping vs. fail-open filtering.
Drill: find one more model using `ScopedManager` with a *relation path* (like `event="submission__event"`) and explain why the path form exists.

## Pattern 2: Declarative object permissions (rules predicates)

Problem it solves: permission logic scattered through views drifts and diverges between UI and API.
General shape: small composable boolean predicates (`is_speaker`, `orga_can_change_submissions`) combined with `|`/`&` into a per-action table attached to the model.
Real example: [submission/models/submission.py L218-L258](../../../src/pretalx/submission/models/submission.py#L218-L258) — `Meta.rules_permissions`.
Second example: predicates in [submission/rules.py L37-L70](../../../src/pretalx/submission/rules.py#L37-L70).
Why this implementation works: one permission source feeds HTML views, DRF ([api/permissions.py L62-L72](../../../src/pretalx/api/permissions.py#L62-L72)), and templates; the table reads like documentation.
Failure modes: predicates that assume `obj.event` return silent False on the wrong object type; predicate performance (each may query) — pretalx caches per request ([user.py L193-L203](../../../src/pretalx/person/models/user.py#L193-L203)).
Use it when: authorization depends on object state + user role. Avoid when: a global role check suffices — a table of predicates for "is_staff" is ceremony.
Interview angle: authn vs. authz, and "where should permission logic live?"
Drill: write the predicate expression for "speakers may withdraw their own non-draft proposal" and check it against `"withdraw"` in the table.

## Pattern 3: Domain layer over fat models

Problem it solves: multi-step business operations (state change + slots + mail + log + signals) don't belong in a view or a 700-line model.
General shape: modules of plain functions (`*/domain/*.py`) that take model instances and orchestrate; models keep data + cheap derived properties; views translate HTTP ↔ domain calls.
Real example: [submission/domain/submission.py L193-L261](../../../src/pretalx/submission/domain/submission.py#L193-L261) — `set_submission_state`.
Second example: [schedule/domain/release.py L36-L89](../../../src/pretalx/schedule/domain/release.py#L36-L89) — `freeze_schedule`.
Why this implementation works: the HTML view ([orga/views/submission.py L181-L240](../../../src/pretalx/orga/views/submission.py#L181-L240)) and the API view call the *same* function — one write path, one test surface.
Failure modes: convention, not compiler, enforces it — model shims like `Submission.accept()` ([models/submission.py L410-L417](../../../src/pretalx/submission/models/submission.py#L410-L417)) keep old call sites working, and a developer can still call `.save()` directly and skip everything.
Use it when: an operation touches >1 aggregate or has side effects. Avoid when: it's a pure field update — a domain function wrapping `obj.save()` is indirection tax.
Interview angle: "Where does business logic live in Django?" — the strong answer contrasts fat models, services/domain modules, and signals, with this repo as the worked example.
Drill: list three functions in `mail/domain/` and classify each as orchestration vs. query vs. rendering.

## Pattern 4: Dual managers (default-filtered vs. all)

Problem it solves: some rows (drafts) must be invisible almost everywhere, but not *everywhere*.
General shape: `objects` excludes the special rows; `all_objects` sees everything; the exclusion is the safe default.
Real example: [submission/models/submission.py L55-L61](../../../src/pretalx/submission/models/submission.py#L55-L61) — `SubmissionManager` excludes `DRAFT`.
Second example: the middleware deliberately uses `Submission.all_objects` to count a user's drafts too ([middleware/event.py L86-L90](../../../src/pretalx/common/middleware/event.py#L86-L90)).
Why this implementation works: privacy by default — an orga listing can't accidentally include drafts.
Failure modes: aggregate counts computed from different managers disagree; `related_name` traversals (`event.submissions`) use the *default* manager, which can surprise.
Use it when: soft-delete, drafts, shadow-bans. Avoid when: visibility depends on the viewer — that's a permission, not a manager.
Interview angle: soft-delete tradeoffs; "how would you hide drafts everywhere at once?"
Drill: predict what `event.submissions.count()` returns for an event with 3 drafts + 2 submitted, then verify which manager the FK uses.

## Pattern 5: Explicit state machine with staged transitions

Problem it solves: proposal lifecycle has rules (who, when, which transitions) and heavy side effects.
General shape: an enum of states, one transition function owning validation + side effects, plus a `pending_state` column to *stage* decisions before applying them.
Real example: [submission/enums.py L11-L31](../../../src/pretalx/submission/enums.py#L11-L31) + [set_submission_state](../../../src/pretalx/submission/domain/submission.py#L193-L261).
Second example: staged application: [set_pending_state / apply_pending_state](../../../src/pretalx/submission/domain/submission.py#L376-L401).
Why this implementation works: accept/reject decisions can be made privately over days and announced atomically — a product-level **consistency** choice encoded in the data model.
Failure modes: nothing at the DB layer prevents an illegal transition — guards live in `rules.py` predicates (`can_be_withdrawn` etc.) checked at the permission layer, so a domain-level caller with orga rights can force odd transitions (*possible risk*, see risk register).
Use it when: entities have lifecycles with side effects. Avoid when: two booleans would do.
Interview angle: the classic "design an order/booking lifecycle" question — bring `pending_state` up as the senior twist.
Drill: draw the full state diagram including DRAFT and pending overlays.

## Pattern 6: Immutable versioned snapshots + mutable working copy

Problem it solves: publishing something (schedule) that keeps changing internally.
General shape: released versions are frozen rows; exactly one unversioned working copy exists; release = stamp + copy-forward; rollback = copy-backward into a *new* working copy.
Real example: [schedule/domain/release.py L48-L74](../../../src/pretalx/schedule/domain/release.py#L48-L74).
Second example: rollback: [unfreeze_schedule L92-L120](../../../src/pretalx/schedule/domain/release.py#L92-L120); invariant self-healing: [event.py L591-L601](../../../src/pretalx/event/models/event.py#L591-L601).
Why this implementation works: the public can permalink v1.0 forever; diffs between versions power notifications ([changes.py](../../../src/pretalx/schedule/domain/changes.py)).
Failure modes: storage grows linearly with releases × slots; the "exactly one WIP" invariant has been violated in the wild (see the self-heal comment) — uniqueness is not DB-enforced (*investigate*: partial unique index would fix it).
Use it when: consumers need stable published views (configs, prices, schedules). Avoid when: only latest matters — a `published_at` flag is enough.
Interview angle: this *is* a system-design answer: versioning, immutability, rollback in one story.
Drill: write the partial unique index (Postgres) that would enforce one WIP per event.

## Pattern 7: Transactional outbox (persistent mail queue)

Problem it solves: emails must survive process crashes and stay visible/editable to humans before and after sending.
General shape: the message is a DB row with a state machine; the worker consumes rows; failures return the row to an editable state with error details; a reaper resets stuck rows.
Real example: [mail/domain/send.py L53-L99](../../../src/pretalx/mail/domain/send.py#L53-L99) + [queued_mail.py L177-L190](../../../src/pretalx/mail/models/queued_mail.py#L177-L190).
Second example: reaper: [expire_stale_queued_mails, queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175).
Why this implementation works: the row is simultaneously queue item, audit record, and UI object (the orga outbox) — one artifact, three jobs.
Failure modes: at-least-once delivery (crash after SMTP-accept, before mark_sent → reaper → resend = duplicate); double-click race on `send_draft`'s read-then-write guard (*possible risk*).
Use it when: side effects must be reliable and human-visible. Avoid when: throwaway notifications — `send_transient` ([send.py L102-L144](../../../src/pretalx/mail/domain/send.py#L102-L144)) exists for exactly that.
Interview angle: "exactly-once vs. at-least-once" — this pattern makes the tradeoff concrete.
Drill: mark each of the three send paths (draft/transient/system) with its delivery guarantee.

## Pattern 8: `transaction.on_commit` for side-effect sequencing

Problem it solves: a Celery task enqueued *inside* a transaction can run before the row it needs is committed (or run for a rolled-back write).
General shape: register the enqueue as an on-commit callback; or deliberately enqueue after the atomic block with the row already in a claimed state.
Real example: [queue_initial_mails, submission/domain/submission.py L159-L168](../../../src/pretalx/submission/domain/submission.py#L159-L168) (`on_commit` + `countdown=60`).
Second example: the *other* variant with an explanatory comment: [send.py L83-L90](../../../src/pretalx/mail/domain/send.py#L83-L90) — dispatch after the SENDING state is committed.
Why this implementation works: eliminates the read-before-commit race without locks.
Failure modes: on-commit callbacks are *lost on process crash* between commit and callback; in eager-Celery test mode ordering differs — tests must be aware.
Use it when: enqueueing work that reads what you just wrote. Avoid when: the work must be atomic with the write — then it belongs *in* the transaction (or use a true outbox: Pattern 7).
Interview angle: the single most common Django+Celery interview trap; being able to cite two variants is a mid→senior signal.
Drill: find one more `on_commit` in the repo ([FileCleanupMixin, mixins.py L180-L184](../../../src/pretalx/common/models/mixins.py#L180-L184)) and explain why file deletion must wait for commit.

## Pattern 9: Classified retries with exponential backoff

Problem it solves: retrying everything hammers dead servers; retrying nothing drops mail on transient hiccups.
General shape: enumerate *retryable* error codes; retry those with backoff and a budget; everything else fails fast into a visible state.
Real example: [mail/tasks.py L21-L55](../../../src/pretalx/mail/tasks.py#L21-L55) — `_RETRYABLE_SMTP_CODES` + `retryable_smtp` (`countdown=2**(retries*2)`, max 5).
Second example: consumers: [task_send_draft L58-L86](../../../src/pretalx/mail/tasks.py#L58-L86) and [task_send_transient L111-L153](../../../src/pretalx/mail/tasks.py#L111-L153).
Why this implementation works: the retry policy is one context manager, reused by both delivery paths; `Retry` is carefully re-raised so Celery keeps control.
Failure modes: backoff without jitter can synchronize retries under load (mild here); the retryable-code list is a judgment call that rots as providers change semantics.
Use it when: talking to flaky external systems. Avoid when: errors are deterministic (validation) — retrying those is pure waste.
Interview angle: "How do you handle failures calling an external API?" — classification + backoff + budget + terminal visibility, in that order.
Drill: compute the retry schedule (seconds) for all 5 attempts.

## Pattern 10: Veto and extension signals (plugin architecture)

Problem it solves: a self-hosted product needs third-party extension without forking.
General shape: named signals at business moments; `send_robust` so listener crashes don't break core flow; *veto* signals let plugins abort by raising a specific exception; registration-style signals let plugins contribute steps/exporters.
Real example: veto: [before_submission_state_change in set_submission_state L219-L225](../../../src/pretalx/submission/domain/submission.py#L219-L225).
Second example: contribution: [cfp_steps in CfPFlow L50-L55](../../../src/pretalx/cfp/flow/flow.py#L50-L55); post-hoc: [schedule_release, release.py L85](../../../src/pretalx/schedule/domain/release.py#L85).
Why this implementation works: the exception-type contract (`SubmissionError`) distinguishes "veto" from "bug" — bugs are logged and ignored, vetoes propagate.
Failure modes: signals are invisible control flow — grep is the only way to find listeners; plugin code runs inside your transactions and request latency.
Use it when: building a platform others extend. Avoid when: it's your own code calling your own code — a direct function call is honest.
Interview angle: "observer pattern in production" + "how would you design a plugin API?"
Drill: list every signal fired during Flow 2 (accept) in order.

## Pattern 11: Human-friendly unique codes with collision retry

Problem it solves: sequential IDs leak volume and are guessable; UUIDs are hostile in URLs and emails.
General shape: short random code from an ambiguity-free alphabet; uniqueness enforced by DB + retry loop on `IntegrityError`.
Real example: [GenerateCode, common/models/mixins.py L258-L354](../../../src/pretalx/common/models/mixins.py#L258-L354) (note the 3-attempt loop and charset without 0/O, 1/I).
Second example: bulk variant pre-checking existing codes in one query: [generate_unique_codes L283-L321](../../../src/pretalx/common/models/mixins.py#L283-L321).
Why this implementation works: the DB constraint is the real guarantee; the loop just makes collisions invisible; `iexact` checks keep it case-insensitive.
Failure modes: birthday-paradox density as tables grow (6 chars ≈ 28^6 ≈ 481M — fine here); scoped uniqueness (`code_scope`) must match the DB constraint or the pre-check lies.
Use it when: codes face humans (URLs, emails, support calls). Avoid when: internal keys — autoincrement/UUID is simpler.
Interview angle: "How would you generate short share codes?" — mention alphabet design, DB-as-arbiter, retry.
Drill: why does `assign_code` use `scopes_disabled()`? What breaks without it?

## Pattern 12: Audit log via generic foreign key

Problem it solves: "who did what when" across dozens of model types without one table per type.
General shape: an `ActivityLog` with `ContentType`+`object_id` generic FK, an `action_type` namespace string, JSON payload, and an `is_orga_action` flag; models opt in via a mixin.
Real example: [common/models/log.py L15-L55](../../../src/pretalx/common/models/log.py#L15-L55); writer: [LogMixin.log_action, mixins.py L40-L89](../../../src/pretalx/common/models/mixins.py#L40-L89).
Second example: sensitive-key masking before persist ([mixins.py L77-L79](../../../src/pretalx/common/models/mixins.py#L77-L79)); display strings resolved via signal so plugins can label their own actions ([log.py L62-L72](../../../src/pretalx/common/models/log.py#L62-L72)).
Why this implementation works: one queryable timeline per event; deletion logging is redirected to a `log_parent` so the trail survives the object ([mixins.py L146-L157](../../../src/pretalx/common/models/mixins.py#L146-L157)).
Failure modes: the model docstring itself warns it is "**not** … a complete or reliable audit trail" ([log.py L19-L21](../../../src/pretalx/common/models/log.py#L19-L21)) — honesty worth imitating; generic FKs can't be DB-enforced and go stale ([display_object guards for that, L74-L90](../../../src/pretalx/common/models/log.py#L74-L90)).
Use it when: operational history for humans. Avoid when: compliance-grade audit — you need append-only storage and triggers, not app-level logging.
Interview angle: "How would you add an audit trail?" — and the senior follow-up: what app-level logging *cannot* guarantee.
Drill: find where `.create` log entries are suppressed for drafts and explain the privacy reasoning.

## Pattern 13: Per-tenant feature flags with code defaults

Problem it solves: events differ (feedback on/off, tracks on/off) without per-event deployments.
General shape: JSONField of flags on the tenant + a code-level defaults function; reads go through one accessor.
Real example: [event/models/event.py L228, L734-L737](../../../src/pretalx/event/models/event.py#L734-L737) — `get_feature_flag` falling back to `default_feature_flags()`.
Second example: consumption inside rules: [use_tracks, submission/rules.py L60-L63](../../../src/pretalx/submission/rules.py#L60-L63) — flags feed *authorization*.
Why this implementation works: defaults live in code (reviewable, versioned); the JSON column stores only overrides.
Failure modes: JSON flags have no schema — typos read as False silently; flag creep without an expiry process.
Use it when: per-tenant behavior toggles. Avoid when: global rollout gating — that wants a real feature-flag service with percentages and kill switches.
Interview angle: feature flags vs. configuration vs. entitlements — three different lifecycles.
Drill: list every key in `default_feature_flags()` ([event.py L102](../../../src/pretalx/event/models/event.py#L102)) and find one consumer for each of three of them.

## Pattern 14: Request-scoped caching + middleware prefetching

Problem it solves: `event.current_schedule`, permissions, and speaker profiles are read many times per request; naive code re-queries each time.
General shape: `cached_property` for per-instance memoization; per-request permission dicts; the middleware pre-annotates hot values with subqueries so later property access is query-free.
Real example: [middleware/event.py L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91) — `_current_schedule_pk` and `request_speaker_name` annotations.
Second example: [User.has_perm cache L193-L203](../../../src/pretalx/person/models/user.py#L193-L203) and [get_permissions_for_event L316-L351](../../../src/pretalx/person/models/user.py#L316-L351).
Why this implementation works: latency is paid once per request, in one place you can measure.
Failure modes: `cached_property` staleness after writes — see `freeze_schedule` manually `del`-ing caches ([release.py L80-L83](../../../src/pretalx/schedule/domain/release.py#L80-L83)); every new cached property adds an invalidation obligation someone will forget (*possible risk*).
Use it when: hot, read-mostly derived values. Avoid when: values change within the request — memoizing those manufactures bugs.
Interview angle: caching layers (per-instance / per-request / cross-request) and invalidation cost.
Drill: enumerate the caches invalidated in `freeze_schedule` and what breaks if one `del` is removed.

## Pattern 15: Declarative URL companions (urlman `EventUrls`)

Problem it solves: hundreds of templates/emails need object URLs; `reverse()` everywhere is noisy and error-prone.
General shape: a nested class of URL templates interpolating `{self.…}`, giving `submission.urls.public`, `submission.orga_urls.accept`.
Real example: [submission/models/submission.py L260-L298](../../../src/pretalx/submission/models/submission.py#L260-L298).
Second example: [SubmissionInvitation.urls L665-L667](../../../src/pretalx/submission/models/submission.py#L665-L667).
Why this implementation works: URL structure is co-located with the model, composes (`user_base` builds on event URLs), and reads naturally in templates.
Failure modes: string templates bypass Django's `reverse()` — renaming a route silently breaks these until a test walks them (**contract** with no compiler).
Use it when: many object-anchored URLs consumed in templates/mails. Avoid when: a handful of views — plain `get_absolute_url` suffices.
Interview angle: DRY vs. explicitness in URL handling; what "co-location" buys.
Drill: trace how `submission.urls.accept_invitation` resolves and which view consumes the token.

## Pattern 16: Simulation via rolled-back transaction

Problem it solves: "what *would* this bulk operation do?" previews without doing it.
General shape: run the real code inside `atomic()`, then raise a sentinel exception to force rollback; return the collected observations.
Real example: [common/models/transaction.py L9-L32](../../../src/pretalx/common/models/transaction.py#L9-L32) — `rolledback_transaction` with its own warning about cost.
Second example: No second example found in `src/pretalx` (consumers are callers of this helper — grep `rolledback_transaction` to locate current use, e.g. schedule preview paths).
Why this implementation works: reuses production code for previews — zero drift between preview and execution.
Failure modes: long transactions block vacuums/other writers (the docstring says so itself); side effects that escape the transaction (Celery enqueues! file writes!) are **not** rolled back — using this around code with `on_commit` hooks is safe (they never fire) but direct `apply_async` calls would leak.
Use it when: previewing DB-only effects. Avoid when: the operation has non-DB side effects or runs often.
Interview angle: a great "clever but sharp-edged" pattern to critique aloud — shows judgment, not just recognition.
Drill: explain precisely why `on_commit` callbacks never fire inside `rolledback_transaction`.
