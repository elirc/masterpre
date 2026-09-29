# Django Signals and the Pretalx Signal Architecture

**Reference:** [Django signals documentation](https://docs.djangoproject.com/en/6.0/topics/signals/)

Signals are Django's observer pattern implementation. Pretalx uses them extensively — both Django's built-in signals and custom ones — for plugin extensibility and for decoupling domain events from their side effects.

---

## What Signals Are and Are Not

A Django signal is a way for senders (code that emits an event) to notify receivers (code that responds to the event) without direct coupling. Receivers are registered at startup and called synchronously when the signal fires.

**They are not:**
- Async. Receivers run in the same thread and same DB transaction as the sender.
- Guaranteed delivery. If the process dies between signal emission and receiver execution, the receiver does not run again.
- Queue-based. They are not Celery tasks; they run immediately, blocking the request.

**They are:**
- Synchronous. Receivers block the sender.
- Transactional (by default). If a receiver raises, the caller's transaction may roll back (depending on `send_robust`).
- A plugin extension point. External plugins can register receivers without modifying pretalx's code.

---

## Signal Definitions in Pretalx

Pretalx defines custom signals in `signals.py` files per app. The submission app's signals:

```python
# src/pretalx/submission/signals.py (typical signal definition)
from django.dispatch import Signal

submission_state_change = Signal()
before_submission_state_change = Signal()
```

These are Python objects. They carry no state themselves — they are dispatch registries. When `submission_state_change.send(sender, ...)` is called, Django looks up all registered receivers and calls them with the provided arguments.

---

## `send` vs `send_robust`

```python
# from src/pretalx/submission/domain/submission.py:219-224
responses = before_submission_state_change.send_robust(
    submission.event,
    submission=submission,
    new_state=new_state,
    user=person,
)
exceptions = [r[1] for r in responses if isinstance(r[1], SubmissionError)]
if exceptions:
    raise exceptions[0]
```

`send_robust` catches exceptions from receivers and returns them as `(receiver, exception)` pairs instead of letting them propagate. This is the correct choice for extensibility: a misbehaving plugin receiver should not crash the entire state transition.

The pattern above then manually re-raises `SubmissionError` exceptions — because `before_submission_state_change` is specifically a veto signal, and `SubmissionError` is the agreed-upon veto mechanism. Other exception types (plugin bugs) are silently swallowed.

`send` (without `_robust`) propagates the first exception. Use it when you control all receivers and want failures to be loud.

> **Senior aside:** *`send_robust` is the correct default for signals that go to plugins. You do not control plugin code quality. The tradeoff is that you must check the return value for exceptions — a receiver raising an unexpected exception type will be silently ignored if you only check for `SubmissionError`. This is a real fragility: a plugin might raise `ValueError` intending to veto, but the veto is swallowed.*

---

## Signal Registration: `receivers.py`

Receivers are typically defined in `receivers.py` files per app and connected in the app's `AppConfig.ready()` method:

```python
# Typical app structure
class SubmissionConfig(AppConfig):
    name = "pretalx.submission"

    def ready(self):
        from pretalx.submission import receivers  # noqa: F401
```

Importing `receivers` causes its module-level `@receiver()` decorators to execute, registering the functions. This is why `AppConfig.ready()` must import the receivers module, not just define a reference to it.

---

## The `cfp_steps` Signal: Plugin Extension Points

The CfP flow uses a signal to allow plugins to add wizard steps:

```python
# from src/pretalx/cfp/flow/flow.py:51-55
for __, response in cfp_steps.send_robust(self.event):
    if isinstance(response, Exception):
        LOGGER.warning(str(response))
        continue
    steps.extend(step_class(event=event) for step_class in response)
```

A plugin that wants to add a step to the CfP wizard:
1. Connects a receiver to `cfp_steps`
2. Returns a list of step classes (not instances) from the receiver
3. The `CfPFlow` instantiates those classes and inserts them into the step list

This is the plugin extension pattern throughout pretalx. The core codebase defines signals at extension points; plugins register receivers. The core never imports from plugins directly.

---

## Django's Built-In Signals Pretalx Uses

**`post_save`:** Used sparingly. Pretalx prefers explicit domain function calls over implicit `post_save` side effects. When used, it's typically in `receivers.py` for cases like "after an event is saved, invalidate its cache."

**`post_delete`:** Similar use pattern.

**`pre_delete`:** Rarely used in pretalx; the `delete()` override in `FileCleanupMixin` handles file deletion.

The pretalx philosophy leans away from built-in model signals for business logic: they make control flow implicit and hard to trace. Explicit domain function calls are preferred. The custom signals (`submission_state_change`, `cfp_steps`) are used specifically as plugin extension points, which is their correct role.

---

## When NOT to Use Signals

Signals are the right tool when:
- You need an extension point for plugins.
- The coupling between sender and receiver genuinely does not belong in the sender's module.

Signals are the wrong tool when:
- You just want to run code after saving a model (use a domain function with explicit save).
- You want to maintain invariants (use a validator or model's `save()` override).
- You need guaranteed execution (use Celery with `on_commit`).
- The receiver is in the same module as the sender (just call the function directly).

A codebase with signals everywhere is hard to debug because control flow is implicit. `grep` for calls to a signal to find all receivers, and `grep` for receivers connected to a signal to understand what it triggers.

---

## The `activitylog_display` Signal: Data-Driven UI

```python
# from src/pretalx/common/models/log.py:63-72
@cached_property
def display(self) -> str:
    for _receiver, response in activitylog_display.send(
        self.event, activitylog=self
    ):
        if response:
            return response
    logger.warning('Unknown log action "%s".', self.action_type)
    return self.action_type
```

`activitylog_display` is a signal used to turn a log `action_type` string (like `"pretalx.submission.accept"`) into a human-readable string. Each app's receivers handle their own action types. The first non-None response wins.

This pattern allows plugins to define their own log action types and provide their own display strings, without the core needing to know about them.

---

## Pitfall Checklist

- Connecting a receiver inside a model's `__init__`. The `__init__` runs once per instance; receivers would be registered multiple times.
- Forgetting to import `receivers.py` in `AppConfig.ready()`. Receivers defined with `@receiver()` are not connected unless the module is imported.
- Using `send` (non-robust) for signals that go to plugins. Plugin exceptions will propagate and break the request.
- Ignoring `send_robust` return values. Exceptions are returned as data; they do not propagate automatically.
- Connecting a receiver to a built-in signal (like `post_save`) without filtering by sender. Your receiver runs on every model save, not just the one you intended.
- Running expensive operations in a receiver that fires synchronously during a request. The receiver blocks the request.
- Using signals to maintain DB consistency. If the receiver fails, the data is inconsistent. Use `transaction.atomic()` and domain functions.
- Registering the same receiver function twice (e.g., by importing `receivers.py` twice). Django will call the receiver twice.
- Not checking for `isinstance(response, Exception)` in `send_robust` loops. A misbehaving receiver can return an exception as a "success" value.
- Writing receivers that have side effects on the sender's transaction and expecting them to commit if the signal fires before the outer `transaction.atomic()` commits.

---

## Drills

1. Find where `submission_state_change` is connected to receivers in `src/pretalx/`. Use `grep -r "submission_state_change" src/pretalx --include="*.py"`. For each receiver, describe: when is it called, what does it do?

2. Add a print to `before_submission_state_change`'s `send_robust` call and accept a submission via the UI. Verify the print fires. Then raise a `SubmissionError` in a test receiver and confirm the state transition is blocked.

3. Read the `activitylog_display` signal usage in `src/pretalx/common/models/log.py:63-72`. Find one app that defines receivers for it. How does the receiver know which `action_type` values to handle?

4. Trace the `cfp_steps` signal: read `src/pretalx/cfp/flow/flow.py:51-55`. What happens if a plugin receiver returns a non-list response? What if it returns an exception?

5. Find a `post_save` signal receiver in `src/pretalx/`. Does it filter by sender model? If not, what models trigger it unintentionally?
