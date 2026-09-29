# Security Checklist

Threat class → how this repo handles it (anchored) → what *you* check before merging. Study order matters: multi-tenant isolation and authz are this app's crown jewels; XSS and uploads are its public attack surface (anyone can submit a proposal).

## Threat-by-threat map

| Threat | This repo's defense | Verify / gaps |
| --- | --- | --- |
| **Cross-tenant access** | fail-closed scoping (Flow 5); `scopes_disabled()` as auditable escape hatches | grep `scopes_disabled` on every PR that adds one; new models must use ScopedManager |
| **IDOR** | object lookups within scope + rules per object + queryset narrowing ([api/permissions.py L57-L72](../../../src/pretalx/api/permissions.py#L57-L72)) | for each new detail endpoint: queryset source? permission predicate inspects the *object*? |
| **AuthZ drift between surfaces** | one predicate table feeds HTML+API ([Meta.rules_permissions](../../../src/pretalx/submission/models/submission.py#L218-L258)) | new action ⇒ new table row, tested on both surfaces |
| **Anonymity leaks (reviewer)** | anonymised JSON on submissions; API refuses reviewers who can't see names ([L40-L47](../../../src/pretalx/api/permissions.py#L40-L47)) | any new expand/serializer field: could it deanonymise? |
| **XSS** | Django template autoescaping; Markdown fields sanitized with **bleach** ([pyproject.toml](../../../pyproject.toml); [MarkdownField](../../../src/pretalx/common/models/fields.py)); CSP headers via django-csp with per-directive config ([settings.py L146-L154](../../../src/pretalx/settings.py#L146-L154)) and per-view CSP updates in the wizard ([wizard.py L100-L102](../../../src/pretalx/cfp/views/wizard.py#L100-L102)) | any `mark_safe`/`|safe` in a diff is a stop-and-read; mail HTML uses its own escaping ([escape_for_html_body](../../../src/pretalx/mail/domain/placeholders.py)) — mail is *outside* browser CSP |
| **CSRF** | Django middleware + `CSRF_TRUSTED_ORIGINS = [SITE_URL]` ([settings.py L158](../../../src/pretalx/settings.py#L158)) | new state-changing GET handler = bug; check custom-domain interactions |
| **CORS** | wildcard only on deliberate endpoints: widget/exports/API ([middleware L111-L141](../../../src/pretalx/common/middleware/event.py#L111-L141)) | pin with a test ([ticket J11](../06-contribution-practice/01-good-first-tickets.md)); never widen to orga routes |
| **SQL injection** | ORM everywhere; no raw SQL found in the paths read (*confirmed for files read; grep `raw(`/`extra(` before asserting globally*) | any `.raw()`/`.extra()` in a diff needs param binding review |
| **Open redirects** | login redirects built by helper ([get_login_redirect](../../../src/pretalx/common/views/redirect.py)) | check it validates `next=` targets (*investigate* — read this file before your first auth-adjacent PR) |
| **Secrets** | INI config outside repo; `SECRET_KEY` from config or generated ([settings.py L171-L172](../../../src/pretalx/settings.py#L171-L172)); log masking for sensitive keys ([mixins.py L77-L79](../../../src/pretalx/common/models/mixins.py#L77-L79)) | never log tokens; extend `SENSITIVE_KEYS` when adding credential-ish fields |
| **Uploads** | size limit from config ([settings.py L125](../../../src/pretalx/settings.py#L125)); images re-processed via Pillow task (re-encode kills polyglot payloads); hashed storage paths ([submission_image_path](../../../src/pretalx/submission/models/submission.py#L38-L43)) | new FileField: extension/content-type policy? served with correct Content-Disposition? path traversal impossible (hashed_path)? |
| **Capability links** | invite/review/access tokens: unguessable (32-char), state-gated ([public_review_link_active](../../../src/pretalx/submission/models/submission.py#L347-L353)), retractable invitations | every new token: expiry? logging? single-use? — ask all three out loud |
| **Session/cookies** | secure flags follow https config ([settings.py L164-L169](../../../src/pretalx/settings.py#L164-L169)) | custom-domain events: cookie domain scoping is subtle — read before touching |
| **Dependency risk** | tight `~=` pins + lockfile + `deps-outdated` routine; security-relevant libs: bleach, defusedcsv/defusedxml (CSV/XML parser hardening — note *defused* variants chosen deliberately) | new dependency = supply-chain decision: maintenance? pins? why not stdlib? |
| **Rate limiting / brute force** | *investigate*: none found in files read — likely delegated to deployment (reverse proxy) | password reset & token endpoints deserve a check before production claims |
| **Webhooks/SSRF** | no outbound user-configured URLs found in core (plugins may add them) | any feature accepting a URL to *fetch* = SSRF review (allowlist, no redirects, no internal IPs) |

## The pre-merge security checklist (print, use on every PR)

1. New queryset: scoped manager? event filter provable?
2. New view/endpoint: permission declared? object-level predicate? both surfaces tested?
3. New serializer field / expand: who sees it in each of the three serializer families? Can a reviewer deanonymise with it?
4. New token/link: expiry, revocation, audit logging — three answers required.
5. Any `mark_safe`, `|safe`, `format_html` with user data, or template `{% autoescape off %}` → escalate.
6. New FileField/upload → the four upload questions above.
7. New `scopes_disabled()` → one-line justification in code, reviewed as security-sensitive.
8. New dependency → pins, maintenance, defused-variant available?
9. Logs/audit data → no secrets, extend SENSITIVE_KEYS if needed.
10. State-changing endpoints → POST/DELETE only, CSRF-protected, idempotent where retried.

## Interview angle

"How would you security-review a Django app?" — walk the table top-down: tenancy → authz → injection classes → capabilities → supply chain, each with this repo's mechanism as your example. "Tell me about an interesting security design" — the reviewer-anonymisation API guard ([permissions.py L40-L47](../../../src/pretalx/api/permissions.py#L40-L47)) is a genuinely good story: information-flow thinking, not checkbox thinking. Cross-link: [08/03 cards](../08-interview-prep/03-api-and-data-modeling-questions.md), the IDOR audit method in [03-architecture/03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md).

Drill: run the 10-point checklist against review kata 7's fake token-hardening PR ([04-code-reading-gym/04-review-katas.md](../04-code-reading-gym/04-review-katas.md)) and against ticket J14's race report. Which checklist items catch them? (Answer: 4 and 10 respectively — if you got that, the checklist is installed.)
