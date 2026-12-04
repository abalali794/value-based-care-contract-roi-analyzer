# Value-Based Care Contract ROI Analyzer

**Should a primary care practice leave Fee-for-Service for an MSSP Enhanced contract? This model answers that in dollars, and shows where the answer comes from.**

![Executive Dashboard](images/dashboard.png)

---

## Why I built it

Most VBC models I have seen stop at Year 1 and report a positive number. That is not the decision a CFO is making. A shared savings contract runs three years, carries downside risk, and needs an upfront investment in care management before it pays anything.

So I built the full picture: an 8,000-patient primary care practice, 4,800 Medicare lives, a $52,000,000 CMS benchmark, and a $355,000 annual care coordination program. Everything runs off one assumptions tab.

---

## The answer

| | Fee-for-Service | VBC Contract |
|---|---:|---:|
| 3-Year Revenue | $42,828,500 | $46,664,686 |
| 3-Year Net Income | $1,513,100 | $4,284,286 |
| 3-Year Net Margin | 3.53% | 9.18% |
| **3-Year Advantage** | | **+$2,771,186** |

VBC wins. But the headline number hides three things that matter more than the number itself.

---

## What's behind the numbers

### 1. The quality gate is a cliff, not a slope

CMS pays shared savings only if you clear a minimum quality score. Below it you forfeit everything, no matter how much you saved.

| Quality Score | Sharing Rate | Year 1 Shared Savings | vs. FFS |
|---:|---:|---:|---:|
| 74% | 0% | $0 | **−$355,000** |
| 75% | 40% | $1,664,000 | +$1,309,000 |
| 85% | 65% | $2,704,000 | +$2,349,000 |

One point of quality score moves $1,664,000. Same patients, same cost control.

And look at the first row. Below the gate the practice is **worse off than never signing** — it still pays $355,000 for care management and gets nothing back. Year 1 net income turns negative at −$135,000.

### 2. The contract pays most in Year 1, less every year after

This is the part I think most models miss. CMS freezes the benchmark for the contract term while your actual cost of care keeps growing with medical trend. The savings pool shrinks on its own.

| | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| Gross savings | $4,160,000 | $3,203,200 | $2,227,264 |
| Shared savings earned | $1,664,000 | $1,281,280 | $890,906 |
| Advantage vs. FFS | $1,309,000 | $926,280 | $535,906 |

The advantage drops 59% from Year 1 to Year 3, and that is while performance holds steady. VBC is not a permanent margin improvement — it is a front-loaded one. You have to keep finding new savings just to hold position.

### 3. The margin gap closes faster than the dollar gap

![Margin and Advantage Charts](images/margin_charts.png)
![Margin and Advantage Charts](images/margin_charts1.png)
![Margin and Advantage Charts](images/margin_charts2.png)
![Margin and Advantage Charts](images/margin_charts3.png)

FFS margin climbs from 1.60% to 5.35% as the panel grows. VBC margin falls from 9.94% to 8.46% as savings dry up. In Year 1 VBC margin is six times FFS. By Year 3 it is 1.6 times — still ahead, but the gap narrows from 8.34 points to 3.10.

### 4. The biggest lever is operational, not financial

The practice sits at 82% quality, which earns the 40% partial rate instead of the full 65%. Over three years that costs **$2,397,616** in savings left on the table.

That is 87% of the entire contract advantage ($2,771,186). Closing a three-point quality gap is worth almost as much as the decision to sign at all. The highest-return move here is not cost reduction — it is quality improvement.

---

## Scenarios

| Scenario | Quality path | 3-Year Advantage | Decision |
|---|---|---:|---|
| Bear | 68% → 74% | −$1,065,000 | Stay FFS |
| Base | 82% → 87% | +$4,243,472 | Enter VBC |
| Bull | 87% → 93% | +$11,388,948 | Enter VBC |
| Downside | 65% → 72% | −$1,065,000 | Stay FFS |

Bear and Downside land on the same number for a reason — neither clears the quality gate in any year, so both lose exactly the three years of program investment. Utilization performance is irrelevant if you fail the gate.

The Base case runs ahead of the headline figure because it assumes quality improves to 87% by Year 3 and reaches the full sharing rate. The headline holds quality flat at 82%, so it is the floor, not the plan.

---

## Does this match reality?

I checked the base case against CMS 2024 MSSP results:

| | This model | 2024 MSSP actual |
|---|---:|---:|
| Gross savings per beneficiary | $867 | $643 |
| Shared savings earned per beneficiary | $347 | ~$282 |

The model runs about a third above the national average, so this is a practice that executes well — not a typical one. I kept it there on purpose. The Bear and Downside cases show what the same contract looks like when execution slips, and both say stay in Fee-for-Service. For context, 75% of the 476 participating ACOs generated savings in 2024.

---

## Inside the model

### Assumptions
Every input lives here. Change one cell and the whole model re-runs.

![Assumptions Tab](images/assumptions.png)

### Fee-for-Service Baseline
The comparator. Panel grows 4% a year, revenue per patient holds flat, operating costs rise with trend. That is why FFS margin climbs from 1.60% to 5.35% without the practice doing anything differently.

![FFS Baseline Tab](images/ffs_baseline.png)

### VBC Contract Engine
Four steps: capitation (zero under MSSP Enhanced), shared savings against the benchmark with risk corridors applied, the quality tier that sets the sharing rate, then the revenue roll-up. The *Savings Lost vs. Full Rate* line is the one to watch — $2,397,616 over the term.

![VBC Contract Engine Tab](images/vbc_engine.png)

### Scenario & Sensitivity
Four cases built year by year, each with its own quality and utilization path, plus a sensitivity run on quality score alone.

![Scenario Analysis Tab](images/scenario_analysis.png)
![Scenario Analysis Tab](images/scenario_analysis1.png)
---

## How it's built

| Tab | What it does |
|---|---|
| Dashboard | Executive view with a quality-tier selector that drives every figure |
| Assumptions | Every input in one place |
| FFS Baseline | Three-year fee-for-service projection by payer |
| VBC Contract Engine | Shared savings, risk corridors, quality tier impact |
| Scenario Analysis | Bear / Base / Bull / Downside plus quality sensitivity |

Each tab has a helper schedule so formulas stay short and auditable instead of chaining long cross-sheet references.

**Key assumptions:** 8,000 patients (60% Medicare/Medicaid), $13,500,000 operating costs, 4% panel growth, 2% medical cost trend, $52,000,000 benchmark, 8% utilization reduction, 82% quality score, $355,000 annual investment. Sharing rates 65% full / 40% partial, gates at 85% and 75%, risk corridors −8% to +15%.

---

**Abdulrahman Alali**
MHA, Saint Louis University · MS Finance, Johns Hopkins University

*Illustrative figures for a representative practice. Built to demonstrate modeling method, not to advise on a specific contract.*
