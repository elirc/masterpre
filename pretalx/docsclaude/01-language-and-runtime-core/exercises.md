# Module 01 Exercises

Self-graded. Do not look up the answer before attempting. Run the code, predict first, then verify. The discomfort of a wrong prediction is the learning.

**Grading scale:** 0 = couldn't attempt; 1 = wrong with details off; 2 = correct but couldn't explain; 3 = correct with clear explanation.

---

## Exercise 1: Mutable Default Argument

**Predict before running:**

```python
def append_to(element, to=[]):
    to.append(element)
    return to

print(append_to(1))
print(append_to(2))
print(append_to(3, []))
print(append_to(4))
```

What does each `print` output?

**Self-grading rubric:**
- Score 3: Correctly predicts `[1]`, `[1, 2]`, `[3]`, `[1, 2, 4]` and explains the shared default list.
- Score 2: Correct outputs but says "the default is weird" without explaining why.
- Score 1: Wrong prediction, understands after seeing the output.
- Score 0: Couldn't reason about it even after seeing the output.

**Connection to pretalx:** Find where [src/pretalx/common/models/mixins.py:40](src/pretalx/common/models/mixins.py#L40) uses `data=None` instead of `data={}`. This is why.

---

## Exercise 2: Closure in a Loop

**Predict before running:**

```python
funcs = []
for i in range(5):
    funcs.append(lambda: i * 2)

results = [f() for f in funcs]
print(results)
```

What is `results`?

**Self-grading rubric:**
- Score 3: `[8, 8, 8, 8, 8]` — and explains that all closures capture the same `i`, which is 4 at the end of the loop.
- Score 2: Correct answer but said "closures share state" without explaining when `i` is evaluated.
- Score 1: Said `[0, 2, 4, 6, 8]` (intuitive but wrong).

**Fix:** Rewrite using `lambda i=i: i * 2`. Verify it produces `[0, 2, 4, 6, 8]`.

---

## Exercise 3: `cached_property` Lifecycle

**Predict before running:**

```python
from functools import cached_property

class Box:
    def __init__(self, val):
        self._val = val

    @cached_property
    def value(self):
        print(f"computing for {self._val}")
        return self._val * 2

b = Box(5)
print(b.value)
b._val = 99
print(b.value)
del b.value
print(b.value)
```

What is the output?

**Self-grading rubric:**
- Score 3: `computing for 5 / 10 / 10 / computing for 99 / 198` — and explains that the second access returns the cached value, `del` clears the cache, and the third access recomputes with the new `_val`.
- Score 2: Gets the sequence right but unclear about when `del b.value` is valid.
- Score 1: Expected all three to print `computing for ...`.

**Connection to pretalx:** Read [src/pretalx/schedule/domain/release.py:80-83](src/pretalx/schedule/domain/release.py#L80-L83) to see this exact pattern used to invalidate stale schedule references.

---

## Exercise 4: Enum `nonmember`

**Predict before running:**

```python
from enum import Enum, nonmember

class Color(Enum):
    RED = "red"
    GREEN = "green"
    BLUE = "blue"
    
    warm_colors = nonmember(("red",))

print(list(Color))
print(Color.warm_colors)
print("red" in Color.warm_colors)
try:
    Color("warm_colors")
except ValueError as e:
    print(f"ValueError: {e}")
```

**Self-grading rubric:**
- Score 3: `[<Color.RED: 'red'>, <Color.GREEN: 'green'>, <Color.BLUE: 'blue'>]`, `('red',)`, `True`, `ValueError: 'warm_colors' is not a valid Color` — and explains `nonmember` excludes from membership.
- Score 2: Gets the non-membership right but confused about `Color("warm_colors")`.
- Score 1: Expected `warm_colors` to appear in `list(Color)`.

---

## Exercise 5: `transaction.on_commit` Timing

**Conceptual — no code to run.**

Given this code:

```python
def process(obj):
    with transaction.atomic():
        obj.state = "processed"
        obj.save()
        task_notify.apply_async(kwargs={"pk": obj.pk})  # BAD
```

And this code:

```python
def process(obj):
    with transaction.atomic():
        obj.state = "processed"
        obj.save()
        transaction.on_commit(
            lambda: task_notify.apply_async(kwargs={"pk": obj.pk})
        )
```

A Celery worker picks up `task_notify` immediately after `apply_async` returns. In the first version, what can go wrong? In the second version, when does `task_notify` actually get enqueued?

**Self-grading rubric:**
- Score 3: First version: worker runs before `COMMIT`, reads stale or missing data from DB (or gets `DoesNotExist`). Second version: enqueue happens only after the `atomic()` block commits, so the worker always sees committed data.
- Score 2: Understands the timing issue but says "the data might not be there" without explaining why.
- Score 1: Doesn't know what `on_commit` does.

---

## Exercise 6: The GIL and I/O

**Conceptual.**

Two Python threads both call `Submission.objects.filter(event=event)` simultaneously. Does this cause a race condition? Does Python's GIL protect against it?

Then: If a function does 100ms of CPU work (parsing a large XML file), does running it in two threads cut the wall time to 50ms?

**Self-grading rubric:**
- Score 3: No race condition from Django's DB query — each thread gets its own DB connection and the DB handles concurrent reads safely. The GIL does not protect against DB-level races (e.g., `select_for_update` is still needed). CPU work in two threads does NOT halve wall time; the GIL allows only one thread to execute bytecode at a time, so two CPU-bound threads effectively run sequentially.
- Score 2: Correct on the GIL preventing CPU parallelism but unclear on DB connection model.
- Score 1: Thinks the GIL prevents all race conditions.

---

## Exercise 7: Module-Level Import Cost

**Measure before predicting.**

In the project root, run:

```bash
time python -c "import pretalx"
time python -c "from pretalx.mail.domain import smtp"
time python -c "import markdown"
```

Note the wall times. Then:

1. Which is fastest? Why?
2. What happens to the wall time if `markdown` is imported at the module level of `src/pretalx/mail/tasks.py`?
3. Find where `markdown` is actually imported in the codebase. What is the import pattern?

**Self-grading rubric:**
- Score 3: `import pretalx` is fast (only imports the thin `__init__.py`). `from pretalx.mail.domain import smtp` triggers the whole chain. `import markdown` is slow (C extensions, parser tables). If `markdown` were at module level in `tasks.py`, it would run at startup/autodiscovery, adding its cost to every process startup. In the actual code, markdown is imported inside the function that uses it (`# noqa: PLC0415 -- leaf`).
- Score 2: Understands the slowness but doesn't connect to startup cost.
- Score 1: Wasn't sure how to measure or interpret the timing.

---

## Exercise 8: `*` Keyword-Only Arguments

**Predict before running:**

```python
def configure(*, host, port=80, secure=False):
    return f"{host}:{port} secure={secure}"

print(configure("example.com"))
print(configure(host="example.com"))
print(configure(host="example.com", secure=True))
```

What is the output of each `print`?

**Self-grading rubric:**
- Score 3: First line raises `TypeError: configure() takes 0 positional arguments but 1 was given`. Second and third lines output correctly. Explains that `*` in the signature makes all subsequent arguments keyword-only.
- Score 2: Correct on the TypeError but can't explain the mechanism.
- Score 1: Expected all three to work.

**Connection to pretalx:** All domain functions use this pattern. Read `create_submission`, `set_submission_state`, `add_speaker` in [src/pretalx/submission/domain/submission.py](src/pretalx/submission/domain/submission.py).

---

## AI-Coaching Prompt Template

If you want a deeper session on any of these concepts, use this prompt with an AI assistant. Do not ask it to show you the answer — ask it to quiz you:

> "I am studying Python's [topic, e.g., 'closure capture semantics']. Instead of explaining it to me, ask me 3 questions that test my understanding, one at a time. After each answer, tell me what I got right and what I missed. Do not give me the answer before I attempt one."

The AI should test, not teach. The struggle is the point.
