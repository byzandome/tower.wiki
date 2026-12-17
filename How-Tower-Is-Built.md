# How Tower is built

This page explains the shape of the system and the reasons behind it. Each decision has a short record in [docs/adr](https://github.com/byzandome/tower/tree/main/docs/adr). Nothing here is implemented yet; it is the agreed design.

## One repository, five deliverables

```
apps/api        NestJS + Fastify, REST and OpenAPI, Better Auth, pg-boss
apps/web        Next.js, for clients
apps/admin      Next.js, for administrators and staff (responsive)
apps/ios        Swift, SwiftUI and TCA, iOS 18+
apps/android    Kotlin, Jetpack Compose and MVI, Android 10+
packages/       API contract and generated client, design tokens, i18n catalog, config
```

A change to the contract, the design tokens or the strings lands together with every client in one pull request. Tooling is pinned with mise, orchestrated by pnpm and Turborepo, and checked with oxlint and oxfmt. Xcode and Gradle keep their own build systems; Turborepo only wraps them as tasks.

## The API

A modular monolith: one deployable, split by bounded context (identity, catalog, booking, credits, requests, content, compliance). Each context has domain, application and infrastructure layers, and the domain layer imports nothing from the framework.

- **Contract:** REST described by OpenAPI. Clients for Swift, Kotlin and TypeScript are generated from it, and CI fails if they drift.
- **Database:** PostgreSQL with Drizzle. Reservations that must not overlap are protected by an exclusion constraint on a time range, so the guarantee holds under concurrent requests.
- **Background work:** scheduled and delayed jobs run on PostgreSQL through pg-boss, so v1 needs no Redis. Reservation states are derived from time instead of being swept by a timer.
- **Real time:** Server-Sent Events feed the live queues that staff work from.
- **Notifications:** email and push go through ports. Push uses APNs for iOS and FCM for Android.

## Identity and access

One login per person, handled by Better Auth running inside the API on the same database. Web and admin use cookie sessions; the native apps use bearer tokens. Permissions are role-based, scoped to an organization or a building, and editable by each organization. People join by invitation, or by asking to join and being approved. The platform super-admin operates the instance and sees customer data only through audited support access.

## Multi-organization from the start

Every record belongs to one organization and every query is scoped by it. Adding this later would touch every table and report, so it is part of the data model from day one.

## Mobile is native

The iOS and Android apps are written natively. iOS is built first; Android follows once the API and design are stable. The native apps serve clients only in v1. Staff screens, such as kitchen and valet queues and QR validation, live in the responsive admin web.

Alternatives were evaluated and recorded: Expo with React Native, Flutter, Kotlin Multiplatform and Exact. Exact was rejected for now because its documentation did not cover push notifications, secure storage, internationalisation, image upload or date pickers, and its real-time streams were web-only. See the [mobile ADR](https://github.com/byzandome/tower/blob/main/docs/adr/0010-native-mobile-apps.md).

## One source for contracts, design and text

With five clients on three technologies, copying drifts. So:

- The OpenAPI spec generates the clients.
- A design-token package emits CSS, Swift and Kotlin.
- One translation catalog (Spanish and English) is converted to each platform's string format.

## Privacy and audit

Compliance is part of v1, aimed at the Mexican LFPDPPP and the GDPR: versioned privacy notices with recorded consent, data subject requests (access, export, deletion or anonymisation that keeps the credit ledger intact), retention with scheduled purges, and an immutable audit record of sensitive actions. Card data is never stored; only payment-provider tokens are.

## Deployment

Undecided on purpose. Tower stays agnostic and must not leak a provider into the code. AWS Amplify is under consideration for the Next.js apps; the API with its jobs and live streams does not fit Amplify Hosting and would need a container host.
