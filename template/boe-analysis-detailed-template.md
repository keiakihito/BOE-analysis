# BOE Analysis — #___

Version: 1.0

## Property Information

| Item | Value |
|---|---|
| Property Address | |
| Listing URL | |
| Analysis Date (YYYY-MM-DD) | |
| Property Type (Single-Family / Duplex / Triplex / Fourplex / Other) | |
| Year Built | |
| Listing Status | |

### Data Status

- **L** — Listed: 掲載情報（独立した検証前）
- **A** — Assumed: 仮定・見積値
- **C** — Calculated: 自分で計算した値
- **?** — Unverified: 未確認・情報不足

金額は USD、収入・経費は原則として年間（$/year）に統一する。
計算中の割合は小数で扱い、表示するときに百分率へ変換する。
不明な数字は 0 で埋めず、? とする。途中の丸めは最小限にする。

---

## Step 1 — Property Analysis

**Goal:** 借入金を考慮せず、物件そのものの収益性を評価する。

| # | Concept | Calculation / Source | Unit | Result | Status |
|---:|---|---|---|---:|---|
| 1 | Property Price | Listing price | $ | | |
| 2 | Number of Units | Listing | units | | |
| 3 | Monthly Scheduled Rent | Sum of unit rents | $/month | | |
| 4 | Annual Scheduled Rent | #3 × 12 | $/year | | |
| 5 | Vacancy / Collection Loss Rate | Actual or assumption | % | | |
| 6 | Effective Rental Income | #4 × (1 − #5) | $/year | | |
| 7 | Annual Operating Expenses | Listing or estimate | $/year | | |
| 8 | Net Operating Income (NOI) | #6 − #7 | $/year | | |
| 9 | Gross Rental Yield | #4 ÷ #1 | %/year | | |
| 10 | Operating Expense Ratio (OER) | #7 ÷ #6 | % | | |
| 11 | Cap Rate | #8 ÷ #1 | %/year | | |

**Rent Roll / Income Notes**

| Unit | Monthly Rent ($/month) | Actual Contract / Projected | Status |
|---|---:|---|---|
| Unit 1 | | | |
| Unit 2 | | | |
| Unit 3 | | | |
| Unit 4 | | | |

- Rent / occupancy assumptions:
- Operating expense details (property tax, insurance, maintenance, management, owner-paid utilities, etc.):
- Unverified items:

> Scheduled rent は全戸の契約賃料または明示した想定賃料の合計。契約賃料と想定賃料は区別する。既に空室損失を控除した実収入に、空室率を重複適用しない。この簡易モデルでは家賃以外の収入を省略する。購入後の税額や保険料を確認し、掲載経費がそのまま使えるとは仮定しない。

**Step 1 Assessment:**

- Observation:
- Concern:

---

## Step 2 — Financing Analysis

**Goal:** 想定する資金調達条件で返済が成立するかを評価する。

| # | Concept | Calculation / Source | Unit | Result | Status |
|---:|---|---|---|---:|---|
| 12 | Down Payment (%) | Assumption / lender terms | % | | |
| 13 | Down Payment ($) | #1 × #12 | $ | | |
| 14 | Loan Amount | #1 − #13 | $ | | |
| 15 | Annual Interest Rate | Assumption / lender quote | %/year | | |
| 16 | Amortization Period | Assumption / lender terms | years | | |
| 17 | Monthly Payment (Principal & Interest) | Mortgage calculator / TI-83 | $/month | | |
| 18 | Annual Debt Service | #17 × 12 | $/year | | |
| 19 | Annual Cash Flow (simplified) | #8 − #18 | $/year | | |
| 20 | Debt Service Coverage Ratio (DSCR) | #8 ÷ #18 | ratio | | |
| 21 | Cash Invested | #13 + acquisition costs + initial investment | $ | | |
| 22 | Cash-on-Cash Return (simplified) | #19 ÷ #21 | %/year | | |

