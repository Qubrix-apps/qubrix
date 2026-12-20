<div align="center">

<img src="banner.png" alt="Qubrix" width="100%">

**Private liquidity on Uniswap V3.**

Provide liquidity on Robinhood Chain without linking your positions to your wallet, and still earn the trading fees.

<p>
  <a href="https://qubrix-apps.vercel.app"><img src="https://img.shields.io/badge/Site-qubrix--apps.vercel.app-7cc8ff?style=flat-square&labelColor=060b13" alt="Site"></a>
  <a href="https://robinhoodchain.blockscout.com/address/0xb09282Fb7ba57811299096c022d69764f149022d"><img src="https://img.shields.io/badge/Robinhood_Chain-4663-7cc8ff?style=flat-square&labelColor=060b13" alt="Robinhood Chain 4663"></a>
  <a href="https://github.com/Qubrix-apps/contracts#reproduce-the-build"><img src="https://img.shields.io/badge/bytecode-reproducible-7cc8ff?style=flat-square&labelColor=060b13&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/Qubrix-apps/circuits"><img src="https://img.shields.io/badge/zero--knowledge-Groth16-7cc8ff?style=flat-square&labelColor=060b13" alt="Groth16"></a>
  <img src="https://img.shields.io/badge/non--custodial-yes-7cc8ff?style=flat-square&labelColor=060b13" alt="Non-custodial">
</p>

</div>

---

Liquidity provision on a public chain is open by default: anyone can look up a wallet, see every position it has opened and
copy its strategy. Qubrix changes that default. You deposit into a shielded pool, and from then on every action is
authorised by a zero-knowledge proof instead of by your wallet. The positions still live on Uniswap V3 and earn real
trading fees, but the contract owns them and nothing on chain links them to you.

Qubrix is non-custodial. A smart contract holds the assets and only a proof made with your keys can spend them. Your keys
are made in your browser and are never sent anywhere. The contract has no upgrade path, and its owner can pause deposits
and set limits but cannot take funds or block an exit.

> Qubrix is experimental software and has not been audited by an outside firm. Mainnet runs a guarded launch with a deposit
> limit and a TVL limit per token.

## How Qubrix works

| Part | What it does |
| :--- | :--- |
| Deposit | Tokens go from your wallet into the pool and become a private note: a commitment in a Merkle tree that only you can open |
| Open a position | A proof shows you own enough notes. The pool mints the Uniswap V3 position itself, so the NFT belongs to the contract and not to your wallet |
| Manage | Increase, decrease, collect fees or close. Whatever a position pays out returns to your private balance as notes |
| Relayers | A relayer sends the transaction and pays the gas, so your wallet is not the sender. Its fee is inside the proof and it cannot change anything |
| Withdraw | Notes become public tokens again, at any address you choose |
| Platform fee | 10% of the trading fees you collect, nothing on the principal. It is fixed in the contract |

Qubrix runs on Robinhood Chain mainnet (4663).

## Launch limits

| Token | Per deposit | TVL limit |
| :--- | ---: | ---: |
| WETH | 1 | 10 |
| USDG | 1,000 | 10,000 |

These are the values read from the chain when the repositories were prepared. The owner of the contract can change them at
any time, and `0` means no limit. [What the owner can and cannot do](https://github.com/Qubrix-apps/contracts#what-the-owner-can-do)

## Repositories

The app itself is not public. These repositories hold everything that you can read, run and check.

| Repository | What it holds |
| :--- | :--- |
| [contracts](https://github.com/Qubrix-apps/contracts) | The pool and the two verifiers, their artifacts and a script that rebuilds the bytecode and compares it with the chain |
| [circuits](https://github.com/Qubrix-apps/circuits) | The Circom circuits, the ceremony keys and a check that the keys are inside the verifiers |
| [docs](https://github.com/Qubrix-apps/docs) | How each part of Qubrix works, and what stays private |
| [interfaces](https://github.com/Qubrix-apps/interfaces) | The ABI and the contract addresses, as JSON and typed constants |
| [verify](https://github.com/Qubrix-apps/verify) | Checks that an address runs the Qubrix contracts |
| [api](https://github.com/Qubrix-apps/api) | The public read API: pools, liquidity, pool facts and health |

## Contracts on Robinhood Chain

| Contract | Address |
| --- | --- |
| ShieldedPool, the pool | [`0xb09282Fb7ba57811299096c022d69764f149022d`](https://robinhoodchain.blockscout.com/address/0xb09282Fb7ba57811299096c022d69764f149022d) |
| SpendVerifier, Groth16 verifier of the `spend` circuit | [`0x89a0a54BEE97Dc19b3c66c91FE5325a0252f923C`](https://robinhoodchain.blockscout.com/address/0x89a0a54BEE97Dc19b3c66c91FE5325a0252f923C) |
| PositionVerifier, Groth16 verifier of the `position` circuit | [`0xD4e5386c08e9283072433148b7AAE9a36b0521bE`](https://robinhoodchain.blockscout.com/address/0xD4e5386c08e9283072433148b7AAE9a36b0521bE) |

All addresses: [Robinhood Chain](https://github.com/Qubrix-apps/interfaces/blob/main/deployments/4663.json) · `git clone https://github.com/Qubrix-apps/contracts && cd contracts && npm ci && node scripts/reproduce.mjs --rpc` rebuilds each one and compares it with its chain.
