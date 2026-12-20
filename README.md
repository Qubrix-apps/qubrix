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

## How Qubrix works

| Part | What it does |
| :--- | :--- |
| Deposit | Tokens go from your wallet into the pool and become a private note: a commitment in a Merkle tree that only you can open |
| Open a position | A proof shows you own enough notes. The pool mints the Uniswap V3 position itself, so the NFT belongs to the contract and not to your wallet |
| Manage | Increase, decrease, collect fees or close. Whatever a position pays out returns to your private balance as notes |
| Relayers | A relayer sends the transaction and pays the gas, so your wallet is not the sender. Its fee is inside the proof and it cannot change anything |
| Withdraw | Notes become public tokens again, at any address you choose |
| Platform fee | 10% of the trading fees you collect, nothing on the principal. It is fixed in the contract |

Qubrix runs on Robinhood Chain mainnet (4663). The `ShieldedPool` is at
[`0xb09282Fb7ba57811299096c022d69764f149022d`](https://robinhoodchain.blockscout.com/address/0xb09282Fb7ba57811299096c022d69764f149022d).
