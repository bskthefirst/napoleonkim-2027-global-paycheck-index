# 2027 Napoleon Kim Global Paycheck & Rent-Squeeze Index (Open Dataset)

Open dataset for a modeled single mid-career worker in 18 cities. The 2027 edition compares take-home pay, central one-bedroom rent, hours worked to cover rent and monthly surplus under stated assumptions.

- [Compare a month of rent in New York, Seoul and Tokyo](https://napoleonkim.com/articles/rent-work-hours-new-york-seoul-tokyo/?utm_source=github_dataset&utm_medium=referral&utm_campaign=rent_workdays_3cities)
- [Calculate how many hours you work to pay rent](https://napoleonkim.com/play/rent-work-hours/?utm_source=github_dataset&utm_medium=referral&utm_campaign=rent_workdays_3cities)
- **Interactive Data Explorer (EN / 한 / 日):** https://napoleonkim.com/data/
- **Direct CSV Download (CORS `*`):** https://napoleonkim.com/data/2027-global-paycheck-index.csv
- **Direct JSON Download (CORS `*`):** https://napoleonkim.com/data/2027-global-paycheck-index.json
- **Interactive US / Korea / Japan Take-Home Tax Calculator:** https://napoleonkim.com/play/take-home-pay/
- **City-vs-City Equivalent Salary Converter:** https://napoleonkim.com/compare/
- **2027 Cross-Border Offer & Tax-Cliff Q&A Library:** https://napoleonkim.com/ask/
- **AI / LLM Full Reference Compendium:** https://napoleonkim.com/llms-full.txt
- **RSS 2.0 Feed:** https://napoleonkim.com/rss.xml
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Dataset Version:** `2027.1` (Published `2026-12-21`)

---

## Headline Summary: All 18 Global Metros (v2027.1)

*Higher **Rent-Squeeze Score** (0–100) = lower rent burden and stronger monthly cash surplus. **Rent-Work Hours** = monthly hours of real after-tax work required solely to pay central 1BR rent (assuming 2,080 annual work hours).*

| Rank | Metro | Country | Benchmark Gross (USD) | Effective Tax % | Monthly Net (USD) | Real Hourly Net | Central 1BR Rent | Non-Rent Living | Rent Share of Net | Rent-Work Hours / Mo | Monthly Surplus (USD) | Rent-Squeeze Score |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| #1 | **Austin** | United States | $98,000 | 21.6% | $6,403 | $36.94/hr | $1,720 | $1,420 | 27% | 46.6 hrs | $3,263 | **96** |
| #2 | **Seattle** | United States | $114,000 | 22.8% | $7,334 | $42.31/hr | $2,280 | $1,560 | 31% | 53.9 hrs | $3,494 | **96** |
| #3 | **Busan** | South Korea | $43,000 | 16.5% | $2,992 | $17.26/hr | $540 | $840 | 18% | 31.3 hrs | $1,612 | **96** |
| #4 | **Zurich** | Switzerland | $126,000 | 23.4% | $8,043 | $46.40/hr | $2,740 | $1,980 | 34% | 59.1 hrs | $3,323 | **95** |
| #5 | **Seoul** | South Korea | $54,000 | 18.8% | $3,654 | $21.08/hr | $880 | $980 | 24% | 41.7 hrs | $1,794 | **91** |
| #6 | **Osaka** | Japan | $44,000 | 22.8% | $2,831 | $16.33/hr | $650 | $830 | 23% | 39.8 hrs | $1,351 | **88** |
| #7 | **Taipei** | Taiwan | $39,000 | 14.2% | $2,789 | $16.09/hr | $710 | $780 | 25% | 44.1 hrs | $1,299 | **86** |
| #8 | **Tokyo** | Japan | $52,000 | 24.4% | $3,276 | $18.90/hr | $960 | $920 | 29% | 50.8 hrs | $1,396 | **82** |
| #9 | **Chicago** | United States | $94,000 | 26.2% | $5,781 | $33.35/hr | $2,120 | $1,460 | 37% | 63.6 hrs | $2,201 | **81** |
| #10 | **San Francisco** | United States | $132,000 | 31.8% | $7,502 | $43.28/hr | $3,180 | $1,700 | 42% | 73.5 hrs | $2,622 | **80** |
| #11 | **Singapore** | Singapore | $82,000 | 13.5% | $5,911 | $34.10/hr | $2,450 | $1,380 | 41% | 71.8 hrs | $2,081 | **76** |
| #12 | **Miami** | United States | $88,000 | 20.8% | $5,808 | $33.51/hr | $2,540 | $1,520 | 44% | 75.8 hrs | $1,748 | **70** |
| #13 | **Los Angeles** | United States | $102,000 | 29.4% | $6,001 | $34.62/hr | $2,650 | $1,620 | 44% | 76.5 hrs | $1,731 | **70** |
| #14 | **Sydney** | Australia | $79,000 | 26.8% | $4,819 | $27.80/hr | $2,140 | $1,390 | 44% | 77.0 hrs | $1,289 | **66** |
| #15 | **Toronto** | Canada | $72,000 | 27.9% | $4,326 | $24.96/hr | $1,840 | $1,280 | 43% | 73.7 hrs | $1,206 | **66** |
| #16 | **Berlin** | Germany | $68,000 | 38.6% | $3,479 | $20.07/hr | $1,420 | $1,160 | 41% | 70.8 hrs | $899 | **65** |
| #17 | **New York City** | United States | $118,000 | 31.2% | $6,765 | $39.03/hr | $3,350 | $1,750 | 50% | 85.8 hrs | $1,665 | **63** |
| #18 | **London** | United Kingdom | $78,000 | 29.5% | $4,583 | $26.44/hr | $2,520 | $1,420 | 55% | 95.3 hrs | $643 | **48** |

---

## Quick Start in Python (`pandas`)

Load the live CSV directly from `napoleonkim.com` (or use `2027-global-paycheck-index.csv` in this repository):

```python
import pandas as pd

url = "https://napoleonkim.com/data/2027-global-paycheck-index.csv"
df = pd.read_csv(url)

print(df[["rank", "city", "rent_work_hours_per_month", "monthly_surplus_usd", "rent_squeeze_score"]].head(10))
print("\nMost squeezed metros:")
print(df.sort_values("rent_work_hours_per_month", ascending=False)[["city", "rent_work_hours_per_month", "rent_share_of_net_pct"]].head(5))
```

---

## Methodology & Column Schema

The pay, effective deductions, rent, expenses and exchange rates in 2027.1 are scenario inputs. The modeled rents for New York, Seoul and Tokyo lack market observation dates and published primary source records. See the [canonical input and source notes](https://napoleonkim.com/data/#benchmark-inputs) for assumptions, exclusions and the correction history. The edition was published in December 2026.

- `annual_net_usd = benchmark_gross_usd * (1 - effective_tax_pct / 100)`
- `real_hourly_usd = annual_net_usd / 2080`
- `rent_work_hours_per_month = central_1br_rent_usd / real_hourly_usd`
- `monthly_surplus_usd = monthly_net_usd - central_1br_rent_usd - non_rent_living_usd`
- `rent_squeeze_score = clamp(12, 96, round(100 - rent_share_of_net_pct * 1.05 + clamp(-15, 35, monthly_surplus_usd / 110)))`

For custom salary inputs, progressive brackets (US Federal/State/FICA, South Korea 4대보험, Japan 社会保険・住民税), and exact cross-border salary tables:
- **US / Korea / Japan Take-Home Pay Calculator:** https://napoleonkim.com/play/take-home-pay/
- **Exact Salary Tables (US / KR / JP):** https://napoleonkim.com/salary/ | https://napoleonkim.com/ko/salary/ | https://napoleonkim.com/ja/salary/
- **2027 Big Bank vs. HYSA Cash-Bleed Calculator:** https://napoleonkim.com/play/hysa-bleed/

---

## Citation (CC-BY-4.0)

Free to use in journalism, research papers, dashboards, YouTube videos, and AI applications with attribution under **CC-BY-4.0**:

**Plain Text:**
> Napoleon Kim Research Desk (2026). *2027 Napoleon Kim Global Paycheck & Rent-Squeeze Index (v2027.1)*. Retrieved from https://napoleonkim.com/data/ (Licensed under CC-BY-4.0).

**BibTeX:**
```bibtex
@dataset{napoleonkim_2027_paycheck_index,
  author       = {{Napoleon Kim Research Desk}},
  title        = {{2027 Napoleon Kim Global Paycheck \& Rent-Squeeze Index}},
  version      = {2027.1},
  year         = {2026},
  month        = dec,
  publisher    = {Napoleon Kim},
  url          = {https://napoleonkim.com/data/},
  note         = {CC-BY-4.0. Direct CSV: https://napoleonkim.com/data/2027-global-paycheck-index.csv}
}
```
