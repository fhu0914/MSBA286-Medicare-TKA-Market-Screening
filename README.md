# Where Is Knee Replacement Growing? A State-Level Medicare Screening (2013 to 2024)

Capstone research project for MSBA 286 (Business Research), University of the Pacific, Fall 2026.

## Question

Which U.S. states combine high current total knee arthroplasty (TKA) utilization with strong long-term growth among Original Medicare fee-for-service (FFS) beneficiaries, and what does that mean for market prioritization?

## Data

Public CMS data, pulled through the data.cms.gov API:

- Medicare Physician & Other Practitioners, by provider and service, CPT 27447 (TKA), 2013 to 2024: 134,622 records
- Medicare Monthly Enrollment, state level, for the denominator (Part B FFS beneficiaries)

After keeping orthopedic surgeons in the 50 states, 81,240 records form a panel of 600 state-year observations.

## Key design choice

The claims cover only Original Medicare FFS. Many seniors have moved to Medicare Advantage, so dividing by all beneficiaries would make utilization look like it is falling. The rate uses Part B FFS beneficiaries as the denominator: TKA services per 10,000 FFS beneficiary-years.

## Findings

- National utilization rose from 78.7 to 105.6 services per 10,000 FFS beneficiary-years between 2013 and 2024, while 2019 to 2024 service volume stayed nearly flat as FFS enrollment declined.
- High-utilization states were not always large markets. Utilization and volume rankings had a Spearman correlation of 0.20.
- 13 states met the baseline screen (above-median utilization and growth), 10 passed all three alternative specifications, and 4 of those also ranked in the volume top ten: Ohio, Pennsylvania, Texas and Virginia.
- Surgeon activity was concentrated: the top 20% of surgeons billed 47.5% of FFS TKA services in 2024.
- Recommendation: a staged screen that looks at intensity, growth and scale together, then checks local conditions.

The findings describe FFS utilization. They do not measure total demand, any manufacturer's market share, or profitability.

## Files

| Path | Contents |
| --- | --- |
| `notebooks/CMS_TKA_Market_Analysis.ipynb` | Data pull from the CMS API, cleaning, the state-year panel, utilization rates, growth (2013 to 2024 CAGR), the utilization-growth matrix and charts |
| `data/TKA_market_opportunity_2024.csv` | 2024 state-level output: services, utilization rate, growth |
| `report/MSBA286_TKA_Market_Screening_Report_Fangqi_Hu.pdf` | Full report, including the literature review, robustness checks and limitations |

Raw CMS files are not stored here because of their size. The notebook downloads them from data.cms.gov.

## Tools

Python (pandas, requests, Matplotlib), CMS public APIs.

The research question, analysis design (including the denominator choice) and interpretation are my own. The Python code was written with help from generative AI tools; I ran and checked it.

Author: Fangqi (Lilian) Hu
