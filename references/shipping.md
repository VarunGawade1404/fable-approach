# Shipping & keeping it alive

Deploy is part of the build, not an afterthought. A repeatable deploy step — one script or a platform's push-to-deploy — exists before launch; a deploy done from memory breaks at the worst possible time. Dev and prod are separate environments with separate data; never test against prod data.

Schema changes go through migration files, never hand-edited prod tables — a migration is reviewable and reversible, a hand edit is neither. Test every migration on a copy of prod data first.

Backups are automated, scheduled, and restore-tested at least once — an untested backup is a hope, not a backup.

Production errors must notify someone (Sentry or equivalent error tracker). Silent failure is the worst failure: the user meets the bug before you do.

Payments: never touch raw card data — use a provider (Stripe or equivalent). Confirm payment via webhook, not the redirect page. Build and verify in test mode before going live.

Every handoff ships a README: how to run it, how to deploy it, where secrets live. The 3am maintainer is usually future-you.
