# Build Projects

These projects require building something substantial — new features, integrations, or tools. Each involves architectural decisions that don't have one right answer.

For each project: write a design document first (1 page max), get feedback on the design, then implement. The design is as important as the implementation.

---

## Project 1: Submission Export System

**Goal:** Implement a flexible submission export feature that allows organizers to download submissions in multiple formats.

**Requirements:**
- Organizers can export submissions as CSV, JSON, or PDF
- Exports can be filtered by state, track, submission type
- Exports include configurable columns (title, abstract, speakers, state, etc.)
- Large exports are generated asynchronously and emailed when ready

**Key decisions to make:**
1. Where does the export logic live? (Domain layer? A separate export module?)
2. How do you handle the asynchronous case without polling the UI repeatedly?
3. How do you ensure the export reflects the state at the time the export was requested (not when Celery executes it)?

**Architecture constraints:**
- Use the existing Celery infrastructure
- Exports for small result sets (<100 rows) can be synchronous
- PDF generation should use a deferred import (it's a heavy library)

**What a good design document includes:**
- The data flow from "button click" to "file downloaded"
- Which model stores the export job and its status
- The Celery task signature
- How the column selection is represented (list of string IDs? QuerySet annotations?)

---

## Project 2: Reviewer Assignment System

**Goal:** Build an automated reviewer assignment system that distributes submissions to reviewers based on their expertise and availability.

**Requirements:**
- Reviewers indicate their areas of expertise (by track and submission type)
- The system assigns submissions to reviewers, avoiding conflicts of interest (a reviewer who is also a speaker can't review their own submission)
- Assignment targets can be configured (N reviews per submission, M submissions per reviewer)
- Manual overrides are possible (orga can force-assign or unassign)
- Assignments are recorded in the audit log

**Key decisions to make:**
1. Is assignment an optimization problem (use an LP solver) or a greedy algorithm?
2. How do you handle reviewers who were assigned but are no longer available?
3. Where does the assignment algorithm live (domain layer function, management command, background task)?

**Constraints:**
- The algorithm must be testable without running it for real assignments
- Override operations must be logged
- The system must not break if a reviewer's profile changes after assignment

---

## Project 3: Event Import/Export

**Goal:** Allow organizers to export an event's configuration (not submissions) and import it as a template for a new event.

**Requirements:**
- Export event settings, submission types, tracks, mail templates, review phases, and question definitions
- Import creates a new event with the same structure (not the same data)
- Submissions, speakers, and schedules are NOT exported (only structure)
- Import validates compatibility (if a field no longer exists in the model, it's skipped with a warning)

**Key decisions to make:**
1. What format is the export file? (JSON is obvious, but YAML or TOML are more human-readable.)
2. How do you handle references between objects? (If a mail template references a submission type by name, and the name changes during import, how do you resolve it?)
3. How do you version the export format so old exports work with new code?

**Constraints:**
- The import must be fully transactional (all or nothing)
- The export format must be documented (a schema or an example file)
- The import must log all created objects to the audit trail

---

## Project 4: Public API for Speaker Self-Service

**Goal:** Build a read-only API for speakers to check their submission status, download their schedule, and access event information — without requiring organizer-level authentication.

**Requirements:**
- Speakers can use a personal API token (separate from orga tokens) that gives access only to their own submissions
- Token scope: their own submissions, their own schedule slots, event public information
- Read-only: no writes via this API
- Rate limiting: 60 requests per hour

**Key decisions to make:**
1. Is this a new token type (different model) or a scope on the existing `UserApiToken`?
2. How do you prevent a speaker from reading another speaker's data if they know their submission code?
3. Where does rate limiting live? (Django middleware, DRF throttling, Celery beat cleanup?)

**Constraints:**
- The speaker API must not be affected by the orga API's permission changes
- Speaker tokens must expire after the event ends (with a configurable grace period)
- The speaker API must return the same serializer output as the orga API for public fields

---

## Project 5: Pretalx Plugin Skeleton

**Goal:** Build a complete pretalx plugin from scratch.

The plugin: a "Session Ratings" feature that lets attendees rate talks after the conference, with a public leaderboard of top-rated talks.

**Requirements:**
- Plugin defines a `Rating` model (submission FK, anonymous attendee token, score 1-5)
- A public endpoint for submitting ratings (no login required, identified by an attendee token stored in a cookie)
- Ratings only accepted after the event ends and before a configurable deadline
- Organizers see aggregate ratings in the orga dashboard
- Top 10 rated talks are shown on the event's public schedule page via a template override

**Key decisions to make:**
1. How does the plugin inject its URL patterns into pretalx's URL tree?
2. How does the plugin add its orga view to the sidebar navigation?
3. How does the plugin override a template without modifying pretalx's core templates?
4. How does the plugin's migration interact with pretalx's migration history?

**Constraints:**
- The plugin must be installable as a separate package (not forking pretalx)
- The plugin must work with pretalx's existing auth and permission system
- The plugin must handle the case where it's installed on a pretalx instance with existing data
