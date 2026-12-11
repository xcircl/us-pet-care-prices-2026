# U.S. Pet Care Prices by Metro (2026 Q4)

A metro-level summary of published pet care prices in 15 large U.S. metro areas, compiled from prices listed on local businesses' own websites.

- **15 U.S. metros:** Atlanta, GA, Austin, TX, Charlotte, NC, Chicago, IL, Dallas-Fort Worth, TX, Denver, CO, Houston, TX, Las Vegas, NV, Los Angeles, CA, Miami, FL, New York, NY, Phoenix, AZ, San Antonio, TX, Seattle, WA, Tampa, FL
- **1,816 unique local businesses** across the 15 metros (deduplicated within each metro across services; see the metro table below)
- **54 metro-service rows:** dog boarding, dog daycare, and dog grooming for all 15 metros, plus cat boarding for 9 metros
- **Data date:** 2026-11-06 (the `verified_date` on every row)

Each row is one metro-service combination. Prices are summary statistics (P25, median, and P75) for that cell, not listings for individual businesses.

## Field dictionary

The CSV has 10 columns:

| Column | Meaning |
|---|---|
| `metro_area` | Metro display name, in the form "City, ST" (for example, "Houston, TX"). |
| `metro_slug` | URL-safe metro identifier used in PetSoMo price page paths, such as `houston-tx`. |
| `service` | Service display name: Dog boarding, Dog daycare, Dog grooming, or Cat boarding. |
| `service_slug` | URL-safe service identifier: `dog-boarding`, `dog-daycare`, `dog-grooming`, or `cat-boarding`. |
| `unit` | Billing unit for the price in the row: `per_night` for boarding, `full_day` for daycare, and `per_visit` for grooming. |
| `sample_size_businesses` | Number of businesses in that metro-service cell with a qualifying published price included in the summary. This is a per-cell count; a business offering more than one service can contribute to more than one cell. |
| `p25_usd` | 25th percentile of published prices in the cell, in U.S. dollars. |
| `median_usd` | Median (50th percentile) of published prices in the cell, in U.S. dollars. |
| `p75_usd` | 75th percentile of published prices in the cell, in U.S. dollars. The P25-to-P75 span covers the middle 50 percent of published prices in the cell. |
| `verified_date` | Date the published prices were checked, in YYYY-MM-DD form. Every row in this file is 2026-11-06. |

## Unique local businesses by metro

Counts below are deduplicated within each metro across the services with published prices. They are not the sum of the per-service `sample_size_businesses` values in the CSV, because one business can list prices for more than one service.

| Metro area | Metro slug | Unique local businesses |
|---|---|---:|
| Atlanta, GA | `atlanta-ga` | 94 |
| Austin, TX | `austin-tx` | 109 |
| Charlotte, NC | `charlotte-nc` | 50 |
| Chicago, IL | `chicago-il` | 107 |
| Dallas-Fort Worth, TX | `dallas-fort-worth-tx` | 198 |
| Denver, CO | `denver-co` | 123 |
| Houston, TX | `houston-tx` | 157 |
| Las Vegas, NV | `las-vegas-nv` | 59 |
| Los Angeles, CA | `los-angeles-ca` | 172 |
| Miami, FL | `miami-fl` | 79 |
| New York, NY | `new-york-ny` | 244 |
| Phoenix, AZ | `phoenix-az` | 127 |
| San Antonio, TX | `san-antonio-tx` | 55 |
| Seattle, WA | `seattle-wa` | 152 |
| Tampa, FL | `tampa-fl` | 90 |
| **Total (15 metros)** |  | **1,816** |

## Core statistics

### Dog boarding: lowest and highest metro medians

Lowest dog boarding medians (per night). Two metros tie at the lowest median, and four metros tie at the next-lowest median:

