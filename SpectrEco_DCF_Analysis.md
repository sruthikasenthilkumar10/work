# SpectrEco — Independent DCF & Investment Analysis
**Prepared by third-party investment analyst · 16 Jul 2026 · Companion model: `SpectrEco_DCF_Model.xlsx`**

---

## Recommendation

**Do not invest $250k at the proposed $5.0M pre / $6.0M post-money as straight equity.** The probability-weighted DCF supports an equity value of roughly **$0.5–0.8M today**, and even a money-back expectation caps the entry price at about **$2.6M post-money**. At $6.0M post, the expected outcome on $250k is **~$110k back (0.44x)**; even the bull case returns only ~1.5x over 4.5 years (~9% IRR) — far below any venture hurdle. Invest only at a materially lower price or with heavy downside structure (Section 5).

---

## 1. Is the company's pro forma reasonable? — **No.**

The Operating Model (04-Sep-2026) is internally consistent and professionally built, but its inputs are disconnected from the company's own financial statements:

1. **Starting revenue is ~8x reality.** The plan assumes $705k net revenue in 2026. Actuals: FY25 revenue $108.8k, FY26 YTD (11 months) $79.0k, H1-2026 cash collections $103.6k. Live subscription ARR is ~$33k (forward ~$119k including the contracted PSO subscription).
2. **Client ramp doesn't match sales velocity.** The plan needs 11.5 net new clients in 2026 and 444 by 2030; the pipeline file shows 22 active clients (most complete or under $20k) and a realized pace of ~1–2 new logos per quarter.
3. **ACV of $22.9k vs. ~$5k actual.** Live platform subscriptions (Brampton, K-Electric, Omran, Jubilee, Akhuwat, Wood Partners) average roughly $5k/yr; the pro forma prices every future client at 4x current reality.
4. **Churn of 12.5%/yr (8-year customer life) is asserted, not evidenced** — the company has no renewal cohort yet. LTV/CAC of 4.1x and the 23-month payback are circular outputs of these unproven inputs.
5. **~24% of plan revenue ($5.9M) flows through the "Sajjad Haider" distribution channel.** Those partners exited in the January 2026 buyout — this revenue must be excised entirely (confirmed by investor).
6. **The valuation method is the weakest link.** The $5M seed value is 90% weighted to a 6.28x multiple on *forward* ARR of $881k that does not exist (150x live ARR), and the 10% DCF sliver uses a 25% discount rate — Series B/C territory for a company with negative equity (–$7.1k), a $2.0M accumulated deficit, and **under one month of runway** at the May-2026 burn of ~$46k/month.
7. **The plan doesn't even fund itself.** Its own cumulative EBITDA 2026–28 is –$980k against a $1.0M raise — zero buffer. My base case needs ~$1.3M+, so further dilution before 2030 is near-certain.

**What is credible:** the cost structure (2026 opex of ~$736k ≈ actual run-rate), the pipeline's existence (PSO $306k/3yr is a real anchor), YoY subscription growth ($24.4k → $54.2k), and a deployed platform in production use (PSO SAP integration). The plan fails on revenue timing and price, not on cost realism.

## 2. Independent DCF — method and result

FCFF DCF, valuation date 30-Jun-2026, mid-year convention, three probability-weighted scenarios. Sajjad Haider channel removed; Oman JV modeled separately (Section 3). Discount rate **45%** (pre-seed venture norm 40–60%, justified by going-concern risk); tax 25% on positive EBITDA; terminal value = 2030 revenue × exit multiple (cross-checked against SaaS/ESG-tech comps at 2.5–4x blended revenue given only ~50% of the mix is recurring).

| | Bear (35%) | Base (45%) | Bull (20%) |
|---|---|---|---|
| 2026 revenue | $130k | $200k | $320k |
| 2030 revenue | $330k | $1.40M | $4.41M |
| EBITDA breakeven | never | 2029 | 2028–29 |
| Exit multiple | 0 (wind-down) | 2.5x | 4.0x |
| Core EV | –$0.9M | –$0.2M | +$2.6M |
| **Equity value (incl. Oman, floored)** | **$0** | **$0** | **$2.6M** |

