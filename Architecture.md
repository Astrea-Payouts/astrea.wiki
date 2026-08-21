# Architecture

Full source of truth: [docs/architecture.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/architecture.md). This page summarizes it for quick reference.

## Principles

1. **Non-custodial, always.** The server never touches private keys. Every money-moving operation follows: backend builds unsigned XDR → the owning role signs in their wallet → backend submits.
2. **The chain is the source of truth.** The database mirrors escrow state for UX and querying; a reconciliation job corrects drift by checking transaction hashes directly against Horizon. No money-related state is marked final without an on-chain confirmation.
3. **Escrow behind a client interface.** Backend code depends on an `EscrowClient` interface, not on raw contract calls scattered through the codebase — this keeps contract-calling logic testable and mockable without hitting testnet on every test run.
4. **Idempotent money operations.** Every escrow operation carries an idempotency key; retries are safe; partial failures (tx confirmed, DB write failed) are healed by reconciliation, never by manual fixes.
5. **Testnet by default.** Network and contract ID are environment configuration. Mainnet is a deliberate, gated change.

## System overview

- **Frontend** — Next.js App Router (`apps/web`), TypeScript strict, Tailwind + shadcn/ui. Wallet connectivity through Stellar Wallets Kit. Signs XDR client-side. Renders public event pages (SSR for shareability/SEO).
- **Backend** — Go service (`services/core-go`). Owns the event/prize state machine, participant registration, real-time tracking, the build-sign-submit transaction pipeline, and reconciliation. The only service that writes transactional state or calls the escrow contract.
- **Database** — Postgres. Mirror tables for events, prizes, participants, wallets, payouts, and an append-only op log for idempotency/auditability.
- **Escrow layer** — a custom Soroban smart contract (`contracts/soroban`): deploy, fund, approve, release, dispute, resolve-dispute. One escrow per event; one milestone per prize. The winner's address is supplied at `release` time, not fixed when the escrow is funded — release pays the winner directly, with no separate forwarding step.

```
┌─ Frontend (Next.js App Router) ───────────────────────────┐
│  Stellar Wallets Kit (Freighter / Albedo / xBull / LOBSTR)│
│  Event wizard · Judge panel · Public event pages          │
│  Client-side XDR signing — private keys never leave       │
│  the user's wallet                                        │
└───────────────┬───────────────────────────────────────────┘
                │ HTTP API
┌───────────────▼───────────────────────────────────────────┐
│  Backend (Go service — services/core-go)                  │
│  EscrowClient interface → Soroban contract calls          │
│  Event/prize state machine · Real-time tracking ·         │
│  Build-sign-submit tx pipeline · Idempotent operations    │
└───────┬──────────────────────────────┬────────────────────┘
        │                              │
┌───────▼────────────┐   ┌─────────────▼─────────────────────┐
│ Postgres            │   │ Stellar network (testnet)         │
│ (Supabase + Prisma) │   │ Custom Soroban escrow contract    │
│ Events, Prizes,     │◄──┤ (contracts/soroban) · USDC        │
│ Judges, Payouts —   │   │ Reconciliation against Horizon    │
│ mirror state        │   │                                  │
└────────────────────┘   └───────────────────────────────────┘
```

## Domain model (Postgres sketch)

```
Event       — id, organizerId, name, dates, status, escrowContractId, network, conditionsMetAt
Prize       — id, eventId, rank, amountUsdc, milestoneIndex, status, winnerWalletId, releaseTxHash
Judge       — id, eventId, walletAddress, displayName, status
Participant — id, eventId, walletId, submissionUrl, registeredAt
Wallet      — id, userId, address, usdcTrustlineVerifiedAt
Payout      — id, prizeId, txHash, amountUsdc, confirmedAt        (append-only audit log)
OpLog       — id, idempotencyKey, operation, payload, status      (idempotency + outbox)
```

## Architecture Decision Records (summary)

| ADR | Decision |
| --- | --- |
| **ADR-001** | Custom Soroban escrow contract, not a third-party escrow provider — the winner's address is supplied at release time, no custody window, no protocol fee, no external dependency on the money-critical path. Owning the contract means owning its audit burden, mitigated by testnet validation plus a mandatory security pass before mainnet. |
| **ADR-002** | Multi-release escrow, one milestone per prize — prizes resolve at different times (per-category judging, a dispute on one prize shouldn't block another), so each prize is an independently approvable/releasable milestone. |
| **ADR-003** | The organizer is never in the payout path — only the judge (as `approver` + `release_signer`) can move escrowed funds. This is what makes "the funds are locked and will pay out" a credible promise rather than one an absent organizer could break. Verified on testnet: an organizer-signed release attempt is rejected both client-side and on-chain. |
| **ADR-004** | USDC trustline is validated at registration *and* re-checked at winner assignment, not discovered for the first time at payout — the worst possible moment for it. |
| **ADR-005** | Connecting a wallet sets a UX session (an httpOnly cookie pointing at a `Wallet.id`), not an authorization boundary — no money-moving action ever trusts it, every escrow operation requires its own on-chain signature. As more account-linked, cross-device features ship (earnings history, persistent "my events" list, notifications), this session is being upgraded to Sign-In With Stellar (SEP-0043 `signMessage`) — additive, not a reversal of the non-custodial guarantee. |

See the [full architecture doc](https://github.com/Astrea-Payouts/astrea/blob/main/docs/architecture.md) for the complete reasoning, verification notes, key sequences (deploy+fund, release, reconciliation loop), security notes, and the failure-modes table.

## Related

- [Contracts Build Plan](Contracts-Build-Plan) — how the escrow contract itself gets built and hardened
- [Product Build Plan](Product-Build-Plan) — how the frontend/backend that calls this contract gets built
