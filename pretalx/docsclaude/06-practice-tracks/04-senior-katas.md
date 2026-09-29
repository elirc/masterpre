# Senior Katas

These are design and judgment exercises. They don't have single right answers. The goal is to develop the reasoning process — how to evaluate tradeoffs, identify risks, and communicate decisions.

For each kata: write your answer, then find someone to discuss it with. The discussion reveals assumptions you made that might be wrong.

---

## Kata 1: The Race Condition

**Scenario:** `set_submission_state` does not use `select_for_update()`. Two organizers both try to accept the same submission simultaneously.

**Question:**
1. What is the exact sequence of events that produces a bug?
2. What is the worst-case observable outcome for organizers and speakers?
3. Would adding `select_for_update()` fix it completely? What would it trade off?
4. Propose an alternative fix using optimistic locking (version field). What does it look like in code? What does it trade off?
5. In pretalx's actual usage patterns (small conferences, infrequent state changes), is this worth fixing? Make a case either way.

---

## Kata 2: The God Object Problem

**Scenario:** The `Event` model is very large. It has settings, CFP configuration, submission types, rooms, schedules, speakers, and more — all reachable through `event.X`.

**Question:**
1. Is this a problem? What are the observable costs of a large model?
2. If you were asked to split `Event` into smaller objects, what would the natural split be? Draw the new object graph.
3. What would break during the migration? List the specific things (views, serializers, templates, ORM queries) that reference `event.X` that would need to change.
4. Is there a way to get the benefits of splitting (clearer responsibilities, smaller objects) without the migration cost? What would that look like?
5. Under what circumstances would you recommend doing this refactor, and under what circumstances would you not?

---

## Kata 3: Plugin Compatibility

**Scenario:** Pretalx has an active plugin ecosystem. You're adding a new field to `Submission`. Some plugins may serialize `Submission` objects directly, bypassing the serializer.

**Question:**
1. What are the ways a plugin could break when you add a new field?
2. What are the ways a plugin could break when you remove or rename an existing field?
3. How does pretalx's API versioning (serializer-level versioning) protect plugins? Where does it not protect them?
4. Propose a compatibility policy: what changes are "safe" (plugins won't break), what changes are "breaking" (require a plugin update), and what changes are "dangerous" (might break plugins silently)?
5. Where would you document this policy so plugin authors can find it?

---

## Kata 4: Testing at Scale

**Scenario:** The test suite currently runs in ~2 minutes. As pretalx grows, it's projected to take 10+ minutes. Some tests are slow because they create many objects; others are slow because they make many real HTTP requests.

**Question:**
1. What is the fastest test (the cheapest kind to add)? What is the slowest?
2. How would you decide which tests to run in CI on every commit vs. which to run nightly?
3. If you had to reduce suite time by 50% without deleting tests, what would you try first?
4. Some pretalx tests use `@pytest.mark.django_db(transaction=True)`. Why does this exist, and what does it trade off vs. rollback-based isolation?
5. Pretalx has `100%` coverage as a target. Is this achievable for a growing project? Should you maintain it? Argue the other side.

---

## Kata 5: The Email Problem

**Scenario:** Pretalx sends emails via Celery tasks. If an email fails (SMTP error), the task retries. But if the same email is sent twice (e.g., the task succeeds but the acknowledgment to Redis fails), a speaker gets two acceptance emails.

**Question:**
1. Is this problem possible with the current architecture? Trace the exact failure mode.
2. What does "at-least-once delivery" mean and why is it a property of all message queues?
3. How would you make email sending idempotent? (Idempotent = safe to call multiple times with the same effect.)
4. The alternative is "at-most-once delivery" — never retry, accept that some emails won't be sent. When is this preferable?
5. What is the right choice for pretalx's use case (conference acceptance emails)? Why?

---

## Kata 6: Scaling Multi-Tenancy

**Scenario:** Pretalx currently serves all events from one database. A very popular conference attracts 50,000 submissions. The database becomes a bottleneck.

**Question:**
1. What are the first things to try before sharding or moving to a different database? (Indexes, connection pooling, query optimization, caching — be specific about what would actually help here.)
2. If you needed to shard by event (each event on a separate database), what in the pretalx architecture would make this hard? What would make it easier?
3. The `django-scopes` library filters querysets by event. Does this make sharding easier or harder?
4. What does a read replica help with in this scenario? What doesn't it help with?
5. If one event generates 10% of all traffic, what architecture change would have the most impact?

---

## Kata 7: Deprecating an API Field

**Scenario:** The API exposes a `submission.duration_in_minutes` field. You want to rename it to `duration` (to be consistent with other fields). Some clients use this field.

**Question:**
1. What is the minimum change needed to rename the field without breaking existing clients?
2. How does pretalx's serializer-level versioning help here? What would the implementation look like?
3. How long should you maintain the old field name? Who decides when to remove it?
4. How do you communicate the deprecation to API consumers? (HTTP headers? Documentation? A deprecation email list?)
5. What does the removal look like in the codebase — is it a one-line change or does it affect many files?

---

## Kata 8: The Monitoring Blind Spot

**Scenario:** Pretalx is deployed for a major conference. Three hours before submissions close, the CfP form starts returning 500 errors. Nobody knows how long it's been failing.

**Question:**
1. What monitoring would have caught this earlier?
2. What is the minimum monitoring setup that would give you confidence in a production deployment?
3. Pretalx uses Celery for email sending. How would you know if email delivery is failing silently?
4. The `ActivityLog` records all orga actions. Could you use it as a monitoring signal? (E.g., alert if no submissions have been accepted in 24 hours during an active review phase.)
5. Propose three specific alerting rules that would be most valuable for pretalx operations.

---

## Kata 9: Code Review Judgment

**Scenario:** A PR adds a new API endpoint for submitting feedback on talks. Read this code:

```python
class FeedbackViewSet(PretalxViewSetMixin, CreateModelMixin, ViewSet):
    endpoint = "feedback"
    serializer_class = FeedbackSerializer
    permission_classes = [ApiPermission]

    def get_queryset(self):
        return Feedback.objects.filter(talk__event=self.request.event)

    def perform_create(self, serializer):
        serializer.save(
            talk=serializer.validated_data["talk"],
            person=self.request.user,
        )
        # Log the creation
        serializer.instance.log_action(".create", person=self.request.user)
```

**Question:**
1. What concerns do you have about this code? List them in priority order.
2. Is `get_queryset` using the right manager? Should it be `Feedback.objects` or something else?
3. The PR description says "feedback is anonymous." Does the code implement this? What would anonymous feedback look like?
4. Is the audit log call correct? Compare to `PretalxViewSetMixin.perform_create` — what's different?
5. Write the code review comment you would leave on the `perform_create` method.

---

## Kata 10: The Architecture Decision Record

**Scenario:** You need to decide whether to use PostgreSQL's LISTEN/NOTIFY for real-time updates (e.g., "new submission received" toast notifications in the orga UI) or to use polling (client requests new data every 30 seconds).

**Question:**
1. What are the technical tradeoffs of each approach for pretalx's deployment model (Django + gunicorn sync workers)?
2. LISTEN/NOTIFY requires a persistent database connection per client. What does this mean for connection pool sizing?
3. The polling approach is simpler but causes unnecessary load. How much load does one request per 30 seconds per organizer actually add? Is it meaningful?
4. WebSockets would enable real-time updates without LISTEN/NOTIFY. What would need to change in the deployment model to support WebSockets?
5. Write a 1-paragraph Architecture Decision Record (ADR) that states the decision, the chosen option, and the key reasons.
