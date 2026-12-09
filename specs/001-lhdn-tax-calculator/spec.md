# Feature Specification: LHDN Personal Income Tax Calculator

**Feature Branch**: `001-lhdn-tax-calculator`

**Created**: 2026-12-09

**Status**: Draft (PRD for review, not yet planned or implemented)

**Input**: User description: "I want to extend the feature of this app. I want to add a new function that calculates the LHDN tax for me. I want the calculator to be Excel-inspired, and I want to type in my salary monthly."

---

## 1. Overview

### 1.1 Problem

Ledger Studio already tracks Khairah's monthly salary, expenses, savings and recurring commitments in MYR. What it cannot answer is the question every Malaysian employee has each year: *"How much income tax will I owe LHDN, and has my monthly PCB already covered it, or will I get a refund?"*

Today that means leaving the app, opening a spreadsheet or a third-party calculator, re-typing twelve months of salary, and looking up the current relief caps and tax bands by hand.

### 1.2 Goal

Add a **Tax Calculator** tab to Ledger Studio that works like a familiar spreadsheet:

- A **monthly salary sheet** with one row per month (January to December). The user types their gross salary for each month, plus any bonus, allowance, EPF, SOCSO/EIS, PCB and zakat for that month.
- A **reliefs sheet** listing the official LHDN personal reliefs, where the user types what they spent and the app caps each line at the legal limit.
- A **summary panel** that shows, step by step, how the annual tax is worked out: total income → minus reliefs → chargeable income → tax per band → minus rebates and zakat → tax payable → minus PCB already deducted → **balance to pay or refund due**.

### 1.3 Non-goals (v1)

- Filing with LHDN, e-Filing integration, or generating an official Form BE.
- Business income (Form B), rental income, foreign-sourced income, or company tax.
- Reproducing LHDN's official PCB/MTD formula to the sen. The app shows the user's *actual* PCB (from their payslip) and only offers a clearly labelled *estimate* (see User Story 4).
- Tax advice. The calculator is an estimate tool, and says so.

### 1.4 How it fits the existing app

| Existing app concept | How the Tax Calculator uses it |
|---|---|
| Sidebar tabs (Overview, Ledger Management, Budget Management) | A fourth tab, **Tax Calculator**, switched the same way. |
| Base currency MYR; display currency switcher (MYR/USD/SGD/AUD) | All tax inputs and rules are in MYR. Results may be *displayed* in the chosen currency, but entry cells stay in RM, because LHDN works only in RM. |
| `#Income` ledger entries (e.g. "Monthly Salary Credit" RM 6,500 on 2026-11-01) | The salary sheet can be pre-filled from the ledger's `#Income` salary entries for months that have them. |
| `#Health`, `#Bills`, etc. expense categories | Out of scope for auto-mapping to reliefs in v1 (a ledger "#Health" expense is not automatically a claimable medical relief). Noted as a future idea. |
| User profile (Khairah Karim) | Greeting and summary heading. |
| Card, KPI, pill and table styles | Reused so the tab looks native. The spreadsheet grid is the one new visual element. |

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Type monthly salary in a spreadsheet and see my annual tax (Priority: P1)

Khairah opens the **Tax Calculator** tab, picks the Year of Assessment, and sees a grid styled like Excel: month names down the left (Jan–Dec), columns across the top, a bold **Total** row at the bottom. She clicks the *Gross Salary* cell for January, types `6500`, presses **Enter** and the cursor drops to February, like a spreadsheet. EPF (11%) fills itself in. As she types, the summary panel updates: total employment income, automatic reliefs (individual RM 9,000, EPF up to RM 4,000, SOCSO/EIS up to RM 350), chargeable income, tax by band, and tax payable.

**Why this priority**: This is the core ask: "type in my salary monthly" and get the LHDN tax. With only this story, the app already answers "how much tax will I owe?" for a salaried resident with no other reliefs.

