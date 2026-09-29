# Observability and Operations

The question that organizes this file: **"How would I know this broke?"** — asked per flow, answered with what exists, what's missing, and what an operator actually sees. pretalx is self-hosted software: its observability posture is "operator-visible states + logs," not SaaS-style metrics/tracing stacks — judging that posture (rather than reflexively demanding Datadog) is the senior skill.

## What exists

| Signal | Mechanism | Anchor |
| --- | --- | --- |
| Structured logs | stdlib `logging` per module (`logger = logging.getLogger(__name__)`), log dir from config ([settings.py L44](../../../src/pretalx/settings.py#L44)) | e.g. [mail/tasks.py L18, L51-L54](../../../src/pretalx/mail/tasks.py#L51-L54) |
| **Operator-visible failure states** | mail rows return to DRAFT with `error_data` + timestamp *in the orga UI* | [queued_mail.py L186-L190](../../../src/pretalx/mail/models/queued_mail.py#L186-L190) |
| Audit timeline | ActivityLog per event: who/what/when, plugin-extensible display | [common/models/log.py](../../../src/pretalx/common/models/log.py) |
| Task progress | Celery `update_state(PROGRESS, …)` for long bulk jobs, surfaced to the UI | [mail/tasks.py L156-L164](../../../src/pretalx/mail/tasks.py#L156-L164) |
| Reconciliation sweeps | stale-SENDING reaper (self-describing error message) | [queue.py L158-L175](../../../src/pretalx/mail/domain/queue.py#L158-L175) |
| Deploy/config sanity | Django system checks ([common/checks.py](../../../src/pretalx/common/checks.py)); startup banner ([log_initial](../../../src/pretalx/settings.py#L19)) | — |
| Update awareness | periodic update-check task ([common/update_check.py](../../../src/pretalx/common/update_check.py)) | — |
| Warning hygiene | warnings-as-errors in tests — future breakage surfaces in CI, not prod ([pyproject L146-L153](../../../pyproject.toml#L146-L153)) | — |

Missing by design or omission (say which, in interviews): metrics/counters (no Prometheus endpoint in core — *confirmed absent from files read*), distributed tracing (monolith — low value), error aggregation (Sentry integration is a common plugin/deployment add — *investigate before claiming*), health endpoint (*investigate*: deployment docs likely rely on any-200s).

## "How would I know this broke?" — per key flow

**Submission wizard (Flow 1)**: user-facing form errors are the primary signal; a 500 lands in logs. Gap: plugin steps failing at assembly are logged-and-skipped ([flow.py L51-L55](../../../src/pretalx/cfp/flow/flow.py#L51-L55)) — a broken plugin *silently removes its step*; speakers just never see those fields. Operator signal: none until someone notices missing data. This is the flow where an error-aggregator earns its keep.

**State changes (Flow 2)**: strong — every transition is an ActivityLog row with previous state; failures surface as form errors from vetoes. "Who rejected this and when" is a query, not archaeology.

**Schedule release (Flow 3)**: log entry + `schedule_release` signal. Gap: crash between commit and notifications (release exists, speakers silent) leaves *no marker* — an operator diagnoses by absence. A "notifications generated" log line or flag would close it (small PR, real value — see [06/02 M-tickets](../06-contribution-practice/02-mid-level-feature-tickets.md)).

**Mail (Flow 4)**: the model to imitate. Every stage has a visible artifact: DRAFT (outbox UI) → SENDING (reaper-guarded) → SENT (timestamped, logged with recipients — [send.py L92-L97](../../../src/pretalx/mail/domain/send.py#L92-L97)) → failure = editable row with the exception preserved. An organiser — not an engineer — can answer "did the acceptance mails go out?" That is the bar for user-critical side effects.

**Tenancy/auth (Flow 5)**: ScopeErrors are loud in logs; permission denials are 403/404s (not logged distinctly — fine; auth *successes* on sensitive orga actions are what the audit log captures).

**API (Flow 6)**: DRF exceptions → structured error responses ([api/exceptions.py](../../../src/pretalx/api/exceptions.py)); schema drift is caught by regenerating the spec (`just api-docs`) in review, not at runtime.

## Operations reality (self-hosted)

Deploy = pip upgrade + `migrate` + collectstatic + restart web/workers; the Celery task-name compat shim ([mail/tasks.py L89-L108](../../../src/pretalx/mail/tasks.py#L89-L108)) exists because *web and workers restart at different moments* — in-flight tasks must survive. Rollback = previous package + reverse migrations where possible (why [02-data-model](../03-architecture-and-patterns/02-data-model-and-persistence.md) insists on additive-first). Backup surface = Postgres + media dir; schedule immutability means public data is also re-exportable ([html export](../../../src/pretalx/agenda/html_export.py)) — a quietly excellent DR property.

## Interview angle

- "How do you make background jobs observable?" → the mail table: per-stage artifacts + reaper + user-visible terminal states. This answer outperforms "we added metrics" in most interviews because it centers the *user's* question.
- "What's your logging philosophy?" → module loggers, exception context at terminal boundaries only (no double-logging — note how `retryable_smtp` logs once and re-raises), sensitive-key masking.
- "Metrics vs logs vs traces?" → know the triad, then argue fitness-for-context: a self-hosted monolith with <10 operators per instance wants visible states first.

Drill: pick the image-processing task ([common/tasks.py](../../../src/pretalx/common/tasks.py)) and write its "how would I know it broke?" paragraph in the style above (signal per stage, gaps, cheapest fix). Basic: identifies silence. Solid: names the artifact that *should* exist. Strong: the fix is proportionate (a log line + admin list filter, not a metrics stack).