| Rank (competition ranking) | Metro area | Median per night | P25–P75 | Businesses in sample |
|---|---|---:|---|---:|
| 1 (tied) | Houston, TX | $45.00 | $37.50–$55.00 | 91 |
| 1 (tied) | Tampa, FL | $45.00 | $38.00–$56.50 | 55 |
| 3 (tied) | Atlanta, GA | $50.00 | $45.00–$58.75 | 47 |
| 3 (tied) | Dallas-Fort Worth, TX | $50.00 | $44.25–$60.00 | 111 |
| 3 (tied) | Miami, FL | $50.00 | $41.00–$63.50 | 43 |
| 3 (tied) | San Antonio, TX | $50.00 | $41.50–$57.50 | 31 |

Highest dog boarding medians (per night):

| Rank from highest | Metro area | Median per night | P25–P75 | Businesses in sample |
|---|---|---:|---|---:|
| 1 | New York, NY | $80.00 | $68.50–$95.00 | 118 |
| 2 | Los Angeles, CA | $72.00 | $61.00–$80.00 | 85 |
| 3 | Seattle, WA | $70.00 | $55.00–$79.50 | 78 |

The two lowest metros (Houston, TX and Tampa, FL, at $45.00 per night) sit $35.00 per night below the highest metro (New York, NY, at $80.00 per night).

### Cross-metro range of city medians, by service

Each range is the span from the lowest city median to the highest city median for that service. It is a range of medians, not a range of individual business prices.

| Service | Unit | Metros with data | Lowest city median | Highest city median | Metro(s) at the lowest median | Metro(s) at the highest median |
|---|---|---:|---:|---:|---|---|
| Dog boarding | per night | 15 | $45.00 | $80.00 | Houston, TX, Tampa, FL | New York, NY |
| Dog daycare | per full day | 15 | $31.98 | $50.00 | San Antonio, TX | New York, NY, Seattle, WA |
| Dog grooming | per visit | 15 | $65.00 | $94.50 | Las Vegas, NV, San Antonio, TX, Tampa, FL | Seattle, WA |
| Cat boarding | per night | 9 | $30.00 | $40.00 | Dallas-Fort Worth, TX, Houston, TX, Tampa, FL | Los Angeles, CA, New York, NY |

## How the prices were collected

- Prices come from local businesses' own websites, checked on 2026-11-06.
- For each metro-service cell, the file records the lowest regular single-pet base price published by each business that listed a qualifying price: a regular nightly rate for one dog or one cat, a regular single full-day rate for one dog, or a starting full-groom price (bath plus haircut) for one dog.
- Only those published base prices enter the cell summary. P25, the median, and P75 are computed from the published prices in the cell.

## Limitations

- **Published base prices only.** The figures reflect the lowest regular single-pet base price a business publishes on its own website. They do not include holiday premiums, custom quotes, suite upgrades, add-on services, taxes, or fees charged at booking.
- **Snapshot, not a price history.** Prices were checked on 2026-11-06 and can change after that date.
- **Sample, not a census.** Each cell covers businesses with a qualifying published price found online. The sample size varies by metro and service, so cells with larger samples describe the published-price distribution with more businesses behind them.
- **Cat boarding coverage is narrower.** Cat boarding rows exist for 9 of the 15 metros.
- **Grooming is a starting price.** Published grooming figures are starting prices for a full groom for one dog; the final price a business charges can differ by animal and request. The CSV carries no breed, size, or coat fields, so no such breakdown can be derived from this file.
- **Medians of published prices.** A metro median describes the middle of the published prices in that cell's sample. Individual businesses can sit well below or above the median, as the P25–P75 span shows.

## License and citation

Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

Suggested citation:

```
PetSoMo. (2026). U.S. Pet Care Prices by Metro — 2026 Q4 (data checked November 6, 2026). Dataset.
Report: https://petsomo.com/prices/2026-us-pet-care-price-report/
All metro price pages: https://petsomo.com/prices/
CSV: https://petsomo.com/data/pet-care-prices-2026q4.csv
```