**Independent Test**: Enter RM 6,500 for all 12 months with defaults and nothing else. The summary must show: total income RM 78,000; EPF relief RM 4,000 (capped from RM 8,580); individual relief RM 9,000; SOCSO/EIS relief at the cap of RM 350; chargeable income RM 64,650; tax payable **RM 3,111.50** (RM 1,500 on the first RM 50,000 plus 11% of RM 14,650).

**Acceptance Scenarios**:

1. **Given** an empty YA 2026 sheet, **When** the user types `6500` into January Gross Salary and presses Enter, **Then** the value is formatted as `6,500.00`, the selection moves to February Gross Salary, January EPF shows `715.00`, and the Total row and summary update immediately.
2. **Given** January holds RM 6,500, **When** the user uses **Fill down** (Ctrl+D, or the fill button) from January over Feb–Dec, **Then** all twelve months show RM 6,500 and the total gross salary is RM 78,000.
3. **Given** the sheet from the Independent Test, **When** the user looks at the summary, **Then** each step (income, each relief, chargeable income, each tax band, rebate, tax payable) is shown as its own labelled line with an amount, so the user can follow the math like a worked spreadsheet.
4. **Given** a month with no salary typed, **When** totals are computed, **Then** that month counts as RM 0 and is not an error (for example, a job that started in March).
5. **Given** the user types an invalid value (letters, a negative number, more than 2 decimal places), **When** they leave the cell, **Then** the cell is flagged red with a short message, and the summary ignores that cell until it is fixed.

---

### User Story 2 - Claim my reliefs on a second sheet (Priority: P1)

Below (or beside) the salary sheet is a **Reliefs** sheet listing every LHDN personal relief for the selected year. Each row shows: relief name, a short "what counts" hint, the **cap** for that year, an input cell for **amount spent/claimed**, and an **allowed** column which is the smaller of the two. Reliefs that depend on family (spouse, children) are driven by a small profile block: marital status, spouse working or not, number of children by category, and disability flags.

**Why this priority**: Without reliefs, nearly every user's tax is overstated. Lifestyle, medical insurance, PRS, SSPN and child reliefs are what people actually check every year.

**Independent Test**: Starting from the User Story 1 data, enter Lifestyle RM 3,000 and Education & medical insurance RM 2,400. Lifestyle is allowed at the RM 2,500 cap and insurance at RM 2,400. Chargeable income drops to RM 59,750, and tax payable becomes **RM 2,572.50** (RM 1,500 plus 11% of RM 9,750).

**Acceptance Scenarios**:

1. **Given** a relief with a cap of RM 2,500, **When** the user enters RM 3,000, **Then** the Allowed cell shows RM 2,500, and the row shows a hint that RM 500 is over the cap.
2. **Given** reliefs that share a combined limit (e.g. EPF + life insurance RM 7,000; medical expenses RM 10,000 with sub-limits for vaccination, dental, health checks and learning disability), **When** the sub-lines add up to more than the combined cap, **Then** the group total is capped and the user sees which limit applied.
3. **Given** the profile says "married, spouse has no income" and "2 children under 18", **When** the summary recalculates, **Then** spouse relief RM 4,000 and child relief 2 × RM 2,000 are applied automatically, and the RM 400 spouse rebate is considered if chargeable income is RM 35,000 or less.
4. **Given** the user switches YA from 2026 to 2025, **When** the relief sheet reloads, **Then** the caps and rows change to that year's rules (for example, the domestic tourism row exists only in YA 2026), and amounts the user typed into rows that exist in both years are kept.

---

### User Story 3 - See whether my PCB covers my tax (refund or balance) (Priority: P2)

Each month row has a **PCB deducted** column where the user types the MTD shown on their payslip, and a **Zakat paid** column. The summary ends with: *Tax payable – zakat rebate – total PCB = balance to pay / refund due*, shown as a large KPI card in the same style as the Overview cards (green for refund, amber for balance to pay).

**Why this priority**: This is the answer people actually want ("will I get money back?"), but it needs User Stories 1 and 2 first to be meaningful.