- Loan-to-Value (LTV), if needed: #14 ÷ #1 = ______ %
- Loan term / balloon / rate type (if applicable):
- Closing costs and initial repairs:
- Cash reserves to retain after purchase:

> #17 は元利返済額のみ。固定資産税・保険料は Step 1 の運営経費に分類し、Escrow に含まれていても二重計上しない。現金一括購入では Debt Service = 0、DSCR は N/A。簡易 Cash Flow と Cash-on-Cash Return は大規模修繕・追加資本支出・所得税等を別途考慮していない。

**Step 2 Assessment:**

- Is annual cash flow positive?
- Does DSCR meet my target?
- Is the required cash investment realistic?

---

## Step 3 — Boundary Analysis

**Goal:** 投資が成立するために必要な境界条件を逆算する。

| # | Concept | Calculation / Source | Unit | Result | Status |
|---:|---|---|---|---:|---|
| 23 | Target Cap Rate | Set target | %/year | | |
| 24 | Maximum Purchase Price (Cap Rate Basis) | #8 ÷ #23 | $ | | |
| 25 | Target DSCR | Set target | ratio | | |
| 26 | Minimum Down Payment (DSCR Basis) | See formula below | $ | | |
| 27 | Break-even Effective Rental Income | #7 + #18 | $/year | | |
| 28 | Maximum Vacancy / Collection Loss Rate | 1 − (#27 ÷ #4) | % | | |

### Boundary Calculation Notes

**Minimum Down Payment (DSCR Basis)**

同じ金利・返済期間・返済方式を維持し、元利返済額が借入額に比例すると仮定する。

- Annual debt service per loan dollar (k): #18 ÷ #14
- Maximum Annual Debt Service: #8 ÷ #25
- Maximum Loan Amount: Maximum Annual Debt Service ÷ k
- Minimum Down Payment: max(0, #1 − Maximum Loan Amount)
- Minimum Down Payment (%): Minimum Down Payment ÷ #1

借入金がゼロの場合や、NOI が正でない場合はこの借入境界式をそのまま適用しない。融資上の最低頭金、LTV、購入諸費用、予備資金等の制約は別途評価する。

**Interpretation**

- #24 は NOI を固定した目標利回り基準の購入価格上限であり、市場価値の確定値ではない。
- #26 は DSCR 基準だけの頭金境界であり、実際の融資承認を保証しない。
- #27 は実効家賃収入の損益分岐点（簡易 Cash Flow = 0）。
- #28 は家賃・経費・返済額を固定した場合の金額ベースの空室・未回収損失率。マイナスなら、満室でも赤字であることを示す。
- DSCR = 1.0 は返済の損益分岐点であり、安全余裕がある状態ではない。

**Stress Test (Optional)**

| Scenario | Annual NOI ($/year) | Annual Cash Flow ($/year) | DSCR |
|---|---:|---:|---:|
| Base Case | | | |
| Higher Vacancy | | | |
| Higher Expenses | | | |

---

## Final Decision — Initial Screening

- [ ] 物件そのものの収益性は目標を満たす。
- [ ] 必要な自己資金は現実的である。
- [ ] 借入金の返済に十分な余裕がある。
- [ ] 空室・経費増加に耐えられる余地がある。

**Decision:** Pass / Hold / Reject

- **Pass:** 詳細調査へ進む
- **Hold:** 情報不足または条件次第
- **Reject:** 今回の前提条件では見送り

**Reason:**

**Questions / Due Diligence:**

- [ ] Rent Roll / actual leases
- [ ] Trailing 12-month operating statements (T12)
- [ ] Property tax after purchase and insurance quote
- [ ] Building condition, major repairs and capital expenditure
- [ ] Actual financing terms and cash reserves
- [ ] Other:

## Learning Log

- What did I notice?
- Which boundary matters most?
- Which calculation or assumption needs further practice?
- What should I improve in the next analysis?

> BOE は一次審査のための概算であり、購入の最終判断ではない。最初の20件は手計算で分析し、未学習・未確認の項目は空欄または ? のまま進める。
