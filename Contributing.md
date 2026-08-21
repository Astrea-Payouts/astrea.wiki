# Contributing

Full source of truth: [CONTRIBUTING.md](https://github.com/Astrea-Payouts/astrea/blob/main/CONTRIBUTING.md). This page summarizes it for quick reference.

All participation is covered by the [Code of Conduct](https://github.com/Astrea-Payouts/astrea/blob/main/CODE_OF_CONDUCT.md). Found a security issue instead of a bug? See [SECURITY.md](https://github.com/Astrea-Payouts/astrea/blob/main/SECURITY.md) — please don't open a public issue for it.

## Before you start

- Read the [Home](Home) page and [Architecture](Architecture) for what Astrea is and how it's built.
- Check the [Product Build Plan](Product-Build-Plan) (and [Contracts Build Plan](Contracts-Build-Plan) if you're working on the escrow contract) for the current phase and task list. Every GitHub issue traces back to a coded task there.

## Local setup

**Fork the repo first** — you won't have push access to `Astrea-Payouts/astrea` directly.

```bash
git clone https://github.com/<your-username>/astrea.git
cd astrea
git remote add upstream https://github.com/Astrea-Payouts/astrea.git
cd apps/web
npm install
cp .env.example .env
```

Fill in `.env` following `.env.example` — a free Supabase project covers the database, and a **testnet** Trustless Work API key from [dapp.trustlesswork.com](https://dapp.trustlesswork.com) covers the rest. Leave `NEXT_PUBLIC_STELLAR_NETWORK=testnet` and `ALLOW_MAINNET=false`.

```bash
npm run dev          # start the dev server
npm run test          # run the test suite (Vitest)
npm run lint           # Biome check
npm run typecheck   # tsc --noEmit
npm run build          # production build
```

To exercise anything wallet-related you'll need one of Freighter, Albedo, xBull, or LOBSTR, **set to testnet**.

## Code quality — enforced, not optional

- **Pre-commit**: `lint-staged` runs Biome on staged files automatically.
- **Commit messages**: must follow [Conventional Commits](https://www.conventionalcommits.org) — enforced locally and again in CI.
- **CI**: every PR runs lint, typecheck, test, and build. All four must pass before merge.

## Opening a PR

1. Branch off your fork's `main`, push it, open the PR against `Astrea-Payouts/astrea:main`.
2. Reference the issue you're working on (`Closes #123`).
3. Keep it scoped to the linked task — file a separate issue for anything else you notice.
4. If your change touches money movement, say so explicitly and how you verified it on testnet — these get extra review.
5. Update docs alongside code — a wrong doc is worse than no doc.

## Where to ask questions

- Open a [GitHub Discussion](https://github.com/Astrea-Payouts/astrea/discussions) or an issue with the `question` label.
- Message the maintainers on Telegram: [@cLamberti](https://t.me/cLamberti) or [@Dmong04](https://t.me/Dmong04).

## Related

- [FAQ](FAQ)
- Full details: [CONTRIBUTING.md](https://github.com/Astrea-Payouts/astrea/blob/main/CONTRIBUTING.md)