**Independent Test**: With tax payable RM 3,111.50 and PCB RM 250 × 12 = RM 3,000 typed, the card shows **"Balance to pay: RM 111.50"**. Changing PCB to RM 270 × 12 (RM 3,240) shows **"Refund due: RM 128.50"**.

**Acceptance Scenarios**:

1. **Given** zakat paid of RM 1,000 and tax payable of RM 3,111.50, **When** the summary recalculates, **Then** the zakat rebate is RM 1,000 and tax after rebates is RM 2,111.50.
2. **Given** zakat paid of RM 5,000 and tax payable of RM 3,111.50, **When** the summary recalculates, **Then** the zakat rebate is limited to RM 3,111.50 (zakat cannot push tax below zero or create a refund by itself), and the excess is shown as "not usable".
3. **Given** PCB totals more than tax payable, **When** the summary shows the result, **Then** it reads "Refund due" with the amount, in green.

---

### User Story 4 - Estimate my monthly PCB before I have payslips (Priority: P3)

For months the user has not filled PCB yet (e.g. future months in the current year), the app can show a **greyed, italic estimated PCB** based on spreading the projected annual tax across the remaining months. Estimated cells are visibly different from typed cells and are labelled "Estimate, not the LHDN MTD formula".

**Why this priority**: Useful for planning, but it is an approximation and the official MTD computerised formula is complex. It must never be confused with real payslip data.

**Independent Test**: With salary for all 12 months and PCB typed for Jan–Oct only, Nov and Dec show estimated PCB such that the year's PCB total equals projected tax payable; typing a real value into Nov replaces the estimate for that cell.

**Acceptance Scenarios**:

1. **Given** PCB is typed for some months, **When** estimates are shown, **Then** they appear only in empty PCB cells, in a visibly different style, and the user can turn them off.
2. **Given** estimates are shown, **When** the balance/refund card is calculated, **Then** it uses typed PCB only, and states separately "if estimates are deducted as shown, balance ≈ RM 0".

---

### User Story 5 - Pre-fill salary from my ledger (Priority: P3)

A **"Fill from ledger"** button copies `#Income` entries whose description contains "salary" into the matching month's Gross Salary cell, so data the user already logged in Ledger Management is not retyped. Cells filled this way show a small ledger icon; the user can overwrite them.

**Why this priority**: Nice integration with the existing app. Today the ledger only has November data in detail (Jul–Oct keep only savings totals), so the benefit is limited until the ledger holds a full year.

**Independent Test**: With the seeded ledger (Monthly Salary Credit RM 6,500 on 2026-11-01), pressing "Fill from ledger" for YA 2026 puts RM 6,500 into November only and leaves other months untouched.

**Acceptance Scenarios**:

1. **Given** a month already has a typed salary, **When** the user fills from ledger, **Then** the app asks before overwriting it, or skips it if declined.

---

### Edge Cases

- **Zero or low income**: Chargeable income ≤ RM 5,000 gives RM 0 tax; RM 0 tax never shows a negative or "refund" from rebates alone (rebates cannot exceed tax).
- **Exactly on a band boundary** (e.g. chargeable income RM 35,000.00): the RM 400 rebate applies (threshold is "does not exceed RM 35,000"), and tax is RM 600 − RM 400 = RM 200.
- **Reliefs larger than income**: chargeable income floors at RM 0.
- **EPF voluntary top-up** (user types EPF above 11%): accepted; the relief is still capped at RM 4,000.
- **Salary above the SOCSO/EIS wage ceiling**: SOCSO and EIS are worked out on the ceiling, not the full salary.
- **Bonus month**: a bonus column per month adds to employment income for the annual calculation.
- **Non-resident** (fewer than 182 days in Malaysia): flat 30% rate, no reliefs, no rebates. The relief sheet is disabled with an explanation.
- **Switching display currency to USD/SGD/AUD**: summary amounts are converted for display only; entry cells and caps stay in RM, and a note says "LHDN calculates in RM".
- **Pasting from Excel/Google Sheets**: pasting a column of 12 numbers into the salary column fills Jan–Dec; thousands separators (`6,500.00`) and `RM` prefixes are stripped.
- **Unsupported year** (e.g. YA 2027, whose Budget 2027 changes are announced but not yet law): not selectable, or shown with a "proposed rules" warning (see Open Questions).

