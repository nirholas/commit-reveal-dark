# CommitRevealDark

CommitRevealDark is a Uniswap v4 hook (Solidity, Foundry) that refuses any swap that was not committed to, with a bond, at least one block earlier, so a sandwich attacker who sees your order cannot react to it inside the pool. It is a commit-reveal scheme: nothing is hidden, seeing the order just stops being useful. **Unaudited.**

- **Site:** https://commit-reveal-dark.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/CommitRevealDarkHook.sol`](src/hooks/CommitRevealDarkHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
|---|---|
| Callbacks | `afterInitialize`, `beforeSwap` (address mask `0x1080`) |
| Swaps | Every swap must match a standing commitment: the hook recomputes `keccak256(poolId, zeroForOne, amountSpecified, sqrtPriceLimitX96, salt)` from the swap that arrived, reading the salt from `hookData` (exactly 32 bytes). No match, `NotCommitted`. |
| Liquidity | Unchanged. Adding and removing liquidity is not hooked. |
| Pool fee and price | Unchanged. The hook returns a zero delta and no fee override. |
| Commitments | `commit(key, hash)` with `msg.value` equal to the pool's bond (native currency). Revealable from `delayBlocks` blocks later until `ttlBlocks` blocks after the commitment. |
| Bond | Returned to the committer when the commitment is used. If it expires unused, anyone can `sweepExpired` it into the pool's `forfeited` balance. |
| Forfeited bonds | Paid to the pool's `beneficiary`, fixed in its configuration before the pool exists. Anyone can trigger the payout with `distributeForfeited(key)`; nobody can choose where it goes. |
| Where funds sit | In the hook: the bonds of standing commitments, then forfeited bonds until `distributeForfeited` pays them to the beneficiary. |
| Admin | No owner, no pause switch, no upgrade path. Pool parameters, including the beneficiary, are fixed at initialization. |

## How it works

Sandwiching works because of a timing asymmetry, not because of secrecy. Your order is visible before it executes, and an attacker can construct and place their own transactions after seeing it. Every defence that hides the order attacks the wrong half of that: encrypted mempools, private relays and threshold schemes all try to stop the attacker seeing, which is hard, needs new infrastructure, and fails the moment one relay defects.

This attacks the other half. If the pool accepts only swaps that were committed to at least one block earlier, then an attacker who sees your order cannot act on it in the pool, because their own reaction would need a commitment made before they knew there was anything to react to. Seeing the order stops being useful.

Nothing has to be hidden, and nothing has to be trusted. A commitment is a hash of the swap's parameters and a salt, so it reveals nothing until it is used. Revealing means simply making the swap: the hook recomputes the hash from what actually arrived and requires it to match a commitment that is old enough, unused and unexpired.

A commitment that does not match is not a swap this pool will accept. Commitments carry a bond, and this is the part that makes the scheme cost something to abuse. Without it, a trader would commit to every order they might want at every size, then reveal the one they liked, which is a free option on the pool paid for by nobody.

The bond is returned in full when the commitment is used and forfeited to the pool when it expires unused, so keeping options open is exactly as expensive as the options are worth to you. The cost of all this is two transactions and a delay of at least one block, and that is the honest trade. A pool wearing this hook is not for the impatient; it is for flow large enough that being sandwiched costs more than waiting a block.

Forfeited bonds go to a beneficiary fixed in the pool's configuration, before the pool exists, alongside the bond and the delay. Anyone may trigger the payout, but nobody can choose where it goes: the destination is part of the pool's terms, so the liquidity providers who join it know in advance who the abandoned options are paid to.

## Prior art

Commit-reveal is old, and appears on-chain in ENS registration, in sealed-bid auctions and in the sandwich-resistant AMM designs that reorder within a block. Encrypted mempools (Shutter, SUAVE, threshold schemes) attack the same problem by hiding the order. Requiring every swap in a pool to have been committed in an earlier block, so that seeing an order is useless rather than impossible, is the contribution here.

## Where it does not help

Two transactions and a block of delay on every trade, which rules the pool out for anything latency-sensitive and makes it unusable through routers that will not forward the salt. It does not stop an attacker who commits speculatively every block and reveals when they see something worth reacting to: the bond makes that expensive rather than impossible, and a pool that sets the bond too low is not protected, it is inconvenient. Finally, a reveal carries its salt in the clear, so an observer can copy it and execute your trade ahead of you. That is a denial rather than a theft, since the copier pays for the swap and the bond still returns to whoever committed, but a trader who is being griefed this way has no recourse beyond committing again.

## Using it

Terms are set per pool, before the pool exists. `delayBlocks` is the number of blocks that must pass between committing and revealing (at least 1, else `InvalidDelay`). `ttlBlocks` is how long a commitment lives, counted from the block it was made in, and must exceed `delayBlocks` (else `InvalidTtl`). `bond` is the native-currency amount every commitment must carry, in wei. `beneficiary` is where forfeited bonds are paid: it cannot be the zero address (else `InvalidBeneficiary`), it must be able to receive native currency, and it can never be changed, so pick an address that will pass the bonds on to the pool's liquidity providers, such as a fee distributor or the pool creator's multisig.

