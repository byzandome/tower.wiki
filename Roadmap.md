# Roadmap

The full plan, with open items, is in [docs/PLAN.md](https://github.com/byzandome/tower/blob/main/docs/PLAN.md). This is the summary.

## Phase 0: foundations

- Monorepo skeleton with mise, pnpm, Turborepo, oxlint, oxfmt, Vitest, Playwright and CI.
- The `LICENSE` file for PolyForm Noncommercial 1.0.0.
- Commit validation as Conventional Commits and independent versioning for each app.
- Database baseline with migrations and demo seeds.
- Pipelines that generate API clients, design tokens and strings, with drift checks.
- Re-run `gh secure` once TypeScript, Swift and Kotlin code exist, so code scanning covers all of them.

## Phase 1: the core release

1. Identity, invitations, access requests, roles, consent and audit.
2. Organizations, buildings, floors, client accounts and members.
3. The service catalog, resources, catalog items with stock, and cancellation policies.
4. Reservations with the no-overlap guarantee and access passes.
5. Credits: wallets, ledger, allocations, credit requests and scheduled recharge.
6. Requests with live queues for fulfillment teams.
7. News, email and push notifications.
8. A dashboard and four reports (reservations, credit consumption, requests, audit) with CSV export.
9. Data subject requests and retention.
10. The web and admin apps, then the iOS app.

## Phase 2

- The Android app.
- Vouchers and the sales and voucher reports.
- Online payments behind a provider interface, Stripe first.
- Door integrations with per-building keys.

## Later, not committed

- A native staff app, if the responsive admin is not enough.
- Reconsidering Exact for mobile once its documentation covers the gaps recorded in the mobile ADR.
- More payment providers.

## Open questions

- Where production runs. It is undecided, and AWS Amplify is being considered.
- Whether the oxfmt formatter sorts Tailwind classes. It is checked in phase 0.
- The minimum OS versions, iOS 18 and Android 10, against the real distribution of users.
