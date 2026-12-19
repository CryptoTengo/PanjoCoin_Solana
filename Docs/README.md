# PanjoCoin (PNJC) — The Wrinkled Revolution

[![Status](https://img.shields.io/badge/Status-Pre--Launch%20v4.2-blue)](#status-and-verification-registry)
[![Network](https://img.shields.io/badge/Network-Solana%20Mainnet--Beta-9945FF)](#technical-architecture)
[![Standard](https://img.shields.io/badge/Token-Classic%20SPL-14F195)](#technical-architecture)
[![Edition](https://img.shields.io/badge/Spec-DEX%20%26%20Institutional%20v4.2-informational)](#v42-documentation-suite)

Official repository overview for **PanjoCoin (PNJC)** (*The Wrinkled Revolution*) — a community, utility, and cultural token project on **Solana Mainnet-Beta** (**Classic SPL** standard, without Token-2022 extensions), paired with the commercial short-form vertical animation funnel **Panjo AI Cartoon Studio** (9:16 format, 20–40 seconds).

- **Package Version:** `v4.2 (DEX & Institutional Edition)`
- **Status:** Pre-launch specification (the PNJC token has not yet been deployed on Mainnet-Beta)
- **Public Links:** [cryptotengo.netlify.app](https://cryptotengo.netlify.app) · [github.com/CryptoTengo/PanjoCoin](https://github.com/CryptoTengo/PanjoCoin)

> **Legal and Technical Notice:** The v4.2 documentation suite is provided solely for informational and technical purposes and does **not** constitute a public offer, prospectus, investment/tax/legal advice, audit report, or guarantee of price, liquidity, reaching the graduation threshold (from 24 SOL; target benchmark 85 SOL), exchange listing, or charitable transfers. Purchasing or holding PNJC is not a donation and grants no shareholder, member, equity, or creditor rights. Implementation takes into account the legislation of Georgia (including the VASP / National Bank of Georgia perimeter, accounting via RS.ge, personal data protection, and copyright law) as well as international standards (including MiCA).

---

## Table of Contents

- [Concept and Fictional Legend](#concept-and-fictional-legend)
- [Technical Architecture](#technical-architecture)
- [Launch Mechanism and Pool Graduation](#launch-mechanism-and-pool-graduation)
- [Tokenomics, Squads Reserves, and 48-Month Vesting](#tokenomics-squads-reserves-and-48-month-vesting)
- [Product Funnel and Ecosystem Utility](#product-funnel-and-ecosystem-utility)
- [Roadmap](#roadmap)
- [Post-Quantum Cryptography (PQC v4.2)](#post-quantum-cryptography-pqc-v42)
- [Financial Model and Commercial Perimeter (Summary)](#financial-model-and-commercial-perimeter-summary)
- [Status and Verification Registry](#status-and-verification-registry)
- [Risks and Legal Boundaries](#risks-and-legal-boundaries)
- [v4.2 Documentation Suite](#v42-documentation-suite)

---

## Concept and Fictional Legend

The **PNJC** brand is built around the Tbilisi legend of a friendly Shar-Pei named **Panjo**, associated with bringing warmth and smiles to young patients at the **M. Iashvili Central Children's Clinical Hospital** (Iashvili CCC) alongside **ClownCare** volunteers and **SmileDonate** coordinators.

The v4.2 architecture strictly separates the creative character from the operational perimeter: the legend serves as the mascot and ethical compass, while actual disbursements from the Charity Reserve (5%) are executed exclusively through a dedicated Squads multisig under a formal 5-status accounting procedure, written agreements under Georgian law, and a strict ban on publishing children's personal or medical data.

---

## Technical Architecture

| Parameter | v4.2 Specification |
| :--- | :--- |
| Network & Standard | Solana Mainnet-Beta · **Classic SPL Token** (no Token-2022 extensions) |
| Maximum Supply | `10,000,000,000 PNJC` (fixed) |
| Decimals | `6` (`1 PNJC = 1,000,000` base units) |
| Token Transfer Fee | `0%` at the SPL token level (only standard Solana network fees in SOL apply) |
| Authorities | `Mint Authority = null`, `Freeze Authority = null` (revoked/disabled at creation) |
| Initial Launch | **Raydium LaunchLab** bonding curve (60% of supply) |
| Target DEX Pool | Auto-migration to **Raydium CPMM** (`0.25%` swap fee) |
| Graduation Threshold | From `24 SOL` (minimum config threshold); target benchmark `85 SOL` |
| LP Token Mode | Irreversibly fixed at launch (burn, lock, or fee-claim NFT key) |
| Treasury & Vesting (40%) | 4 **Squads** multisigs (30%) + **48-month** on-chain vesting (10%) |

### Core Protocol Invariants

1. **Fixed Supply and Revoked Authorities:** `Mint Authority = null` and `Freeze Authority = null` upon initialization.
2. **60% / 40% Split:** 60% is allocated to LaunchLab / CPMM migration; 40% is segregated into Squads reserves (30%) and vesting (10%).
3. **Pre-Graduation Vesting Binding:** Recipient addresses for the 10% vesting share are locked strictly before pool graduation.
4. **Exclusion from DAO Quorum:** Unused Squads reserves (30%) and unvested balances (10%) are excluded from circulating voting supply and DAO quorum.
5. **Three Tiers of Verification:** (1) protocol architecture, (2) configuration parameters, and (3) confirmed on-chain facts on Solscan / Solana Explorer.

---

## Launch Mechanism and Pool Graduation

```text
[Phase A: LaunchLab (60%)]  ──▶  SOL Threshold (from 24 SOL;  ──▶  [Phase B: Raydium CPMM]
  6.00B PNJC (Classic SPL)        benchmark 85 SOL)                 Auto-migration + 0.25% fee
                                                                    LP mode fixed at launch
```

In parallel with the launch, the **40% perimeter (4.00B PNJC)** is established: 30% is placed into four **Squads** vaults, and 10% enters a 48-month vesting schedule (12-month cliff starting from pool graduation + 36 months linear unlock).

---

## Tokenomics, Squads Reserves, and 48-Month Vesting

| # | Category | Share | Volume (PNJC) | Control, Caps, and Purpose |
| :-: | :--- | :---: | :---: | :--- |
| 1 | Public Launch & CPMM Pool | 60% | 6,000,000,000 | Raydium LaunchLab → auto-migration to CPMM (0.25%) |
| 2 | DAO Treasury | 12% | 1,200,000,000 | Squads; 0.5% proposal threshold, 5% quorum, 5-day window, `>50%` Yes; spend guide up to 5%/qtr |
| 3 | Community & Ecosystem | 7% | 700,000,000 | Squads; animation contests, grants, Panjo Story Relay |
| 4 | Project Treasury | 6% | 600,000,000 | Squads; dev, AI/GPU, security, legal, public expense log; spend guide up to 10%/qtr |
| 5 | Core Team | 5% | 500,000,000 | 48-month on-chain vesting (13,888,889 PNJC/mo post-cliff) |
| 6 | Founder | 5% | 500,000,000 | 48-month on-chain vesting (13,888,889 PNJC/mo post-cliff) |
| 7 | Charity Reserve | 5% | 500,000,000 | Squads; cap up to 50,000,000 PNJC/mo, 5-status accounting, Georgian law agreements |
| — | **Total** | **100%** | **10,000,000,000** | Reserves (30%) and unvested tokens (10%) excluded from DAO quorum |

### Vesting Schedule (10% = 1,000,000,000 PNJC Total)

| Milestone | Team (5%) | Founder (5%) | Total Unlocked | Cumulative % |
| :--- | :---: | :---: | :---: | :---: |
| Launch / Pre-Graduation | 0 | 0 | 0 | 0.0% |
| Month 12 (end of cliff from pool) | 0 | 0 | 0 | 0.0% |
| Month 24 (12 mos. linear) | 166,666,667 | 166,666,667 | 333,333,333 | 33.3% |
| Month 36 (24 mos. linear) | 333,333,333 | 333,333,333 | 666,666,667 | 66.7% |
| Month 48 (36 mos. linear complete) | 500,000,000 | 500,000,000 | 1,000,000,000 | 100.0% |

---

## Product Funnel and Ecosystem Utility

1. **Panjo AI Cartoon Studio** — vertical video creation (`9:16`, 20–40 sec.) with zero-crypto onboarding; advanced features (4K export, AI Lip-Sync, priority render queue, exclusive scenes/characters) accessed via commercial plans of the Georgian LLC or verified PNJC holding/usage.
2. **Animation Contests and Grants (7% Reserve)** — unified rule: `10,000` combined views, likes, and reposts within 1 calendar month → `10,000 PNJC` reward after anti-fraud and compliance checks; all submitted animations transfer ownership to the project regardless of winning.
3. **Panjo Story Relay & Co-Creation NFTs** — interactive storyline branches and on-chain co-creation certificates on Solana (no dividend or equity rights).

---

## Roadmap

| Stage | Status | Key Deliverables and Transition Criteria |
| :--- | :---: | :--- |
| **Stage 0. Architecture** | Completed | v4.2 documentation suite, 60%/40% model, three verification tiers, pre-launch registry |
| **Stage 1. Deploy & Pool** | In Preparation | Classic SPL mint, 4 Squads multisigs (30%), vesting recipient binding (10%) pre-graduation, LaunchLab → CPMM (0.25%) |
| **Stage 2. Products & Accounting** | In Development | Panjo AI Cartoon Studio features, contests/grants (7%), voting supply methodology, public expense log (6%) |
| **Stage 3. DAO & Partners** | Planned | DAO governance rules (12%), partnerships, Charity Reserve (5%) initiatives and 5-status reporting |

---

## Post-Quantum Cryptography (PQC v4.2)

Because Classic SPL on Solana cannot replace base network cryptography in a single transaction, PQC adoption is structured as a phased hybrid architecture (8 steps aligned with Stages 0–3):

- securing key materials, offline backups, Squads signers, and vesting addresses prior to deployment and pool graduation;
- hybrid TLS / encryption and integrity profiles for APIs, archives, and the commercial Georgian LLC perimeter (including RS.ge accounting and personal data protection);
- scheduled key rotation, restore drills, and readiness to adapt as Solana adopts quantum-resistant standards.

---

## Financial Model and Commercial Perimeter (Summary)

Commercial SaaS operations are run through a legal entity in Georgia (LLC, accounting via RS.ge), completely separated from liquidity pools. The figures below are **forecast models** from the pre-launch Business Plan v4.2 (24-month horizon, 18% annual discount rate, illustrative target round of `$250,000` within a `$150,000–$350,000` range):

- **24-Month Revenue Scenarios:** Conservative — `$135,000`, Base — `$300,000`, Optimistic — `$620,000`.
- **Base Scenario Benchmarks:** Gross Margin `~63.8%`, break-even `~M16–M18`, NPV `~$12,400`, IRR `~22%`, ROI `~42%`, ending cash at M24 `~$105,400`.
- **Illustrative Use of Funds:** Studio development & scaling (`~35%`), AI/GPU infrastructure (`~25%`), marketing/activations (`~20%`), legal/RS.ge/ops (`~12%`), reserve/CAPEX (`~8%`).

---

## Status and Verification Registry

All items below currently hold **Pre-Launch v4.2** status. The *“Confirmed On-Chain”* status is assigned only after publishing addresses and transaction hashes on **Solscan** / **Solana Explorer**.

| Registry Object | Verification Target | Current Status |
| :--- | :--- | :---: |
| PNJC SPL Token Mint | 10B PNJC, 6 decimals, `Mint/Freeze = null` | Pre-Launch v4.2 |
| LaunchLab Curve & CPMM Pool | 60%, from 24 SOL (benchmark 85 SOL), CPMM 0.25%, LP mode | Pre-Launch v4.2 |
| 4 Squads Multisigs (30%) | DAO (12%), Community (7%), Project (6%), Charity (5%) | Pre-Launch v4.2 |
| 48-Month Vesting (10%) | Team (5%) + Founder (5%), bound pre-graduation, 12m cliff + 36m linear | Pre-Launch v4.2 |

---

## Risks and Legal Boundaries

- **Market and Liquidity:** volatility, risk of not reaching the graduation threshold, or low DEX liquidity.
- **Technical and Third-Party Risks:** Solana / Raydium / Squads outages, GPU/API price increases; **no independent third-party audit of custom code is claimed** until a report is published.
- **Regulatory and Operational:** changes in NBG / VASP regulations, taxation (RS.ge), IP, personal data protection, and MiCA; no unlicensed custodial intermediation.
- **Social Perimeter:** strict prohibition on publishing children's names, photos, diagnoses, or other personal/medical data.

---

## v4.2 Documentation Suite

- Official White Paper v4.2 (`DEX & Institutional Edition`)
- One-Pager v4.2
- Pitch Deck v4.2
- Tokenomics v4.2
- Liquidity Pool Graduation v4.2
- Ecosystem Utility & Product Briefing v4.2
- Legal Notice & Risk Disclosure v4.2
- Investment & Operational Business Plan v4.2
- Post-Quantum Cryptography (PQC) Implementation Roadmap v4.2
