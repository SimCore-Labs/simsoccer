# SimSoccer: business plan

**An interactive football experience where fans predict simulated matches with virtual credits between live fixtures.**

Raising a $1,200,000 seed round on a post-money SAFE. Built Nov 23, 2026 from the files in seed/.

| Key number | |
| --- | ---: |
| The raise | $1,200,000 seed |
| Market (TAM / SAM / SOM) | $149.9B / $300M / $12M |
| Take rate | 10% of a $5.00 bet |
| Contribution per bet | $0.23 |
| LTV:CAC | 0.94x (LTV $14.06, CAC $15.00) |
| CAC payback | 13.33 months |
| Revenue, years 1 to 3 | $92,115 / $367,275 / $890,415 |
| Breakeven | not inside the model |
| Peak burn | $64,277.25 a month (month 36) |
| Runway | 26 months: the cash runs out in month 27 |

## Checks

- Note: LTV:CAC is 0.94x, under the 3x most seed investors look for.
- Note: CAC payback is 13.33 months, over the 12 investors usually want.
- Note: The cash runs out in month 27 (Mar 2029): the raise covers 26 months. Say what it buys by then, or raise more.
- Note: No breakeven inside the 36 months of the model.

## 1. Executive summary

SimSoccer is a seeded football simulation with internal markets and server-side settlement. The repository includes an optional SOL credit-purchase flow, while the terms say credits cannot be purchased; no cash-out path or public fairness proof was found. The product payment and legal model needs reconciliation before launch. The draft $1.2M post-money SAFE plan targets a one-market validation before geographic expansion.

- Deterministic seeded simulation; not an AI model.
- Paid-credit code conflicts with the current terms page.
- Payment, cash-out and legal treatment need validation.

**Team.** Muiz Adesope, Founder & CEO.

## 2. Problem

In the collected US App Store sample, 6 of 33 recent one- and two-star Football Head Coach 27 reviews mention bugs; 2 of 9 Football GOAT low-star reviews mention fees. These are keyword-classified reviews, not representative surveys, and do not establish overall product quality or market-wide demand.

- Football Head Coach 27: bugs in 6/33 sampled low-star reviews.
- Football GOAT: fees in 2/9 sampled low-star reviews.
- Small keyword-coded sample; not market-wide evidence.

What the competitors' own reviews say (seed/competitors.json, 2026-11-23):

- Football Head Coach 27: 6 of 33 recent 1 and 2 star reviews mention bugs and app quality.
- Football GOAT: 2 of 9 recent 1 and 2 star reviews mention fees and pricing.

## 3. Solution

The repository contains a deterministic, seeded football simulation and backend settlement for internal credits. Its settlement worker records outcomes in the database; no public commitment-and-reveal proof was found. A configurable Solana credit-payment flow exists, but the terms page says credits cannot be purchased. No withdrawal path was found. Reconcile those behaviors and the intended legal classification before describing the product as real-money betting or provably fair.

- Seeded simulation is reproducible, not independently proven fair.
- Settlement is backend/database based, not on-chain.
- Paid-credit flow and terms currently conflict.

## 4. Market

The American Gaming Association reports $149.9B in US sports-betting handle for 2024; this is a broad category ceiling, not a simulated-football market estimate. The $300M SAM assumes 1M prospective users, 60 annual bets and a $5 stake; none of that audience or behavior is validated. The $12M three-year SOM is aligned to the model's 40,078 month-36 customers. Straits Research separately estimates a $43.18B global online sports-betting market in 2025; its market-value basis differs from handle.

- TAM: $149.9B U.S. sports-betting handle.
- SAM: $300M annual handle; 1M-user cohort assumed.
- SOM: $12M modeled handle, not revenue.

| | Size (USD) |
| --- | ---: |
| TAM, the whole market | $149,900,000,000 ($149.9B) |
| SAM, the part you can serve | $300,000,000 ($300M) |
| SOM, the part you can win | $12,000,000 ($12M) |

Method: top-down TAM, bottom-up SAM, SOM 4% of SAM in 3 years. The inputs and where each comes from:

