# Review Katas

## Kata 1: “Simplify submission lookup”
**Author intent:** remove “unnecessary filtering” from favourite toggling.
**Fake diff summary:**
- replaces `submissions_for_user(...).filter(code__iexact=code)` with `Submission.objects.get(code=code)`
**Files this resembles:**
- `src/pretalx/api/views/submission.py:467-476`
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- bypasses visibility scoping and may expose wrong-event or hidden submissions
Important:
- changes case-insensitive matching behavior
Optional:
- add a regression test
**Good review comment example:**
> This removes the visibility-aware queryset and changes the authorization boundary. Can we keep the filtered helper and simplify elsewhere?

## Kata 2: “Make schedule release faster”
**Author intent:** remove transaction around publish.
**Fake diff summary:**
- deletes `@transaction.atomic`
**Files this resembles:**
- `src/pretalx/schedule/domain/release.py:52-89`
**Expected findings:**
Blocking:
- risks partial publication and racey WIP/current state

## Kata 3: “Let reviewers expand speakers”
**Author intent:** make API more convenient.
**Files this resembles:**
- `src/pretalx/api/permissions.py:41-47`
**Expected findings:**
Blocking:
- privacy leak for reviewer-scoped tokens

## Kata 4: “Catch all mail failures quietly”
**Files this resembles:**
- `src/pretalx/mail/tasks.py:21-55`
**Expected findings:**
Blocking:
- hides real delivery failures
Important:
- breaks retry semantics

## Kata 5: “Use common helper for everything”
**Files this resembles:**
- `doc/developer/architecture/structure.rst:46-48`
**Expected findings:**
Important:
- grows `common/` without clear ownership

## Kata 6: “Skip wizard revalidation on finish”
**Files this resembles:**
- `src/pretalx/cfp/views/wizard.py:105-123`
**Expected findings:**
Blocking:
- later-step invalid data may persist

## Kata 7: “Make security middleware inspect multipart too”
**Files this resembles:**
- `src/pretalx/common/middleware/security.py:24-27`
**Expected findings:**
Important:
- understand legitimate binary payload impact before broadening checks

## Kata 8: “Delete legacy API path now”
**Files this resembles:**
- `src/pretalx/api/urls.py:26-37`
**Expected findings:**
Important:
- compatibility and migration plan missing

