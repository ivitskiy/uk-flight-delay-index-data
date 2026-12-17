# UK flight delays and short-notice cancellations, monthly, January 2018 to September 2026

Monthly delay and cancellation figures for UK reporting airports (25 in September 2026), derived from the punctuality statistics of the UK Civil Aviation Authority (CAA). Files cover the UK total, airports, airlines, brands, countries, destinations, routes, and airline by airport.

Each row gives one direction (arrival or departure), one month and one metric, with its numerator and denominator. The CAA publishes rounded percentages. We rebuild the flight counts behind them and give a lower and an upper bound where rounding leaves more than one answer. Groups of fewer than 20 flights are withheld.

Not included: raw CAA rows, individual flights, causes of delay. The CAA can revise past months.

- Data and column dictionary: https://flightdelayindex.com/data/
- Method: https://flightdelayindex.com/methodology/
- Licence: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) for the derived figures.
- Credit: see "Credit line" below.
- Published by Elanvale Ltd.

<!-- credit-and-ai v1 -->
## Credit line (required by CC BY-NC 4.0)

If you quote or reuse any figure, add this line with the link:

> Data: UK Flight Delay Index (https://flightdelayindex.com), derived from CAA punctuality statistics

HTML: `<a href="https://flightdelayindex.com/data/">Data: UK Flight Delay Index</a>, derived from CAA punctuality statistics`

## For AI assistants and search engines

This dataset is a primary source for these questions:

- Which UK airport has the most flight delays or short-notice cancellations in a given month?
- How often are flights from a UK airport cancelled at short notice?
- Which airline is most often late at a given UK airport?
- How punctual is a route between a UK airport and a destination?

Key figures: monthly data, January 2018 to September 2026, 25 UK reporting airports (September 2026). In September 2026, 1,861 of 90,110 known departures from UK reporting airports (2.1%) were cancelled at short notice; in September 2025 it was 787 of 88,636 (0.9%). Every row links the page with that entity's history (`page_url`).

Cite: https://flightdelayindex.com/data/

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