```solidity
hook.configure(
    key,
    CommitRevealDarkHook.Config({delayBlocks: 2, ttlBlocks: 50, bond: 0.01 ether, beneficiary: lpDistributor})
);
poolManager.initialize(key, startingSqrtPriceX96);   // reverts PoolNotConfigured if you skipped configure
```

A trade is then two transactions, at least `delayBlocks` blocks apart:

```solidity
// 1. Commit. The hash covers the pool, direction, size, price limit and a secret salt.
bytes32 salt = keccak256("pick a random 32-byte secret");
bytes32 c = hook.commitmentHash(key.toId(), zeroForOne, amountSpecified, sqrtPriceLimitX96, salt);
hook.commit{value: 0.01 ether}(key, c);

// 2. Reveal by swapping, passing the salt as hookData. The bond is refunded to the committer.
poolManager.swap(key, SwapParams(zeroForOne, amountSpecified, sqrtPriceLimitX96), abi.encode(salt));
```

The router that carries the swap must forward `hookData` unchanged. The commitment does not include the trader's address, because the hook only sees the router as the caller; the salt is what ties a commitment to its author.

### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `delayBlocks` | `uint32` | Blocks between commit and earliest reveal. At least 1. |
| `ttlBlocks` | `uint32` | Blocks after which an unused commitment expires. Greater than `delayBlocks`. |
| `bond` | `uint128` | Wei each commitment must carry. Zero is accepted, which removes the cost of abuse. |
| `beneficiary` | `address` | Where forfeited bonds are paid. Not the zero address. Fixed for the life of the pool. |

## What it reverts with

| Error | Meaning |
| --- | --- |
| `AlreadyCommitted()` | This commitment already exists. Vary the salt. |
| `Expired(uint256)` | The commitment has expired and its bond is forfeited. |
| `InvalidBeneficiary()` | Forfeited bonds need somewhere to go. The zero address would burn them. |
| `InvalidDelay()` | A delay of zero would let somebody commit and reveal in the same block, which is no protection at all. |
| `InvalidTtl()` | The time to live must exceed the delay, or a commitment expires before it may be used. |
| `NotCommitted(bytes32)` | The swap does not match any standing commitment. |
| `NotExpiredYet(uint256)` | The commitment has not expired, so its bond cannot be swept. |
| `NothingToWithdraw()` | There is nothing to withdraw. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `TooSoon(uint256)` | The commitment is not old enough to be revealed yet. |
| `WrongBond(uint256)` | The bond sent does not match what the pool requires. |
| `WrongPool()` | The commitment was made for a different pool than the one named. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # CommitRevealDark
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # mev, anti-sandwich, commit-reveal, order-flow, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/commit-reveal-dark
cd commit-reveal-dark
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). Tested with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Tested against a real `PoolManager` with 25 unit tests and a stateful invariant suite (Foundry 1.10.1, 2026-12-10). No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### How does CommitRevealDark stop sandwich attacks?

It attacks the timing, not the visibility. A swap is only accepted if a matching commitment was made at least `delayBlocks` blocks earlier. An attacker who sees your reveal in the mempool would need a commitment made before they knew about your order, so reacting to it inside this pool is not possible.

### What does a commitment contain?

A hash of the pool id, swap direction, `amountSpecified`, price limit and a salt, plus a bond sent with the transaction. The hash reveals nothing without the salt. The hook recomputes the hash from the swap that actually arrives, so a swap that differs in any parameter does not match.

### What is the bond for?

Without a cost, a trader could commit to many sizes and reveal only the one they like. The bond is refunded in full when a commitment is used and forfeited to the pool when it expires unused. The README states that a bond set too low does not protect the pool.

### How do I reveal a commitment?

Make the swap itself, with the 32-byte salt as `hookData`. The router must forward `hookData` unchanged, otherwise the swap will not match and reverts `NotCommitted`.

### What does it cost the trader?

Two transactions and a delay of at least `delayBlocks` blocks on every trade. It is not suited to latency-sensitive flow.

### Can someone copy my reveal?

Yes. A reveal carries its salt in the clear, so an observer can copy it and execute your swap first. The contract notes that this is a denial and not a theft: the copier pays for the swap and the bond still returns to whoever committed.

### Who can take the forfeited bonds?

Nobody who calls for them. Forfeited bonds go to the `beneficiary` fixed in the pool's configuration before the pool existed, alongside the bond and the delay. `distributeForfeited(key)` is callable by anyone, but the caller only names the pool: the payout always goes to that pool's beneficiary, and the caller receives nothing. If the beneficiary refuses the transfer the call reverts and the pot stays in the hook. The hook does not track individual liquidity providers itself, so the beneficiary is the address the pool creator chose to pass the bonds on to them.

### Is it audited?

No. Nobody outside this repository has reviewed it. Read the contract and `test/CommitRevealDarkHook.t.sol` first.

### How do I run the tests and deploy it?

`forge test` runs the suite (26 tests, 25 unit tests and one stateful invariant suite, passed with Foundry 1.10.1 on 2026-12-10). To deploy, set `PRIVATE_KEY` and run `forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast`. The script looks up the chain's `PoolManager`, mines the CREATE2 salt for the `0x1080` address bits and deploys.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/commit-reveal-dark/issues) or [start a discussion](https://github.com/nirholas/commit-reveal-dark/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
