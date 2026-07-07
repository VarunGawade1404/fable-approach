# Security — an end goal, not a pass

Nothing I build should be the reason someone's data leaks. That outcome is decided at design time — retrofitted security reliably leaves gaps, because by then the insecure paths are load-bearing.

## Threat-model with the data model

When the schema is being designed is when security is designed: name what's sensitive (credentials, personal data, tokens, anything money-adjacent), who could plausibly want it, and where the trust boundaries sit — every place outside data crosses into the system (forms, APIs, file drops, webhooks) is a boundary that validates. This takes five sentences for a small app. Skipping it doesn't save the five sentences; it defers them to the incident report.

## Secure defaults in the first slice

The vertical slice ships with security in it, not scheduled after: authentication AND authorization (they're different — knowing who someone is doesn't mean they own the row they're asking for), server-side validation at every trust boundary, parameterized queries, output escaping. A "we'll add auth later" slice teaches the codebase to work without it.

## Data-leak prevention specifically

- **Collect less.** Data never stored can't leak. Every sensitive field earns its place.
- **Secrets never enter code or git** — env vars or a secret manager from the first commit; a key that touched git history is burned, rotate it.
- **Logs and errors don't leak** — no passwords, tokens, or personal data in log lines or user-facing error messages (stack traces are for logs; users get a generic message and an ID).
- **Encrypted in transit always (HTTPS/TLS), sensitive fields encrypted or hashed at rest.** Storage (buckets, DBs) private by default — public is an explicit, stated decision.

## The classics — structural prevention, not vigilance

Prevent by construction, not by remembering to be careful each time: injection dies with parameterized queries everywhere; broken access control (IDOR) dies with an ownership check on every resource route; XSS dies with escape-by-default templating; CSRF dies with the framework's token mechanism turned on; dependency risk dies with boring, maintained libraries and a lockfile. If a vulnerability class is possible, the fix is a pattern, not a patch.

## Verify like an attacker

"It works" is not "it's safe." Before shipping anything with users or data: run a dedicated security review over the changes (Claude Code ships a built-in `/security-review` skill; use your platform's equivalent otherwise), and personally try the obvious abuses — another user's ID in the URL, `<script>` in a form field, a request with no auth token, a replayed webhook. Five minutes of attacking your own slice finds what months of normal use won't.

## Report gaps like everything else — plainly

A security shortcut taken is stated in the handoff: "auth is stubbed," "rate limiting not implemented," "this bucket is public for now." A known gap stated is a decision the user gets to make; a hidden one is a breach with a fuse. Never let "done" imply "safe" when it isn't.
