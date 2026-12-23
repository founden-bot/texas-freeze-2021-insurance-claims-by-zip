# Insurance claims after the February 2021 Texas freeze, by ZIP code

For 1,478 Texas ZIP codes: how many insurance claims followed the freeze of 11 to 19 February 2021 (Winter Storm Uri), the share insurers paid, the share they closed without a payment, and the dollars paid. As of 30 June 2022, the last count the state published.

With it: what Texas home insurers paid for water damage alone in every county, each year from 2019 to 2025.

The Texas Department of Insurance printed the ZIP code figures as a table in a PDF. This is that table as a file. The rows, with the report's own lines for small and unknown ZIP codes, add up to its grand total of 511,473 claims.

Look up one ZIP code, or compare cities: [waterdamagerepair.now/insurance/texas-freeze-claims](https://waterdamagerepair.now/insurance/texas-freeze-claims)

## Home policies alone

| Home policy | Claims | Paid | Closed unpaid | Average paid | Days to close |
| --- | --- | --- | --- | --- | --- |
| Pays to replace | 380,905 | 62% | 37% | $18,050 | 64 |
| Pays actual cash value | 53,663 | 45% | 55% | $14,350 | 42 |
| All home claims | 434,568 | 59% | 39% | $17,700 | 61 |

The average is the money paid divided by the claims closed with a payment.

## The 25 cities with the most claims

All kinds of insurance together: homes, businesses and cars.

| City | Claims | Paid | Closed unpaid | Total paid |
| --- | --- | --- | --- | --- |
| Houston | 73,219 | 60% | 37% | $1.1 billion |
| San Antonio | 41,208 | 56% | 43% | $275.5 million |
| Austin | 29,643 | 56% | 41% | $682.6 million |
| Dallas | 24,092 | 58% | 38% | $758.8 million |
| Fort Worth | 15,651 | 58% | 40% | $275.5 million |
| Katy | 13,164 | 67% | 32% | $205.9 million |
| Spring | 11,217 | 64% | 34% | $200.4 million |
| Plano | 8,131 | 64% | 33% | $258.0 million |
| Arlington | 6,974 | 60% | 37% | $137.2 million |
| Killeen | 6,645 | 57% | 43% | $19.1 million |
| Cypress | 6,295 | 64% | 34% | $87.9 million |
| Irving | 4,705 | 59% | 38% | $101.6 million |
| Sugar Land | 4,445 | 67% | 31% | $75.1 million |
| McKinney | 4,432 | 65% | 32% | $116.7 million |
| Garland | 4,418 | 61% | 36% | $70.7 million |
| Humble | 4,300 | 61% | 36% | $58.9 million |
| Frisco | 4,231 | 62% | 35% | $140.2 million |
| Richmond | 4,001 | 61% | 36% | $59.4 million |
| Pearland | 3,933 | 64% | 34% | $50.9 million |
| Round Rock | 3,682 | 54% | 44% | $44.4 million |
| Corpus Christi | 3,627 | 42% | 55% | $17.4 million |
| Grand Prairie | 3,233 | 58% | 39% | $49.3 million |
| Tomball | 3,143 | 66% | 30% | $64.7 million |
| Conroe | 3,083 | 61% | 37% | $39.6 million |
| Pflugerville | 3,074 | 55% | 45% | $17.5 million |

## Water damage alone, by county and year

A second table of the Texas Department of Insurance splits what home insurers paid by cause. `data/texas-home-insurance-water-damage-by-county-2019-2025.csv` holds its water damage for all 254 counties, 2019 to 2025. The whole state:

| Year | Paid for water damage | Per homeowners policy | Share of all paid |
| --- | --- | --- | --- |
| 2025 | $1,452 million | $255 | 17% |
| 2024 | $1,613 million | $282 | 16% |
| 2023 | $1,935 million | $343 | 20% |
| 2022 | $1,659 million | $297 | 25% |
| 2021 | $4,748 million | $874 | 46% |
| 2020 | $838 million | $160 | 15% |
| 2019 | $828 million | $166 | 15% |

The freeze was in 2021. Homeowners policies only: renters, condo and dwelling policies and flood insurance are not in it.

| Column | What it holds |
| --- | --- |
| `county_fips`, `county` | The county |
| `year` | Calendar year in which the money was paid |
| `homeowners_policies` | Policies in force at the end of the year |
| `paid_for_water_usd` | Dollars paid for water damage. Below zero where an insurer got back more than it paid |
| `paid_for_water_per_policy_usd` | The one divided by the other |

## Columns of the ZIP code file

| Column | What it holds |
| --- | --- |
| `zip_code`, `city` | The ZIP code, and the city the post office names for it |
| `claims` | Claims reported, all kinds of insurance |
| `closed_with_payment_pct`, `closed_without_payment_pct`, `open_pct` | How they stood on 30 June 2022 |
| `paid_usd` | Dollars paid, which the report rounds to $0.1 million |

## What to keep in mind

- The report covers insurers that write about 94% of Texas property insurance, so all claims together were more.
- A ZIP code's figures include businesses, whose larger claims took 46% of the money. Its dollars divided by its claims is not what a home got.
- All damage from the freeze is counted together: burst pipes and their water, fallen limbs, ice and wind. The report does not split them.
- It gives no reason why a claim closed without a payment.
- ZIP codes with fewer than 10 claims are not listed one by one in the report, and so not here.

## Source

Texas Department of Insurance, February 2021 Texas winter weather event, data as of 30 June 2022 (report and appendix C), read on 22 December 2026 from the Internet Archive's copy: [report](https://web.archive.org/web/20230918180552/https://tdi.texas.gov/reports/documents/feb2021-tx-winter-weather-summary-jun2022.pdf), [ZIP code appendix](https://web.archive.org/web/20230918180615/https://tdi.texas.gov/reports/documents/feb2021-tx-winter-weather-appendixcd-jun2022.pdf).

Water damage by county: Texas Department of Insurance, [Texas homeowners losses by county](https://tdi.texas.gov/consumer/homeowners-losses-by-county.html), updated 22 June 2026.

If a row differs from the report, please open an issue.

## Reuse

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, with credit and a link to https://waterdamagerepair.now/insurance/texas-freeze-claims

Published by [WaterDamageRepair.Now](https://waterdamagerepair.now/), which publishes water damage costs by city and connects homeowners with cleanup companies by phone.
