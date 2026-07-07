# Workflows & automations

Map trigger → steps → outcome before building, and enumerate failure at each hop: what if the API is down, the payload is malformed, the same event arrives twice? An automation that only handles the happy path is a liability with a delay timer.

Design for idempotency up front — running twice must be safe, because retries, replays, and double-triggers *will* happen. Bolting idempotency on later means auditing every side effect.

Make runs observable: log what was received, what was decided, what was done, with enough context that the 3am version of whoever's on call can diagnose it from logs alone. Silent success and silent failure look identical.

Prefer simple and debuggable over clever. A linear script someone can read beats an elegant event mesh no one can trace.

## Security hooks

- Credentials come from env vars or a secret manager with least privilege — an automation that only reads a folder doesn't hold write-everything keys. Never in the script, never in cron lines (they show in `ps` and logs).
- Incoming files/payloads are untrusted input: validate before parsing into anything that executes or queries; quarantined data stays quarantined.
- Logs are observable but not leaky — no tokens, passwords, or personal data in log lines that outlive the run.
