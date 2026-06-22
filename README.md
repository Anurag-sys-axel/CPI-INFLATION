# CPI-INFLATION
# The Personal Inflation Gap — Data and Calculation Workbook

**Replication material for:**
*"The Personal Inflation Gap: Constructing a Household-Level Healthcare Price Index for India"*
Anurag Sourav | Independent Researcher (MBA Student) | Working Paper, June 2026

> SSRN Link: *[Add your SSRN link here once uploaded]*

---

## What this repository contains

This repository holds the complete underlying data and calculation workbook for the working paper above. Every number in the paper — the verified MoSPI baseline, the component sub-indices, the HC-CPI composite, and the weight derivation — can be traced directly to a cell in one of these four files. Nothing is hardcoded in the paper without a corresponding source entry here.

The paper's primary empirical claim (a 50-basis-point verified gap between the MoSPI Health sub-index and headline CPI over 2015–2024) is fully reproducible from `SECTION1_Data.xlsx` alone, using official MoSPI eSankhyiki monthly data. The composite HC-CPI index in `SECTION2_Sheet3_Composite.xlsx` is a methodological prototype — it is documented, transparent, and replicable, but carries the proxy and data-provenance caveats stated plainly in Section 8 of the paper.

---

## Files

| File | Contents | Rows / Period |
|------|----------|---------------|
| `SECTION1_Data.xlsx` | Monthly MoSPI Health sub-index, Headline CPI Combined, and RBI repo rate. Annual average calculations and year-on-year gap (pp). Base 2012=100. | 120 months, Jan 2015–Dec 2024 |
| `SECTION2_Sheet1_Annual_Raw_Data.xlsx` | Annual raw inputs for all four HC-CPI components: MoSPI Health annual averages, NPPA WPI drug ceiling revisions, NHSRC per-capita OOP health expenditure, and private hospital revenue growth proxy (Apollo / Narayana Health / Max Healthcare 3-company average). Includes source flags and assumption markers. | 10 years, 2015–2024 |
| `SECTION2_Sheet2_Weightage.xlsx` | Bottom-up weight derivation from the Sharma household's itemised FY 2024–25 healthcare expenditure (₹4,69,200 total). Maps each line item to one of four index components. Shows raw computed shares and the rounding reconciliation to the published 49/24/15/12 weights. | Single household, FY 2024–25 |
| `SECTION2_Sheet3_Composite.xlsx` | Full composite index construction. Four component sub-indices built from 2015=100 base. Weighted aggregation using 0.49/0.24/0.15/0.12 fixed weights. Final composite rebased to January 2024=100. Year-on-year HC-CPI inflation and excess vs. MoSPI Health. CAGR summary table. | 10 years, 2015–2024 |

---

## Composite index formula

```
HC-CPI(t) = 0.49 × Hospital_Index(t)
           + 0.24 × Medicine_Index(t)
           + 0.15 × Diagnostic_Index(t)
           + 0.12 × Consultation_Index(t)
```

All four component indices are built from a January 2015 base of 100 using their respective year-on-year growth proxies. The raw composite is then rebased to January 2024 = 100 to align with MoSPI's current base year.

---

## Component proxies and data sources

| Component | Weight | Proxy Used | Primary Source |
|-----------|--------|------------|----------------|
| Hospital Services | 49% | 3-company avg YoY revenue growth: Apollo Hospitals (BSE: 508869), Narayana Health (NSE: NH), Max Healthcare (NSE: MAXHEALTH) | BSE/NSE annual filings, 2015–2024 |
| Medicine Price | 24% | NPPA annual WPI-linked ceiling price revision % (DPCO 2013, Schedule I) | [nppa.gov.in](https://nppa.gov.in) — Gazette Notifications |
| Diagnostics | 15% | Avg revenue growth: Thyrocare Technologies (NSE: THYROCARE) + SRL Diagnostics (via Fortis Healthcare annual report) | NSE/BSE filings |
| Consultation & OOP | 12% | NHSRC per-capita out-of-pocket health expenditure growth rate | [nhsrcindia.org](https://nhsrcindia.org) — National Health Accounts India 2021–22 |

**MoSPI baseline (Section 1):**
Monthly CPI Health sub-index and CPI Combined, Base 2012=100.
Source: [MoSPI eSankhyiki portal](https://esankhyiki.mospi.gov.in)

---

## Known limitations and flagged assumptions

These are stated openly in Section 8 of the paper and are flagged in the workbook cells themselves.

1. **Hospital Services sub-index (2016–2019):** In the underlying workbook, the hospital revenue-growth proxy is applied with a one-year lag for 2016–2019 — meaning the growth rate recorded for year *t* was applied to the index value for year *t+1* in this sub-period. The error is self-correcting from 2020 onward and does not affect the source revenue-growth data, but it does affect the simulated path of the Hospital sub-index in those four years.

2. **Diagnostics sub-index:** The year-by-year series has not been independently cross-checked against primary Thyrocare and SRL Diagnostics company filings at the time of this version. The figures are best described as illustrative pending a full independent audit. A corrected workbook is planned for the next revision.

3. **NHSRC 2023–24 OOP estimate:** NHSRC has not published the NHA 2023–24 edition as of June 2026. The 2023 and 2024 OOP growth figures are estimated at 8% based on the 2019–2022 trend. These cells are yellow-flagged in `SECTION2_Sheet1_Annual_Raw_Data.xlsx`.

4. **Single-household calibration:** The weights are derived from one household's expenditure pattern (the Sharma household, Salt Lake, Kolkata). They are not nationally representative. The methodology is a proof of concept, not a population estimate.

The paper's verified core finding — the 50-basis-point MoSPI Health vs. headline CPI gap — is unaffected by all of the above, since it is computed entirely from official MoSPI monthly data in `SECTION1_Data.xlsx`.

---

## EXCEL DATA

**Verified MoSPI baseline (Section 4.1 of paper):**
1. Open `SECTION1_Data.xlsx`
2. Column C = MoSPI Health sub-index monthly readings
3. Column D = Headline CPI Combined monthly readings
4. Annual averages are pre-computed in the sheet
5. CAGR: Health = 5.54% p.a.; Headline = 5.04% p.a.; Gap = +50 bps

**HC-CPI Composite (Section 4.2 of paper):**
1. Open `SECTION2_Sheet1_Annual_Raw_Data.xlsx` — review raw inputs and source flags
2. Open `SECTION2_Sheet2_Weightage.xlsx` — review weight derivation from household expenditure
3. Open `SECTION2_Sheet3_Composite.xlsx` — the composite formula is live; change any input in Sheet 1 and the composite in Sheet 3 auto-recalculates
4. CAGR of composite: 8.65% p.a. (column I, summary table)

---




