# Performance Thinking

Rule zero: **measure first**. Every claim below about "likely hotspots" is a *hypothesis with anchors* — the discipline this file teaches is turning hypotheses into numbers before changing code. Tools here: query capture in tests (the suite already pins query counts — [conftest L63-L68](../../../src/tests/conftest.py#L63-L68) exists to stabilize them), `EXPLAIN ANALYZE` via `just run dbshell` (**inferred**), Python profiling (`cProfile`/`pyinstrument`) around suspect views, and production timing logs.

## The performance domains of this app

| Domain | Where it bites here | The classes of fix |
| --- | --- | --- |
| Query count (N+1) | orga lists, agenda pages, serializer expansions | select_related / Prefetch / annotations |
| Single-query cost | submission list sorts/filters at 10³-10⁴ rows; log timelines | indexes, narrower SELECTs, pagination |
| Python CPU | schedule diffing ([changes.py](../../../src/pretalx/schedule/domain/changes.py), 351 lines of comparison), mail bulk-render loops, PDF/export generation | algorithmic care, task offload |
| Template render | big schedule grids, long lists | pagination, fragment caching, the Vue widget (client-side rendering of the grid) |
| Bundle/static | widget JS shipped to third-party sites | Vite build, checksummed caching ([widget.py](../../../src/pretalx/agenda/views/widget.py)) |
| Memory | bulk operations loading full querysets (`list(...)` in [unfreeze_schedule L99-L103](../../../src/pretalx/schedule/domain/release.py#L99-L103)) | iterator(), chunking |
| Cache | per-request caches everywhere; cross-request caching *notably absent* by default | immutable versions make agenda caching safe — exploit that |

## The repo's existing mitigations — read as a hotspot map

Where past engineers added machinery is where pain lived (archaeology as profiling):
1. Middleware pre-annotation of current-schedule pk and speaker name ([event.py L66-L91](../../../src/pretalx/common/middleware/event.py#L66-L91)) → event context reads were hot on *every* request.
2. Purpose-built prefetches for ordered speakers ([with_sorted_speakers](../../../src/pretalx/submission/models/submission.py#L46-L52)) + prefetch-cache awareness in `sorted_speakers` ([L519-L523](../../../src/pretalx/submission/models/submission.py#L519-L523)) → speaker display on lists was an N+1 factory.
3. Heavy select_related in the orga list ([orga/views/submission.py L165-L178](../../../src/pretalx/orga/views/submission.py#L165-L178)) → the busiest backoffice view.
4. Per-request permission caching ([user.py L193-L203, L316-L351](../../../src/pretalx/person/models/user.py#L193-L203)) → rules predicates over lists.
5. Bulk code pre-generation ([generate_unique_codes](../../../src/pretalx/common/models/mixins.py#L283-L321)) → per-row uniqueness checks in imports.
6. The nuclear option: full static HTML export of the agenda ([agenda/html_export.py](../../../src/pretalx/agenda/html_export.py)) → conference-day read spikes shouldn't touch Django at all.

## How to hunt each class here

**N+1**: write a test that renders the view with 3 rows, capture queries; add 3 more rows; count again — growth = N+1. Fix in the queryset, then *pin the count* in the test so templates can't regress it silently. Suspects to audit first: any template touching `submission.answers`, `reviews`, or per-row `median_score` ([L548-L553](../../../src/pretalx/submission/models/submission.py#L548-L553) iterates `reviews.all()` — prefetched on some paths, not all — *hypothesis, measure*).

**Serial async**: bulk mail renders serially with progress ([task_create_mails_for_template](../../../src/pretalx/mail/tasks.py#L167-L198)) — fine for 10³ mails; at 10⁴ you'd chunk into subtasks. Know the number before proposing chunking.

**Missing indexes**: the filters actually used — `(event, state)` on Submission, `(event, published)` on Schedule — check `Meta.indexes` presence (*investigate*), then EXPLAIN with realistic data. SQLite dev data lies about Postgres plans; measure on Postgres.

**Unbounded queries**: audit endpoints/list views for missing pagination — the API paginates ([api/pagination.py](../../../src/pretalx/api/pagination.py)); exporters intentionally don't (full-dataset by design; they belong in tasks if slow).

**Expensive renders**: the schedule grid is delegated to Vue precisely because DOM-diffing a grid client-side beats re-rendering server templates; fragment-cache remaining hot templates only with an invalidation story (immutable schedule versions have a natural one: cache key = version).

## The judgment layer (what interviews probe)

- Don't optimize the write path (accept/freeze happen thousands of times per event, not millions) — optimize public reads and orga lists.
- Prefer *structural* fixes (immutability → cacheability; prefetch built into the queryset API) over point caching with manual invalidation.
- Every optimization needs: the measurement that motivated it, the test pinning it, and the number it improved. PR text: "list view: 214 → 9 queries at 500 rows; pinned."

Interview angle: "How would you find and fix a slow endpoint?" → the test-measured N+1 hunt, verbatim; "When is caching wrong?" → manual invalidation vs. immutable keys, with the schedule-version example. Cross-links: [08/01 Q12](../08-interview-prep/01-python-django-deep-dive.md), [08/04 Step 5](../08-interview-prep/04-system-design-from-this-repo.md).

Drill: pick the agenda talk page ([agenda/views/talk.py](../../../src/pretalx/agenda/views/talk.py)). Predict its query count for a talk with 2 speakers and 3 resources; then (if you have the env running) measure. Whatever the gap between prediction and reality is — that gap is your current skill ceiling; the fix list you produce from the measurement is the deliverable.
