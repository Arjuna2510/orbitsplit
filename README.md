# OrbitSplit — split a group bill on Stellar in one transaction

**Live demo:** https://arjuna2510.github.io/orbitsplit/ (Stellar **testnet**, no real funds)

Dinner, rent, a creator payout run: add everyone who should get paid, set their
shares, and OrbitSplit settles all of them **atomically** with one
multi-operation Stellar transaction. Stellar transactions can carry up to 100
operations, so one payment per recipient goes into a single transaction — the
split lands for everyone or for no one. One fee, one hash as the receipt,
~5-second finality.

## How it works

1. The page generates a demo keypair in your browser (stored only in
   `localStorage`) and funds it with testnet XLM from Friendbot.
2. You add recipient addresses + share percentages and a total amount.
3. OrbitSplit builds one transaction with one operation per recipient:
   `payment` for existing accounts, `createAccount` for unfunded ones (so a
   first-time recipient still gets paid in the same atomic split), plus a
   text memo describing the bill.
4. It signs locally with the Stellar JS SDK and submits to Horizon testnet,
   then links the receipt on Stellar Expert.

## Proof it runs on Stellar (testnet)

A real 50/30/20 split of 90 XLM settled in one transaction with 3 operations:

- Tx hash: `74f3f4cbbaa5d1e3a48905c33b624bb752cddf2030abf03b643e1dfb98240146`
- Ledger: 6203429 · memo: `Team dinner split` · successful: true
- Ops: createAccount 45 XLM → `GBO3JRR7…`, 27 XLM → `GC7L4SGN…`, 18 XLM → `GBRLMKXZ…`
- Explorer: https://stellar.expert/explorer/testnet/tx/74f3f4cbbaa5d1e3a48905c33b624bb752cddf2030abf03b643e1dfb98240146

## How to run

No build step. Either open the live demo above, or:

```bash
git clone https://github.com/Arjuna2510/orbitsplit.git
cd orbitsplit
python3 -m http.server 8000   # then open http://localhost:8000
```

The only dependency is `@stellar/stellar-sdk` loaded from CDN; all network
calls go to `horizon-testnet.stellar.org` and `friendbot.stellar.org`.

## Honest status / roadmap

- Working: demo wallet + Friendbot funding, share validation, atomic
  multi-op settlement (payment + createAccount), memo receipt, explorer link.
- Not yet: mainnet mode, Freighter/Varial wallet connect, non-native assets
  (USDC etc.), shareable split links/QR, recurring splits. These are the
  natural next steps; the transaction-building core already supports them.

Built for **Stellar Hacks: Full Orbit** (DoraHacks, Dec 2026).
