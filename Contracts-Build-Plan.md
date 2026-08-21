# Contracts Build Plan

Full source of truth: [docs/contracts-build-plan.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/contracts-build-plan.md). This page summarizes it for quick reference.

The escrow contract, on its own: a custom Soroban smart contract (Rust) in `contracts/soroban` — the on-chain guarantee the rest of the product is built on top of. See [Architecture](Architecture) for the ADRs behind the role model, and [Product Build Plan](Product-Build-Plan) for the frontend/backend that calls this contract.

## Phases

| Phase | Focus | Status |
| --- | --- | --- |
| **0 — Spike** | Validate the role model end-to-end on testnet (initialize → fund → approve → release → dispute → resolve): judge as both approver and release-signer, funder can't withdraw once escrowed, winner's address supplied at release | ✅ Done — see [spikes/k01-soroban-escrow](https://github.com/Astrea-Payouts/astrea/tree/main/spikes/k01-soroban-escrow) |
| **1 — Production contract** | Extend the single-milestone spike into the production multi-milestone design (one contract per event, N independently approvable/releasable prize milestones), full test suite, testnet vertical-slice demo | In progress |
| **2 — Hardening (before mainnet)** | Security review (ideally external audit, at minimum a careful internal pass against known Soroban pitfalls — reentrancy, integer overflow, auth bypass), treasury/signer key custody review, optional formal verification/fuzz testing | Not started — **mandatory gate before any mainnet deployment** |

## Sequencing rules

1. The Phase 0 spike gates everything else — if it had falsified the role-model assumption, the plan would change while changing it was still cheap.
2. The multi-milestone production contract (Phase 1) is a real rewrite of the spike's single-milestone shape, not an incremental patch.
3. The security pass (Phase 2) is mandatory before any mainnet deployment, regardless of how much testnet usage has accumulated by then.

## Related

- [Architecture](Architecture) — the role model (organizer never in the payout path, judge as approver + release-signer) this contract implements
- [Product Build Plan](Product-Build-Plan) — the frontend/backend built against this contract via `EscrowClient`
