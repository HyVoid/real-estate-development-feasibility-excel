# Real Estate Development Deal Screening Tool: Multi-Scheme Feasibility, Cash Flow & IRR Excel Template
<img width="1920" height="849" alt="image" src="https://github.com/user-attachments/assets/b340b707-6f95-450f-b10f-05fbb77aae1e" />

 
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
![Version](https://img.shields.io/badge/Release-2.0.0-informational.svg)
![Offer](https://img.shields.io/badge/Excel%20Workbook-Free%20%2F%20Pay%20What%20You%20Want%20($0%2B)-brightgreen.svg)
![Trial](https://img.shields.io/badge/Browser%20Experience-Interactive%20Trial-informational.svg)
![Status](https://img.shields.io/badge/Updates-Actively%20Maintained-blue.svg)
![Macros](https://img.shields.io/badge/VBA%20%2F%20Macros-None%20Required-success.svg)
 
**Real Estate Development Deal Screening Tool** is an Excel feasibility workbook that tests **different development products on the same site side by side**: detached sale, townhouse sale and hold-for-rent, all run through one shared cost structure. Designed for independent property developers, small builders, land brokers, and JV investors, it takes one set of site inputs and market comparables, then calculates for each of up to three schemes the **Gross Realisation**, **Net Realisation**, **Total Project Cost**, **Profit on Cost (POC)**, **pessimistic and optimistic cases**, **price cushion**, **land price ceiling**, and a **monthly cash-flow model** with **unlevered and equity IRR, equity multiple, peak equity and post-tax profit**. Each scheme receives a **`PASS`**, **`CAUTION`**, **`FAIL`**, or **`INCOMPLETE`** screening verdict before you commit capital to formal studies.
 
- **Try the workflow:** [Open the interactive browser trial experience](https://hyvoid.github.io/real-estate-development-feasibility-excel/): walk through a representative deal-screening flow in your browser and export a one-page PDF deal summary. The browser trial demonstrates the core screening process; it does not replace the full offline Excel workbook.
- **Use the Excel workbook:** [Get the Full Excel Feasibility Workbook — Free / Pay What You Want ($0+)](https://theseusworkshop.com/l/mmabu?utm_source=github&utm_medium=GitHub%20README). Download the complete `.xlsx` workbook on **Theseus Workshop** to run local offline screenings, compare schemes on the same site, model cash flow and IRR, and keep permanent deal files. Two editions are provided: a **Sample** edition with fictional demonstration data and a **Blank** edition ready for your own deal.
- **Alternative delivery channel (Google Sheets copy):** Prefer a Google Sheets copy? Leave your **email address** and the **repository name (`real-estate-development-feasibility-excel`)** in [GitHub Discussions — Questions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions), and we will send you a Google Sheets download link within 24 hours. *(The workbook is designed for Microsoft Excel. Download as `.xlsx` and run final calculations in Excel; protection, conditional formatting, data bars and the chart may not behave identically in Google Sheets.)*
 
**Current release: 2.0.0** — see [RELEASE_NOTES.md](https://github.com/HyVoid/real-estate-development-feasibility-excel/releases/tag/2.0.0).
 
---
 
## Browser Trial Experience vs. Full Excel Workbook at a Glance
 
The product is one complete Excel workbook (available on a **Free / Pay What You Want `$0+`** basis, with a Google Sheets copy on request as an alternative delivery channel) paired with a browser-based interactive trial on GitHub Pages. The trial demonstrates the core screening flow; the Excel workbook is the full local analysis environment.
 
| Capability / Component | Browser Trial Experience (GitHub Pages) | Full Excel Workbook (`.xlsx`) |
|---|:---:|:---:|
| **Best For** | Exploring the screening workflow quickly with sample numbers | Running repeatable feasibility checks and product comparisons on real acquisition sites |
| **Privacy / Offline Use** | Runs in browser; review current privacy/data-handling terms before entering real deal data (use sample data for evaluation) | Runs locally on your device in Microsoft Excel; no third-party upload required |
| **Save & Reuse Work** | Session-based trial; supports exporting a one-page PDF summary | Save unlimited local `.xlsx` deal files and archive histories |
| **Reusable Global Settings (`01_Global_Settings`)** | Basic session assumptions | Included: hurdle, scenario sizes, stamp duty method and brackets, cost allowances, financing, income tax, cap rate and check thresholds set once for all schemes |
| **Same-Site Multi-Scheme Comparison** | Representative walkthrough | Included: up to 3 schemes side by side (Detached Sale, Townhouse Sale, Hold for Rent) |
| **Unit Mix Pricing** | Excel workbook only | Included: up to 4 unit types per scheme, each with its own size and price adjustment |
| **Comparable Benchmarking** | Representative comp inputs | Included: 10 land comps, 12 sales comps (by product type) and 10 rental comps, with sample-size and area-consistency flags |
| **Stamp Duty** | Representative inputs | Included: progressive bracket table, flat rate, or actual-amount override |
| **Monthly Cash Flow, IRR & Income Tax** | Excel workbook only | Included: unlevered and equity IRR, equity multiple, peak equity, payback month, post-tax profit, cumulative equity chart |
| **Protected Formula Architecture** | Web interface | Included: yellow unlocked inputs, locked formulas on every sheet, zero VBA/macros |
| **Access / Commercial Offer** | Free browser trial (no signup) | Free / Pay What You Want (`$0+`) via Theseus Workshop (or Google Sheets copy on request) |
 
---
 
## What It Helps You Track
 
Early-stage property deals require connecting land pricing, exit values, product choice, timing and the full cost stack into one consistent return test. This workbook tracks the core commercial variables behind residential development feasibility:
 
| User Question / Problem | What the Tool Handles | Result or Decision Supported |
|---|---|---|
| **Which product works best on this site?** | Runs up to three schemes (detached, townhouse, hold-for-rent) through the same cost structure on one comparison sheet. | Side-by-side verdict, POC, profit, IRR, equity need and risk self-assessment for each scheme. |
| **Am I overpaying for the land?** | Averages up to 10 land comps (blank rows ignored), compares the agreed price with the model-indicated value, and solves for a land price ceiling. | A market-backed reference plus the **land price ceiling**: the highest land price that still meets your target POC. |
| **What is true net revenue, and do different units price differently?** | Prices each unit type from comps rate per sqm × its own area × your price adjustment, then deducts commission and per-unit marketing/legal costs. | **Net Realisation** that reflects unit size and mix, available to cover land, build and finance costs. |
| **Are hidden soft costs, duty and financing eroding the margin?** | Stacks purchase price, bracketed stamp duty, legal fees, construction, council fees, professional fees, contingency, an allowance for other unlisted items, holding costs and modelled financing. | One **Total Project Cost** before any go/no-go commitment. |
| **How fragile is the margin?** | Re-runs each scheme under pessimistic and optimistic price/cost assumptions and calculates how far price can fall before the target POC is lost. | **Pessimistic / optimistic POC**, **price cushion**, and a `CAUTION` flag when the buffer is thin. |
| **Does the return justify the capital and time?** | Builds a monthly cash flow with debt drawdown, monthly interest, repayment from proceeds and income tax. | **Unlevered IRR, equity IRR (pre- and post-tax), equity multiple, peak equity, payback month, realised post-tax profit.** |
| **Should I sell or hold?** | Values a hold scheme as net operating income ÷ cap rate, reports yield on cost against the cap rate, and models rents plus an exit at the end of the hold period. | **Yield-on-cost spread** for the completion valuation and a realised hold return for IRR. |
| **What risks sit outside the numbers?** | Six low / medium / high self-assessment items per scheme (approvals, absorption, construction, financing, holding burden, policy and tax). | Qualitative risk shown beside the numbers, never mixed into the calculation. |
| **Can I trust the inputs?** | Flags small comp samples, unit-area mismatches against comps, the source of each unit value, and a land price far from the comps-indicated value. | Data-quality warnings, and `INCOMPLETE` (not a false `FAIL`) when required inputs are missing. |
 
---
 
## Quick Start Workflow
 
The workbook uses a protected, formula-driven layout with zero macros. Type your assumptions only into the **light-yellow input cells**; all calculations, verdicts and charts update automatically. Every sheet is protected without a password.
 
1. **Configure Global Settings (`01_Global_Settings`)**
   Set the target **POC** hurdle, pessimistic and optimistic case sizes, stamp duty method (bracket table or flat rate) and brackets, professional fee, contingency and other-unlisted-items allowances, holding cost rate, financing (LVR, interest rate, upfront fee), construction spend curve, income tax rate, sales commission, sales price basis (ex-tax or tax-inclusive), hold-for-rent assumptions (vacancy, operating expenses, cap rate) and the check thresholds. **The defaults are illustrative, not market data. Replace them before relying on any output.**
2. **Enter the Site and Market Comparables (`02_Site_Comps`)**
   Enter site area, agreed or intended land price, legal and due-diligence fees, an optional stamp duty override, then land comps, sales comps (choose Detached Sale or Townhouse Sale for each) and rental comps (monthly rent per unit).
3. **Define Up to Three Schemes (`03_Schemes`)**
   For each scheme choose a product type, then enter the unit mix (up to four unit types, each with its own count, GFA per unit and price adjustment), construction rate, council fees per unit, marketing and settlement costs, optional overrides, and the timeline in months (pre-construction, construction, post-completion, and lease-up delay for hold schemes). Leave a scheme column blank to ignore it.
4. **Rate the Qualitative Risks (`03_Schemes`, bottom section)**
   Score each scheme low / medium / high on six risk items. This does not affect the numbers; it appears beside them on the comparison sheet.
5. **Read the Comparison (`06_Compare`)**
   Read the verdict first, then the pessimistic case and price cushion, then IRR, equity multiple and peak equity, then the land price ceiling and the data-quality flags. `INCOMPLETE` means required inputs are missing; it does not mean the project is bad.
6. **Save or Share the Output**
   Save the `.xlsx` locally to archive the deal and compare sites over time.
 
> **Browser Trial vs. Excel Workbook Scope:** The trial demonstrates the core screening flow with sample numbers and exports a one-page PDF summary. Multi-scheme comparison, unit mix pricing, bracketed stamp duty, the monthly cash-flow model and IRR outputs, income tax, persistent global settings and native Excel formula auditing are part of the `.xlsx` workbook.
 
### How to Read the Verdict
 
| Verdict | Meaning | Typical Next Step |
|---|---|---|
| **`PASS`** (green) | Base-case POC meets the target and the pessimistic case stays at or above your floor. | Check the **price cushion** and **data-quality flags** before relying on it; a `PASS` can still sit close to the hurdle. |
| **`CAUTION`** (blue) | Base-case POC meets the target, but the pessimistic case falls below your floor. | Treat as fragile; renegotiate price or test a different scheme. |
| **`FAIL`** (red) | Base-case POC is below the target hurdle. | Compare the agreed price with the **land price ceiling**. |
| **`INCOMPLETE`** (grey) | A required input is missing; the cell lists what is missing. | Complete the listed inputs. |
| **`—`** | Scheme column is blank and ignored. | None. |
 
---
 
## The Business Logic & Methodology
 
### The Industry Logic Behind Early-Stage Deal Screening (and 4 Costly Blind Spots)
 
> **Core underwriting principle:** In residential property development, land value is a residual, not an independent asking price. A site is only commercially viable once realistic net exit proceeds absorb every acquisition, construction, statutory, selling and finance cost plus your required risk-adjusted return, and the product you build should be the one that clears that test best.
 
Early-stage evaluations frequently break down because key numbers sit scattered across listing emails, broker PDFs and builder texts. Even experienced buyers commonly run into four structural blind spots:
 
1. **The "Asking-Price Anchor" (Treating Seller Prices as Market Land Value)**
   - **What happens in practice:** A buyer judges a plot as "well priced" by comparing the seller's asking price with nearby listings or an agent's verbal estimate.
   - **The consequence:** Overpaying at acquisition locks in a thin or negative margin before design or construction starts.
   - **How this workbook addresses it:** Averages completed comparable land sales, reports the deviation of your agreed price from the model-indicated value, and solves for the **land price ceiling** that still meets your target POC.
 
2. **The "Gross-Revenue Illusion" (Confusing Headline Sales with Net Realisation)**
   - **What happens in practice:** A developer multiplies a headline unit price by unit count and compares it with land plus build cost, ignoring unit size differences and selling leakage.
   - **The consequence:** Profit looks several points healthier on paper than what reaches settlement, and larger or smaller units are priced as if identical.
   - **How this workbook addresses it:** Prices every unit type from the comps rate per sqm times its own area and your adjustment, then strips out commission and per-unit marketing and legal costs to report true **Net Realisation**.
 
3. **The "Partial Cost Stack" (Calling a Deal Viable Before Soft Costs, Duty and Finance Are Included)**
   - **What happens in practice:** Back-of-the-envelope checks sum land and raw build cost while treating duty, levies, fees, contingency, holding costs and interest as afterthoughts.
   - **The consequence:** A project that looked profitable turns underwater once real costs land, often after money has gone into surveys, architects or legal work.
   - **How this workbook addresses it:** Consolidates bracketed stamp duty, construction, council fees, professional fees, contingency, an other-items allowance, holding costs and timeline-based financing into one **Total Project Cost**.
 
4. **The "Single-Point, Single-Product" Blind Spot (One Number, One Design, No Time)**
   - **What happens in practice:** A deal is judged on one base-case margin for one product, with no downside test and no sense of how long capital is tied up.
   - **The consequence:** A margin that passes by a hair is treated as safe, and an alternative product that would have worked better is never tested.
   - **How this workbook addresses it:** Runs three products through the same engine, shows pessimistic and optimistic POC and the **price cushion**, and adds a monthly cash flow so IRR, equity multiple, peak equity and payback show the cost of time.
 
### Why Understanding Residual Feasibility Is Easy, but Applying It Yourself Breaks Down
 
In theory, screening is one equation: `Net Sales - Total Cost = Profit`. In practice, an ad-hoc spreadsheet becomes fragile as interacting variables drift out of sync:
 
| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
|---|---|---|
| **Variable comparable counts & blank rows** | Fixed `AVERAGE` ranges break with `#DIV/0!` or get diluted by zeros when a site has only 3–5 valid comps. | Per-row ratios and `AVERAGEIFS` ignore empty rows; a sample-size flag warns when comps are few. |
| **Unit size and price mismatch** | Revenue uses one average price even when planned units are larger, smaller or premium. | Revenue follows comps rate per sqm × each unit type's area × adjustment; an area-consistency flag compares your average unit size with the comps. |
| **Progressive stamp duty** | A single flat rate over- or under-states duty depending on price. | A bracket table of marginal rates, a flat-rate option and an actual-amount override; the land price ceiling is solved consistently with whichever is active. |
| **Financing and timing** | A lump-sum "finance allowance" ignores how long money is outstanding. | Debt is drawn as land and development costs are incurred and repaid from settlement or exit proceeds; interest follows the timeline. |
| **Sell vs. hold comparisons** | A rental scheme is judged by a sale-style margin, or the two are compared as if they were the same thing. | Hold schemes are valued as NOI ÷ cap rate for POC and run on rents plus a cap-rate exit for IRR; the basis is labelled on the comparison sheet. |
| **Blank templates & hurdle boundary errors** | Unfilled sheets show false `FAIL` warnings or `#DIV/0!`; decimals such as `24.99999%` trigger misleading boundary verdicts. | Missing required inputs return `INCOMPLETE` with a list; POC is rounded to 4 decimals before comparison with the hurdle. |
| **Repeated screening & formula fragility** | Reusing an unprotected scratch file leads to hardcoded numbers typed over formulas. | Every sheet is protected (no password); only light-yellow input cells are editable; zero VBA or macros. |
 
### Everyday DIY Spreadsheets vs. This Workbook
 
| Real-World Challenge | Common DIY / Ad-Hoc Approach | How This Workbook Handles It |
|---|---|---|
| **Evaluating a new listing quickly** | Rebuilding a rough tab or copying an old file and hoping no stale rates carry over. | Clean separation between global settings, site and comps, scheme inputs and the comparison sheet. |
| **Testing how much to offer** | Manually recalculating duty, acquisition totals and margin after each price revision. | A land price ceiling per scheme shows the highest price that still meets the target POC; the agreed price is compared against it. |
| **Comparing detached, townhouse and hold options** | Separate files with inconsistent assumptions. | One site, one cost structure, three scheme columns, one comparison sheet. |
| **Sharing numbers with partners or brokers** | Sending messy scratchpads with unexplained formulas. | Standardised layout with colour-coded verdicts and a cumulative equity cash-flow chart. |
| **Auditing the math before committing** | Hunting through nested, inconsistent references. | One-directional flow from inputs to decision layer, documented below; calculation sheets can be unhidden for inspection. |
 
---
 
## Who This Tool Is Built For & Supported Scenarios
 
### Intended Users
 
- **First-Time & Independent Property Developers:** Screen off-market land and small infill sites before spending on architects, surveyors or planners.
- **Small Builders & Renovators Expanding into Development:** Protect margins from overlooked soft costs, statutory levies and selling fees.
- **Land Brokers, Real Estate Agents & Acquisitions Staff:** Back land valuations with comparable evidence and prepare structured preliminary screens.
- **Joint Venture (JV) Partners & Private Investors:** Run an independent, disciplined sanity check on project pitches without enterprise software.
- **Architects & Site Planners:** Pair early capacity sketches with quick commercial feedback on which product to pursue.
 
### Supported Scenarios vs. Scope Boundaries
 
- **Supported scenarios:** Early-stage feasibility screening and product comparison for **residential subdivisions**, **detached infill**, **small-to-mid townhouse developments** and **build-to-hold rental** on the same site; pre-offer price benchmarking using the land price ceiling; quick sensitivity checks on price, cost, unit mix, timeline, duty and financing.
- **Out of scope / follow-up required:** This is a **screening workbook with a simplified monthly cash flow**, not a lender-grade cash-flow model, tax-structuring tool or institutional development suite. It does not model pre-sale deposits, interest capitalisation, tax loss carry-forward or depreciation, GST/VAT timing, staged releases, or price and rate changes over time. Once a scheme achieves a `PASS`, proceed to detailed cash-flow forecasting, formal quantity-surveyor quotes, planning and statutory verification, tax advice and full lender due diligence.
 
---
 
## Technical Details
 
Expand the reference block below to inspect the workbook architecture, data flow, calculation rules, a worked example, readable formula reference, validation rules and compatibility notes.
 
<details>
<summary><strong>Click to expand: Workbook Architecture, Calculation Rules, Worked Example, Formula Reference & Validation Rules</strong></summary>
 
### Workbook Architecture
 
The Excel workbook consists of seven connected worksheets built from native Excel formulas (zero VBA / zero macros). Scheme A, B and C occupy the same columns on every sheet that shows them.
 
| Sheet | Visibility | Role | Primary Responsibility |
| :--- | :--- | :--- | :--- |
| `00_Start_Here` | Visible | Onboarding | Purpose, five-step workflow, colour legend, key concepts and known limitations |
| `01_Global_Settings` | Visible | Parameters | Hurdles, scenario sizes, cost allowances, stamp duty method and bracket table, financing, spend curve, income tax, hold-for-rent assumptions, check thresholds |
| `02_Site_Comps` | Visible | Inputs | Site and land price, legal fees, stamp duty override, land comps, sales comps by product type, rental comps |
| `03_Schemes` | Visible | Inputs | Product type, unit mix, costs and overrides, timeline, qualitative risk self-assessment for up to three schemes |
| `04_Calc` | Hidden | Calculation | Scalar engine: revenue, costs, financing coefficients, scenarios, tax and IRR outputs, price cushion, land price ceiling, verdict logic |
| `05_CashFlow` | Hidden | Calculation | Monthly grid (month 0 to 120) per scheme: spend, inflows, debt, interest, tax and cumulative equity cash flow |
| `06_Compare` | Visible | Decision layer | Verdicts, POC and scenarios, scale and funding, IRR and returns, tax, cushion and land price ceiling, hold metrics, data-quality flags, risk self-assessment, cumulative equity chart |
 
The calculation architecture follows a strict one-directional flow:
 
```text
RAW INPUTS
     |
     +-- Global Settings (hurdles, allowances, duty, financing, tax, cap rate)
     +-- Site, Land Price, Legal Fees, Stamp Duty Override
     +-- Land Comps (10) / Sales Comps by Product Type (12) / Rental Comps (10)
     +-- Scheme Inputs: Product Type, Unit Mix (4 types), Costs, Timeline
     |
     v
CALCULATION ENGINE (04_Calc + 05_CashFlow)
     |
     +-- Comps averages by product type (AVERAGEIFS, blank rows ignored)
     +-- Revenue: comps rate per sqm x unit area x (1 + adjustment)   [sale]
     |            monthly rent -> NOI -> valuation at cap rate        [hold]
     +-- Selling costs, Net Realisation
     +-- Land: price + stamp duty (brackets / flat / override) + legal
     +-- Development: construction, council fees, professional fees,
     |                contingency, other unlisted allowance
     +-- Holding costs, Financing (timeline-derived)
     +-- Total Project Cost
     +-- Monthly cash flow -> debt -> interest -> tax -> equity cash flow
     |
     v
DECISION LAYER (06_Compare)
     |
     +-- Net Development Profit, POC, pessimistic / optimistic POC
     +-- Price cushion, land price ceiling
     +-- Unlevered / equity IRR, equity multiple, peak equity, payback
     +-- Income tax, realised post-tax profit
     +-- PASS / CAUTION / FAIL / INCOMPLETE
```
 
### Decision Framework
 
```text
Comparable Land Evidence -> Model-Indicated Land Value -> Compare with Agreed Land Price
        |
        v
Land Acquisition Cost + Development + Holding + Financing = Total Project Cost
        |
        v
Comparable Sales / Rental Evidence -> Unit-Mix Revenue -> Net Realisation (or Valuation)
        |
        v
Net Development Profit -> POC vs. Hurdle -> Pessimistic POC vs. Floor -> Verdict
        |
        v
Monthly Cash Flow -> IRR, Equity Multiple, Peak Equity, Payback, Post-Tax Profit
```
 
### Calculation Rules
 
**Timeline and cash-flow rules (per scheme, months 0 to 120)**
 
| Item | Rule |
| :--- | :--- |
| Total duration `T` | Pre-construction + construction + post-completion months; must not exceed 120 |
| Land and acquisition | Paid in full in month 0 (price, stamp duty, legal fees) |
| Professional fees | Spread evenly over pre-construction and construction months |
| Council fees | Paid in the month construction starts |
| Construction, contingency, other allowance | Spread over the construction months using the selected curve (S-curve or straight-line) |
| Holding cost | Monthly from month 1 to `T` on the land price |
| Sale proceeds | Net proceeds settle evenly over the post-completion months |
| Hold-for-rent inflows | NOI ÷ 12 monthly after the lease-up delay; exit at month `T` at NOI ÷ cap rate, less sales commission |
| Debt | Draws `LVR` × (land + development spend) as incurred; repaid pro rata with settlements (sale) or in full at exit (hold) |
| Interest and fees | Interest paid in cash monthly on the prior month's balance; upfront fee on each drawdown; a financing override, if entered, is spread in proportion to the modelled profile |
| Income tax | Flat rate on positive realised pre-tax profit after financing, paid in month `T`; no loss carry-forward |
| IRR | Monthly IRR annualised as `(1 + IRR)^12 - 1`; `n/a` when no IRR exists |
| Scenarios | Pessimistic / optimistic cases change price (or valuation) and development cost, not land cost; IRR and tax outputs use the base case only |
 
**Why S-curve and straight-line spend give the same total interest:** the symmetric S-curve has the same average cumulative spend as straight-line, so the choice changes IRR and payback timing but not total interest or POC.
 
### Worked Example Scenario (Scheme B: Townhouse Sale, Sample Edition)
 
The Sample edition ships with fictional data. Scheme B shows how bracketed duty, unit mix and modelled financing flow through to the verdict. **All inputs and defaults are illustrative, not market data.**
 
| Input | Illustrative Value |
| :--- | ---: |
| Site area | 850 sqm |
| Agreed purchase price | 1,100,000 |
| Legal / due diligence | 14,000 |
| Stamp duty | Bracket table (illustrative brackets: 1% from 0, 3% from 300,000, 4% from 600,000, 5% from 1,000,000, 6% from 3,000,000) |
| Townhouse comps | 3 comps averaging about 6,533 per sqm |
| Unit mix | 2 units × 145 sqm (0% adjustment) + 2 units × 155 sqm (+3% adjustment) = 600 sqm |
| Construction rate | 2,200 per sqm |
| Council fees | 25,000 per unit |
| Marketing / legal | 3,000 per unit |
| Professional fees / contingency / other allowance | 6% / 5% / 5% of construction |
| Holding cost | 1% of land price per year |
| Financing | LVR 65%, interest 7%, upfront fee 1% |
| Timeline | 6 months pre-construction + 12 construction + 6 settlement = 24 months |
| Sales commission | 2.2% |
| Target POC / pessimistic floor | 25% / 0% |
| Pessimistic case | price -10%, development cost +10% |
| Income tax | 25% |
 
**Calculation Breakdown:**
 
```text
Stamp duty         = 1% x 1,100,000 + 2% x 800,000 + 1% x 500,000 + 1% x 100,000   = 33,000
Land acquisition   = 1,100,000 + 33,000 + 14,000                                   = 1,147,000
 
Construction       = 600 sqm x 2,200                                               = 1,320,000
Council fees       = 4 x 25,000                                                    = 100,000
Professional fees  = 1,320,000 x 6%                                                = 79,200
Contingency        = 1,320,000 x 5%                                                = 66,000
Other allowance    = 1,320,000 x 5%                                                = 66,000
Development cost                                                                   = 1,631,200
 
Holding cost       = 1,100,000 x 1% x 24 / 12                                      = 22,000
Financing (modelled from timeline)                                                 = 170,593
------------------------------------------------------------------------------------------
Total Project Cost                                                                 = 2,970,793
 
Gross Realisation  = 6,533 x (2 x 145 + 2 x 155 x 1.03)                            = 3,980,689
Selling costs      = 3,980,689 x 2.2% + 4 x 3,000                                  = 99,575
------------------------------------------------------------------------------------------
Net Realisation                                                                    = 3,881,114
 
Net Development Profit = 3,881,114 - 2,970,793                                     = 910,321
POC                    = 910,321 / 2,970,793                                       = 30.64%
Pessimistic / Optimistic POC                                                       = 11.2% / 41.2%
Price cushion                                                                      = 4.3%
Land price ceiling                                                                 = 1,215,361
Verdict                                                                            = PASS
```
 
**Cash-flow outputs (same scheme):** unlevered IRR 30.2%, equity IRR 61.9% pre-tax and 48.8% post-tax, equity multiple 1.61x, peak equity 1,122,594, payback in month 22, income tax 227,580, realised post-tax profit 682,741.
 
**Takeaway:** The scheme passes the 25% hurdle, yet the price cushion is only 4.3%: a modest fall in sale price would take it below the hurdle. The high equity IRR reflects the illustrative 65% leverage and short timeline. Read the cushion and the data-quality flags, not the verdict alone.
 
**The three sample schemes side by side (illustrative):**
 
| | A · Detached | B · Townhouse | C · Hold & rent |
|---|---:|---:|---:|
| Verdict | FAIL | PASS | FAIL |
| POC (base) | 8.0% | 30.6% | -15.3% |
| Equity IRR (post-tax) | 14.4% | 48.8% | -10.5% |
| Peak equity | 989,664 | 1,122,594 | 1,159,793 |
| Land price ceiling | 787,026 | 1,215,361 | 269,921 |
 
### Readable Formula Reference
 
The workbook formulas reference named parameters (for example `cfg_POC`, `cfg_Comm`, `site_Price`) and rows of the hidden `04_Calc` sheet. The expressions below are written with descriptive names so the logic can be audited without cell addresses.
 
**Comparable engine**
```excel
Per-comp rate per sqm      =IF(AND(ISNUMBER(Price),ISNUMBER(GFA),GFA>0),ROUND(Price/GFA,2),"")
Average rate (by type)     =IFERROR(AVERAGEIFS(RatePerSqm,ProductType,Type,RatePerSqm,">0"),0)
Model-indicated land value =ROUND(SiteArea*AverageLandRate,0)
```
 
**Revenue**
```excel
Mix factor (area)          =SUMPRODUCT(Units, GFAPerUnit, 1+PriceAdjustment)
Revenue base               =IF(Rate>0, ROUND(Rate*MixFactor,0), ROUND(AvgCompPrice*SUMPRODUCT(Units,1+PriceAdjustment),0))
Gross realisation (sale)   =ROUND(RevenueBase/IF(cfg_TaxMode="Tax-inclusive price",1+cfg_TaxRate,1),0)
Selling costs              =ROUND(Gross*cfg_Comm,0)+Units*MarketingPerUnit
Net realisation            =Gross-SellingCosts
NOI (hold)                 =ROUND(MonthlyRent*12*(1-cfg_Vacancy)*(1-cfg_Opex),0)
Valuation (hold)           =ROUND(NOI/cfg_Cap,0)
```
 
**Costs**
```excel
Stamp duty (brackets)      =SUMPRODUCT((Price>Threshold)*(Price-Threshold)*IncrementalRate)   // IncrementalRate = Rate(i) - Rate(i-1)
Stamp duty (used)          =IF(Override>0, Override, ROUND(IF(cfg_StampMethod="Bracket table", BracketDuty, Price*cfg_Stamp),0))
Land acquisition           =Price+StampDuty+LegalFees
Construction               =ROUND(TotalGFA*ConstructionRate,0)
Council fees               =ROUND(Units*FeesPerUnit,0)
Professional fees          =ROUND(Construction*cfg_Prof,0)
Contingency                =ROUND(Construction*IF(Override="",cfg_Cont,Override),0)
Other allowance            =ROUND(Construction*cfg_Other,0)
Holding cost               =ROUND(Price*cfg_HoldRate*T/12,0)
Financing                  =IF(Override>0, Override, ROUND(a*Land + b*Development,0))
   a = cfg_LVR*(cfg_Rate*yL + cfg_FinFee)     // yL, yD = debt-years per 1 of principal,
   b = cfg_LVR*(cfg_Rate*yD + cfg_FinFee)     // derived from the monthly grid
Total project cost         =Land+Development+HoldingCost+Financing
```
 
**Decision engine**
```excel
Net development profit     =NetRealisation-TotalProjectCost
POC                        =IF(TotalProjectCost>0, Profit/TotalProjectCost, 0)
Pessimistic POC            =(Gross*(1+cfg_PessPrice) - Selling(shocked) - (Land + Development*(1+cfg_PessCost) + Holding + Financing(shocked))) / (same total cost)
Verdict                    =IF(Used=0,"—",IF(Missing<>"","INCOMPLETE",IF(ROUND(POC,4)<ROUND(cfg_POC,4),"FAIL",IF(ROUND(PessPOC,4)<ROUND(cfg_PessFloor,4),"CAUTION","PASS"))))
```
 
**Price cushion and land price ceiling**
```excel
Price cushion (sale)       =1-(TotalCost*(1+cfg_POC)+Units*MarketingPerUnit)/(Gross*(1-cfg_Comm))
Price cushion (hold)       =1-TotalCost*(1+cfg_POC)/Gross
Cost(P) = (1+a)*(P + Duty(P) + Legal) + HoldRate*T/12*P + Development*(1+b)      // fixed financing if overridden
Ceiling P* solves Cost(P*) = NetRealisation/(1+cfg_POC)
```
With a bracket table, duty is piecewise linear in the price, so the workbook solves each bracket in closed form and keeps the candidate that lies inside its own bracket. With a flat rate or an override it solves a single linear equation.
 
**Cash-flow and return outputs**
```excel
Realised pre-tax profit    =SUM(UnleveredCF)-SUM(FinancingPaid)
Income tax                 =ROUND(cfg_IncTax*MAX(0,RealisedPreTaxProfit),0)
Annualised IRR             =IFERROR((1+IRR(MonthlyCashFlow,0.01))^12-1,"n/a")
Equity multiple            =SUMIF(EquityCF,">0")/-SUMIF(EquityCF,"<0")
Peak equity                =MAX(0,-MIN(CumulativeEquityCF))
Payback month              =COUNTIFS(CumulativeEquityCF,"<0",Month,"<="&T)    // "Not recovered" if still negative at T
```
 
### Validation Rules & Error Protection
 
| Field / Area | Rule | Error / Decision Behaviour |
| :--- | :--- | :--- |
| Rates and ratios | Percentages between 0% and 100% (scenario sizes between -100% and 100%; unit price adjustments between -50% and 50%) | Entry rejected with a message |
| Unit types | Units are whole numbers ≥ 0; GFA per unit ≥ 0 | A unit type with units but no GFA returns `INCOMPLETE` ("Unit GFA") |
| Timeline | Construction and post-completion months ≥ 1; pre-construction and lease-up ≥ 0; total ≤ 120 | Out-of-range or longer timelines return `INCOMPLETE` |
| Hold schemes | Lease-up delay must be shorter than the hold period; cap rate must be > 0 | `INCOMPLETE` with the reason listed |
| Missing comps | No usable comps for a scheme's product type and no manual rate | `INCOMPLETE` ("Price data" / "Rent data"), never a false `FAIL` |
| Comps | Blank or invalid rows ignored; comps without a product type are excluded and counted | Sample-size and area-consistency flags on the comparison sheet |
| Stamp duty | Brackets entered in ascending order; unused bracket rows left blank | Override wins; otherwise the selected method applies |
| Contingency | Global default or per-scheme override; blank inherits the global rate, `0` means none | Applied to construction cost |
| POC comparison | Rounded to 4 decimals before comparison | Prevents floating-point boundary errors |
| Workbook protection | Every sheet protected without a password; only light-yellow cells editable | Prevents accidental formula deletion |
 
### Visual Operating Rules, Compatibility & Verification
 
| Visual State | Meaning | User Action |
| :--- | :--- | :--- |
| Light yellow | Unlocked input cell | Enter or edit assumptions |
| White / off-white | Locked calculation or label cell | Do not edit |
| Green text | `PASS` | Clears the hurdle and the pessimistic floor |
| Blue text | `CAUTION` | Clears the hurdle but not the pessimistic floor |
| Red text | `FAIL`; also a negative price cushion | Below the hurdle |
| Grey italic text | `INCOMPLETE` | Complete the listed inputs |
 
- **Interface language:** English only.
- **Compatibility:** Built from classic worksheet functions (`AVERAGEIFS`, `COUNTIFS`, `SUMIFS`, `SUMPRODUCT`, `INDEX`, `IRR`, `IFERROR`, `RANK`, `HYPERLINK`); no dynamic-array functions and no macros, so Microsoft 365 is not required. The workbook is designed for Microsoft Excel.
- **Verification performed:** Each edition recalculates with zero formula errors in LibreOffice, and an independent model written outside Excel reproduced all scheme-level outputs of the Sample edition with zero mismatches, including IRRs, equity multiple, peak equity, payback, tax, scenarios, price cushion and the land price ceiling. Nine edge scenarios (flat-rate duty, duty override, straight-line spend, zero tax, financing override, over-long timeline, missing unit GFA, lease-up longer than the hold period, an unused scheme column) behaved as designed.
- **Not yet verified:** Display features that depend on the host application (navigation hyperlinks, data bars, the cumulative equity chart) were not tested in every Excel version, and Google Sheets was not tested.
- **Navigation:** The top bar links to the visible sheets. `04_Calc` and `05_CashFlow` are hidden by default; right-click a sheet tab and choose Unhide to inspect them.
 
</details>
 
---
 
## Questions, Feedback & Ongoing Product Updates
 
This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report technical issues, or follow product updates through the links below:
 
- **Questions & workflow fit (including Google Sheets copy requests):** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a reproducible bug or issue:** [Open the product issue form](https://github.com/HyVoid/real-estate-development-feasibility-excel/issues/new?template=bug-report.yml) *(include the affected sheet/workflow, Excel or browser version, and steps to reproduce)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
 
_Privacy & safe examples reminder: Do not publish property-owner details, seller/buyer identities, lender offers, contracts, settlement statements, unredacted accounting exports, or confidential site acquisition terms in public GitHub Issues or Discussions. Use synthetic numbers or redacted sample rows whenever possible. For the browser-based trial experience, do not enter confidential production deal data until you have independently reviewed its current privacy and data-handling information and confirmed that its use is appropriate; this README does not claim that browser data is processed only on your device or is never transmitted or retained._
 
---
 
## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook (Free / Pay What You Want):** [View Real Estate Development Deal Screening Tool in the Workshop](https://theseusworkshop.com/l/mmabu?utm_source=github&utm_medium=GitHub%20README)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools
 
Related toolkits that support adjacent stages of property evaluation, financing, construction costing, and cash-flow planning:
 
- **[Real-Estate-Valuation](https://github.com/HyVoid/Real-Estate-Valuation)** — Estimate what a property is worth across multiple valuation methods, tax rules, and CapEx scenarios.
- **[Multifamily-Value-Add-Acquisition-Model](https://github.com/HyVoid/Multifamily-Value-Add-Acquisition-Model)** — Test whether a multifamily acquisition still creates equity after renovation and operating costs.
- **[loan-sizer-excel](https://github.com/HyVoid/loan-sizer-excel)** — Evaluate bridge or fix-and-flip loan sizing and pricing under different borrower and collateral assumptions.
- **[construction-Contractor-Estimating](https://github.com/HyVoid/construction-Contractor-Estimating)** — Track which contractor jobs and clients remain profitable once actual site costs are recorded.
- **[UK-residential-construction-estimating](https://github.com/HyVoid/UK-residential-construction-estimating)** — Model UK residential build margins as trade rates, waste factors, and site logistics shift.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Follow up a passing project screen with rolling liquidity tracking to spot upcoming cash shortfalls.
 
---
 
## License
 
This repository and its documentation are released under the **Apache License 2.0** (see the repository [LICENSE](https://www.apache.org/licenses/LICENSE-2.0) terms). You may use, modify, distribute, and adapt the repository materials subject to the terms of the Apache License 2.0.
 
---
 
## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Real Estate Development Deal Screening Tool in the Workshop](https://theseusworkshop.com/l/mmabu?utm_source=github&utm_medium=GitHub%20README) to inspect workbook previews and download the unlocked, macro-free Excel workbook (Free / Pay What You Want).
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
