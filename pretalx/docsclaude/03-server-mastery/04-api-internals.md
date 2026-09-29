# API Internals: DRF Serializers, Versioning, and Pagination

**Reference:** [DRF Serializers](https://www.django-rest-framework.org/api-guide/serializers/), [drf-flex-fields](https://github.com/rsinger86/drf-flex-fields)

---

## Serializers: The API's Validation and Transformation Layer

DRF serializers play the role that Django forms play in the browser interface: they validate input, convert between Python objects and JSON, and control which fields are exposed.

```python
# Illustrative of the DRF serializer pattern in pretalx
class SubmissionSerializer(FlexFieldsModelSerializer):
    class Meta:
        model = Submission
        fields = [
            "code", "title", "abstract", "state",
            "submission_type", "track", "speakers",
        ]
        expandable_fields = {
            "submission_type": ("SubmissionTypeSerializer", {}),
            "speakers": ("SpeakerSerializer", {"many": True}),
        }
```

**`FlexFieldsModelSerializer`** (from `drf-flex-fields`) adds the `?expand=` feature: by default, ForeignKey fields are returned as IDs; with `?expand=speakers`, the serializer returns full speaker objects. This avoids the tradeoff between "small responses" and "requiring multiple round-trips."

**`read_only=True` vs `write_only=True`:** Fields marked `read_only` appear in GET responses but are ignored in POST/PATCH. Fields marked `write_only` can be submitted but are not returned. State fields (like `submission.state`) are often read-only in public APIs — you change state through dedicated endpoints, not by PATCHing the field directly.

---

## API Versioning

Pretalx uses a custom versioning scheme based on request headers. The version determines which serializer class is used:

```python
# from src/pretalx/api/views/mixins.py:35-46
def get_serializer_class(self):
    if hasattr(self, "get_unversioned_serializer_class"):
        base_class = self.get_unversioned_serializer_class()
    else:
        base_class = self.serializer_class
    return self.get_versioned_serializer(base_class.__name__)
```

`get_versioned_serializer` looks up the serializer by name and API version. Different versions can return different fields without breaking older clients that don't send a version header.

This is versioning at the serializer level, not the URL level (`/api/v1/` vs `/api/v2/`). URL-level versioning is simpler to understand but requires maintaining two routing trees. Serializer-level versioning keeps one URL tree and varies the response shape.

The version logic lives in [src/pretalx/api/versions.py](src/pretalx/api/versions.py):

```python
# from src/pretalx/api/versions.py (approximate)
def get_api_version_from_request(request):
    version = request.headers.get("X-Pretalx-API-Version")
    return version or DEFAULT_API_VERSION
```

---

## Serializer Field Expansion: The N+1 Risk

`?expand=speakers` on a submission list can cause N+1 queries:

```
GET /api/events/{event}/submissions/?expand=speakers
→ 1 query for submissions
→ N queries for speakers (one per submission)
→ Total: 1 + N queries
```

DRF does not automatically prefetch expanded fields. `drf-flex-fields` addresses this partially, but the serializer must be configured to use `prefetch_related` when expansion is requested.

The ViewSet mixin has:

```python
# from src/pretalx/api/views/mixins.py:81-84
def check_expanded_fields(self, *args):
    expand_value = self.request.query_params.get("expand", "")
    expand_fields = [f.strip() for f in expand_value.split(",") if f.strip()]
    return [arg for arg in args if arg in expand_fields]
```

Individual ViewSets should call `check_expanded_fields()` and conditionally apply `prefetch_related` based on whether expansion is requested. Whether all ViewSets do this consistently is worth checking (it's a common oversight).

---

## Pagination

```python
# from src/pretalx/api/pagination.py (approximate)
class PretalxPagination(PageNumberPagination):
    page_size = 25
    page_size_query_param = "page_size"
    max_page_size = settings.MAX_PAGINATION_LIMIT  # configurable, default 250

    def get_paginated_response(self, data):
        return Response({
            "count": self.page.paginator.count,
            "next": self.get_next_link(),
            "previous": self.get_previous_link(),
            "results": data,
        })
```

Pagination is mandatory for list endpoints. Every list view returns at most `page_size` items. The `count` field tells clients how many total items exist without fetching all of them.

The legacy API compatibility note in [src/pretalx/api/pagination.py:17](src/pretalx/api/pagination.py#L17) ("TODO remove implementation details once the legacy API is getting removed") indicates there are two pagination formats in the codebase — one for the current API version and one for backward compatibility with older clients. This is a real maintenance burden.

---

## Authentication in API Requests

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

The authentication class:
1. Extracts the token from the `Authorization: Token {key}` header
2. Looks up the token in `UserApiToken.objects.active()` (active tokens only)
3. Prefetches `events` so `token.events.all()` doesn't generate a separate query in `ApiPermission`
4. Returns `(user, token)` — DRF stores these as `request.user` and `request.auth`

`request.auth` is the token object. This is how `ApiPermission` can check `request.auth.events.all()` — it's checking whether the token is scoped to the current event.

---

## The `?expand=` Feature and Security

Expanding a ForeignKey field returns more data. This is a potential data leak:

- `?expand=speakers` on a submission returns speaker names and bios.
- If a reviewer is not allowed to see speaker names (blind review phase), expanding speakers leaks the names.

The API permission system handles this:

```python
# from src/pretalx/api/permissions.py:43-48
if is_only_reviewer(request.user, event) and not can_view_speaker_names(
    request.user, event
):
    return False
```

Reviewers without speaker name visibility cannot access the API at all for that event. This is a blunt instrument — it prevents the reviewer from using any API, not just the expanding part. A more nuanced implementation would remove speaker data from the serializer output for reviewers. The current approach is simpler and safer.

---

## Pitfall Checklist

- Using `serializer.data` before calling `serializer.is_valid()` on input data. `data` is the serialized (output) representation, not the validated input.
- Forgetting that `serializer.save()` calls either `create()` or `update()` depending on whether `instance` was passed to the serializer.
- Not setting `read_only` on fields that should not be writable. A PATCH request with `state="accepted"` will succeed if `state` is not read-only.
- Using `?expand=` without adding `prefetch_related` in the ViewSet. This generates N+1 queries.
- Returning different field sets from `list()` and `retrieve()` without documenting it. Clients expect consistency.
- Not handling `ValidationError` from `serializer.is_valid()`. It should produce a 400 response; if uncaught, it becomes 500.
- Assuming `request.user.has_perm()` runs the same permissions as `ApiPermission`. The API permission layer adds token-level checks that `has_perm()` alone does not.
- Using `id` instead of semantic lookup fields (e.g., `code` for submissions). IDs leak database structure; semantic codes are better for public APIs.
- Not paginating list endpoints. Returning all records for large datasets causes memory issues and slow responses.

---

## Drills

1. Read [src/pretalx/api/auth.py:10-25](src/pretalx/api/auth.py#L10-L25). What does `model.objects.active()` filter? Find the `UserApiToken` model and its `active()` manager method.

2. Make an API request with `curl -H "Authorization: Token badtoken" .../api/events/`. What HTTP status code do you get? What JSON body?

3. Make a request with a valid token to `GET /api/events/{event}/submissions/?expand=speakers`. Compare the response to `GET /api/events/{event}/submissions/` without expand. How many extra queries does the expansion generate?

4. Read [src/pretalx/api/versions.py](src/pretalx/api/versions.py). What happens if a client sends an unrecognized version header? Does it get an error or fall back to a default?

5. Find a serializer that has different behavior for `create()` and `update()`. What is the difference and why?
