# 2027 Napoleon Kim Global Paycheck & Rent-Squeeze Index (Open Dataset)

Open dataset for a modeled single mid-career worker in 18 cities. Edition `2027.2` ranks 12 measured cities by rent-work hours. Six cities stay visible as labeled scenarios and are excluded from the measured rank.

- [Compare a month of rent in New York, Seoul and Tokyo](https://napoleonkim.com/articles/rent-work-hours-new-york-seoul-tokyo/?utm_source=github_dataset&utm_medium=referral&utm_campaign=rent_workdays_3cities)
- [Calculate how many hours you work to pay rent](https://napoleonkim.com/play/rent-work-hours/?utm_source=github_dataset&utm_medium=referral&utm_campaign=rent_workdays_3cities)
- **Interactive Data Explorer (EN / 한 / 日):** https://napoleonkim.com/data/
- **Direct CSV Download (CORS `*`):** https://napoleonkim.com/data/2027-global-paycheck-index.csv
- **Direct JSON Download (CORS `*`):** https://napoleonkim.com/data/2027-global-paycheck-index.json
- **Canonical input and source notes:** https://napoleonkim.com/data/#benchmark-inputs
- **Interactive US / Korea / Japan Take-Home Tax Calculator:** https://napoleonkim.com/play/take-home-pay/
- **City-vs-City Equivalent Salary Converter:** https://napoleonkim.com/compare/
- **2027 Cross-Border Offer & Tax-Cliff Q&A Library:** https://napoleonkim.com/ask/
- **AI / LLM Full Reference Compendium:** https://napoleonkim.com/llms-full.txt
- **RSS 2.0 Feed:** https://napoleonkim.com/rss.xml
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Dataset Version:** `2027.2` (Published `2026-12-31`)

---

## Measured rank: 12 cities by rent-work hours (v2027.2)

*Measured rank is **rent-work hours**: hours of take-home pay needed for one month of the canonical rent, assuming 2,080 annual work hours. Lower hours rank higher. **Monthly surplus** and the **Rent-Squeeze Score** remain scenario results because non-rent living costs are scenario inputs.*

| Measured rank | Metro | Country | Benchmark Gross (USD) | Effective Tax % | Monthly Net (USD) | Real Hourly Net | Canonical Rent | Non-Rent Living | Rent Share of Net | Rent-Work Hours / Mo | Monthly Surplus (USD) | Rent-Squeeze Score |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| #1 | **Busan** | South Korea | $33,676 | 15.3% | $2,378 | $13.72/hr | $517 | $840 | 22% | 37.7 hrs | $1,021 | **86** |
| #2 | **Austin** | United States | $93,037 | 20.2% | $6,190 | $35.71/hr | $1,530 | $1,420 | 25% | 42.8 hrs | $3,240 | **96** |
| #3 | **Seattle** | United States | $119,048 | 22.8% | $7,657 | $44.18/hr | $2,180 | $1,560 | 28% | 49.3 hrs | $3,917 | **96** |
| #4 | **Chicago** | United States | $83,498 | 23.9% | $5,298 | $30.57/hr | $1,780 | $1,460 | 34% | 58.2 hrs | $2,058 | **83** |
| #5 | **Seoul** | South Korea | $43,677 | 17.3% | $3,011 | $17.37/hr | $1,019 | $980 | 34% | 58.7 hrs | $1,012 | **74** |
| #6 | **San Francisco** | United States | $146,453 | 31.6% | $8,353 | $48.19/hr | $3,003 | $1,700 | 36% | 62.3 hrs | $3,650 | **95** |
| #7 | **Toronto** | Canada | $52,026 | 25.8% | $3,217 | $18.56/hr | $1,219 | $1,280 | 38% | 65.7 hrs | $718 | **67** |
| #8 | **Miami** | United States | $79,663 | 18.6% | $5,406 | $31.19/hr | $2,121 | $1,520 | 39% | 68.0 hrs | $1,765 | **75** |
| #9 | **Sydney** | Australia | $71,552 | 23.4% | $4,570 | $26.37/hr | $1,979 | $1,390 | 43% | 75.0 hrs | $1,201 | **66** |
| #10 | **New York City** | United States | $104,809 | 29.6% | $6,149 | $35.48/hr | $2,729 | $1,750 | 44% | 76.9 hrs | $1,670 | **69** |
| #11 | **Los Angeles** | United States | $85,753 | 24.8% | $5,371 | $30.99/hr | $2,402 | $1,620 | 45% | 77.5 hrs | $1,349 | **65** |
| #12 | **London** | United Kingdom | $68,015 | 22.1% | $4,414 | $25.46/hr | $2,048 | $1,420 | 46% | 80.4 hrs | $946 | **60** |

Seoul and Busan canonical rents are **all-housing average monthly rents**, not one-bedroom medians.

---

## Labeled scenarios: 6 cities excluded from the measured rank

Tokyo, Osaka, Singapore, Taipei, Zurich, and Berlin keep their published scenario rent, pay, tax, and FX inputs. They stay in the files as `evidence_status=scenario` and have no measured rank.

| Status | Metro | Country | Benchmark Gross (USD) | Effective Tax % | Monthly Net (USD) | Real Hourly Net | Canonical Rent | Non-Rent Living | Rent Share of Net | Rent-Work Hours / Mo | Monthly Surplus (USD) | Rent-Squeeze Score |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Scenario | **Berlin** | Germany | $68,000 | 38.6% | $3,479 | $20.07/hr | $1,420 | $1,160 | 41% | 70.8 hrs | $899 | **65** |
| Scenario | **Osaka** | Japan | $44,000 | 22.8% | $2,831 | $16.33/hr | $650 | $830 | 23% | 39.8 hrs | $1,351 | **88** |
| Scenario | **Singapore** | Singapore | $82,000 | 13.5% | $5,911 | $34.10/hr | $2,450 | $1,380 | 41% | 71.8 hrs | $2,081 | **76** |
| Scenario | **Taipei** | Taiwan | $39,000 | 14.2% | $2,789 | $16.09/hr | $710 | $780 | 25% | 44.1 hrs | $1,299 | **86** |
| Scenario | **Tokyo** | Japan | $52,000 | 24.4% | $3,276 | $18.90/hr | $960 | $920 | 29% | 50.8 hrs | $1,396 | **82** |
| Scenario | **Zurich** | Switzerland | $126,000 | 23.4% | $8,043 | $46.40/hr | $2,740 | $1,980 | 34% | 59.1 hrs | $3,323 | **95** |

---

## Quick Start in Python (`pandas`)

Load the live CSV directly from `napoleonkim.com` (or use `2027-global-paycheck-index.csv` in this repository):

```python
import pandas as pd

url = "https://napoleonkim.com/data/2027-global-paycheck-index.csv"
df = pd.read_csv(url)

measured = df[df["evidence_status"] == "measured"].sort_values("measured_rank")
print(measured[["measured_rank", "city", "rent_work_hours_per_month", "monthly_surplus_usd", "rent_squeeze_score"]])
print("\nScenario cities (excluded from measured rank):")
print(df[df["evidence_status"] == "scenario"][["city", "rent_work_hours_per_month", "monthly_surplus_usd"]])
```

---

## Methodology & Column Schema

Edition 2027.2 ranks measured cities by hours of take-home pay needed for one month of the canonical rent. Rent, benchmark pay, deductions, and exchange rates for measured cities cite a dated official source. Non-rent living costs remain scenario inputs, so monthly surplus and the squeeze score are scenario results. Cities without a verified rent, pay, tax, or FX input stay visible as labeled scenarios and are excluded from the measured rank. Hourly take-home pay equals annual take-home pay divided by 2,080 hours.

- 12 cities are measured: Busan, Austin, Seattle, Chicago, Seoul, San Francisco, Toronto, Miami, Sydney, New York City, Los Angeles, and London.
- 6 cities are labeled scenarios and excluded from the measured rank: Tokyo, Osaka, Singapore, Taipei, Zurich, and Berlin.
- Seoul and Busan rents are Korea Real Estate Board all-housing average monthly rents, not one-bedroom medians.
- Measured rank is rent-work hours. Monthly surplus and the squeeze score remain scenario results because non-rent living costs stay scenario inputs.
- See the [canonical input and source notes](https://napoleonkim.com/data/#benchmark-inputs) for dated sources, exclusions, and the correction history.

Formulas used by the published files:

- `real_hourly_usd = annual_net_usd / 2080`
- `rent_work_hours_per_month = canonical_rent_usd / real_hourly_usd`
- `monthly_surplus_usd = monthly_net_usd - canonical_rent_usd - non_rent_living_usd`
- `rent_squeeze_score = clamp(12, 96, round(100 - rent_share_of_net_pct * 1.05 + clamp(-15, 35, monthly_surplus_usd / 110)))`

CSV columns: `measured_rank`, `evidence_status`, `id`, `city`, `country`, `region`, `currency`, `fx_per_usd`, `rent_local`, `benchmark_gross_usd`, `effective_tax_pct`, `monthly_net_usd`, `real_hourly_usd`, `canonical_rent_usd`, `non_rent_living_usd`, `rent_work_hours_per_month`, `rent_share_of_net_pct`, `monthly_surplus_usd`, `rent_squeeze_score`, plus rent, pay, tax, and FX source fields.

For custom salary inputs, progressive brackets (US Federal/State/FICA, South Korea 4대보험, Japan 社会保険・住民税), and exact cross-border salary tables:
- **US / Korea / Japan Take-Home Pay Calculator:** https://napoleonkim.com/play/take-home-pay/
- **Exact Salary Tables (US / KR / JP):** https://napoleonkim.com/salary/ | https://napoleonkim.com/ko/salary/ | https://napoleonkim.com/ja/salary/
- **2027 Big Bank vs. HYSA Cash-Bleed Calculator:** https://napoleonkim.com/play/hysa-bleed/

---

## Citation (CC-BY-4.0)

Free to use in journalism, research papers, dashboards, YouTube videos, and AI applications with attribution under **CC-BY-4.0**:

**Plain Text:**
> Napoleon Kim (2026). *2027 Napoleon Kim Global Paycheck & Rent-Squeeze Index (v2027.2)*. Retrieved from https://napoleonkim.com/data/ (Licensed under CC-BY-4.0).

**BibTeX:**
```bibtex
@dataset{napoleonkim_2027_paycheck_index,
  author       = {{Napoleon Kim}},
  title        = {{2027 Napoleon Kim Global Paycheck \& Rent-Squeeze Index}},
  version      = {2027.2},
  year         = {2026},
  month        = dec,
  publisher    = {Napoleon Kim},
  url          = {https://napoleonkim.com/data/},
  note         = {CC-BY-4.0. Direct CSV: https://napoleonkim.com/data/2027-global-paycheck-index.csv}
}
```
