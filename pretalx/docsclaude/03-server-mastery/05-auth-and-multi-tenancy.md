# Auth and Multi-Tenancy

**Reference:** [django-scopes](https://github.com/raphaelm/django-scopes), [rules library](https://github.com/dfunckt/django-rules), [DRF authentication](https://www.django-rest-framework.org/api-guide/authentication/)

Pretalx hosts multiple conferences (events) for multiple organizers on one installation. The core security challenge: user A's token must never return user B's event data. Every layer of the stack participates in preventing this.

---

## Authentication: Two Separate Systems

Pretalx has two authentication systems that coexist:

**Session-based auth** — for the browser interface (orga dashboard, CfP). Django's standard session middleware reads a session cookie, looks up `request.user`. Every orga view checks `request.user.has_perm(...)` against the rules system.

**Token-based auth** — for the REST API. `UserTokenAuthentication` reads an `Authorization: Token <key>` header, looks up the token in `UserApiToken`, and sets both `request.user` and `request.auth` (the token object). The permission system then checks the token's scope in addition to the user's object-level permissions.

These systems are independent. A browser session does not produce an API token. An API token does not create a session.

```python
# from src/pretalx/api/auth.py:10-25
class UserTokenAuthentication(TokenAuthentication):
    model = UserApiToken

    def authenticate_credentials(self, key):
        model = self.get_model()
        try:
            token = (
                model.objects.active()
                .select_related("user")
                .prefetch_related("events")
                .get(token=key)
            )
        except model.DoesNotExist:
            raise exceptions.AuthenticationFailed("Invalid token.") from None
        return token.user, token
```

`model.objects.active()` filters tokens that are not expired:

```python
# from src/pretalx/person/models/auth_token.py:59-63
class UserApiTokenManager(models.Manager):
    def active(self):
        return self.get_queryset().filter(
            Q(expires__isnull=True) | Q(expires__gt=now())
        )
```

A token with a past `expires` value simply doesn't exist from the authentication system's perspective — `get(token=key)` raises `DoesNotExist`, authentication fails with 401.

---

## The `UserApiToken` Model: Scoped Permissions

```python
# from src/pretalx/person/models/auth_token.py:66-98
class UserApiToken(PretalxModel):
    token = models.CharField(default=generate_api_token, max_length=64, unique=True)
    user = models.ForeignKey(to="person.User", ...)
    events = models.ManyToManyField(to="event.Event", ...)
    expires = DateTimeField(null=True, blank=True)
    endpoints = models.JSONField(default=dict, blank=True)

    def has_endpoint_permission(self, endpoint, method):
        if method == "partial_update":
            method = "update"
        elif method not in dict(PERMISSION_CHOICES):
            method = "actions"
        return method in self.endpoints.get(endpoint, [])
```

Tokens have two dimensions of scope:
1. **Event scope** — `token.events` is a ManyToMany. A token created for event "pyconde-2025" cannot be used to read event "djangocon-2025" data.
2. **Endpoint scope** — `token.endpoints` is a JSON dict mapping endpoint names to allowed methods: `{"submissions": ["list", "retrieve"], "speakers": ["list"]}`. A read-only token cannot POST.

This is defense in depth: even if a user has orga-level permissions on an event, their token must also be explicitly granted access to that event and those endpoints.

---

## Multi-Tenancy: `django-scopes`

The most critical security guarantee in pretalx is that ORM queries are automatically filtered to the current event. This is provided by `django-scopes`.

**How it works:**

1. Models with a `ScopedManager` have their default queryset filtered by the current scope.
2. The scope is set as a thread-local context variable.
3. `EventPermissionMiddleware` sets the scope for every request.

```python
# from src/pretalx/common/middleware/event.py:134-138
if event:
    with scope(event=event):
        response = self.get_response(request)
else:
    response = self.get_response(request)
```

Every view handler, ORM call, and template render that happens inside `self.get_response(request)` runs inside the `scope(event=event)` context. Any queryset that uses the scoped manager is automatically appended with `.filter(event=event)`.

**The scope context manager** is from `django-scopes`. It stores the event in a `ContextVar`. Each request's scope is independent — concurrent requests for different events don't interfere.

**Opting out:** Code that must query across events (the admin, the middleware itself loading the event) uses `scopes_disabled()`:

```python
# from src/pretalx/common/middleware/event.py:64
with scopes_disabled():
    request.event = get_object_or_404(queryset, slug__iexact=event_slug)
```

The scope can't be active when loading the event because the event doesn't exist in scope yet. `scopes_disabled()` is an explicit, visible opt-out — easy to audit for misuse.

---

## Cross-Tenant Attack Trace

Suppose a malicious user has a valid API token for event "evil-conf" and tries to read submissions from "victim-conf". Here is where each defense stops them.

**Attack:** `GET /api/events/victim-conf/submissions/` with `Authorization: Token <evil-conf-token>`

**Layer 1 — Event loading (middleware):**

```python
# from src/pretalx/common/middleware/event.py:62-92
with scopes_disabled():
    request.event = get_object_or_404(queryset, slug__iexact="victim-conf")
```

`request.event` is set to the victim-conf event object. The middleware succeeds here — it just resolves the slug.

**Layer 2 — Scope activation (middleware):**

```python
with scope(event=victim-conf):
    response = self.get_response(request)
```

All ORM queries inside the view now auto-filter to `victim-conf`. The attacker's scope is victim-conf for this request.

**Layer 3 — Token event check (ApiPermission):**

```python
# from src/pretalx/api/permissions.py:39
if event not in request.auth.events.all():
    return False
```

`request.auth.events.all()` returns the events the token is authorized for. The evil-conf token has `events = [evil-conf]`. `victim-conf not in [evil-conf]` → returns `False` → DRF raises `PermissionDenied` → 403 response.

The attack is stopped here. Even if somehow layers 1 and 2 were bypassed, layer 4 (object-level permission via `rules`) would also block it — the attacker's user account would not have `orga_access` to victim-conf.

---

## The `rules` Permission System

Pretalx uses the `rules` library for object-level permissions. Instead of Django's built-in model-level permissions (which only distinguish "can add this model type"), `rules` predicates can inspect the specific object and user relationship.

**Predicates** are functions decorated with `@rules.predicate`:

```python
# from src/pretalx/submission/rules.py:37-44
@rules.predicate
def orga_can_change_submissions(user, obj):
    event = getattr(obj, "event", None)
    if not user or user.is_anonymous or not obj or not event:
        return False
    if user.is_administrator:
        return True
    return "can_change_submissions" in user.get_permissions_for_event(event)
```

**Combining predicates** with `|` and `&`:

```python
# from src/pretalx/submission/rules.py:47-50
orga_can_view_submissions = orga_can_change_submissions | is_reviewer
orga_or_reviewer_can_change_submission = orga_can_change_submissions | (
    is_reviewer & reviewer_can_change_submissions
)
```

`|` means either predicate can grant access. `&` requires both. These compose into arbitrarily complex access policies without nested if-trees.

**Registering a rule:** Models register which rule governs which action in their `Meta` or via `rules.add_perm(...)`. The model inherits `RulesModelMixin` (via `PretalxModel`), which provides `Model.get_perm("view")`, `Model.get_perm("update")`, etc. — these return the dotted rule name.

**Checking permissions:**

```python
request.user.has_perm("submission.orga_list_submissions", event)
# or via model shorthand:
request.user.has_perm(Submission.get_perm("list"), event)
```

`has_perm` is patched by the `rules` library to call the registered predicate with `(user, obj)`.

---

## `get_permissions_for_event`: The Team Permission Cache

```python
# from src/pretalx/event/rules.py:12-17
def check_team_permission(user, event, permission):
    return user.is_administrator or permission in user.get_permissions_for_event(event)
```

`user.get_permissions_for_event(event)` returns the set of permissions the user has for that event via their team memberships. It is `@cached_property`-equivalent (memoized per request) — the first call hits the DB, subsequent calls return the cached set.

The permission strings are team flags: `"can_change_submissions"`, `"can_change_event_settings"`, `"can_change_teams"`, `"is_reviewer"`. A team member has exactly the permissions their team grants.

---

## The Reviewer Blind Spot

A reviewer's permissions are deliberately restricted during blind review phases:

```python
# from src/pretalx/person/rules.py:27-28
@rules.predicate
def is_only_reviewer(user, obj):
    return user.get_permissions_for_event(obj.event) == {"is_reviewer"}
```

This predicate is true only for users whose only permission is reviewer access — no organizer flags. The API permission layer uses this:

```python
# from src/pretalx/api/permissions.py:45-48
if is_only_reviewer(request.user, event) and not can_view_speaker_names(
    request.user, event
):
    return False
```

Reviewers who cannot see speaker names are blocked from the entire API for that event. This is deliberately blunt: it prevents `?expand=speakers` from leaking anonymized speaker data. A more surgical implementation would strip speaker fields from the response, but the blunt version is simpler and safe.

---

## IDOR Prevention Summary

IDOR (Insecure Direct Object Reference) is accessing an object by its ID without checking authorization. Pretalx prevents this at multiple layers:

| Layer | Mechanism | Where |
|-------|-----------|-------|
| ORM | `ScopedManager` auto-filters to event | Every queryset with the default manager |
| Middleware | `scope(event=event)` context | `EventPermissionMiddleware.__call__` |
| API auth | Token event membership check | `ApiPermission._has_permission` |
| API auth | Token endpoint permission check | `ApiPermission._has_permission` |
| Object-level | `rules` predicate via `has_perm` | `ApiPermission._has_permission` |
| Semantic codes | Submissions identified by `code`, not `pk` | Public URLs use opaque codes |

The last point is worth noting: submission URLs use `code` (e.g., `ABCDEF`), not the database primary key. This prevents enumeration attacks — an attacker can't guess `pk=1, pk=2, pk=3` to harvest submissions.

---

## Session Auth vs Token Auth: When Each Applies

The orga views use `@login_required` or `PermissionRequiredMixin`, which redirect to the login page if the session is unauthenticated. The API uses `UserTokenAuthentication`, which returns 401 if the header is missing or invalid.

The two systems share the `User` model but nothing else. A session cookie cannot be used to authenticate an API request. An API token cannot log in to the orga interface.

---

## Pitfall Checklist

- Calling `scopes_disabled()` in a view to "make the code simpler." This bypasses the entire multi-tenant guarantee. Only use it for middleware, admin, and management commands.
- Forgetting that `token.events.all()` performs a query unless prefetched. The authentication class prefetches events for exactly this reason.
- Writing a custom view that bypasses DRF's `permission_classes`. Any view that does its own queryset filtering without going through `ApiPermission` must manually replicate all four permission checks.
- Using `Submission.objects.get(pk=pk)` in a view instead of `get_object_or_404`. The scoped manager filters by event, but `objects.get(pk=pk)` still returns the object if it exists in any event — wait, no: the scoped manager applies to `Submission.objects`, so `Submission.objects.get(pk=pk)` inside a scoped request will raise `DoesNotExist` if `pk` belongs to another event. This is correct behavior — the scope protects you. But `Submission.all_objects.get(pk=pk)` bypasses the scope.
- Checking `request.user.is_authenticated` without also checking event permission. A user can be authenticated but have no team membership for the current event.
- Writing a predicate that catches all exceptions. Predicates that `except Exception` and return `False` silently swallow bugs, making permission failures look like denied access.
- Not testing the anonymous user case. Predicates must handle `user.is_anonymous` explicitly; `user.get_permissions_for_event` raises `AttributeError` for anonymous users in some code paths.

---

## Drills

1. Read [src/pretalx/person/models/auth_token.py:59-63](src/pretalx/person/models/auth_token.py#L59-L63). What does a token with `expires=None` mean? What does `expires` set to yesterday mean? Trace through `UserApiTokenManager.active()`.

2. In the Django shell, create a `UserApiToken` with `endpoints={}`. What does `token.clean()` raise? Why?

3. Read [src/pretalx/common/middleware/event.py:134-138](src/pretalx/common/middleware/event.py#L134-L138). What happens to a request for `/api/events/` (no event slug)? Is the scope active?

4. Find a `rules.predicate` in [src/pretalx/submission/rules.py](src/pretalx/submission/rules.py) that combines two other predicates with `|`. Write out in plain English what the combined predicate allows.

5. Make an API request with a token that has event access to event A, but request data for event B. What HTTP status do you get? Which line in `ApiPermission` produces it?
