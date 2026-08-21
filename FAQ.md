# FAQ

### What wallets does Astrea support today?

Freighter, Albedo, xBull, and LOBSTR, via [Stellar Wallets Kit](https://github.com/Creit-Tech/Stellar-Wallets-Kit). Stellar Wallets Kit ships 16 wallet modules in total — expanding support to the rest (Rabet, Hana, Klever, D'CENT, OneKey, HotWallet, Bitget, CactusLink, Fordefi, Ledger, Trezor, WalletConnect) is tracked as task `K05` in the [Product Build Plan](Product-Build-Plan).

### Is Astrea on mainnet?

No — Astrea runs on Stellar **testnet** by default. Mainnet is a deliberate, explicitly gated change (`ALLOW_MAINNET` must be set) that only happens after the escrow contract's mandatory security pass — see [Contracts Build Plan](Contracts-Build-Plan) Phase 2.

### Does Astrea ever hold user funds?

No. Astrea is non-custodial by design (see [Architecture](Architecture), Principle 1) — every money-moving operation is signed client-side by the party who owns it (organizer funds, judge approves/releases). The backend only ever builds unsigned transactions; it never holds a private key.

### What languages does the UI support?

English and Spanish, via `next-intl` with locale-prefixed routing (`/en`, `/es`). New UI work adds strings in English by default; translation quality for Spanish is swept and verified by a dedicated, bilingual-fluency-required task (`U16` in the [Product Build Plan](Product-Build-Plan)) rather than requiring every contributor to be bilingual.

### Why a custom escrow contract instead of a third-party escrow provider?

See ADR-001 in [Architecture](Architecture) — mainly so the winner's address can be supplied at release time (no custody window, no forwarding transaction) and so there's no third-party protocol fee or uptime dependency on the money-critical path. The trade-off is that Astrea owns the contract's audit burden, mitigated by testnet validation and a mandatory security pass before mainnet.

### Can the organizer take back or redirect the prize money after funding?

No — this is a structural guarantee, not just a policy. See ADR-003 in [Architecture](Architecture): the organizer's address appears in no function that can move escrowed funds. Only the judge (as both `approver` and `release_signer`) can approve and release, and this has been verified on testnet — an organizer-signed release attempt is rejected both client-side and by the contract's own on-chain check.

### How do I report a security vulnerability?

Please don't open a public issue. See [SECURITY.md](https://github.com/Astrea-Payouts/astrea/blob/main/SECURITY.md) — use GitHub's private vulnerability reporting on this repo, or reach a maintainer directly on Telegram.

### How do I start contributing?

See [Contributing](Contributing) for the full local setup and PR process. Issues labeled `good first issue` are the easiest entry points.
