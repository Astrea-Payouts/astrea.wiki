# Product Build Plan

Full source of truth: [docs/build-plan.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/build-plan.md). This page summarizes it for quick reference — every task listed there becomes a GitHub issue with its code in the title (e.g. `[U11] QR code on public event page`).

Covers `apps/web` (Next.js frontend/BFF) and `services/core-go` (Go backend). The escrow contract has its own plan — see [Contracts Build Plan](Contracts-Build-Plan).

## Phases

| Phase | Focus | Status |
| --- | --- | --- |
| **0 — Spike** | De-risk before building: confirm the contract works, confirm target wallets can sign for it | Mostly done (K02 done; K03 wallet checks in progress) |
| **1 — Foundations** | Monorepo scaffold, CI, Postgres schema, env config, wallet connect, Sign-In With Stellar | Wallet connect (S05) done; rest in progress |
| **2 — Core system** | Event lifecycle, `EscrowClient`, build-sign-submit pipeline, real-time tracking, reconciliation, the vertical-slice demo that proves the product's core guarantee end-to-end | In progress |
| **Milestone** | Apply to GrantFox as maintainer, once Phases 0–2 prove the core promise works | Not yet reached |
| **3 — Product UI** | Event wizard, dashboards, judge panel, public event pages, QR sharing, PWA, i18n QA — **contributor backlog opens here** | Homepage shell (L00) done; open for contributors |
| **4 — Trust & edge cases** | Dispute flow, cancellation/refunds, notifications, E2E money-path tests | Not started |
| **5 — Hardening** | Security pass, observability | Not started |

## Sequencing rules

1. K02/K03 (spikes) happen before Phase 1 — cheaper to learn now that the app/backend can talk to the contract and target wallets can sign for it than after building on top of an untested assumption.
2. E05 (reconciliation) ships in the same phase as the first real money operation, never later.
3. The GrantFox application happens right after Phase 2, not after Phases 3–4 — those phases are the contributor-facing backlog the application is *for*, not a prerequisite to it.
4. E03's manual-start rule (an event never auto-activates, only an explicit admin action starts it) is part of the state machine from day one — U02 (organizer dashboard) has nothing to call without it.
5. Mainnet is out of scope for every task in this plan; it gets its own phase after real testnet usage, gated by the [Contracts Build Plan](Contracts-Build-Plan)'s security pass.

## Picking up a task

- Browse [open issues](https://github.com/Astrea-Payouts/astrea/issues) — each one traces back to a coded task in the build plan.
- Look for the `good first issue` label if you're new to the codebase.
- Every issue lists its phase, size, dependencies, and whether it's on the money path (extra review) or needs a screenshot / i18n placeholder (UI tasks).
- See [Contributing](Contributing) for local setup and PR expectations.

## Related

- [Architecture](Architecture) — the system design these tasks build toward
- [Contracts Build Plan](Contracts-Build-Plan) — the escrow contract's own, separate plan
