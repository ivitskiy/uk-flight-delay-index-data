# UK flight delays and short-notice cancellations, monthly, January 2018 to September 2026

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=uk-airport-delays)

Monthly delay and cancellation figures for UK reporting airports (25 in September 2026), derived from the punctuality statistics of the UK Civil Aviation Authority (CAA). Files cover the UK total, airports, airlines, brands, countries, destinations, routes, and airline by airport.

Each row gives one direction (arrival or departure), one month and one metric, with its numerator and denominator. The CAA publishes rounded percentages. We rebuild the flight counts behind them and give a lower and an upper bound where rounding leaves more than one answer. Groups of fewer than 20 flights are withheld.

Not included: raw CAA rows, individual flights, causes of delay. The CAA can revise past months.

- Data and column dictionary: https://flightdelayindex.com/data/
- Method: https://flightdelayindex.com/methodology/
- Licence: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) for the derived figures.
- Credit: UK Flight Delay Index, derived from CAA punctuality statistics.
- Published by Elanvale Ltd.

## Files

| File | One entity is | Rows |
|---|---|---|
| `data/national.csv.gz` | the UK reporting network | 2,310 |
| `data/airports.csv.gz` | a UK reporting airport | 57,123 |
| `data/airlines.csv.gz` | an operating airline, as the CAA names it | 228,206 |
| `data/brands.csv.gz` | a passenger-facing airline brand | 208,043 |
| `data/countries.csv.gz` | a country of the other end of the flight | 191,290 |
| `data/destinations.csv.gz` | an airport or city at the other end | 659,131 |
| `data/routes.csv.gz` | a UK airport and the other end | 1,301,088 |
| `data/airline-airports.csv.gz` | a brand at one UK airport | 559,251 |

`checksums.txt` holds the SHA-256 of each file.

## How to read a row

- `metric = disruption`: flights more than 15 minutes late or cancelled at short notice.
- `metric = short_notice_cancellation`: flights cancelled at short notice.
- Other metrics are the CAA delay bands.
- `direction`: `A` is arrivals at the UK airport, `D` is departures from it. Do not add the two.
- `count_low`, `count_high`, `denominator`: flights. `rate_low` and `rate_high` are the counts divided by the denominator.
- `period_start` and `period_end`: the month, `YYYYMM`.
- `page_url`: the page with the history of that entity.

Example: in September 2026, 1,861 of 90,110 known departures from UK reporting airports (2.1%) were cancelled at short notice. In September 2025 it was 787 of 88,636 (0.9%).

The monthly files on the website carry three more machine columns: `claim_id`, `version` and `source_url`.

Source: [CAA UK flight punctuality statistics](https://www.caa.co.uk/data-and-analysis/uk-aviation-market/flight-punctuality/uk-flight-punctuality-statistics/). UK Flight Delay Index is independent and not affiliated with the CAA.
