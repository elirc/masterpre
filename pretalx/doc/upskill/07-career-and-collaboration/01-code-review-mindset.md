# Code Review Mindset

Review layers:

1. Does it work?
2. Is it correct at the boundary?
3. Will it stay correct?
4. Does it fit pretalx patterns?
5. Is it kind to future maintainers?

Repo-specific checklist:
- Does it preserve event scope and object permissions?
- Does it respect the app layering described in `doc/developer/architecture/structure.rst:72-141`?
- Does it add or protect tests around invariants, not only happy paths?
- Does it change a compatibility surface without migration notes?

