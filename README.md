
<img width="400" height="200" alt="Screenshot 2026-07-16 at 7 14 11 PM" src="https://github.com/user-attachments/assets/5b0c046a-447b-44d4-ac14-76c8c24f2aa7" />
<img width="400" height="200" alt="Screenshot 2026-07-16 at 7 14 25 PM" src="https://github.com/user-attachments/assets/49288920-f67f-45b9-bbef-189a38dcd046" />




# ESG Rating Dashboard — Indian Textile & Apparel Manufacturers

An end-to-end ESG (Environmental, Social, Governance) scoring engine and interactive dashboard built in Excel, benchmarking **15 Indian textile and apparel manufacturers** on a transparent, disclosure-based 0–100 ESG scale.

![ESG Rating](https://img.shields.io/badge/ESG-Analytics-2e7d32?style=flat-square)
![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat-square)
![Companies](https://img.shields.io/badge/Peer%20Set-15%20Companies-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-orange?style=flat-square)

---

## Overview

The global apparel supply chain is under increasing pressure from investors, buyers (H&M, Walmart, Gap Inc., Inditex, etc.), and regulators to prove environmental and social performance — yet ESG disclosure across Indian textile manufacturers is fragmented, inconsistent in format, and rarely benchmarked on a like-for-like basis. This project builds a **peer-comparable ESG rating framework** from scratch: it ingests company-disclosed data (BRSR filings, sustainability reports, integrated annual reports) for 15 manufacturers, converts raw disclosures into normalized 0–100 metric scores, rolls those up into Environmental / Social / Governance / Transparency dimension scores, and produces a single defensible **Overall ESG Score and letter rating (AAA–CCC)** for every company.

The workbook is intentionally built as a **transparent, auditable scoring engine** rather than a black-box rating: every number on the dashboard can be traced back through one visible formula to one disclosed data point. This mirrors how real-world ESG rating agencies (MSCI, Sustainalytics, CRISIL) structure their methodology — dimension weights, metric-level normalization, tiered scoring for qualitative disclosures, and a data-coverage/confidence flag — but built entirely with native spreadsheet formulas so the logic stays fully inspectable.

The dashboard layer (shown in the screenshots below) presents this engine through two views: a **single-company profile page** for deep-dives (location, emissions split, climate targets, certifications) and a **portfolio/peer-ranking page** for cross-company benchmarking (leaderboard, rating distribution, certification adoption).

> **Note on tooling:** This project was built and audited in Microsoft Excel using **native formulas** (`IF`, `AVERAGE`, `SUMPRODUCT`, `SEARCH`, `MAX`/`MIN` normalization, `IFERROR`, `COUNT`) across linked worksheets. It does **not** use Power Query (M) or DAX/Power Pivot — there is no query-editor transformation log or Power BI data model behind this file. Where this README refers to "calculated measures" or "data model," it means Excel formulas and a linear multi-sheet worksheet design, not DAX measures or a star-schema Power Pivot model. This distinction is called out explicitly so the methodology is represented accurately.

---

## Business Problem

Buyers, investors, and internal sustainability teams evaluating Indian textile suppliers face three recurring problems:

1. **No common yardstick** — each company reports ESG data in a different format (BRSR, GRI, TCFD, sustainability report, integrated annual report), making direct comparison difficult.
2. **Inconsistent disclosure completeness** — some companies disclose granular Scope 1/2 emissions and water intensity; others disclose almost nothing, and a naive scoring model would either penalize non-disclosure unfairly or silently ignore it.
3. **Opaque third-party ESG scores** — commercial ESG ratings are often a black box, making it hard for an analyst to explain *why* one company scored higher than another.

## Project Objective

Build a **from-scratch, fully transparent ESG scoring model and dashboard** that:
- Converts heterogeneous, company-disclosed ESG data into one standardized 0–100 score per company.
- Makes every scoring rule (weights, normalization method, tier lookups) explicit and auditable in a documented framework sheet.
- Flags **data confidence** separately from the score itself, so a high score backed by complete disclosure is distinguishable from a high score based on partial data.
- Presents results through an executive-friendly dashboard for both single-company review and portfolio-wide benchmarking.

---

## Dashboard Features

Based on the two dashboard views captured in this project:

**Company Profile page**
- Company selector (drop-down style header) with company metadata: HQ location, year established, employee count
- Headline **ESG Rating badge** and **Overall ESG Score**
- Environmental / Social / Governance sub-scores as KPI tiles
- Embedded location map for the selected company's HQ
- Scope 1 vs. Scope 2 emissions split (stacked bar, % share)
- Workforce gender diversity split (male/female %)
- Renewable Energy % and Sustainable Materials % donut charts
- Climate target callouts: renewable energy target and coal phase-out status (free-text disclosure)
- Operational KPI tiles: Solar Capacity (MWp), Total Waste Generated (MT), Total Energy (TJ), Energy Carbon Intensity (tCO₂e/TJ), Total Water (KL)
- Certification badge strip: SBTi, CDP, ISO 14001, GOTS, RE100, ZLD — color-coded by adoption status
- Data source and reporting-year footer (GRI + BRSR + SASB + TCFD + UNGC, FY2024-25)

**Portfolio Insights page**
- Horizontal bar chart ranking all 15 companies by Overall ESG Score, color-graded red→green by score band
- ESG Ratings donut showing the distribution of companies across rating bands (AAA–CCC)
- Certification & commitment adoption rates across the peer set (GOTS, ISO 14001, CDP, SBTi, RE100)
- "Top ESG Leaders" callouts (highest score, best renewable energy %, lowest water intensity, best sustainable materials %)
- "Portfolio Insights" summary panel: highest/lowest/average ESG score, ISO 14001 certification rate, RE100 membership rate, average number of reporting frameworks used

---

## Dataset Overview

| | |
|---|---|
| **Peer set size** | 15 Indian textile & apparel manufacturers |
| **Reporting period** | FY2023-24 and FY2024-25 (most recent disclosed year per company) |
| **Data sources** | Company-disclosed BRSR filings, sustainability reports, and integrated annual reports (GRI, SASB, TCFD, UNGC frameworks referenced across the set) |
| **Companies covered** | Shahi Exports, Vardhman Textiles, Arvind Limited, Trident Limited, K.P.R. Mill Limited, Page Industries, Indo Count, Pearl Global, Welspun Living, Siyaram's Silk Mills, Jindal Worldwide, Grasim Industries, RSWM Limited, Gokaldas Exports Limited, Vamani Overseas Pvt. Ltd. |
| **Raw fields captured** | 48 columns per company, spanning company profile (HQ, employees, ownership), workforce diversity, emissions (Scope 1 & 2), energy & renewables, water, waste (total/hazardous/plastic), certifications (SBTi, CDP, ISO 14001, GOTS, RE100), sustainable materials %, farmer engagement, climate targets (free text), and supply-chain context (major buyers, raw materials, sourcing geography) |
| **Derived fields** | Employee Carbon Intensity (tCO₂e/employee), Energy Carbon Intensity (tCO₂e/TJ), 4 dimension scores, Overall ESG Score, ESG Rating, Data Coverage % |

---

## Data Cleaning & Transformation

No Power Query steps exist in this workbook; all cleaning and derivation is done with live worksheet formulas so each transformation stays visible and auditable:

- **Percent-of-total calculations** — Male % and Female % are derived on the fly (`=ROUND((Male Count/Total Employees)*100,2)`) rather than hardcoded, so they self-correct if headcount is revised.
- **Intensity metrics computed from raw disclosures** — Employee Carbon Intensity (`Scope1+2 ÷ Employees`) and Energy Carbon Intensity (`Scope1+2 ÷ Total Energy`) are calculated with `IFERROR(...,"")` guards so a missing denominator returns a blank instead of a `#DIV/0!` error.
- **Free-text disclosure parsing** — Reporting Framework Count uses `SUMPRODUCT(--ISNUMBER(SEARCH({"GRI","SASB","TCFD","BRSR","UNGC","Integrated Annual Report","Sustainability Report"}, ...)))` to count, per company, how many recognized reporting standards appear in its free-text "Reporting Standard" field — turning unstructured text into a structured count without manual re-entry.
- **Non-disclosure handling** — Every qualitative field (SBTi status, RE100 membership, CDP score, Ownership type) is mapped through nested `IF` tier-lookup formulas with an explicit branch for "Not Disclosed" / "Not found," so missing data scores 0 (or is excluded from the coverage denominator) rather than being silently dropped or averaged away.
- **Peer-relative normalization** — The three "lower-is-better" intensity metrics (Emissions, Water, Waste Intensity) are normalized with min-max scaling **against the 15-company peer set** (`(MAX(range)-value)/(MAX(range)-MIN(range))*100`), not against a fixed external benchmark — a deliberate design choice documented in the framework sheet.
- **Data Coverage % as a cleaning byproduct** — `COUNT()` across the 12 scored metric cells per company automatically calculates what % of the scoring inputs were actually usable/numeric for that company, banded into High (≥80%), Medium (60–79.9%), Low (<60%) confidence.

---

## Data Model

This is a **single-subject, denormalized worksheet model** — appropriate for a 15-row peer comparison — rather than a relational star-schema (fact/dimension) Power Pivot model. There are no defined table relationships; sheets are linked by direct cell references, with each row aligned 1:1 by company across all four sheets.

```
Framework_Overview   → static documentation sheet (methodology, weights, rating scale, assumptions)
        ↓ (referenced by)
LS_Main_Dataset       → 15 rows × 48 columns of raw + lightly-derived company data (the "source table")
        ↓ (row-by-row formula references)
Calculations          → hidden working sheet: metric scores → dimension scores → Overall ESG Score → Rating → Confidence
        ↓ (pulled back into)
LS_Main_Dataset (AP:AV) and ESG_Scorecard → final presentation-ready columns
```

**Why this matters for a portfolio reviewer:** the model prioritizes *traceability* (any dashboard number can be followed back to `Calculations!` → `LS_Main_Dataset!` in two hops) over the reusability and performance benefits a true relational model (Power Pivot/DAX) would offer at larger scale. This trade-off is appropriate at n=15 but is explicitly called out under [Limitations](#limitations-honest-self-assessment) and [Future Improvements](#future-improvements).

---

## Scoring Methodology (Formula-Based, not DAX)

All scoring logic lives in the `Calculations` sheet and is fully documented in `Framework_Overview`. In plain terms:

**Step 1 — Metric scores (0–100), one per disclosed metric**

| Metric | Direction | Scoring method |
|---|---|---|
| Emissions Intensity (tCO₂e/employee) | Lower is better | Peer min-max normalization |
| Renewable Energy % | Higher is better | Direct value used as score |
| Water Intensity (KL/employee) | Lower is better | Peer min-max normalization |
| Waste Intensity (MT/employee) | Lower is better | Peer min-max normalization |
| Sustainable Materials % | Higher is better | Direct value used as score |
| SBTi Status | Higher is better | Fixed tier lookup (Committed=100, Not Committed=40, Not a member=15, Not found=10, Not Disclosed=0) |
| RE100 Membership | Higher is better | Binary (Yes=100, No=0) |
| Gender Diversity (Female %) | Higher is better | Direct value used as score |
| Farmer/Smallholder Engagement | Higher is better | Binary (disclosed=100, not disclosed=0) |
| Ownership Type | Higher is better | Fixed tier lookup (Public Listed=100, Private=55) |
| Reporting Framework Count | Higher is better | Auto-counted from text, then tiered (0→0 … 6+→100) |
| CDP Disclosure Score | Higher is better | Fixed tier lookup (A=100 down to D=25, Not Disclosed=0) |

**Step 2 — Dimension scores** = simple (unweighted) average of that dimension's metric scores. There is no criterion-level sub-weighting.

| Dimension | Weight | Metrics averaged |
|---|---|---|
| Environmental (E) | 40% | 7 metrics |
| Social (S) | 25% | 2 metrics |
| Governance (G) | 20% | 1 metric |
| Transparency (T) | 15% | 2 metrics |

**Step 3 — Overall ESG Score**
```
Overall ESG Score = (Environmental × 40%) + (Social × 25%) + (Governance × 20%) + (Transparency × 15%)
```

**Step 4 — Rating band**

| Score | Rating |
|---|---|
| ≥ 90 | AAA |
| 80 – 89.9 | AA |
| 70 – 79.9 | A |
| 60 – 69.9 | BBB |
| 50 – 59.9 | BB |
| 40 – 49.9 | B |
| < 40 | CCC |

**Step 5 — Confidence Score** = `COUNT` of usable values across the 12 scored metrics ÷ 12, banded High (≥80%) / Medium (60–79.9%) / Low (<60%). This is reported **alongside**, not blended into, the ESG score — so a reviewer can see when a score is based on thin evidence.

---

## Important KPIs and Calculated Fields

| KPI / Field | Definition |
|---|---|
| **Overall ESG Score** | Weighted blend of E/S/G/T dimension scores (0–100) |
| **ESG Rating** | Letter band (AAA–CCC) derived from Overall ESG Score |
| **Environmental / Social / Governance / Transparency Score** | Simple average of each dimension's underlying metric scores |
| **Data Coverage %** | Share of the 12 scored metrics with a usable disclosed value, per company |
| **Confidence Level** | High / Medium / Low band derived from Data Coverage % |
| **Employee Carbon Intensity** | Scope 1+2 emissions ÷ employee headcount (tCO₂e/employee/year) |
| **Energy Carbon Intensity** | Scope 1+2 emissions ÷ total energy consumption (tCO₂e/TJ) |
| **Water Intensity / Waste Intensity** | Total water (or waste) ÷ employee headcount — used only inside the scoring engine, not shown as a standalone raw KPI on the dashboard |
| **Reporting Framework Count** | Number of recognized ESG reporting standards (GRI, SASB, TCFD, BRSR, UNGC, etc.) referenced in a company's disclosure |

---

## Dashboard Pages

### 1. Company Profile (single-company deep dive)
Designed for a supplier-review or account-manager use case: select one company and see its full ESG story on one screen — identity (location, size, founding year), headline rating, dimension scores, emissions composition, workforce diversity, climate commitments, and certification status, all sourced from the same underlying `LS_Main_Dataset` row.

![Company Profile Dashboard](assets/screenshots/company_profile_dashboard.png)

### 2. Portfolio Insights (peer benchmarking)
Designed for a portfolio manager or category-sourcing lead comparing suppliers at a glance: a full ranked leaderboard, the shape of the rating distribution across the peer set, and adoption rates of the certifications buyers increasingly require (GOTS, ISO 14001, RE100).

![Portfolio Insights Dashboard](assets/screenshots/portfolio_insights_dashboard.png)

---

## Filters & Interactivity

- **Company selector** on the Profile page drives every visual on that page from a single input, so the dashboard reflects one company's full profile at a time without duplicating layouts.
- Certification badges and rating colors are conditionally styled (green = achieved/certified, red = not achieved) for at-a-glance scanning.
- The rating leaderboard and adoption-rate bars on the Portfolio page recompute automatically whenever the underlying `Calculations` sheet updates — there is no manual re-entry of ranked values.

*(Note: because the interactive dashboard sheet itself was not included in the data file provided for this review — only the four data/calculation sheets were — the filter mechanics above are described from the dashboard screenshots and the workbook's formula logic, not from an inspected slicer/dropdown object. See [Limitations](#limitations-honest-self-assessment).)*

---

## Key Business Insights

Based on the 15-company scored dataset:

- **Portfolio average Overall ESG Score is ~57–58 out of 100** (BB/BBB band), indicating the peer set as a whole sits in the middle of the rating scale — solid disclosure but meaningful room for improvement, particularly on Environmental and Social dimensions.
- **Page Industries and Welspun Living lead the peer set** (Overall ESG Scores in the high 70s, "A" rating), driven by strong Social and Transparency scores alongside above-average Environmental performance.
- **Grasim Industries scores lowest** (CCC band, high 30s), driven primarily by a very low Environmental score — a reminder that scale (large integrated operations) and absolute emissions volume can weigh heavily on a peer-relative intensity metric.
- **Governance scores cluster near the ceiling** — most companies score 100 (Public Listed) or 55 (Private) on the single governance metric, meaning **Governance barely differentiates companies in this dataset** — a known limitation of using ownership type as a lone governance proxy (see Limitations).
- **Certification adoption is uneven**: ISO 14001 (13/15 companies) and GOTS (12/15) are near-universal, but SBTi commitment (4/15) and CDP disclosure (11/15, with scores varying widely) remain differentiators. **Zero companies in the peer set are RE100 members**, so this metric currently contributes nothing to score differentiation.
- **Data completeness varies by company** — most companies sit at "High" confidence (≥80% coverage), but a few fall into "Medium" confidence, meaning their score should be read with more caution than a same-scoring "High" confidence peer.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Data storage & modeling | Microsoft Excel (.xlsx) |
| Calculation engine | Native Excel formulas (`IF`, `IFERROR`, `AVERAGE`, `ROUND`, `MAX`/`MIN`, `SUMPRODUCT`, `SEARCH`, `COUNT`) |
| Dashboard visuals | Excel charts, KPI tiles, conditional formatting, embedded map |
| Documentation | Markdown (this README) + PDF methodology report |

---

## Future Improvements

- **Migrate the calculation engine to Power BI (Power Query + DAX)** to gain true calculated measures, a relational data model, and native drill-through — replacing the current formula-chain design.
- **Automated data refresh** from a live database or API instead of manually updated disclosure figures.
- **Multi-year trend view** once 2+ years of comparable disclosure are available (currently single-year, cross-sectional only).
- **External benchmarking** against a global or sector ESG index rather than only peer-relative (min-max) normalization.
- **Governance dimension expansion** — add board composition, ESG oversight committee, and external assurance fields if/when disclosed, rather than relying solely on ownership type.
- **Predictive layer** — a simple regression or scenario model estimating how a renewable-energy or waste-reduction target would move a company's projected score.
- **Publish to Power BI Service / a hosted dashboard** for shareable, no-download access.

---

## How to Use

1. Clone or download this repository.
2. Open `data/ESG_Dashboard.xlsx` in Microsoft Excel (formulas use standard Excel functions and will recalculate automatically).
3. Start on `Framework_Overview` to read the full scoring methodology before interpreting any score.
4. Review `LS_Main_Dataset` for raw, company-level disclosed data.
5. Unhide the `Calculations` sheet to audit any single company's score end-to-end, metric by metric.
6. Review `ESG_Scorecard` for the clean, presentation-ready output table (used to build the dashboard visuals shown in `assets/screenshots/`).

---

## Limitations (Honest Self-Assessment)

- Peer group limited to 15 Indian textile & apparel manufacturers; scores are peer-relative and **not comparable to companies outside this set**.
- Governance is scored on a single metric (Ownership Type) because no other governance-specific fields (board composition, ESG oversight committee, external assurance) were available in the source disclosures.
- Social includes Farmer/Smallholder Engagement even though only 3 of 15 companies disclose it — most companies score 0 here because it is genuinely undisclosed, not because it was estimated.
- RE100 Membership currently doesn't differentiate any company in this peer set (all disclose "No").
- No third-party verification was performed beyond each company's own disclosed CDP/assurance status.
- This is a single-year, cross-sectional snapshot (FY2023-24 / FY2024-25) — no trend analysis over time.
- This is an educational/portfolio project, not an investment research product, and should not be used for investment or procurement decisions.

---

## Conclusion

This project demonstrates the full analyst workflow behind a real-world ESG rating product: sourcing heterogeneous company disclosures, designing a transparent and defensible scoring methodology, building a traceable calculation engine, and presenting the results through a decision-ready dashboard for both single-company and portfolio-level use. The emphasis throughout is on **auditability over automation** — every score, badge, and ranking on the dashboard can be explained back to a specific formula and a specific disclosed data point, which is the standard a real ESG or credit-rating analyst is held to.

---

## Author

*Portfolio project — Data Analytics / ESG Analytics.*
