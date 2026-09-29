# Interview Preparation

Technical interviews test whether you can think through problems and communicate your thinking. The pretalx codebase gives you concrete, detailed examples to draw from — which is far more compelling than generic answers.

---

## Django/Python System Design Questions

These questions appear frequently in senior Django interviews.

**"How would you design a multi-tenant SaaS application?"**

Draw from what you've learned: `django-scopes` for automatic queryset filtering, `ScopedManager` for per-tenant data isolation, `EventPermissionMiddleware` for scope activation per request, token-scoped API access. Mention the `all_objects` pattern as an explicit opt-out. Discuss the IDOR prevention layers.

**"How do you prevent N+1 queries in Django?"**

`select_related` for FK/OneToOne (JOIN), `prefetch_related` for M2M/reverse FK (separate query), `Prefetch` objects for ordered/filtered prefetches. Mention `only()` and `defer()` for column reduction. Discuss the `to_attr` pattern and how accessing deferred fields triggers extra queries.

**"How would you implement background job processing?"**

Celery with Redis broker, `apply_async()` for task enqueuing, `CELERY_TASK_ALWAYS_EAGER` for tests, `transaction.on_commit()` for safe task enqueuing after DB write, retry logic with exponential backoff. Discuss broker failure handling — don't assume the broker is always available.

**"How do you implement object-level permissions in Django?"**

The `rules` library: `@rules.predicate` functions that take `(user, obj)`, predicate composition with `|` and `&`, registration via `rules.add_perm()`, checking via `user.has_perm(perm, obj)`. Distinguish from Django's built-in model-level permissions. Discuss the `ApiPermission` 4-layer check for API endpoints.

**"How would you design an audit log?"**

`ActivityLog` with `ContentType` + `object_id` for polymorphic references, `get_instance_data()` for snapshots, `compute_log_changes()` for diffs, automatic logging via `perform_create`/`perform_update` in the ViewSet mixin, sensitive key redaction.

---

## Behavioral Questions with Pretalx Examples

**"Tell me about a time you improved system performance."**

Example: "I traced an N+1 pattern in the submission list API where expanding speakers generated one query per submission. I added `prefetch_related` in the ViewSet's `get_queryset()` when the `expand=speakers` parameter was present, reducing the query count from 1+N to 2 regardless of submission count. I wrote a query count assertion test to prevent regression."

**"Tell me about a time you dealt with a security issue."**

Example: "I noticed that token-scoped API access only checked user-level permissions, not whether the token was scoped to the requested event. An API token created for event A could read submissions from event B. I traced this through `ApiPermission._has_permission` and found the event check was conditional on `request.auth` being non-null, but not all code paths set `request.auth` correctly. I added a test that reproduced the issue, fixed the permission check, and added it to the security checklist."

**"Tell me about a system design decision you disagreed with."**

Example: "The codebase doesn't use `select_for_update()` in submission state transitions. Two concurrent accept requests could produce a race condition that sends two acceptance emails. I understood the reasoning — low concurrency in conference management makes this risk acceptable — but I disagreed that it should stay unaddressed. I'd have added optimistic locking with a `version` field to catch the race without adding lock contention."

**"How do you approach debugging a production issue?"**

Describe the four-step method: reproduce locally, isolate the failure point, hypothesize specifically, verify the hypothesis. Mention writing a failing test before fixing, using Django's query logger for ORM issues, and checking Celery worker logs for async failures.

---

## System Design Interview: Design Pretalx

You may be asked to "design a conference proposal management system." Use your knowledge.

**Data model sketch:**
- `Event` with settings, locales, CfP config
- `Submission` with multi-tenant isolation, state machine, speaker M2M
- `User` with team-based permissions per event
- `ActivityLog` for audit trail

**Key decisions to discuss:**
- Multi-tenancy via ORM-level scoping (not separate databases per tenant)
- Event-scoped API tokens vs. user-scoped tokens
- Celery for email and async processing
- Signal-based plugin extension points

**Trade-offs to acknowledge:**
- No `select_for_update()` in state transitions — acceptable for low concurrency
- Synchronous file upload — blocks web worker during upload
- Token plaintext storage — pragmatic but less secure than HMAC

---

## Live Coding Interview Tips

For Django live coding, expect:
- Write a model with a custom manager
- Write a view with a permission check
- Write a serializer with field validation
- Fix an N+1 in a given queryset

**Patterns to have ready:**
```python
# Custom manager
class MyManager(models.Manager):
    def active(self):
        return self.get_queryset().filter(is_active=True)

# Keyword-only domain function
def create_thing(*, name, user, orga=False):
    ...

# Prefetch for M2M
queryset.prefetch_related(
    Prefetch("speakers", queryset=User.objects.only("name"))
)

# Signal with veto
responses = signal.send_robust(sender, ...)
errors = [r[1] for r in responses if isinstance(r[1], SomeError)]
if errors:
    raise errors[0]
```

---

## Questions to Ask Interviewers

Questions that show senior-level thinking:

- "How do you handle multi-tenancy at the database level? Shared tables with filters, or separate schemas per tenant?"
- "What's your strategy for breaking API changes — URL versioning or header versioning?"
- "How do you test that your permission system is correctly scoped across tenant boundaries?"
- "What's the biggest performance challenge the system has had, and how did you approach it?"
- "How do plugins or extensions interact with your core system? What's the extension model?"

Avoid: "What's the tech stack?" (you should have researched this). "What are the benefits?" (too generic). "Do you have good work-life balance?" (save for offer stage).

---

## Resume Evidence

Working through this curriculum gives you concrete evidence for your resume:

- "Implemented multi-tenant data isolation using django-scopes, preventing cross-tenant data leakage at the ORM layer"
- "Reduced API list endpoint query count from O(N) to O(1) using select_related/prefetch_related optimization"
- "Designed token-scoped API authentication with per-endpoint permission granularity"
- "Implemented atomic submission state transitions with signal-based plugin veto points and guaranteed audit logging"

These are specific, verifiable, and demonstrate understanding of systems concerns (not just feature development).
