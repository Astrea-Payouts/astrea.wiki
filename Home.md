# Astrea

**Escrow-backed prize payouts for hackathons, bounties, and community challenges. Funds are locked on-chain before the event starts, using Stellar smart escrows.**

Astrea puts prize money on-chain before a competition starts. Organizers fund a multi-release smart escrow on Stellar; participants can verify the prizes exist before investing their time; winners are paid in USDC as soon as judges approve.

*The name comes from Astraea, the Greek goddess of justice associated with the constellation Virgo.*

## The problem

Hackathon and bounty programs share a common promise — win, and you get paid. That promise breaks more often than it should:

- Prize pools are announced without ever being fully backed.
- Winners wait weeks or months for payment after the event ends.
- Payouts happen through manual transfers with no public record.
- Participants, often students and early-career builders, have no recourse when payment doesn't arrive.

The people with the least leverage in the process carry most of the risk.

## The approach

Astrea inverts the usual trust model:

- **Locked before launch.** An event cannot go live unless the escrow balance covers every prize.
- **Verifiable by anyone.** The public event page links directly to the escrow contract, so participants can audit the pool before committing their time.
- **Fast payouts.** A judge's approval and release settle in seconds; USDC reaches the winner's wallet immediately after.
- **Non-custodial.** Astrea never holds the funds. Every transaction is signed client-side by the party who owns it.
- **Fully auditable.** Every movement of funds has a transaction hash and a public explorer link.

## How it works

1. **Organizer creates an event** — prizes, amounts (USDC), judges, and deadlines.
2. **Organizer funds the escrow** — one multi-release escrow per event, one milestone per prize. The event goes live only once it is fully funded.
3. **Participants register and submit** — wallet and USDC trustline are verified at registration, not at payout time.
4. **Judges approve and release** — the winner is not known when the prize pool is locked, so the winner's address is supplied at release time. The judge approves and releases each prize directly to the winner's wallet, with no forwarding step.
5. **Everything stays on the record** — winners, amounts, and transaction hashes are published on the public event page.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (App Router), TypeScript (strict), internationalized (English + Spanish) |
| Backend | Go (`services/core-go`) |
| UI | Tailwind CSS + shadcn/ui |
| Wallets | Stellar Wallets Kit (Freighter, Albedo, xBull, LOBSTR today — more in progress, see [Product Build Plan](Product-Build-Plan)) |
| Escrows | Custom Soroban smart contract (`contracts/soroban`, Rust) |
| ORM | Prisma + PostgreSQL |
| Database hosting | Supabase |
| Blockchain | Stellar testnet · USDC |
| CI/CD | GitHub Actions · Vercel |

## Wiki contents

- **[Architecture](Architecture)** — system design, principles, and Architecture Decision Records (ADRs)
- **[Product Build Plan](Product-Build-Plan)** — the phased task list behind `apps/web` and `services/core-go`
- **[Contracts Build Plan](Contracts-Build-Plan)** — the escrow smart contract's own build plan
- **[Contributing](Contributing)** — how to pick up a task and open a pull request
- **[FAQ](FAQ)** — common questions

## Repository

Everything here summarizes and links back to the canonical docs in the repository, which are the source of truth:

- [README.md](https://github.com/Astrea-Payouts/astrea/blob/main/README.md)
- [docs/architecture.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/architecture.md)
- [docs/build-plan.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/build-plan.md)
- [docs/contracts-build-plan.md](https://github.com/Astrea-Payouts/astrea/blob/main/docs/contracts-build-plan.md)
- [CONTRIBUTING.md](https://github.com/Astrea-Payouts/astrea/blob/main/CONTRIBUTING.md)