---

## Requirements *(mandatory)*

### Functional Requirements

**Navigation and layout**

- **FR-001**: The app MUST add a fourth sidebar tab, **Tax Calculator**, which switches views the same way as the existing tabs.
- **FR-002**: The tab MUST have a Year of Assessment selector offering at least YA 2025 and YA 2026, defaulting to the current year (YA 2026).
- **FR-003**: The tab MUST show, in order: (a) a short taxpayer profile block, (b) the monthly salary sheet, (c) the reliefs sheet, (d) the step-by-step summary, (e) a result KPI card.

**Excel-inspired monthly salary sheet**

- **FR-010**: The salary sheet MUST be a grid with 12 month rows (Jan–Dec of the selected YA) and a **Total** row, with column letters (A, B, C…) and row numbers shown in the header gutter, gridlines, a frozen header row, and right-aligned tabular numbers, to read like a spreadsheet.
- **FR-011**: Columns MUST be: Month · Gross Salary · Bonus / Other employment income · EPF (employee) · SOCSO · EIS · PCB deducted · Zakat paid.
- **FR-012**: Users MUST be able to select a cell by click, move with arrow keys, Tab/Shift+Tab, and Enter/Shift+Enter, start typing to overwrite, press F2 or double-click to edit, and press Esc to cancel an edit.
- **FR-013**: Users MUST be able to fill a value down a column (Ctrl/Cmd+D and a visible button) and paste a block of values copied from Excel or Google Sheets (tab/newline-separated).
- **FR-014**: EPF MUST auto-fill as 11% of (gross salary + bonus) for each month, and SOCSO and EIS MUST auto-fill from the employee contribution schedule up to the wage ceiling; the user MUST be able to overwrite any auto-filled cell, and auto-filled cells MUST look different from typed cells (e.g. grey text).
- **FR-015**: The selected cell's raw value MUST show in a formula-bar-style strip above the grid (e.g. `B2 = 6500`, or `D2 = 11% × B2` for an auto-filled EPF cell), so the user can see where each number comes from.
- **FR-016**: Values MUST be validated on commit: non-negative, numeric, at most 2 decimal places. Invalid cells MUST be highlighted with an inline message and excluded from totals until fixed.

**Reliefs sheet**

