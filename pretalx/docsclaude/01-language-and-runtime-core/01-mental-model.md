# Python Mental Model

**Reference:** [Python Data Model — Objects, values and types](https://docs.python.org/3/reference/datamodel.html)

The single most valuable thing to internalize about Python's runtime is this: **everything is an object, and names are references to objects.** This sounds obvious until you start predicting what code actually does.

---

## Names, Objects, and Identity

In Python, a variable is not a container. It is a name bound to an object.

```python
# Illustrative — not from the repo
x = [1, 2, 3]
y = x        # y now refers to the same list object
y.append(4)
print(x)     # [1, 2, 3, 4]
```

`y = x` did not copy the list. Both names point to the same object. This is the source of a large class of bugs where you "modify a copy" and find the original changed.

```python
# Illustrative — not from the repo
x = [1, 2, 3]
y = x[:]     # y is a shallow copy
y.append(4)
print(x)     # [1, 2, 3] — original unchanged
```

**Identity vs equality:** `is` checks identity (same object in memory). `==` checks equality (same value). In CPython, small integers (-5 to 256) and short strings are interned, which is why `a is b` can be `True` for literals. Never rely on `is` for value comparison; use it only for `None`, `True`, `False`, and sentinel objects.

---

## Mutability and Immutability

Python objects are either mutable (their internal state can change) or immutable (they cannot be modified in place).

| Mutable | Immutable |
|---------|-----------|
| `list`, `dict`, `set` | `int`, `str`, `float`, `tuple`, `frozenset` |
| Most class instances | `None`, `True`, `False` |

Immutability is not about whether the name can be rebound — it is about whether the object at that address can be modified.

```python
# Illustrative — not from the repo
t = ([1], [2])  # tuple is immutable
t[0].append(3)  # but the LIST inside it is mutable
print(t)        # ([1, 3], [2]) — the tuple's identity didn't change, but its content did
```

In pretalx, this matters when you see methods that take `data=None` as a default:

```python
# from src/pretalx/common/models/mixins.py:40-50
def log_action(
    self,
    action,
    data=None,
    ...
):
```

The default is `None`, not `{}`. Using a mutable default argument (e.g., `data={}`) is a classic Python trap: the default object is shared across all calls and accumulates state. `data=None` avoids this by creating a new dict only when needed.

> **Senior aside:** *The mutable default argument trap (`def f(lst=[])`) creates a single list object at function definition time, shared across all calls. It is not recreated per call. This is a well-known gotcha; `data=None` followed by `if data is None: data = {}` is the standard avoidance pattern.*

---

## Scoping: LEGB

Python resolves names in this order: Local → Enclosing → Global → Built-in (LEGB).

```python
# Illustrative — not from the repo
x = "global"

def outer():
    x = "enclosing"
    def inner():
        print(x)  # "enclosing" — not "global"
    inner()
```

The `global` and `nonlocal` keywords reach up to higher scopes. Pretalx rarely uses them — their presence usually indicates a code smell worth examining.

**Module-level scope** is the global scope of a module. Any name defined at the top level of a `.py` file is accessible to code inside that file without qualification. This is why the banned-module-level-imports rule matters (covered in Module 01-03): a slow import at module level runs when the module is imported, not when the function is called.

---

## Closures

A closure is a function that captures variables from its enclosing scope. In Python, closures capture by reference, not by value.

```python
# Illustrative — not from the repo
def make_adders():
    funcs = []
    for i in range(3):
        funcs.append(lambda x: x + i)  # captures `i` by reference
    return funcs

adders = make_adders()
print(adders[0](10))  # 12, not 10 — i is 2 at call time, not 0
```

Pretalx uses closures in signal handlers and `transaction.on_commit`:

```python
# from src/pretalx/submission/domain/submission.py:163-168
def queue_initial_mails(submission, *, person):
    transaction.on_commit(
        lambda: task_send_initial_mails.apply_async(
            kwargs={"submission_id": submission.pk, "person_id": person.pk},
            countdown=60,
        )
    )
```

This lambda captures `submission` and `person` by reference. In a loop, each lambda captures the same name, which would be the loop's final value — but here it's fine because `submission` and `person` are function parameters (immutable in terms of rebinding within this scope).

> **Senior aside:** *The classic closure-in-loop bug (`for i in range(n): funcs.append(lambda: i)`) produces `n` functions all returning the final value of `i`. The fix is `lambda i=i: i` (default argument captures by value at definition time) or a factory function. This bug is rare in modern Python code because list comprehensions and explicit `partial` calls avoid the pattern.*

---

## How Python Passes Arguments

Python uses "pass by assignment": the function receives a reference to the same object the caller has. For mutable objects, this means the function can modify the object in place and the caller will see the change. For immutable objects, the function can't affect the caller's reference.

```python
# Illustrative — not from the repo
def add_item(lst, item):
    lst.append(item)   # modifies the caller's list

def replace_list(lst, new_list):
    lst = new_list     # rebinds the LOCAL name — caller unchanged
```

In Django views and forms, this is relevant when you see:

```python
# Illustrative — not from the repo
def form_valid(self, form):
    obj = form.save(commit=False)
    obj.event = self.request.event
    obj.save()
```

`form.save(commit=False)` returns the model instance. `obj.event = ...` mutates that object in place. The caller and the view share the same object until `obj.save()` persists it.

---

## `cached_property` and Object Lifecycle

Django uses `@cached_property` extensively, and pretalx extends this pattern. A `cached_property` computes on first access and stores the result on the instance's `__dict__`:

```python
# from src/pretalx/common/middleware/event.py:57-58 (illustrating the pattern)
# from src/pretalx/api/views/mixins.py:71-74
@cached_property
def event(self):
    return getattr(self.request, "event", None)
```

The stored value survives as long as the instance does. In Django views (one instance per request), this is safe. In tests or long-lived objects, stale cached properties cause subtle bugs. The `functools.cached_property` can be cleared by deleting the key from `__dict__`:

```python
# Illustrative — not from the repo
with suppress(AttributeError):
    del obj.event  # clears the cached value
```

You see this exact pattern in `schedule/domain/release.py:81-83` where the WIP schedule's cached event references are invalidated after a freeze.

---

## Equality and Hash Contracts

Python objects that define `__eq__` should also define `__hash__`, because sets and dict keys rely on both. The rules:
- Objects that compare equal must have the same hash.
- If `__eq__` is defined without `__hash__`, Python sets `__hash__` to `None` (making the object unhashable).
- Django models define `__eq__` based on the primary key, and `__hash__` similarly.

```python
# Illustrative — not from the repo
s1 = Submission.objects.get(pk=1)
s2 = Submission.objects.get(pk=1)
print(s1 == s2)       # True — same pk
print(s1 is s2)       # False — different Python objects
print(s1 in {s2})     # True — same hash, equal
```

This matters when you see code like `{submission}` (building a set of model instances) or `submission in my_set`. The comparison is pk-based, not field-value-based.

---

## Pitfall Checklist

- Mutating a list/dict received as a function argument modifies the caller's object. Copy if you need to modify safely.
- Using a mutable object as a function default argument (`def f(data={})`). Use `None` and create inside.
- Testing identity with `is` instead of equality with `==` for values (except `None`, `True`, `False`).
- Expecting a `tuple` to be deeply immutable when its elements are mutable objects.
- Closure capturing the loop variable by reference, not by value. Final value is used at call time.
- Assuming `cached_property` is invalidated when the underlying data changes. It is not; only deletion clears it.
- Shallow copies (`list[:]`, `list.copy()`) do not deep-copy nested mutable objects.
- Removing from a list while iterating it. The iteration skips elements.
- Assuming `str.format()` is safe with untrusted input. `"{}".format(obj)` calls `obj.__format__`, which can return arbitrary strings. Use `%s` with `%` or explicit `str(obj)` for untrusted data.
- Comparing `NaN` values: `float('nan') == float('nan')` is `False`. Use `math.isnan()`.
- Expecting `dict` insertion order in Python < 3.7. CPython 3.7+ guarantees insertion order; Python spec since 3.7.

---

## Drills

1. Open [src/pretalx/common/models/mixins.py:36-89](src/pretalx/common/models/mixins.py#L36-L89). Find every argument that defaults to `None` instead of a mutable default. Confirm each one checks `if data is None` before using it.

2. In the Django shell (`python -m pretalx shell`), create two `Submission` instances with the same pk from two separate queries. Confirm they are `==` but not `is`. Put them in a set and confirm the set has size 1.

3. Find a `@cached_property` in [src/pretalx/common/models/log.py](src/pretalx/common/models/log.py). Trace what happens if the underlying data changes after first access. Is there anywhere in the codebase that clears this cache?

4. Read [src/pretalx/submission/domain/submission.py:163-168](src/pretalx/submission/domain/submission.py#L163-L168). If `queue_initial_mails` is called in a loop for multiple submissions, does the lambda capture the right `submission` each time? Why or why not?

5. Run `python -c "x = 256; y = 256; print(x is y)"` and `python -c "x = 257; y = 257; print(x is y)"`. Explain the difference.
