# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A Uniswap v4 hook (Solidity, Foundry) that only accepts swaps committed to in an earlier block, so an attacker who sees your order cannot sandwich it. Bonded commit-reveal. Unaudited.

- Homepage: https://commit-reveal-dark.pages.dev
- Source: https://github.com/nirholas/commit-reveal-dark
- Primary language: Solidity
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/hooks/CommitRevealDarkHook.sol`: the hook. `src/base/`: `ForgeHook`, `PoolConfigurable` (per-pool terms fixed before initialization). `src/libraries/Chains.sol`: known `PoolManager` addresses.
- `test/CommitRevealDarkHook.t.sol`: 25 tests against a real `PoolManager`. `test/invariant/CommitRevealDarkInvariant.t.sol`: stateful invariants for order flow and bond accounting. `test/utils/ForgeTest.sol`: the harness.
- `script/Deploy.s.sol`: mines the CREATE2 salt and deploys. `script/DeployLocal.s.sol`: local deployment.
- `web/`: the site source. `node web/build.mjs` writes `web/dist`.
- `docs/`: deploying and integrating notes. `hook.json`: the manifest `specURI()` points at, including the ABI. Update it when the contract's public surface changes.
- `lib/`: git submodules. Clone with `--recurse-submodules`.

## Setup

```bash
git clone --recurse-submodules https://github.com/nirholas/commit-reveal-dark
cd commit-reveal-dark
```

No npm install is needed. Foundry is required for the contracts; Node is only used for `node web/build.mjs`.

## Commands

| Task | Command |
|---|---|
| build contracts | `forge build` |
| test (26 tests) | `forge test` |
| build the site | `node web/build.mjs` |

Run `forge test` before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of skipping it.

## Hook rules

- The hook's callbacks are fixed by the low 14 bits of its address (mask `0x1080`). Changing `getHookPermissions()` changes the salt that must be mined.
- Bonds are native currency held by the hook. Do not describe the hook as holding no funds.
- Forfeited bonds are paid only to the pool's `beneficiary`, fixed in `Config` before the pool exists and never changeable. `distributeForfeited(key)` is permissionless to trigger but takes no recipient: never add a caller-chosen destination, and keep `test_aStrangerCannotRedirectTheForfeitedPot` and `invariant_forfeitedBondsOnlyReachTheBeneficiary` passing. The hook does not identify liquidity providers itself; do not claim it pays them directly.
- It is unaudited.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/commit-reveal-dark/issues
- Questions and ideas: https://github.com/nirholas/commit-reveal-dark/discussions
- Security issues: report privately at https://github.com/nirholas/commit-reveal-dark/security/advisories/new, never in a public issue.
