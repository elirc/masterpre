# Trace Tables

## UI to API trace: favourite a schedule session

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| browser sends request | `src/pretalx/api/views/submission.py:464-482` | session user + submission code | widget/browser | POST or DELETE | unauthenticated toggle |
| auth check | `src/pretalx/api/views/submission.py:465-469` | session/token auth | API | require `schedule.list_schedule` | wrong user scope |
| filtered lookup | `src/pretalx/api/views/submission.py:470-476` | submission queryset | submission query layer | code -> visible submission | favorite hidden submission |
| mutation | `src/pretalx/api/views/submission.py:478-481` | favourite relation | submission model | add/remove link | duplicate toggles |

## Persistence trace: schedule release

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| choose WIP | `src/pretalx/event/models/event.py:582-589` | event -> schedule | event model | resolve editable schedule | wrong schedule selected |
| validate version | `src/pretalx/schedule/domain/release.py:36-50` | string | schedule domain | reject invalid names | broken public path |
| publish/copy | `src/pretalx/schedule/domain/release.py:52-79` | schedule + slots | schedule domain | new WIP, old WIP becomes release | partial copy |

## Auth trace: reviewer API access

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| token loaded | `src/pretalx/api/auth.py:10-25` | token -> user/events | auth | preload scope | stale token |
| permission gate | `src/pretalx/api/permissions.py:29-47` | request/view/token | API permission | event and expand restrictions | speaker-name leak |
| object permission | `src/pretalx/api/permissions.py:61-72` | object | rules layer | final allow/deny | IDOR-style exposure |

## Error trace: null byte request rejected

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| request enters middleware | `src/pretalx/common/middleware/security.py:16-37` | path/query/post fields | middleware | detect bad input | false positives |
| exception raised | `src/pretalx/common/middleware/security.py:22,37` | `BadRequest` | middleware | stop request early | missing logs/observability |
| behavior pinned | `src/tests/common/middleware/test_security.py:34-80` | test cases | tests | assert 400-style rejection | regression if path changes |

