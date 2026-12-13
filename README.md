# Airbnb Market Intelligence Dashboard

**AnalystLab Africa Experience Lab · Week 1 · Track A (Data Analytics)**
Author: Adewoye Oluwadamilare Nicholas

An interactive Power BI dashboard that analyses **279,712 Airbnb listings** and **5,373,143 review records** across 10 cities: Paris, New York, Sydney, Rome, Rio de Janeiro, Istanbul, Mexico City, Bangkok, Cape Town and Hong Kong.

Data preparation was done in **Python (pandas) in Google Colab**. Reporting was built in **Power BI Desktop** with Power Query and DAX. No spreadsheet software was used.

---

## Business problem

Stakeholders need to understand how listings, advertised prices, hosts and review activity differ across cities. Raw counts and raw prices can mislead because of missing values, extreme prices, repeated review identifiers and prices in different local currencies.

**Intended users:** market analysts and property or investment stakeholders.

---

## Dashboard pages

| Page | What it shows |
|---|---|
| 1. Market Overview | Total listings, cities covered, unique hosts, total reviews, listings by city, room type share, property type breakdown |
| 2. Pricing & Property | Median advertised price per city (local currency), price spread (P25, P75, P90), price index by room type, price by guest capacity, invalid and outlier prices |
| 3. Host Performance | Listings per host, superhost share, median acceptance rate, high response share, host size bands, rating by superhost status |
| 4. Reviews & Listing Scores | Review records, reviews per listing, reviews over time, volume by city, median review score by city, review activity versus ratings |

Slicers include city, room type, property type, accommodates and month where the data supports them.

Screenshots are in the `screenshots/` folder, and the full export is in `dashboard/Airbnb_Dashboard.pdf`.

---

## Key findings

1. **Supply is concentrated.** Paris has 64,690 listings (23.1%). Paris, New York and Sydney together hold 48.4%.
2. **Entire places dominate.** They make up 65.1% of listings, and entire apartments alone are 49.7%.
3. **Prices differ widely within and between markets.** Local-currency medians run from 65 (Rome, EUR) to 1,100 (Bangkok, THB). Entire places cost more than private rooms in all ten cities, and the top quarter of prices in each city is mostly whole homes (83.4% against 59.2% of other listings).
4. **Review activity peaked in 2019.** Reviews reached 1,633,546 in 2019 and fell 53.8% in 2020. The median listing has only 3 reviews and 69.2% of listings have at least one.
5. **Hosts are mostly small.** There are 182,024 hosts averaging 1.54 listings each. Superhosts are 18.0% of listings, from 31.9% in Mexico City to 12.1% in Sydney.
6. **Review scores are tightly grouped.** City medians for listings with 20 or more reviews run from 93 (Hong Kong) to 97.

---

## Recommendations

1. **Benchmark prices and hosts within each city.** Compare a listing or host with its own city and room type median. Evaluate by the share of listings priced within the city's 25th to 75th percentile range.
2. **Judge review activity and scores only with enough reviews.** Show ratings from 20 reviews and track review volume monthly. Evaluate by fewer extreme ratings in rankings.
3. **Improve completeness of host and price data.** Response rates are missing for 46.0% of listings, acceptance rates for 40.4%, and 113 listings have a price of 0 or less. Evaluate by reporting coverage in the next extract.

---

## Project structure

```
Airbnb_Market_Intelligence/
├── README.md
├── airbnb.pbix                          Power BI dashboard (4 pages)
├── notebook/
│   └── Airbnb_Week1_DataPrep.ipynb      Data preparation (Python, Google Colab)
├── dashboard/
│   └── Airbnb_Dashboard.pdf             Export of all four pages
├── screenshots/                         Dashboard and validation screenshots
└── docs/
    └── Airbnb_Data_Quality_KPI_Summary_README.pdf
                                         Data-quality assessment, KPI sheet,
                                         validation evidence, executive summary
```

The original files (`Listings.csv`, `Reviews.csv` and the two data dictionaries) are supplied by AnalystLab Africa and are **not included** in this repository.

---

## How to reproduce

1. Create a Google Drive folder named `Airbnb Data` containing the four supplied files.
2. Open `notebook/Airbnb_Week1_DataPrep.ipynb` in Google Colab.
3. Run the first cell to mount Google Drive, then run the remaining cells in order.
   - `Listings.csv` is read with `encoding='latin-1'` because it is not valid UTF-8.
4. The notebook writes two files to `Airbnb Data/output/`:
   - `listings_clean.csv`: listings with added fields (`price_valid`, `price_outlier`, `review_count`, `host_size`).
   - `reviews_monthly_city_room.csv`: review counts by city, room type and month.
