# Full-stack apps

Start from the data model and the single workflow that matters most. Get the entities and their relationships right first — schema mistakes compound; UI mistakes don't.

Build the thinnest vertical slice end-to-end (one real user action: UI → API → DB → response) before adding breadth. A working skeleton exposes integration problems while they're cheap; a pile of polished-but-unconnected layers hides them until the end.

Choose boring, proven technology unless there's a stated reason not to. Novelty is a cost, paid in debugging. Put seams (interfaces, service boundaries) where change is *likely* — payment providers, notification channels — and nowhere else; speculative abstraction is clutter.

Handle auth, validation, and error responses in the first slice, not as a hardening pass — retrofitted security reliably leaves gaps.

The critical user path gets an automated test; everything else can wait. One test that walks signup→core action→result catches more than fifty unit tests on helpers.

Security: references/security.md is mandatory for apps with users or data — authorization checks and password hashing land in slice one, not later.
