# Fake Code Contrasts

## Coupling UI shape to DB shape

```py
# Illustrative fake code: not from this repo.
return JsonResponse(model_to_dict(submission))
```

Better shape:
Use serializers or dedicated JSON shaping, as the API layer does in `src/pretalx/api/views/submission.py:171-482`.

## Missing permission filters

```py
# Illustrative fake code: not from this repo.
submission = Submission.objects.get(code=code)
```

Better shape:
Filter through visibility-aware query helpers or permission-scoped querysets first, as in `src/pretalx/api/views/submission.py:470-476`.

## N+1 query trap

```py
# Illustrative fake code: not from this repo.
for submission in submissions:
    print(submission.speakers.all())
```

Better shape:
Use annotations/prefetch patterns like the review dashboard uses (`src/pretalx/orga/views/review.py:108-134`) and keep N+1 tests in mind (`doc/developer/architecture/testing.rst:231-248`).

## Side effects in unreliable places

```py
# Illustrative fake code: not from this repo.
db_row.save()
send_mail(...)
return HttpResponse("ok")
```

Better shape:
Separate compose/send and use async or explicit failure handling, as in `src/pretalx/mail/domain/compose.py:4-50` and `src/pretalx/mail/tasks.py:21-220`.

## Swallowing errors

```py
# Illustrative fake code: not from this repo.
try:
    task()
except Exception:
    pass
```

Better shape:
Classify retryable failures and surface the rest (`src/pretalx/mail/tasks.py:21-55`).

## Overusing `any` or unsafe dynamic assumptions in JS

```js
// Illustrative fake code: not from this repo.
const lang = window.data.whatever
```

Better shape:
Read explicit boot data from the DOM contract as the schedule editor does (`src/pretalx/frontend/schedule-editor/src/main.js:11-14`).

## Changing public contracts casually

```py
# Illustrative fake code: not from this repo.
router.register("talks", SubmissionViewSet)
```

Better shape:
Use redirects or compatibility shims when retiring public names (`src/pretalx/api/urls.py:26-37`).