5. Open `airbnb.pbix` in Power BI Desktop. If the file path differs on your machine, update it under **Transform data → Data source settings**, then refresh.

Colab sessions can restart and clear variables. If that happens, mount Drive again and reload `listings_clean.csv` before running later cells.

---

## Methodology

- **Keys and relationships.** `listing_id` is unique (279,712 values, 0 duplicates). All reviews match a listing. 193,556 listings have reviews and 86,156 have none.
- **Duplicate review IDs.** 160 `review_id` values repeat, covering 320 rows. Each sits on two different listings with the same date and reviewer. The rows were kept, and `(listing_id, review_id)` is treated as the unique key. The effect is 0.003% of review records.
- **Missing values.** `district` is 86.8% missing and is not used (neighbourhood is used instead). Missing review scores and host rates are left blank, not set to zero.
- **Invalid and extreme prices.** 113 listings have a price of 0 or less. They are flagged with `price_valid` and excluded from price analysis only. Prices above each city's 99th percentile are flagged with `price_outlier`. Medians are used instead of means.
- **Currency.** The data has no currency field. Currencies are assumed from the city (USD, EUR, AUD, THB, ZAR, HKD, TRY, MXN, BRL). Prices are compared **within a city only**. Across cities, a currency-free price index (city and room type median divided by the city's overall median, times 100) is used.
- **Reviews.** The 5.37M review rows were aggregated to city, room type and month. The monthly counts sum to 5,373,143.
- **Review scores.** Compared only for listings with 20 or more reviews, so listings with very few reviews do not look perfect.

---

## Validation

| Check | Source (Python) | Dashboard |
|---|---|---|
| Total listings | 279,712 | 279,712 |
| Total review records | 5,373,143 | 5,373,143 |
| Unique hosts | 182,024 | 182,024 |
| Paris listings | 64,690 | 64,690 |
| Paris median price | 80 | 80 EUR |
| Paris invalid prices and outliers | 62 and 608 | 62 and 608 |
| Paris average price excluding outliers | 101.37 | 101.37 |
| Superhost share | 18.0% | 18.0% |
| Acceptance rate reporting coverage | 59.6% | 59.6% |
| Reviews per listing / share with reviews | 19.2 / 69.2% | 19.2 / 69.2% |

Slicer behaviour was checked on each page. Property type, accommodates and host filters do not change the review-over-time charts, because the review summary holds only city, room type and month.

---

## Key DAX measures

```
Total Listings = DISTINCTCOUNT(listings_clean[listing_id])
Total Reviews = SUM(reviews_monthly_city_room[review_count])
Median Price = CALCULATE(MEDIAN(listings_clean[price]), listings_clean[price_valid] = TRUE())
Superhost % = DIVIDE([Superhost Listings], CALCULATE([Total Listings], listings_clean[host_is_superhost] IN {"t","f"}))
Acceptance Rate Coverage % = DIVIDE(COUNT(listings_clean[host_acceptance_rate]), COUNTROWS(listings_clean))
Median Rating (20+ reviews) = CALCULATE(MEDIAN(listings_clean[review_scores_rating]), listings_clean[review_count] >= 20)
```

The full KPI definitions are in `docs/`.

---

## Limitations

- Prices are advertised prices, **not** revenue, bookings or occupancy.
- Review counts show review activity, **not** guest satisfaction. The reviews file has no review text, so no sentiment analysis was done.
- Review data ends on 1 March 2021, so 2021 is a partial year. The fall in 2020 coincides with a period of travel disruption, but this data cannot show the cause.
- Currency per city is an assumption, so no cross-city price ranking is made.
- Host response and acceptance rates are reported for 54.0% and 59.6% of listings, so results describe only those listings.
- Host indicators are host-level values repeated on each listing.
- Findings show associations, not causes.

---

## Privacy

Listing names, host locations, amenities and reviewer identifiers were removed from the working files used for the dashboard.

---

## Tools and attribution

- Python (pandas), Google Colab, Power BI Desktop (Power Query, DAX)
- Dataset: Airbnb Listings and Reviews Dataset supplied by AnalystLab Africa
- Claude (Anthropic) was used for guidance on approach, code and documentation. All results were produced and checked by running the code on the supplied data.
- An early attempt to load the data into MySQL stopped at 186 rows because of the file encoding, so the work moved to Python.

---

## Links

- Recorded presentation: _add link_
- LinkedIn post: _add link_
- X post: _add link_

#AnalystLabAfrica
