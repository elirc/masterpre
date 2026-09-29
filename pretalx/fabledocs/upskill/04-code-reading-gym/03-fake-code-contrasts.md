# Fake-Code Contrasts

Nine bad-vs-better pairs. All snippets are **illustrative fake code: not from this repo** (every one is labeled). Each pair maps to a real pretalx pattern so you can check the "better" against production reality. Read the bad version first and articulate the smell *before* reading on.

---

## Contrast 1: Tenant filtering by discipline vs. by construction

```python
# Illustrative fake code: not from this repo — BAD
def orga_submission_list(request, event_slug):
    event = Event.objects.get(slug=event_slug)
    return render(request, "list.html", {
        "submissions": Submission.objects.filter(event=event),  # remembered here…
        "reviews": Review.objects.all(),  # …forgotten here: cross-tenant leak
    })
```

Better: don't repeat the filter — make it impossible to forget. Middleware activates a scope; managers refuse unscoped queries. Real: [middleware L134-L138](../../../src/pretalx/common/middleware/event.py#L134-L138), [ScopedManager](../../../src/pretalx/submission/models/submission.py#L209-L210). The `Review.objects.all()` above *raises* under scopes instead of leaking.

## Contrast 2: State change as field assignment vs. as an operation

```python
# Illustrative fake code: not from this repo — BAD
def accept_view(request, code):
    s = get_object_or_404(Submission, code=code)
    s.state = "accepted"
    s.save()
    send_mail("Accepted!", ..., [s.speakers.first().user.email])  # in-request SMTP!
    return redirect("list")
```

Smells: no permission check, no slot reconciliation, no audit, mail synchronous and to *one* speaker, no veto point, `save()` rewrites every column. Better: one domain function owns the transition and its side effects; view translates HTTP. Real: [set_submission_state](../../../src/pretalx/submission/domain/submission.py#L193-L261) + [the thin view](../../../src/pretalx/orga/views/submission.py#L209-L214).

## Contrast 3: Enqueue inside the transaction

```python
# Illustrative fake code: not from this repo — BAD
with transaction.atomic():
    mail = QueuedMail.objects.create(...)
    task_send.delay(mail.pk)   # worker may run before commit → DoesNotExist
```

Better: claim state in the transaction, dispatch after — or `transaction.on_commit`. Real, both variants with rationale comments: [send.py L68-L90](../../../src/pretalx/mail/domain/send.py#L68-L90), [queue_initial_mails](../../../src/pretalx/submission/domain/submission.py#L159-L168).

## Contrast 4: Retry everything vs. classified retries

```python
# Illustrative fake code: not from this repo — BAD
@app.task(bind=True, max_retries=None)
def send(self, pk):
    try:
        deliver(pk)
    except Exception:
        self.retry(countdown=5)   # retries auth failures & bugs forever, 5s hammer
```

Smells: unbounded budget, constant interval, retrying deterministic failures, no terminal visibility. Better: enumerate retryable codes, exponential backoff, budget, terminal failure lands in a user-visible state. Real: [retryable_smtp + task_send_draft](../../../src/pretalx/mail/tasks.py#L21-L86).

## Contrast 5: The N+1 template

```python
# Illustrative fake code: not from this repo — BAD (view + template)
submissions = event.submissions.all()
# template: {% for s in submissions %} {{ s.track.name }} — {% for sp in s.speakers.all %}{{ sp.name }}{% endfor %} {% endfor %}
```

Two queries per row. Better: the queryset *anticipates the template*: `select_related` for to-one, purpose-built `Prefetch` for ordered M2M. Real: [orga list queryset](../../../src/pretalx/orga/views/submission.py#L165-L178), [with_sorted_speakers](../../../src/pretalx/submission/models/submission.py#L46-L52) — and note `sorted_speakers` checking the prefetch cache before ordering ([L519-L523](../../../src/pretalx/submission/models/submission.py#L519-L523)) so it never *re-queries what's already loaded*.

## Contrast 6: Permission checks in the template

```django
# Illustrative fake code: not from this repo — BAD
{% if user.is_staff or user in submission.event.organiser_users %}
  <a href="{{ submission.orga_urls.accept }}">Accept</a>
{% endif %}
```

Smells: authz duplicated per template, drifts from the view's actual check, `is_staff` is not event-scoped. Better: one predicate source consumed everywhere (`rules_permissions` + `has_perm` in views/templates/API). Real: [Meta table](../../../src/pretalx/submission/models/submission.py#L218-L258). The button and the endpoint can never disagree.

## Contrast 7: Swallowed errors vs. contracted errors

```python
# Illustrative fake code: not from this repo — BAD
for _receiver, response in my_signal.send_robust(event, obj=obj):
    pass  # errors silently ignored — vetoes impossible, bugs invisible
```

Better: `send_robust` + *inspect responses*: veto exceptions re-raised by contract type, others logged. Real: [set_submission_state L219-L225](../../../src/pretalx/submission/domain/submission.py#L219-L225) vs. the logged-and-skipped variant in [CfPFlow L51-L55](../../../src/pretalx/cfp/flow/flow.py#L51-L55) — two *different, correct* policies for two boundary types. The lesson isn't "always re-raise"; it's "decide per boundary and make it visible."

## Contrast 8: Cloning a model instance naively

```python
# Illustrative fake code: not from this repo — BAD
new_mail = QueuedMail.objects.get(pk=old.pk)
new_mail.pk = None
new_mail.save()          # M2Ms silently lost; stale sent/error fields copied
```

Better: deepcopy, reset pk *and* `_state.adding`, explicitly reset lifecycle fields, explicitly copy M2Ms after save. Real: [copy_to_draft](../../../src/pretalx/mail/domain/queue.py#L117-L133) — count the field resets; each one is a bug the naive version ships.

## Contrast 9: Coupling API shape to model shape

```python
# Illustrative fake code: not from this repo — BAD
class SubmissionSerializer(serializers.ModelSerializer):
    class Meta:
        model = Submission
        fields = "__all__"   # internal_notes, review_code, anonymised… all public
```

`fields="__all__"` makes every future model field public by default — new column = silent API change = possible leak (this model holds `internal_notes` and `review_code`!). Better: explicit field lists per audience, three serializer families, legacy frozen separately. Real: [api/serializers/submission.py](../../../src/pretalx/api/serializers/submission.py), [legacy.py](../../../src/pretalx/api/serializers/legacy.py). Rule: the serializer is a **contract**; contracts are written, not inherited.

---

Self-grading across all nine — Basic: you named the primary smell before reading the answer (7/9+). Solid: you can cite the real-code anchor from memory for five. Strong: for any pair, you can construct the *failure scenario* as a one-sentence incident report ("new `password_hint` column shipped straight to the public API because fields='__all__'…"). That sentence format is exactly how to flag issues in a code-review interview ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md)).