- **FR-020**: The reliefs sheet MUST list the reliefs for the selected YA (Appendix A), each with name, short eligibility hint, cap, amount claimed (input), and amount allowed (= min(claimed, cap), respecting combined group limits).
- **FR-021**: Automatic reliefs (individual RM 9,000; EPF from the salary sheet; SOCSO + EIS from the salary sheet) MUST be calculated without user input and shown as read-only rows.
- **FR-022**: Family reliefs (spouse, children by category, disabled spouse/child/self) MUST be driven by the profile block (marital status, spouse has income yes/no, number of children per category, disability flags) rather than free amounts.
- **FR-023**: Reliefs with combined limits (EPF + life insurance; medical expenses and its sub-limits; parents' care and its sub-limit; self-education and its upskilling sub-limit) MUST be capped at the group level as well as per line, and show which cap applied.

**Calculation**

- **FR-030**: The system MUST compute: total employment income = Σ(gross salary + bonus); total relief = Σ allowed reliefs; chargeable income = max(0, income − total relief).
- **FR-031**: The system MUST compute tax on chargeable income using the resident progressive bands for the selected YA (Appendix B), and show tax per band.
- **FR-032**: The system MUST apply the RM 400 individual rebate (and RM 400 spouse rebate where the spouse has no income or is jointly assessed) only when chargeable income does not exceed RM 35,000, and MUST NOT let rebates reduce tax below RM 0.
- **FR-033**: The system MUST apply zakat/fitrah paid as a rebate, limited to the tax remaining after other rebates.
- **FR-034**: The system MUST compute: balance = tax after rebates − total PCB deducted, and label it "Balance to pay" (> 0), "Refund due" (< 0) or "Fully settled" (= 0).
- **FR-035**: For a non-resident profile, the system MUST apply the flat non-resident rate (30%) to total income, with no reliefs or rebates.
- **FR-036**: All amounts MUST be calculated in MYR and rounded to 2 decimal places only for display; intermediate sums MUST not accumulate rounding errors (e.g. work in sen).
- **FR-037**: Recalculation MUST happen on every committed cell edit, with no "Calculate" button required.

**Rules data**

- **FR-040**: Tax bands, rebate thresholds, relief caps and contribution rates MUST live in one per-year rules table that is separate from the calculator logic, so adding YA 2027 later means adding data, not changing formulas.
- **FR-041**: Each year's rules MUST record their source and the date they were last checked, shown in the tab footer (e.g. "Rules: LHDN YA 2026, checked Dec 2026").

**Results and integration**

- **FR-050**: The summary MUST present each step as a labelled row in a two-column "worksheet" layout (label | amount) matching the LHDN Form BE order: income → reliefs → chargeable income → tax → rebates → tax payable → PCB → balance.
- **FR-051**: The result KPI card MUST reuse the existing KPI card style and colour pills (emerald for refund, amber for balance to pay).
- **FR-052**: Summary amounts MUST honour the display currency switcher; entry cells and caps MUST remain in RM.
- **FR-053**: A "Fill from ledger" action SHOULD copy `#Income` salary entries into the matching months (User Story 5).
- **FR-054**: The tab MUST show a visible disclaimer: "Estimate only. Confirm with LHDN e-Filing (MyTax) before you file."
- **FR-055**: Users MUST be able to clear the sheet for the selected year in one action, with a confirmation.

### Key Entities

- **TaxYear (Year of Assessment)**: the year being assessed (e.g. 2026, filed by 30 April 2027). Owns one rules set and one taxpayer worksheet.
- **TaxRules**: per-YA data: resident bands (lower bound, upper bound, rate, cumulative tax), rebate threshold and amounts, non-resident rate, relief definitions, EPF rate, SOCSO/EIS wage ceiling and schedule, source and last-checked date.
- **ReliefDefinition**: id, name, hint, cap, group (for combined limits), kind (automatic, profile-driven, user-entered), years it applies to.
- **TaxpayerProfile**: residency, marital status, spouse has income, children by category (under 18; 18+ in A-level/diploma; 18+ in degree or higher; disabled), disability flags.
- **MonthlyIncomeRow**: month, gross salary, bonus/other, EPF, SOCSO, EIS, PCB, zakat; each value tagged as typed, auto-filled, filled-from-ledger or estimated.
- **ReliefClaim**: relief id, amount claimed, amount allowed, which cap applied.
- **TaxComputation** (derived, not stored): total income, total relief, chargeable income, tax per band, gross tax, rebates, zakat rebate, tax payable, total PCB, balance.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can enter 12 months of the same salary and see their estimated annual tax in under 60 seconds (type once, fill down).
- **SC-002**: For every worked example in Appendix C, the calculator's tax payable matches the hand calculation to the sen.
- **SC-003**: Every number in the summary can be traced to either a typed cell, an auto-fill rule (shown in the formula bar), or a cap in the rules table, with no unexplained figures.
- **SC-004**: Changing any cell updates the summary and result card within 100 ms on a typical laptop.
- **SC-005**: A user familiar with Excel can move through the grid, edit, fill down and paste without reading instructions (keyboard behaviour matches Excel for Enter, Tab, arrows, F2, Esc, Ctrl+D, Ctrl+V).
- **SC-006**: Updating the app for a new Year of Assessment requires editing only the rules data, not the calculation or UI code.

---

## Assumptions

- **Single taxpayer, resident, employment income only** for v1 (Form BE). Non-resident is supported only as the flat-rate edge case.
- **Separate assessment** is assumed; joint assessment is reflected only through the spouse relief and spouse rebate flags.
- **Data lives in the browser session**, like the rest of the app today (state in `userModule.js` is in memory and resets on reload). Persistence across reloads is a plan-phase decision (see Open Questions).
- **No backend or external API**: rules ship with the app; the existing currency API is used only for display conversion.
- **EPF default 11%** (Malaysian employee under 60). Users aged 60+ or non-Malaysians can overwrite the EPF column.
- **SOCSO and EIS amounts** use the PERKESO employee schedule with a RM 6,000 monthly wage ceiling (since October 2024); the combined relief cap is RM 350. The exact per-band contribution table must be checked against PERKESO during planning.
- **Desktop-first**, matching the current fixed sidebar layout; a mobile layout is not in scope for v1.
- The Ledger's current month model (November 2026 open, earlier months as savings totals only) is unchanged by this feature.

---

## Open Questions

These do not block planning; the stated default will be used unless the user decides otherwise.

1. **Save between visits?** Default: keep in-memory like the rest of the app. Alternative: save the tax sheet in the browser's local storage so a year's entries survive a refresh.
2. **YA 2027 (Budget 2027)?** Budget 2027 (tabled 9 Oct 2026) proposes raising individual relief to RM 12,000 and cutting two middle bands by one point. Default: do not offer YA 2027 until the Finance Act is gazetted; add it as data afterwards (FR-040).
3. **Export?** Default: none in v1. Alternative: "Download as .xlsx/.csv" to fit the Excel-inspired design.

---

## Appendix A - Relief table

Source: LHDN individual relief list for YA 2025, with YA 2026 changes from the TP1 form and Budget 2026 notes. **All caps must be re-checked against hasil.gov.my during planning** (FR-041).

| # | Relief | YA 2025 cap (RM) | YA 2026 cap (RM) | Kind / notes |
|---|---|---|---|---|
| 1 | Individual and dependent relatives | 9,000 | 9,000 | Automatic |
| 2 | Disabled individual (additional) | 7,000 | 7,000 | Profile flag |
| 3 | Spouse (no income / joint) or alimony | 4,000 | 4,000 | Profile |
| 4 | Disabled spouse (additional) | 6,000 | 6,000 | Profile |
| 5 | Child under 18 | 2,000 each | 2,000 each | Profile count |
| 6 | Child 18+ in A-level/certificate/matriculation | 2,000 each | 2,000 each | Profile count |
| 7 | Child 18+ in diploma/degree or higher | 8,000 each | 8,000 each | Profile count |
| 8 | Disabled child (plus RM 8,000 if in higher education) | 8,000 each | 8,000 each | Profile count |
| 9 | Childcare / kindergarten fees | 3,000 (child ≤ 6) | 3,000 (age limit reported as ≤ 12; verify) | Entered |
| 10 | Breastfeeding equipment (child ≤ 2, once every 2 YAs) | 1,000 | 1,000 | Entered |
| 11 | Parents/grandparents medical, dental, care (incl. exam ≤ 1,000) | 8,000 | 8,000 | Entered, group |
| 12 | Disability support equipment (self, spouse, child, parent) | 6,000 | 6,000 | Entered |
| 13 | Self education fees (incl. upskilling ≤ 2,000) | 7,000 | 7,000 | Entered, group |
| 14 | Medical expenses: serious disease, fertility, vaccination (≤ 1,000), dental (≤ 1,000), health checks (≤ 1,000), child learning disability (≤ 6,000 in 2025; ≤ 10,000 in 2026) | 10,000 combined | 10,000 combined | Entered, group |
| 15 | Lifestyle: books, PC/phone/tablet, internet, upskilling courses | 2,500 | 2,500 | Entered |
| 16 | Sports: equipment, facility fees, competitions, gym | 1,000 | 1,000 | Entered |
| 17 | EPF (employee, mandatory + voluntary) | 4,000 | 4,000 | Automatic from sheet; group with #18 (7,000) |
| 18 | Life insurance / family takaful | 3,000 | 3,000 | Entered; group with #17 |
| 19 | Education and medical insurance | 4,000 | 4,000 | Entered |
| 20 | PRS and deferred annuity | 3,000 | 3,000 | Entered |
| 21 | SSPN net deposit | 8,000 | 8,000 | Entered |
| 22 | SOCSO + EIS (employee) | 350 | 350 | Automatic from sheet |
| 23 | EV charging, food-waste composting machine, home CCTV (2026: once every 2 years) | 2,500 | 2,500 | Entered |
| 24 | First-home housing loan interest (SPA 2025–2027) | 7,000 (≤ RM 500k) / 5,000 (RM 500k–750k) | same | Entered + price band |
| 25 | Domestic tourism / arts entrance (Visit Malaysia 2026) | n/a | 1,000 | Entered, YA 2026 only |

Rebates (not reliefs): RM 400 self and RM 400 spouse if chargeable income ≤ RM 35,000; zakat/fitrah up to tax payable; departure levy for umrah/religious travel (out of scope v1).

## Appendix B - Resident tax bands (YA 2025 and YA 2026)

Unchanged since YA 2023.

| Chargeable income (RM) | Rate | Tax on band (RM) | Cumulative tax at top of band (RM) |
|---|---|---|---|
| 0 – 5,000 | 0% | 0 | 0 |
| 5,001 – 20,000 | 1% | 150 | 150 |
| 20,001 – 35,000 | 3% | 450 | 600 |
| 35,001 – 50,000 | 6% | 900 | 1,500 |
| 50,001 – 70,000 | 11% | 2,200 | 3,700 |
| 70,001 – 100,000 | 19% | 5,700 | 9,400 |
| 100,001 – 400,000 | 25% | 75,000 | 84,400 |
| 400,001 – 600,000 | 26% | 52,000 | 136,400 |
| 600,001 – 2,000,000 | 28% | 392,000 | 528,400 |
| Above 2,000,000 | 30% | – | – |

Non-resident: flat 30%, no reliefs or rebates.

Filing (YA 2026): Form BE due 30 April 2027 (e-Filing usually allowed to 15 May 2027).

## Appendix C - Worked examples (acceptance fixtures)

| # | Scenario | Income | Reliefs | Chargeable | Tax | Rebates | Tax payable |
|---|---|---|---|---|---|---|---|
| C1 | RM 6,500 × 12, defaults only | 78,000 | 9,000 + 4,000 EPF + 350 SOCSO/EIS = 13,350 | 64,650 | 1,500 + 11% × 14,650 = 3,111.50 | 0 | **3,111.50** |
| C2 | C1 + lifestyle 3,000 (cap 2,500) + medical insurance 2,400 | 78,000 | 13,350 + 2,500 + 2,400 = 18,250 | 59,750 | 1,500 + 11% × 9,750 = 2,572.50 | 0 | **2,572.50** |
| C3 | C1 + zakat 1,000 | 78,000 | 13,350 | 64,650 | 3,111.50 | zakat 1,000 | **2,111.50** |
| C4 | Chargeable exactly 35,000 | – | – | 35,000 | 600 | 400 | **200.00** |
| C5 | Chargeable 4,800 | – | – | 4,800 | 0 | 0 (cannot go negative) | **0.00** |
| C6 | C1 with PCB 250 × 12 | – | – | – | – | – | Balance to pay **111.50** |

## Sources (checked 9 Dec 2026)

- LHDN employer MTD/PCB pages: https://www.hasil.gov.my/en/employers/mtd-schedular/
- Resident rates and YA 2026 deadlines: https://kschia.com.my/your-complete-guide-to-personal-income-tax-in-malaysia/
- YA 2025 relief list and YA 2026 changes: https://www.swingvy.com/blog-my/tax-relief-malaysia
- EPF/SOCSO/EIS rates: https://www.talenox.com/blog/epf-socso-eis-pcb-complete-malaysian-payroll-compliance-outsourcing-guide
- Budget 2027 proposals (YA 2027, not yet law): https://www.businesstoday.com.my/2026/10/09/budget-2027-individual-tax-relief-raised-to-rm12000-rates-cut-for-m40/