| Input | Value | Source |
| --- | ---: | --- |
| planning cohort of potential sports-sim bettors across four proposed launch markets | 1,000,000 | assumption: 1M prospective bettors across US, UK, Nigeria, Ghana; no audience overlap or acquisition has been validated |
| bets a year per customer | 60 per year | assumption: current model uses 5 bets per active customer monthly; annualized, not observed |
| price per bet | $5 | assumption: current model uses a $5 average stake per bet; not validated by transactions |
| US sports betting market (one aggregate market) | 1 | American Gaming Association, State of the States 2025: Americans legally bet $149.90B on sports in 2024 (https://www.americangaming.org/resources/state-of-the-states-2025/) |
| reported market covered | 100% | assumption: use the whole reported U.S. sports betting handle as a broad category ceiling, not product-specific demand |
| annual sports betting handle per market | $149,900,000,000 a year | American Gaming Association, State of the States 2025: Americans legally bet $149.90B on sports in 2024 (https://www.americangaming.org/resources/state-of-the-states-2025/) |
| Global online sports betting market estimate, 2025 (category benchmark) | $43,180,000,000 | Straits Research, Online Sports Betting Market, updated September 2, 2026; 2025 estimate: $43.18B (https://straitsresearch.com/report/online-sports-betting-market) |

## 5. Competition

Two adjacent football apps show different complaints in sampled US App Store reviews: 6 of 33 Football Head Coach 27 low-star reviews mention bugs; 2 of 9 Football GOAT reviews mention fees. These keyword-coded samples are not representative and do not establish overall product quality or product-market demand. SimSoccer's distinction and regulatory status remain unvalidated.

- Football Head Coach 27: bugs mentioned in 6/33 low-star reviews.
- Football GOAT: fees mentioned in 2/9 low-star reviews.
- Small review samples; no broad superiority claim.

| App | Rating | Ratings | Low reviews | Weak point | Evidence |
| --- | ---: | ---: | ---: | --- | --- |
| Football Head Coach 27 | 4.8 | 82,198 | 33 of 100 read | App bugs | 6 of 33 mention bugs and app quality |
| Football GOAT | 4.9 | 17,543 | 9 of 50 read | Fees | 2 of 9 mention fees and pricing |

Sources: https://itunes.apple.com/us/rss/customerreviews/page=1/id=1566854514/sortby=mostrecent/json (pages 1-2), https://itunes.apple.com/us/rss/customerreviews/page=1/id=6450971694/sortby=mostrecent/json

## 6. Business model

The draft model assumes a 10% rake on $5 bets, $0.275 cost per bet, $15 CAC and 8% monthly churn. These are not verified operating results, and the 10% rake is not established by the current product code. The modeled LTV:CAC is 0.94x with 13.33-month CAC payback. Resolve paid-credit terms, payment costs and the revenue mechanism before presenting this as a live business model.

- Modeled LTV:CAC: 0.94x; CAC payback: 13.33 months.
- Take rate, acquisition cost and churn are assumptions.
- No subscription or rake implementation verified.

| Per bet | |
| --- | ---: |
| Price | $5.00 |
| You keep (10% take rate) | $0.50 |
| Costs of one bet | $0.28 (payment processing allowance (assumption) $0.23, simulation compute estimate (assumption) $0.05) |
| **Contribution per bet** | **$0.23** |
| Bets per customer a month | 5 |
| Contribution per customer a month | $1.13 |
| CAC (cost to win one customer) | $15.00 |
| CAC payback | 13.33 months (CAC / contribution per customer a month) |
| Monthly churn | 8% |
| LTV | $14.06 (contribution per customer a month / churn) |
| **LTV:CAC** | **0.94x** |

## 7. Go-to-market

Begin with jurisdiction-specific legal review and a limited product pilot only where counsel confirms the product and payment model can operate. Reconcile the terms with the credit-purchase code, define age and consumer safeguards, and measure repeat use, paid conversion and acquisition cost. Expand only after legal eligibility and product economics are supported by evidence; no licence or market access is claimed as secured.

- Confirm credit, payment and gambling classification with counsel.
- Measure repeat use, paid conversion and acquisition cost in a pilot.
- Expand only after compliance and retention evidence.

## 8. Financial plan

The unvalidated 36-month model projects $92K, $367K and $890K revenue in years one through three, respectively, and $8.9M year-three handle. Cash runs out in month 27; the model has no breakeven and ends with a $549K cash deficit. LTV:CAC is 0.94x. These are scenario outputs from current assumptions, not operating results or a forecast; funding or a later round is not assured.

- $1.2M raise; no breakeven in the 36-month model.
- Modeled LTV:CAC: 0.94x; acquisition economics need evidence.
- Projections are assumptions, not operating results.

| | Year 1 | Year 2 | Year 3 |
| --- | ---: | ---: | ---: |
| Bets | 184,230 | 734,550 | 1,780,830 |
| GMV | $921,150 | $3,672,750 | $8,904,150 |
| Revenue | $92,115 | $367,275 | $890,415 |
| Gross profit | $41,452 | $165,274 | $400,687 |
| Opex | $528,080 | $734,265 | $1,103,850 |
| Net | -$486,628 | -$568,991 | -$703,163 |
| Cash at year end | $723,372 | $154,380 | -$548,783 |

- Breakeven: not inside the model.
- Peak burn: $64,277.25 in month 36.
- Runway: 26 months: the cash runs out in month 27.

_From seed/model.json, Jan 2027 to Dec 2029: projections from your own assumptions, not a forecast._

## 9. Use of funds

The draft $1.2M post-money SAFE allocation is $480K product and simulation, $300K marketing, $150K legal and compliance, $120K operations, and $150K launch and partnerships. These categories are planning assumptions, not vendor quotes. No gambling licence is represented as secured; validate the allocation after selecting a legally feasible market and product model.

- 40% product and simulation; 25% marketing.
- 12.5% legal and compliance.
- Draft allocation; validate before circulation.

| Use | Amount | Share |
| --- | ---: | ---: |
| Product & simulation | $480,000 | 40% |
| Marketing | $300,000 | 25% |
| Legal & compliance | $150,000 | 12.5% |
| Operations | $120,000 | 10% |
| Launch & partnerships | $150,000 | 12.5% |
| **Total** | **$1,200,000** | **100%** |

Adds up to the $1,200,000 raise.

---

_Every number in this plan comes from the files in seed/. Projections come from your own assumptions in seed/model.json: a plan, not a promise. Raising money depends on the business, and investors decide. Not investment advice._
