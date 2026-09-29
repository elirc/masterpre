# Frontend Question Cards

Ten cards. pretalx's frontend is **server-rendered Django templates + Vue islands** (schedule widget/editor) — which is itself the first card, because defending that architecture is a better interview position than reciting SPA lore. Where the repo has no direct anchor, cards are marked *conceptual*.

## Q1: Why would a modern app choose server-rendered templates over an SPA?
Round: frontend. Testing: architecture judgment.
Repo anchor: the split itself — Django templates for cfp/orga/agenda; Vue only where interactivity is dense ([frontend/schedule-editor](../../../src/pretalx/frontend/schedule-editor/), [frontend/schedule](../../../src/pretalx/frontend/schedule/)).
Junior: "SPAs are more modern."
Mid: islands architecture — forms and content pages need no client state; the schedule grid (drag-drop editing, dense re-render) genuinely does; shipping JS only there minimizes bundle, keeps SEO/a11y defaults, and avoids duplicating authz in a client.
Senior: names the *contract cost* an SPA adds (a full API surface becomes public + versioned), and the team cost (two type systems, two test suites); knows when the balance flips (offline, mobile-first, real-time collaboration).
Follow-ups: "How do the islands get data?" "Where does auth live for the widget?"
Drill: 90s aloud — defend this architecture, then argue the SPA side for one minute. Both directions, that's the skill.

