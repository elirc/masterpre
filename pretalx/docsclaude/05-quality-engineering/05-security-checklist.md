# Security Checklist

This is a practical checklist for reviewing code — your own and in pull requests. It covers the vulnerabilities most likely to appear in a Django application like pretalx.

---

## 1. Injection

**SQL injection:** Django's ORM parameterizes queries automatically. The risk is in raw SQL:

```python
# Dangerous — f-string in raw query
Submission.objects.raw(f"SELECT * FROM submissions WHERE title = '{title}'")

# Safe — parameterized
Submission.objects.raw("SELECT * FROM submissions WHERE title = %s", [title])

# Safe — ORM
Submission.objects.filter(title=title)
```

**Review rule:** Any use of `raw()`, `extra()`, or `connection.cursor()` must use parameterized queries. Search for `raw(f"` or `extra(where=` with user input.

**Template injection:** Django templates auto-escape HTML. The risk is in `mark_safe()`:

```python
# Dangerous — user input marked safe
return mark_safe(f"<p>{user_input}</p>")

# Safe — let the template escape it
return user_input  # template will escape
```

Pretalx uses `mark_safe` for rendered Markdown (via `bleach`-sanitized output). The security relies on the sanitizer catching XSS — verify bleach is applied before `mark_safe`.

---

## 2. Authentication Bypass

Pretalx has two auth systems (session and token). Code that checks one but not the other can be bypassed.

**Check for:** Views that check `request.user.is_authenticated` but don't verify token scope. The API views use `ApiPermission` which checks both — custom views must do the same.

**Anonymous user predicates:** Rules predicates must handle `user.is_anonymous`:

```python
@rules.predicate
def orga_can_change_submissions(user, obj):
    if not user or user.is_anonymous:
        return False  # early exit — don't call methods on anonymous users
    ...
```

A predicate that calls `user.get_permissions_for_event(event)` on an anonymous user will raise `AttributeError` — this surfaces as a 500, not a 403, which is a security-visible error.

---

## 3. IDOR (Insecure Direct Object Reference)

IDOR is accessing an object by its identifier without checking if the requester is authorized for that object.

**Pretalx's mitigations:** `ScopedManager` auto-filters to the current event. `ApiPermission` checks token event scope. `has_perm` checks object-level permissions.

**Where it can break down:**
- `all_objects` manager bypasses scope
- Custom views that use `Model.objects.get(pk=pk)` without checking event membership
- Celery tasks that accept PKs and fetch objects without verifying the object's event matches the task's intended scope

**Review rule:** Any code that fetches an object by PK or code should immediately verify the object belongs to the expected event. `get_object_or_404(Submission, code=code, event=request.event)` is safer than `get_object_or_404(Submission, code=code)`.

---

## 4. Mass Assignment

Mass assignment is when user-submitted data is blindly applied to all model fields.

DRF's `ModelSerializer` explicitly lists `fields` in `Meta`. Any field not listed is ignored. This prevents users from submitting `{"state": "accepted"}` and having it applied.

**Review rule:** Check serializer `Meta.fields`. Is every listed field safe for user input? Fields like `state`, `is_orga_action`, `is_administrator` should be `read_only=True` or absent from the writable field list.

**In forms:** `ModelForm.Meta.fields` or `Meta.exclude` defines what's writable. `exclude = ["state"]` is dangerous if `fields` isn't also specified — adding a new field to the model automatically makes it writable.

---

## 5. Sensitive Data Exposure

**In the audit log:** `LogMixin.log_action` redacts fields with `password`, `secret`, or `api_key` in their name. But it only checks field names, not values. A field named `auth_url` containing a password would not be redacted.

**In API responses:** Serializers control what's exposed. Verify that `email`, `password_hash`, and other personal data are explicitly excluded from public API serializers (speaker profiles visible to the public shouldn't include email).

**In error messages:** Django's `DEBUG=True` exposes stack traces and SQL to anyone who can trigger an error. Production deployments must have `DEBUG=False`. Check that `OperationalError` and `PermissionDenied` responses don't leak internal structure.

**In tokens:** `UserApiToken.token` is stored as plaintext in the database. This is a common pattern (DRF's built-in `Token` model also does this) but it means a database dump exposes all API tokens. HMAC-based tokens (store hash, verify on request) are more secure but pretalx doesn't use them.

---

## 6. CSRF

Django's CSRF middleware protects all POST requests in browser sessions. API requests authenticated with token headers are exempt — CSRF doesn't apply to non-session auth.

**Risk:** CSRF can be bypassed by using AJAX with session cookies instead of token headers. Ensure API endpoints that should require token auth don't accidentally accept session cookies.

**Review rule:** Check `@csrf_exempt` — any view using it must explicitly justify why. Check that API views use `SessionAuthentication` only where appropriate (it comes with CSRF checks in DRF).

---

## 7. Open Redirect

Pretalx redirects after login with a `next` parameter:

```python
redirect(f"/login/?next={request.path}")
```

If `next` accepts absolute URLs (`next=https://evil.com`), this is an open redirect — attackers can craft login URLs that redirect victims to attacker-controlled sites.

Django's `redirect()` is safe for relative URLs. Pretalx uses `get_login_redirect(request)` which should validate the `next` parameter. **Review:** Ensure any code that reads `request.GET.get("next")` and redirects validates it's a relative URL to the same host.

---

## 8. File Upload Risks

Pretalx accepts file uploads for speaker photos, resources, etc. `FileCleanupMixin` handles cleanup. Security concerns:

**File type validation:** Does the upload validate that the file is the declared type? An attacker uploading a PHP file with a `.jpg` extension could execute code if the server is misconfigured.

**File size limits:** Django's `MAX_UPLOAD_SIZE` setting limits upload size. Verify this is set in production settings.

**Storage path:** Uploaded files should be stored outside the web root (not directly accessible via URL). Django's `FileField` stores files in `MEDIA_ROOT`; nginx must not serve `MEDIA_ROOT` directly without authorization.

---

## 9. Permission Escalation via Team Management

An orga user who can manage teams can add themselves to any team, including teams with higher permissions. If "can change teams" implies "can give yourself any permission," it's a privilege escalation path.

**Pretalx's mitigations:** Team management requires `can_change_teams` permission. Administrators can manage anything. This is by design — organizers who can change teams are trusted.

**Review rule:** Any new permission flag that grants significant access should be added to the permission audit checklist. A flag like `can_access_finances` that doesn't appear in team management forms would be invisible to organizers.

---

## Security Review Checklist for PRs

When reviewing a PR that adds or modifies:

- [ ] A new endpoint: Does it have `permission_classes`? Does it check event scope?
- [ ] A new serializer field: Is it `read_only` if it shouldn't be user-writable?
- [ ] A new form: Does it use `Meta.fields` (not just `Meta.exclude`)?
- [ ] A new template: Is user input escaped? Is `mark_safe` used safely?
- [ ] A new domain function: Does it call `log_action`?
- [ ] A new Celery task: Does it verify the object's event on fetch?
- [ ] A new file upload: Is the file type validated? Is the path safe?
- [ ] A new redirect: Is the `next` URL validated?
- [ ] Raw SQL: Is it parameterized?
