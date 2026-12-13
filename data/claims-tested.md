# Three claims tested against the data

Data: CFPB complaints export, 1–31 August 2026, 667,140 rows (`data/CCDB_Export_21_August_2026.zip`).
Code: section 6 of `analysis.ipynb`.

Verdicts used: **Holds**, **Does not hold**, **Can't tell**.

---

## Claim 1 – Regulator

| | |
|---|---|
| **Claim** | Companies "provided a timely response to more than 99% of complaints" sent to them. |
| **Source** | CFPB, *Consumer Response Annual Report, January 1 – December 31, 2025* (published March 2026). https://files.consumerfinance.gov/f/documents/cfpb_2025-cr-annual-report_2026-03.pdf |
| **Test** | Count rows where `Timely response? == "Yes"`, divided by all rows. |
| **Result** | 665,937 / 667,140 = **99.82%** |
| **Verdict** | **Holds** |
| **What it changes** | Speed is not the problem. Firms really do answer almost everything on time. So a 99% timely rate tells the board nothing about whether customers were helped. In the same file, only 25.1% of closed complaints (16.3% in money transfer) got any relief. The regulator's headline measure is true, but it is the wrong measure for my decision. |

---

## Claim 2 – Regulator (enforcement)

| | |
|---|---|
| **Claim** | Block (Cash App) "closed cases of reported fraud without even opening a legally required investigation." |
| **Source** | CFPB press release and Consent Order 2025-CFPB-0001, *In the Matter of Block, Inc.*, 16 January 2025. https://files.consumerfinance.gov/f/documents/cfpb_block-inc-consent-order_2025-01.pdf |
| **Test** | Block, Product = Money transfer, Issue = "Fraud or scam" or "Unauthorized transactions or other transaction problem": count each `Company response to consumer` value. |
| **Result** | 453 complaints: **417 closed with explanation, 0 closed with any relief**, 36 in progress. Across all Block products in August 2026: **1 of 1,092** closed complaints got relief. |
| **Verdict** | **Can't tell** |
| **Why** | The data records how a complaint was *closed*, not whether it was *investigated*. The order is also about Block's conduct before January 2025, and this data is from August 2026. |
| **What it changes** | The pattern is consistent with the order: 18 months later, Block still closes almost every complaint with an explanation only. But whether that means "no investigation", "investigated and refused" or "labelled differently" cannot be seen here (*inferred*, not observed). This is why my decision cannot rest on closure labels alone: I need a measure the customer confirms. |

---

## Claim 3 – AI

| | |
|---|---|
| **Claim** | "About 98 out of every 100 complaints get a timely reply." |
| **Source** | Claude (AI assistant), in this project's chat on 12 December 2026, before any data was opened (see `ai-log/`). |
| **Test** | Same filter as Claim 1. |
| **Result** | **99.8%** (665,937 / 667,140) |
| **Verdict** | **Holds**, but slightly understated |
| **What it changes** | The AI guessed from memory, and the real figure is even higher. That makes the gap I am studying *wider* than the AI suggested: near-perfect speed next to low relief. Lesson for my process: the AI's number was close but not exact, so every figure on my pages comes from the data, not from the AI. |