- **Probability-weighted equity value: ~$525k.** At a friendlier 35% discount rate it is still under ~$0.8M.
- The striking result — base-case equity ≈ $0 — is driven by ~$1.2M of cumulative pre-profit burn that must be financed before any terminal value accrues. This is the honest arithmetic of investing pre-revenue-inflection at a $6M price.
- For context, the bull case already assumes the company hits **~55% of management's own 2030 plan** — and it still only supports ~$2.6M of present equity value.
- Sanity anchor: Spectra's own capital account prices 60% of the parent at $1.8M — an internal mark of ~$3M, half the ask.

## 3. Oman JV (AlManarah LLC) — real but unbankable today

Strategically sensible: Spectreco keeps 70% equity, local partners carry formation/licensing/office costs, cost reimbursement plus a post-2026 license fee sit senior to distributions, and Omran (~$23k/yr collected) proves Oman demand. But the MOU is **non-binding, unsigned, with a blank funding exhibit**, and Murad AlBulushi's redlines attack precisely the terms most favorable to Spectreco (uncapped cost reimbursement, unilateral contract veto, license-fee quantum, equity split 20%→25–30%, non-compete breadth). Expect Spectreco's effective take to be negotiated down.

Modeled as a risk-weighted option: JV revenue ramping $50k→$1.1M by 2030, Spectreco cash take ~15–16% of JV revenue (license fee + 70% of profits after the 20% management pool), **40% probability of the JV executing** → risk-weighted PV ≈ **$100k**, exit contribution ≈ $280k. It improves the story, not the price: it moves the weighted valuation by ~2% of the ask.

## 4. What your $250k buys at $6.0M post

$250k = 4.17% at entry → ~2.08% at exit after the planned Series A/B/C dilution (50% assumed — consistent with the company's own cap-table waterfall).

| | Bear | Base | Bull |
|---|---|---|---|
| Exit equity value (2030) | $0 | $3.8M | $17.9M |
| Your proceeds | $0 | $79k | $373k |
| Multiple / IRR | 0x | 0.32x | 1.49x / 9.3% |

**Expected proceeds ≈ $110k → 0.44x expected multiple.** Also note: $250k covers only ~5 months of current burn — you'd be funding survival, not the growth plan, unless the full $1M round closes around you. And because Spectra owns 100% and sets the price, this is a related-party mark, not market validation.

## 5. Price and terms that would make this investable

- **Max supportable post-money** (from expected exit value of ~$5.3M and 50% dilution): **~$2.6M for money-back expectation, ~$1.3M for 2x, ~$0.9M for 3x.** A defensible negotiating range is **$1.5–2.5M post**, or a **SAFE/convertible with a cap ≤ $2.5–3M** and a discount.
- **If management holds at $6M**, require structure: milestone-based tranches (e.g., 2nd tranche only on forward ARR > $250k), 1x non-participating liquidation preference, broad-based anti-dilution, and board/information rights.
- **Conditions precedent regardless of price:** (1) PSO $86k ARR recognition actually starting (milestone ~30 Jul 2026); (2) signed Oman JV agreement with capped reimbursements; (3) C-corp conversion executed with a clean cap table; (4) resolution of the May-2026 cash discrepancy ($48.9k vs $29.4k); (5) confirmation of the full $1M round — do not be the only new money in.
- **Re-test trigger:** if live ARR exceeds ~$250k with 2+ renewals by early 2027, the base case shifts toward today's bull case and a $5–6M valuation becomes arguable. Price the company on evidence, not the pro forma.

---

## Model guide (`SpectrEco_DCF_Model.xlsx`)

Yellow cells on **Inputs** drive everything: scenario revenue/margins/multiples/probabilities, discount rate, deal terms, Oman assumptions. **DCF** = three FCFF scenarios + weighted equity value; **Oman** = risk-weighted JV economics; **Returns** = your $250k outcome and max supportable post-money; **Sensitivity** = base equity value across discount rate (30–60%) × exit multiple (1.5–4.5x); **ProForma vs Analyst** = line-by-line critique. All figures cited above recompute live if you change inputs.
