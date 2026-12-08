# Real Estate Development Deal Screening Tool: Feasibility & Financial Modeling Excel Template

<img width="1163" height="790" alt="Real Estate Development Feasibility Excel Template Dashboard Preview" src="https://github.com/user-attachments/assets/f10a4379-a8ca-45eb-a2e5-28fc56175a5c" />

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
![Offer](https://img.shields.io/badge/Excel%20Workbook-Free%20%2F%20Pay%20What%20You%20Want%20($0%2B)-brightgreen.svg)
![Trial](https://img.shields.io/badge/Browser%20Experience-Interactive%20Trial-informational.svg)
![Status](https://img.shields.io/badge/Updates-Actively%20Maintained-blue.svg)
![Macros](https://img.shields.io/badge/VBA%20%2F%20Macros-None%20Required-success.svg)

**Real Estate Development Deal Screening Tool** is an Excel feasibility template and financial screening workbook built for **residential land subdivisions** and **multi-unit townhouse projects**. Designed for independent property developers, small builders, land brokers, and JV investors, it structures site inputs, comparable land and retail sales, full acquisition/development cost stacks, and finance allowances to calculate **Residual Land Value**, **Gross Realization Value (GRV)**, **Net Realization**, **Total Project Cost**, and **Profit on Cost (POC)**—delivering a clear **`PASS`**, **`FAIL`**, or **`PENDING INPUT`** screening verdict before you commit capital to formal studies.

- **Try the workflow:** [Open the interactive browser trial experience](https://hyvoid.github.io/real-estate-development-feasibility-excel/) — Walk through a representative deal-screening flow in your browser and export a one-page PDF deal summary. This browser trial demonstrates the screening process; it does not replace the full offline Excel workbook or persistent multi-site setup.
- **Use the Excel workbook:** [Get the Full Excel Feasibility Workbook — Free / Pay What You Want ($0+)](https://theseusworkshop.com/l/mmabu?utm_source=github&utm_medium=GitHub%20README) — Download the complete `.xlsx` workbook on **Theseus Workshop** to run local offline screenings, lock in reusable baseline tax and fee rates, save permanent deal histories, and evaluate unlimited residential subdivision or townhouse sites.
- **Alternative delivery channel (Google Sheets copy):** If store checkout (`$0+` / Pay What You Want) is not convenient, leave your **email address** and the **repository name (`real-estate-development-feasibility-excel`)** in [GitHub Discussions — Questions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions), and we will send you a Google Sheets download link within 24 hours. *(Download as `.xlsx` and run final calculations in Microsoft Excel for full dynamic-array formula support.)*

---

## Browser Trial Experience vs. Full Excel Workbook at a Glance

This product is offered as one complete Excel feasibility workbook (available on a **Free / Pay What You Want `$0+`** basis, with a Google Sheets copy available on request as an alternative delivery channel) paired with a browser-based interactive trial experience on GitHub Pages. Both share the same core 4-step underwriting logic, while the Excel workbook serves as the full local analysis environment for reusable baseline settings, multi-deal record keeping, and protected formula auditing.

| Capability / Component | Browser Trial Experience (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring the screening workflow quickly and testing sample deal numbers | Running ongoing, repeatable feasibility checks across real acquisition sites |
| **Privacy / Offline Use** | Runs in browser; review current privacy/data-handling terms before entering real deal data (use sample data for evaluation) | Runs locally on your device in Microsoft Excel; no third-party upload required |
| **Save & Reuse Work** | Session-based trial; supports exporting a one-page PDF summary | Save unlimited local `.xlsx` deal files, archive histories, and compare sites side by side |
| **Reusable Global Settings (`01_Global_Settings`)** | Basic session assumptions | Included — set currency, target POC hurdle, stamp duty, fees, contingency, and commission once for all deals |
| **Subdivision & Townhouse Engines** | Representative deal-screening flow | Included — dedicated `02_Residential_Deal` and `03_Townhouse_Deal` worksheets |
| **Comparable Sales Benchmarking** | Representative comp inputs | Included — up to 10 land comps and 10 retail sales comps with dynamic `FILTER` averaging |
| **Cost Stack & Contingency Overrides** | Representative cost inputs | Included — full hard/soft/finance cost stack with project-level contingency override |
| **Protected Formula Architecture** | Web interface | Included — soft-blue unlocked inputs, locked native formulas, zero VBA/macros |
| **Access / Commercial Offer** | Free browser trial (no signup) | Free / Pay What You Want (`$0+`) via Theseus Workshop (or Google Sheets copy on request) |

---

## What It Helps You Track

Early-stage property deals require connecting land pricing, exit values, build density, and full cost stacks into one consistent return test. This workbook tracks the core commercial variables behind residential development feasibility:

| User Question / Problem | What the Tool Handles | Result or Decision Supported |
|---|---|---|
| **Am I overpaying for the land?** | Logs up to 10 comparable land sales and dynamically averages market price per SQM/SQFT (ignoring blank rows). | Market-backed **Residual Land Value** benchmark to compare against the asking or agreed price. |
| **What is true net sales revenue after selling leakage?** | Aggregates up to 10 comparable finished-property sales for **Gross Realization Value (GRV)**, then deducts agent commissions and per-unit marketing/legal fees. | True **Net Realization** available to cover acquisition, construction, and finance costs. |
| **Are hidden soft costs and holding costs eroding the margin?** | Stacks purchase price, stamp duty, legal/due-diligence fees, hard construction cost, council/municipal contributions, professional fees, contingency (global or project override), and finance allowances. | Unified **Total Project Cost** before making any go/no-go commitment. |
| **Does townhouse density work on a per-unit basis?** | Calculates unit yield efficiency across site area and target Gross Floor Area (GFA) on the dedicated townhouse tab. | Automatic **land cost per door**, **average GFA per unit**, and build cost per SQM/SQFT. |
| **Does the return justify the capital and risk?** | Computes **Net Development Profit** and **Profit on Cost (POC)**, then tests achieved POC against your target investment hurdle (default `25.00%`). | Objective, color-coded **`PASS`** (green), **`FAIL`** (red), or **`PENDING INPUT`** verdict. |
| **What is my Maximum Allowable Offer (MAO)?** | Links the purchase price input directly through acquisition costs, total cost, and final POC. | Adjust one cell to locate the exact land price that flips a `FAIL` deal to `PASS` before negotiating. |

---

## Quick Start Workflow

The workbook uses a protected, formula-driven layout with zero macros. Type your assumptions only into the **soft-blue unlocked input cells**; all calculations and verdict indicators update automatically.

1. **Configure Global Baseline Rules (`01_Global_Settings`)**
   Set your currency display, target **Profit on Cost (POC)** hurdle (default `25.00%`), stamp duty rate, professional fee percentage, default construction contingency buffer, and sales agent commission rate. Set these assumptions once and reuse them across every site you screen.
2. **Select Your Project Tab & Enter Site and Market Comps**
   Open either `02_Residential_Deal` (subdivision / single-dwelling) or `03_Townhouse_Deal` (multi-unit townhouse). Enter site area, proposed unit yield, target Gross Floor Area (GFA), agreed or asking land price, up to **10 recent comparable land sales**, and up to **10 comparable finished-property sales**.
3. **Enter Construction, Statutory & Finance Assumptions**
   Input estimated construction rate per SQM/SQFT, acquisition legal/due-diligence allowance, council/municipal contributions per unit, per-unit marketing/legal costs, finance allowance, and an optional project-specific contingency override if the site carries higher build risk.
4. **Read the Instant Verdict & Check Maximum Allowable Offer (MAO)**
   Review **Total Project Cost**, **Net Realization**, **Net Development Profit**, **Achieved POC**, variance against your hurdle, and the automated **`PASS` / `FAIL`** verdict. If the site shows `FAIL`, adjust the purchase price input cell until the verdict flips to `PASS` to identify your maximum acquisition ceiling.
5. **Save or Share the Deal Screening Output**
   Save the `.xlsx` file locally to archive the deal and compare multiple sites side by side.

> **Browser Trial vs. Excel Workbook Scope:** Steps 2 through 4 can be explored with sample numbers in the [interactive browser trial experience](https://hyvoid.github.io/real-estate-development-feasibility-excel/), which also lets you export a one-page PDF screening summary. Persistent global rate settings (`01_Global_Settings`), side-by-side local deal files, both dedicated deal tabs, and full native Excel formula auditing require the `.xlsx` workbook.

---

## The Business Logic & Methodology

### The Industry Logic Behind Early-Stage Deal Screening (and 3 Costly Blind Spots)

> **Core underwriting principle:** In residential property development, land value is a residual—not an independent asking price. A site is only commercially viable once realistic net exit sales absorb every acquisition, construction, statutory, selling, and finance cost plus your required risk-adjusted profit margin.

Early-stage property evaluations frequently break down because key numbers sit scattered across listing emails, broker PDFs, and builder texts. Even experienced buyers commonly run into three structural blind spots:

1. **The "Asking-Price Anchor" (Treating Seller Prices as Market Land Value)**
   - **What happens in practice:** A buyer judges a plot as "well priced" by comparing the seller's asking price against nearby listings or an agent's verbal estimate.
   - **Why it fails:** Asking prices reflect seller expectations, not cleared transaction value or site-yield economics.
   - **The consequence:** Overpaying at acquisition locks in a thin or negative margin before design or construction even starts.
   - **How this workbook addresses it:** Logs up to 10 completed comparable land sales and dynamically filters out empty rows to establish an objective price-per-SQM benchmark and **Model-Indicated Land Value**.

2. **The "Gross-Revenue Illusion" (Confusing Headline GRV with Net Realization)**
   - **What happens in practice:** A developer multiplies expected unit sale price by unit count and compares that headline figure directly against land plus build cost.
   - **Why it fails:** Gross Realization Value (GRV) is not net cash available to the project—selling commissions, marketing budgets, and settlement legal fees leave the project at exit.
   - **The consequence:** Profit looks several percentage points healthier on paper than what actually arrives at settlement.
   - **How this workbook addresses it:** Calculates **GRV** from up to 10 comparable finished-property sales, then automatically strips out percentage-based agent commissions and per-unit marketing/legal costs to report true **Net Realization**.

3. **The "Partial Cost Stack" (Calling a Deal Viable Before Soft Costs and Finance Are Included)**
   - **What happens in practice:** Initial back-of-the-envelope checks sum only land price and raw build cost while treating stamp duty, council levies, architect/engineering fees, contingencies, and finance holding costs as rough afterthoughts.
   - **Why it fails:** Soft costs, statutory contributions, contingencies, and interest allowances routinely add tens or hundreds of thousands to total capital exposure.
   - **The consequence:** A project that looked profitable at first glance turns structurally underwater once real project costs materialize—often after thousands have already been spent on surveys, architects, or legal work.
   - **How this workbook addresses it:** Consolidates acquisition costs, hard build costs, statutory levies, percentage-based professional fees, contingency buffers, and finance allowances into **Total Project Cost** before testing **Profit on Cost (POC)** against your locked hurdle rate.

### Why Understanding Residual Feasibility Is Easy — But Applying It Yourself Breaks Down

In theory, development screening is one simple equation: `Net Sales - Total Cost = Profit`. In practice, building and reusing an ad-hoc spreadsheet across multiple sites becomes fragile as interacting variables drift out of sync:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Variable comparable counts & blank rows** | Fixed `AVERAGE` ranges break with `#DIV/0!` errors or get diluted by zeros when a site only has 3–5 valid comps instead of 10. | Uses dynamic `FILTER` with `ISNUMBER` and `>0` criteria so empty or incomplete comp rows are cleanly excluded from market averages. |
| **Global baseline rates vs. site-specific risk** | Hardcoding tax, fee, or contingency percentages inside formulas causes inconsistent assumptions across deals—or forces manual edits in multiple cells. | Centralizes baseline rates in `01_Global_Settings` while allowing a single project-level contingency override cell that inherits the global rate when left blank. |
| **Townhouse yield & GFA scaling** | Changing unit count or total GFA requires manually updating council levies, unit marketing fees, build cost, and per-door benchmarks. | Links `Proposed_Units_Yield` and `Target_GFA_SQM` across build costs, per-unit levies, selling expenses, average GFA per unit, and land cost per door automatically. |
| **Gross-to-net exit deductions** | Commissions and per-unit settlement/marketing costs are often forgotten or calculated on the wrong base when unit pricing changes. | Automatically links comparable retail averages to GRV, deducts global commission rate and per-unit selling costs, and passes only **Net Realization** to the profit engine. |
| **Blank templates & hurdle boundary errors** | Unfilled tabs show false `FAIL` warnings or `#DIV/0!` errors, while floating-point decimals (e.g., `24.99999%`) trigger misleading boundary verdicts. | Returns `PENDING INPUT` whenever total project cost is zero and applies `ROUND(...,4)` before evaluating achieved POC against the target hurdle. |
| **Repeated screening & formula fragility** | Reusing an unprotected scratch spreadsheet across multiple negotiations leads to accidentally typing over formulas with hardcoded numbers. | Locks all calculation and presentation cells by default while keeping only soft-blue input cells editable—with zero VBA or macros. |

### Everyday DIY Spreadsheets vs. This Workbook

Manual spreadsheets can work well for one-off calculations, but they require constant maintenance and auditing when screening multiple sites under negotiation pressure. Here is how typical ad-hoc screening compares with this structured workbook:

| Real-World Challenge | Common DIY / Ad-Hoc Approach | How This Workbook Handles It |
|---|---|---|
| **Evaluating a new listing quickly** | Rebuilding a rough tab from scratch or copying an old deal file and hoping no stale rates carry over. | Clean separation between global baseline settings (`01_Global_Settings`) and deal tabs (`02_Residential_Deal`, `03_Townhouse_Deal`) for repeatable 5-minute screening. |
| **Testing Maximum Allowable Offer (MAO)** | Manually recalculating stamp duty, acquisition totals, and profit margins after each price revision. | Purchase price flows directly through stamp duty, acquisition total, project cost, POC, and the `PASS`/`FAIL` flag in real time. |
| **Comparing subdivision vs. townhouse options** | Mixing unit-level metrics into single-lot templates or overlooking per-door land efficiency. | Dedicated tabs for residential subdivision and multi-unit townhouse economics, exposing per-door land cost and average GFA per unit automatically. |
| **Sharing numbers with partners or brokers** | Sending messy scratchpads with unexplained formulas and inconsistent formatting. | Standardized input/output layout with color-coded `PASS`/`FAIL` indicators and a clean one-page screening structure (plus PDF summary export in the browser trial). |
| **Auditing the math before committing** | Hunting through nested, inconsistent cell references to check whether soft costs or selling fees were included. | Transparent, one-directional native Excel calculation flow from raw inputs to decision layer, fully documented below. |

---

## Who This Tool Is Built For & Supported Scenarios

### Intended Users

- **First-Time & Independent Property Developers:** Screen off-market land and small infill sites quickly before spending capital on architects, surveyors, or zoning consultants.
- **Small Builders & Renovators Expanding into Development:** Protect construction and development margins from overlooked soft costs, statutory levies, and selling fees.
- **Land Brokers, Real Estate Agents & Acquisitions Staff:** Back up land valuations with comparable evidence and prepare structured preliminary screening summaries for buyers.
- **Joint Venture (JV) Partners & Private Investors:** Run an independent, disciplined sanity check on residential project pitches without complex enterprise software.
- **Architects & Site Planners:** Pair early site-capacity sketches with quick commercial viability feedback at the concept stage.

### Supported Scenarios vs. Scope Boundaries

- **Supported scenarios:** Early-stage feasibility screening for **residential land subdivisions**, **single-dwelling infill projects**, and **small-to-mid multi-unit townhouse developments**; pre-offer MAO benchmarking; quick sensitivity checks on land price, unit yield, GFA, and build rates.
- **Out of scope / follow-up required:** This workbook is engineered specifically for **fast, static early-stage deal screening**. It is **not** a monthly cash-flow model, tax-structuring tool, or institutional multi-stage commercial development suite. Once a site achieves a `PASS`, you should proceed to detailed monthly cash-flow forecasting, formal quantity surveyor (QS) quotes, statutory/planning verification, and full lender due diligence.

---

## Technical Details

Expand the reference block below to inspect the workbook architecture, one-directional data flow, a worked 4-unit townhouse example, exact native Excel formulas, validation rules, and compatibility notes.

<details>
<summary><strong>Click to expand: Workbook Architecture, Worked 4-Unit Example, Excel Formulas & Validation Rules</strong></summary>

### Workbook Architecture

The Excel workbook consists of four connected worksheets built entirely with modern native Excel formulas (zero VBA / zero macros):

| Sheet | Role | Primary Responsibility |
| :--- | :--- | :--- |
| `00_Start_Here` | Onboarding | Usage instructions, color legend, methodology explanation, and a completed benchmark example |
| `01_Global_Settings` | Parameters | Central investment assumptions, currency display, hurdle rates, and standard cost percentages |
| `02_Residential_Deal` | Decision Engine | Residential subdivision / single-dwelling development screening |
| `03_Townhouse_Deal` | Decision Engine | Multi-unit townhouse development screening |

The calculation architecture follows a strict one-directional flow:

```text
RAW DEAL INPUTS
     |
     +-- Site / Yield / GFA
     +-- Land Comparables (up to 10)
     +-- Retail Comparables (up to 10)
     +-- Acquisition Assumptions
     +-- Development Cost & Finance Assumptions
     |
     v
CALCULATION ENGINE
     |
     +-- Comparable Market Averages (Dynamic FILTER)
     +-- Land Acquisition Cost
     +-- Gross Realisation (GRV)
     +-- Selling Costs
     +-- Net Realisation
     +-- Development Costs (Hard, Statutory, Soft, Contingency)
     +-- Finance Allowance
     +-- Total Project Cost
     |
     v
DECISION LAYER
     |
     +-- Net Development Profit
     +-- Profit on Cost (POC)
     +-- Target POC Hurdle
     +-- PASS / FAIL / PENDING INPUT
```

### Decision Framework

```text
Comparable Land Evidence
        |
        v
Land Market Price Benchmark
        |
        v
Model-Indicated Land Value
        |
        v
Actual Acquisition Cost  +  Development & Finance Costs
        |
        v
Finished-Property Comparable Evidence -> Gross Realisation -> Less Selling Costs -> Net Realisation
        |
        v
Net Development Profit -> Profit on Cost (POC) vs. Investment Hurdle -> PASS / FAIL
```

### Worked Example Scenario (4-Unit Townhouse Project)

The following **illustrative example** demonstrates how the full cost stack exposes a structurally underwater deal even when the land price sits below the comparable market benchmark:

| Input | Illustrative Value |
| :--- | ---: |
| Site area | 800 sqm |
| Proposed units | 4 |
| Target GFA | 600 sqm (150 sqm/unit) |
| Agreed purchase price | $900,000 |
| Acquisition legal / due diligence | $15,000 |
| Stamp duty | 5.50% |
| Average comparable land value | $1,150/sqm |
| Average comparable townhouse sale price | $650,000/unit |
| Construction rate | $2,800/sqm |
| Council contribution | $12,000/unit |
| Professional fees | 6.00% of build cost |
| Contingency | 5.00% of build cost |
| Finance allowance | $100,000 |
| Sales commission | 2.20% |
| Marketing / legal | $8,000/unit |
| Target POC hurdle | 25.00% |

**Automated Calculation Breakdown:**

```text
Acquisition Cost  = $900,000 + ($900,000 * 5.5%) + $15,000         = $964,500
Construction Cost = 600 sqm * $2,800                               = $1,680,000
Council Levies    = 4 * $12,000                                    = $48,000
Professional Fees = $1,680,000 * 6%                                = $100,800
Contingency       = $1,680,000 * 5%                                = $84,000
Finance Allowance = $100,000                                       = $100,000
------------------------------------------------------------------------------
Total Project Cost                                                 = $2,977,300

Gross Realisation = 4 * $650,000                                   = $2,600,000
Selling Costs     = ($2,600,000 * 2.2%) + (4 * $8,000)             = $89,200
------------------------------------------------------------------------------
Net Realisation                                                    = $2,510,800

Net Development Profit = $2,510,800 - $2,977,300                   = -$466,500
Achieved POC           = -$466,500 / $2,977,300                    = -15.67%
Deal Verdict                                                       = FAIL
```

**Takeaway:** Although the `$900,000` land price appears favorable relative to the `$920,000` comparable land benchmark (`800 sqm * $1,150/sqm`), the full cost stack reveals a `-$466,500` projected loss. The developer immediately sees which levers—land price, unit yield, build specification, or exit pricing—must change before committing further costs.

### Complete Excel Formula Reference

#### Planning & Per-Unit Metrics

**Average GFA per unit**
```excel
=IF(C6>0,ROUND(C7/C6,2),0)
```

**Land cost per door**
```excel
=IF(C6>0,ROUND(C31/C6,0),0)
```

#### Land Comparable Engine

**Comparable land price per square metre**
```excel
=IF(D14:D23="","",
   IF(ISNUMBER(C14:C23/D14:D23),
      ROUND(C14:C23/D14:D23,2),
      ""
   )
)
```

**Average comparable land price**
```excel
=IFERROR(
   AVERAGE(
      FILTER(
         E14:E23,
         (ISNUMBER(E14:E23))*(E14:E23>0)
      )
   ),
   0
)
```

**Model-indicated land value**
```excel
=ROUND(C5*E24,0)
```

#### Sales Comparable & Realisation Engine

**Comparable sale price per square metre**
```excel
=IF(E36:E45="","",
   IF(ISNUMBER(D36:D45/E36:E45),
      ROUND(D36:D45/E36:E45,2),
      ""
   )
)
```

**Average comparable unit price**
```excel
=IFERROR(
   AVERAGE(
      FILTER(
         D36:D45,
         (ISNUMBER(D36:D45))*(D36:D45>0)
      )
   ),
   0
)
```

**Gross realisation**
```excel
=ROUND(C6*D46,0)
```

**Agent commission**
```excel
=ROUND(C50*'01_Global_Settings'!$C$9,0)
```

**Total selling costs**
```excel
=C51+(C6*C52)
```

**Net realisation**
```excel
=C50-C53
```

#### Development Cost Engine

**Total build cost**
```excel
=ROUND(C7*C58,0)
```

**Council contributions**
```excel
=ROUND(C6*C60,0)
```

**Professional fees**
```excel
=ROUND(C59*'01_Global_Settings'!$C$7,0)
```

**Contingency with project-level override**
```excel
=ROUND(
   C59*IF(
      C63="",
      '01_Global_Settings'!$C$8,
      C63
   ),
   0
)
```

**Total development costs**
```excel
=SUM(C59,C61,C62,C64)
```

#### Final Decision Engine

**Total project cost**
```excel
=C31+C65+C69
```

**Net development profit**
```excel
=C54-C70
```

**Profit on Cost (POC)**
```excel
=IF(C70>0,C71/C70,0)
```

**Target POC threshold**
```excel
='01_Global_Settings'!$C$5
```

**Deal verdict**
```excel
=IF(
   C70=0,
   "PENDING INPUT",
   IF(
      ROUND(C72,4)>=ROUND(C73,4),
      "PASS",
      "FAIL"
   )
)
```

### Validation Rules & Error Protection

| Field / Area | Rule | Error / Decision Behavior |
| :--- | :--- | :--- |
| `Site_Area_SQM` | Must represent a valid positive site area | Incomplete inputs prevent a misleading decision |
| `Proposed_Units_Yield` | Must be greater than zero for unit metrics | Guarded against division-by-zero errors |
| `Target_GFA_SQM` | Total development Gross Floor Area | Drives total construction cost |
| Land & sales comp rows | Blank or invalid rows ignored via `FILTER` | Empty rows never dilute market averages |
| Purchase price | Actual acquisition assumption | Drives acquisition cost and final POC |
| Stamp duty & fee rates | Controlled centrally in `01_Global_Settings` | Automatically applied across deal tabs |
| Contingency | Global default or project-specific override | Blank project cell inherits global rate |
| Project cost | Must be greater than zero for POC | Zero cost returns `PENDING INPUT` (not `FAIL`) |
| POC comparison | Rounded to 4 decimals before comparison | Prevents floating-point boundary errors |
| Workbook protection | Calculation cells locked by default | Prevents accidental formula deletion |

### Visual Operating Rules, Compatibility & Trial Implementation Note

| Visual State | Meaning | User Action |
| :--- | :--- | :--- |
| Soft blue | Unlocked input cell | Enter or edit deal assumptions |
| White / grey | Locked calculation or label cell | Do not edit |
| Green | `PASS` | Deal clears your investment hurdle |
| Red | `FAIL` | Deal falls below your investment hurdle |

- **Supported Excel Platforms:** Microsoft 365 and Excel 2021 or later (required for dynamic-array `FILTER` formulas). Google Sheets is supported as an alternative delivery copy; download as `.xlsx` and run final calculations in Microsoft Excel for full dynamic-array formula fidelity.
- **Zero-Macro Design:** Built entirely with native Excel formulas—safe to open without macro security warnings.
- **Browser Trial Note:** The GitHub Pages experience implements a streamlined browser-based walkthrough for rapid deal testing and one-page PDF summary export. It is intentionally scoped as an interactive trial rather than a replacement for the 4-sheet `.xlsx` workbook.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report technical issues, or follow product updates through the links below:

- **Questions & workflow fit (including Google Sheets copy requests):** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a reproducible bug or issue:** [Open the product issue form](https://github.com/HyVoid/real-estate-development-feasibility-excel/issues/new?template=bug-report.yml) *(include the affected tab/workflow, Excel or browser version, and steps to reproduce)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy & safe examples reminder: Do not publish property-owner details, seller/buyer identities, lender offers, contracts, settlement statements, unredacted accounting exports, or confidential site acquisition terms in public GitHub Issues or Discussions. Use synthetic numbers or redacted sample rows whenever possible. For the browser-based trial experience, do not enter confidential production deal data until you have independently reviewed its current privacy and data-handling information and confirmed that its use is appropriate; this README does not claim that browser data is processed only on your device or is never transmitted or retained._

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Theseus Workshop Product Page](https://theseusworkshop.com/l/mmabu?utm_source=github&utm_medium=GitHub%20README)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

Related toolkits that support adjacent stages of property evaluation, financing, construction costing, and cash-flow planning:

- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — Estimate what a property is worth across multiple valuation methods, tax rules, and CapEx scenarios.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Test whether a multifamily acquisition still creates equity after renovation and operating costs.
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — Evaluate bridge or fix-and-flip loan sizing and pricing under different borrower and collateral assumptions.
- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — Track which contractor jobs and clients remain profitable once actual site costs are recorded.
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — Model UK residential build margins as trade rates, waste factors, and site logistics shift.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Follow up a passing project screen with rolling liquidity tracking to spot upcoming cash shortfalls.

---

## License

This repository and its documentation are released under the **Apache License 2.0** (see the repository [LICENSE](https://www.apache.org/licenses/LICENSE-2.0) terms). You may use, modify, distribute, and adapt the repository materials subject to the terms of the Apache License 2.0.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your project planning clearer, smoother, and more rewarding.
