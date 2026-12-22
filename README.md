# 2027 US Private Jet Charter Pricing, Airport Runway Access & Aviation Tax Dataset

**Primary Live Dataset & Methodology:** [https://charterpricing.com/reports/2027-private-jet-pricing-report](https://charterpricing.com/reports/2027-private-jet-pricing-report)  
**Publisher:** [CharterPricing](https://charterpricing.com) (Los Angeles, CA · US DOT 14 CFR Part 295 Air Charter Broker)  
**License:** CC BY 4.0 (Free for editorial, academic, and financial analysis with link attribution)

Open CSV benchmark dataset covering **8,288 paved executive and commercial airports**, **641 certificates and 4,720 charter aircraft indexed from the public US FAA Part 135 OpSpec D085 registry**, **7 cabin-class hourly charter rate bands**, **2026/2027 IRS federal aviation excise tax rules (IRC Sections 4261 & 4262)**, and **quality-screened empty-leg discount distributions**.

## Included CSV Files

1. [`data/cabin_class_hourly_rates_2027.csv`](data/cabin_class_hourly_rates_2027.csv) - 2026/2027 non-binding market hourly charter planning ranges, daily Part 135 billable hour minimums (1.5h Turboprop/VLJ; 2.0h Light through Ultra Long Range Jets), passenger capacity, nonstop range, minimum paved runway length, and public US FAA Part 135 tail counts.
2. [`data/executive_airport_runway_access_2027.csv`](data/executive_airport_runway_access_2027.csv) - Breakdown of 8,288 indexed global airports (2,302 US, 5,986 International) across four operational paved-runway thresholds (`<3,500 ft`, `3,500-4,999 ft`, `5,000-6,999 ft`, `7,000+ ft`).
3. [`data/flagship_route_benchmarks_2027.csv`](data/flagship_route_benchmarks_2027.csv) - All-in one-way charter planning estimates and statutory IRS tax classifications across 8 flagship North American, Caribbean, Hawaiian, and transatlantic corridors.
4. [`data/us_federal_aviation_tax_rules_2026_2027.csv`](data/us_federal_aviation_tax_rules_2026_2027.csv) - Statutory IRS Form 720 tax matrix comparing 2026 (`Rev. Proc. 2025-32`) and official 2027 (`Rev. Proc. 2026-35, sec. 3.48`) per-passenger rates: 7.5% domestic FET, $5.50/pax domestic segment fees ($5.30 in 2026), the 225-mile Canada/Mexico border zone, 0% FET international exemptions ($24.10/pax head tax; $23.40 in 2026), and mainland-to-Hawaii/Alaska airspace prorating ($12.10/pax; $11.70 in 2026).

## Snapshot Summary Tables

### 1. Cabin-Class Hourly Charter Benchmarks (2026/2027 Planning Estimates)

| Cabin Class | Est. Hourly Rate (Pre-Tax/Fees) | Daily Minimum | Seats | Max Range | Min Paved Runway | Public US FAA Part 135 Tails |
| --- | --- | --- | --- | --- | --- | --- |
| Turboprop | $2,400 to $3,400/hr | 1.5h | 8 to 9 | 1,806 nm | 2,485 ft | 782 |
| Very Light Jet | $3,100 to $4,200/hr | 1.5h | 4 to 6 | 1,550 nm | 3,190 ft | 348 |
| Light Jet | $3,900 to $5,250/hr | 2.0h | 7 to 8 | 2,165 nm | 3,209 ft | 860 |
| Midsize Jet | $4,750 to $6,250/hr | 2.0h | Up to 8 | 2,540 nm | 3,560 ft | 574 |
| Super Midsize Jet | $6,250 to $8,450/hr | 2.0h | 9 to 10 | 4,018 nm | 4,436 ft | 1,136 |
| Heavy Jet | $8,800 to $11,950/hr | 2.0h | 12 to 14 | 4,350 nm | 5,600 ft | 541 |
| Ultra Long Range | $12,800 to $17,600/hr | 2.0h | Up to 16 | 7,700 nm | 5,760 ft | 479 |

### 2. Flagship Corridor Planning Estimates & IRS Tax Buckets

| Corridor | Great-Circle Distance | Starting All-In Est. | Midsize Cabin Est. | IRS Tax Treatment |
| --- | --- | --- | --- | --- |
| [Los Angeles (KVNY) to Las Vegas (KLAS)](https://charterpricing.com/routes/KVNY-KLAS) | 199 nm | $5,400 | $14,200 to $16,600 | Domestic (7.5% FET + $5.50/pax) |
| [New York / Teterboro (KTEB) to Miami (KOPF)](https://charterpricing.com/routes/KTEB-KOPF) | 949 nm | $13,100 | $18,600 to $21,800 | Domestic (7.5% FET + $5.50/pax) |
| [New York / Teterboro (KTEB) to Aspen (KASE)](https://charterpricing.com/routes/KTEB-KASE) | 1,502 nm | $20,000 | $27,200 to $31,900 | Domestic (7.5% FET + $5.50/pax) |
| [New York / Teterboro (KTEB) to Los Angeles (KVNY)](https://charterpricing.com/routes/KTEB-KVNY) | 2,129 nm | $29,500 | $36,900 to $43,300 | Domestic (7.5% FET + $5.50/pax) |
| [Los Angeles (KVNY) to Kahului / Maui (PHOG)](https://charterpricing.com/routes/KVNY-PHOG) | 2,157 nm | $28,100 | $35,100 to $41,100 | Hawaii ($12.10/pax + prorated US FET) |
| [Miami (KOPF) to Nassau (MYNN)](https://charterpricing.com/routes/KOPF-MYNN) | 161 nm | $5,500 | $13,700 to $16,100 | International (0% US FET + $24.10/pax) |
| [Los Angeles (KVNY) to Cabo San Lucas (MMSL)](https://charterpricing.com/routes/KVNY-MMSL) | 812 nm | $11,300 | $15,800 to $18,500 | International (0% US FET + $24.10/pax) |
| [New York / Teterboro (KTEB) to London (EGLF)](https://charterpricing.com/routes/KTEB-EGLF) | 2,986 nm | $38,100 | $51,800 to $60,700 | International (0% US FET + $24.10/pax) |

### 3. Quality-Screened Empty-Leg Repositioning Snapshot

- **Live Approved Listings at Snapshot:** `302` one-way repositioning flights passing automated Deal Quality Gate screening (20% to 85% verified discount below standard route baseline)
- **Average Screened Discount:** `55%` (`20%` to `80%`)
- **Median Whole-Cabin Listing Price:** `$5,400` (starting from `$1,600`)
- **Live Nationwide & Metro Feeds:** [All One-Way Deals](https://charterpricing.com/deals) · [Los Angeles (`KVNY`)](https://charterpricing.com/deals/los-angeles) · [New York (`KTEB`)](https://charterpricing.com/deals/new-york) · [Miami (`KOPF`)](https://charterpricing.com/deals/miami) · [Las Vegas (`KLAS`)](https://charterpricing.com/deals/las-vegas)

## Related Research & Event Aviation Guides

- [2027 Private Jet Charter Cost & IRS Tax Guide](https://charterpricing.com/prices)
- [JSX (DOT Part 380 By-The-Seat) vs. Whole-Aircraft Part 135 Private Charter Math](https://charterpricing.com/jsx-vs-private-jet-charter)
- [NetJets & Flexjet Fractional / 25-Hour Cards vs. Pay-As-You-Go Charter](https://charterpricing.com/netjets-vs-on-demand-charter)
- [Super Bowl LXI (Feb 14, 2027 · SoFi Stadium) Los Angeles Private Jet Airport Matrix](https://charterpricing.com/events/super-bowl-2027-los-angeles)
- [Aspen (`KASE`) Winter Ski Private Jet Wingspan, Curfew & De-Icing Guide](https://charterpricing.com/events/aspen-ski-private-jet-guide)
- [2027 Masters Tournament Augusta (`KAGS` vs. `KDNL`) Private Jet Slot Guide](https://charterpricing.com/events/masters-augusta-private-jet-guide)

## Regulatory & Methodology Note

All charter prices and hourly bands in this repository are non-binding market planning estimates. Under US DOT 14 CFR Part 295, CharterPricing LLC acts solely as an air charter broker and is not a direct air carrier; final binding pricing, aircraft availability, and operational control reside exclusively with FAA-certificated Part 135 (or equivalent foreign) direct air carriers. Operator and tail counts reflect public US FAA Part 135 OpSpec D085 registry records.

## How to Cite

> CharterPricing Research Desk (2026). *2027 US Private Jet Charter Pricing, Airport Runway Access & Federal Aviation Tax Benchmark Dataset*. Retrieved from https://charterpricing.com/reports/2027-private-jet-pricing-report
