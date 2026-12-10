# SUBMISSION DRAFT — Aevum Builder Challenge #1 (DoraHacks)

> STATUS: READY TO SUBMIT — deployed, source-verified, and demo run
> end-to-end on testnet (10 Dec 2026). Only the DoraHacks form submit
> itself remains, which needs a human DoraHacks account.

## Project

- **Title:** AevumPay — tUSD8 invoice escrow for stablecoin payments
- **Tagline:** One end-to-end stablecoin payment flow on Aevum testnet: invoice,
  escrow, confirm, release — in tUSD8, with expiry refunds.
- **Track / challenge:** Aevum Builder Challenge #1 (QDay.io / Aevum)
- **Team:** Solo — Januar (@januar / Tiannuryadins)

## Links

- **GitHub repo:** `github.com/Tiannuryadins/aevum-pay` (public, live since
  18 Nov 2026; MIT license).
- **Live demo (UI):** `app/index.html` (static; serve or host on GitHub Pages)
- **Contract (Aevum testnet):** `0x5859864930EE073C51EaB7d3d4BB2A51e80052D2` —
  https://explorer-test.qday.info/address/0x5859864930EE073C51EaB7d3d4BB2A51e80052D2
  (source verified, "Pass - Verified"; deploy tx
  `0xaf26534f116d024930c4cc9dd0a66a2d30c3d9af103076c48b9e7d7e62ccb6b0`,
  block 5346214)
- **Demo transactions (invoice #0, 0.50 tUSD8, all on the contract above):**
  approve `0x141017722a922175fae645f74dddbaf8051cc8b46c76e7dabecf3c3547e92e1a`,
  createInvoice `0x4e4a59c1236049a5719526edda5fe469cec02665e04c1c6517a0af03e189f65c`,
  fundInvoice `0xd044d6f01f39fc44192479ba4966b6e05c7d3363be508b0edec5a7d0bec05d96`,
  confirmDelivery `0xe95b2f50fe914ab7877a3cf3d6157b3ec95e41e9000f3db05b1d71075173a058`.
  Final state verified on-chain: invoice #0 status Released, payer 4.00
  tUSD8, merchant 1.00 tUSD8, escrow 0. (A first deployment at
  `0xBf1Ff7F12916485A3B482c07B17622109f7AB7fd` was superseded: its Cancun
  build emitted MCOPY in `getInvoice`, which the Aevum RPC rejects on
  eth_call; the live contract is the Shanghai build, which reads fine.)
- **Hackathon page:** https://dorahacks.io/hackathon/qday/detail

## Description (for the submission form)

AevumPay is a minimal invoice-escrow dApp for stablecoin payments on the QDay
Aevum testnet. A payer creates an invoice for a merchant in tUSD8 (QDay's
testnet USD stablecoin), approves the amount, and funds it into escrow. When
the payer confirms delivery, the escrow releases the tUSD8 to the merchant;
if the payer never confirms and the invoice expires, the payer can refund.
One contract, one flow, fully on-chain and verifiable.

Why escrow: it is the smallest payment primitive a merchant or an AI agent
actually needs — pay on delivery confirmation, with a refund path, no
custodian. The contract has no owner, no admin keys, no fees, and no
upgradeability: it can only move tUSD8 along the invoice lifecycle.

## Architecture

- `AevumPay.sol` — single-file, zero-dependency Solidity 0.8.30 escrow.
  Invoice lifecycle: Created → Funded → Released | Refunded | Cancelled.
  Reentrancy guard + checks-effects-interactions; only the payer can fund,
  confirm, refund, or cancel their invoice. Compiled with
  `evm_version = "shanghai"`: the Aevum RPC rejects the Cancun MCOPY
  opcode on `eth_call`, so the Shanghai build keeps all view functions
  readable (verified live via `getInvoice`).
- `tUSD8` — official QDay testnet stablecoin
  (`0x456569838f1d43009A91ebA4263147Afd7233483`, 6 decimals).
- `app/index.html` — single-file UI (MetaMask + ethers.js, no build step).
- `scripts/demo.sh` — reproducible CLI demo (cast) printing every tx hash.
- `test/AevumPay.t.sol` — 19 Foundry tests (happy path, refund, cancel,
  14 revert cases), all passing.

## Demo (short)

1. Payer (deployer) held 5 tUSD8 from the Discord `/faucet` drip
   (10 Dec 2026, 17:34 WIB).
2. Create invoice #0: merchant `0xafCda03810C1F06Ead618dd588dAE0d963Ab8674`,
   0.50 tUSD8, 1-hour expiry, memo `demo-order-001`.
3. Approve 0.50 tUSD8 → fund invoice (escrow holds 0.50 tUSD8).
4. Confirm delivery → merchant receives 0.50 tUSD8, escrow returns to 0.
5. Verified live on-chain: invoice #0 status Released (`getInvoice`
   returns status 2); payer 4.00 tUSD8, merchant 1.00 tUSD8
   (0.50 from this demo + 0.50 from the earlier demo on the superseded
   first deployment), escrow 0. Every step is a testnet transaction
   with an explorer link — see Links above.

Reproduce: `bash scripts/demo.sh 0x5859864930EE073C51EaB7d3d4BB2A51e80052D2` (see README).

## Technologies

Solidity 0.8.30, Foundry (forge/cast), QDay Aevum testnet (EVM, chain 44005),
tUSD8 ERC-20, ethers.js v6, Blockscout source verification.

## Known constraints (honest)

- Testnet demo contract, not audited; not for mainnet use.
- Single-flow scope by design. x402 / ERC-4337 / ERC-8004 are listed by QDay
  as Phase 1.5-live but without published endpoints/addresses at build time,
  so this entry does not claim them.
- Demo video: the required deliverable is a short demo; a 3–5 minute live
  presentation is only needed if selected as a Top 5 finalist (Demo Day
  15 Dec) — that is a human step.

## Submission checklist

- [x] Deployer funded (Discord QDay `/faucet`, 10 Dec 2026 17:34 WIB)
- [x] AevumPay deployed to Aevum testnet (44005)
- [x] Source verified on https://explorer-test.qday.info
- [x] `scripts/demo.sh` run end-to-end; tx hashes recorded
- [x] `deployments/aevum-testnet.json` + README + `app/index.html` filled in
- [x] GitHub repo public, pushed
- [x] This draft's TBD fields filled in
- [ ] Submitted on DoraHacks (human step — needs DoraHacks account)
- [ ] Deadline: **11 Dec 2026, 15:00 WIB** (16:00 HKT / 08:00 UTC)