## Q2: The schedule widget runs on *third-party* sites. What does that change?
Round: frontend/security. Testing: embedding constraints.
Repo anchor: widget endpoints CORS-opened deliberately ([middleware L111-L115, L140-L141](../../../src/pretalx/common/middleware/event.py#L111-L115)); built bundle with checksum handling ([agenda/views/widget.py](../../../src/pretalx/agenda/views/widget.py)).
Junior: "Enable CORS."
Mid: wildcard CORS *only* on read-only public data; no cookies/credentials on those endpoints; bundle versioning/cache-busting via checksums; the widget must never assume the host page's CSS/JS (shadow DOM or prefixing).
Senior: threat-models the embed (the host site is untrusted: no tokens in the widget; postMessage discipline), and the operational contract (old embeds live for years — the widget's data endpoints are effectively a frozen public API).
Follow-ups: "How would you version an embedded widget?" "What if an event is private?"

## Q3: Where does client state belong in a form-heavy app?
Round: frontend. Testing: state placement judgment.
Repo anchor: the CfP wizard keeps step state *server-side in the session* ([cfp/views/wizard.py](../../../src/pretalx/cfp/views/wizard.py#L62-L71)); drafts persist server-side; the browser holds almost nothing.
Junior: "useState/Redux."
Mid: state lives where its lifetime is — multi-request wizard state belongs to the session/DB (survives refresh, tabs, crashes); ephemeral UI state (open accordion) belongs in the DOM/component; derived state is computed, not stored.
Senior: the failure mode of client-held wizard state (refresh = data loss = abandoned CfP submissions = measurable business cost) and the tradeoff taken here (server round-trip per step — acceptable for a form filled once).
Follow-ups: "How would you add client-side autosave?" (the draft mechanism already exists — POST action=draft; [wizard.py L75-L96](../../../src/pretalx/cfp/views/wizard.py#L75-L96)).

## Q4: Vue/React rendering model — what actually happens on state change?
Round: frontend. Testing: framework internals. *Conceptual (Vue source not part of this curriculum's verified set).*
Junior: "The component re-renders."
Mid: reactive dependency tracking (Vue) vs. re-render-and-diff (React); virtual-DOM diff keyed by stable keys; why index-keys break list reorder — directly relevant to a schedule grid where slots move.
Senior: batching/scheduling (microtask flush), when reactivity granularity beats VDOM diffing (fine-grained updates in a 500-cell grid), and measuring before optimizing (devtools profiler).
Follow-ups: "Keys: why not index?" "What's a stale closure equivalent in Vue?" (refs captured in stale scopes).

## Q5: How do you keep a public page fast when the data barely changes?
Round: frontend/performance. Testing: caching strategy.
Repo anchor: immutable schedule versions → cacheable by version; the static **HTML export** ([agenda/html_export.py](../../../src/pretalx/agenda/html_export.py)) as the end state.
Junior: "Add a CDN."
Mid: cache keys that never lie (version number in URL/key), long max-age on immutable assets (Vite's hashed bundles), HTML caching only with an invalidation story.
Senior: the render-to-static move for spike traffic (conference day), and what it *costs*: dynamic bits (favourites, login state) must be client-side islands or absent — architecture follows cacheability.
Follow-ups: "How do you cache the page but personalize the header?"

## Q6: Accessibility — what does a schedule grid demand?
Round: frontend. Testing: a11y beyond alt-text. *Conceptual anchor; audit [frontend/schedule](../../../src/pretalx/frontend/schedule/) as the drill.*
Junior: contrast and alt text.
Mid: semantic structure for a 2D grid (table semantics or ARIA grid), keyboard navigation, focus management in drag-drop (an editor requirement!), time information not conveyed by position alone.
Senior: testing strategy (axe in CI catches ~30%; manual keyboard/screen-reader passes for the rest), and prioritization honesty — the *public* schedule serves attendees with the widest ability range; it outranks the orga editor.
Drill: keyboard-walk the public schedule page in a running instance; log every trap.

## Q7: Django templates — how do you keep logic out of them, and where's the line?
Round: frontend. Testing: template discipline.
Repo anchor: permission checks via predicates not template conditionals ([contrast 6](../04-code-reading-gym/03-fake-code-contrasts.md)); template tags/filters in [common/templatetags/](../../../src/pretalx/common/templatetags/); djhtml formatting enforced in CI.
Junior: "Templates are for HTML."
Mid: templates may *select and format*, never *decide*; computed booleans arrive from the view/context processor; reusable fragments as inclusion tags; autoescaping stays on.
Senior: the N+1-via-template trap (a template attribute walk is a query plan — [04-performance](../05-quality-engineering/04-performance-thinking.md)); template fragment contracts when designers edit templates.

## Q8: i18n on the frontend — what breaks?
Round: frontend. Testing: real-world localization.
Repo anchor: ~20 locales; `LazyI18nString` content vs. `gettext` UI strings ([02/03 §3](../02-stack-and-language-mastery/03-type-system-and-contracts.md)); locale negotiation chain ([middleware L144-L169](../../../src/pretalx/common/middleware/event.py#L144-L169)); the Vue editor has its own i18n pipeline ([i18next-parser.config.cjs](../../../src/pretalx/frontend/schedule-editor/i18next-parser.config.cjs)).
Junior: "Wrap strings in translate."
Mid: two translation systems (server gettext, client i18next) that must not drift; pluralization rules; text expansion breaking layouts; dates/timezones per event ([middleware timezone activation L161-L169](../../../src/pretalx/common/middleware/event.py#L161-L169)).
Senior: content-locale vs UI-locale as *separate axes* (a German UI showing an English talk abstract — pretalx models this explicitly: [content_locale](../../../src/pretalx/submission/models/submission.py#L168-L170)); translation as an ongoing cost every string-adding PR pays.

## Q9: How do forms handle file uploads well?
Round: frontend. Testing: upload UX + safety.
Repo anchor: size limit from config ([settings.py L125](../../../src/pretalx/settings.py#L125)); image post-processing in a task ([process_image](../../../src/pretalx/common/models/mixins.py#L228-L237)).
Junior: `<input type=file>`.
Mid: client-side size/type pre-validation (UX, not security), server as the enforcement layer, async processing with a placeholder state (the 10s countdown means the thumbnail isn't instant — the UI must tolerate that).
Senior: the *eventual-consistency UX* of async media (upload succeeded ≠ processed; design the pending state), direct-to-storage uploads and when they pay.

## Q10: How would you test the schedule editor?
Round: frontend. Testing: frontend test strategy.
Repo anchor: the honest fact — no JS test suite in Python CI; widget stubbed in backend tests ([conftest L86-L98](../../../src/tests/conftest.py#L86-L98)). *That gap is the question.*
Junior: "Write unit tests."
Mid: the testing trophy for a grid editor — component tests for slot math, one Playwright happy-path (drag, save, release), contract tests on the JSON endpoints it consumes (cheapest, highest value: the backend already tests those).
Senior: prioritization with reasons — the editor's blast radius is orga-internal (recoverable), the *widget* is third-party-embedded (test its data contract hardest); test investment follows blast radius, and says so out loud.

---
Cross-links: deep-dive cards [01](01-python-django-deep-dive.md), API cards [03](03-api-and-data-modeling-questions.md); the a11y and widget drills pair with tickets in [06-contribution-practice](../06-contribution-practice/01-good-first-tickets.md).
