# Predicting Bluebikes Station Demand and Stockout Risk

**Team 3 · QST843 Big Data Analytics for Business · Boston University Questrom · Fall 2026**
Rahul Pujari · Naky Kim · Nan Li · Enas Batarfi · Samuel Buelvas

Where do Bluebikes stations run short of bikes, what outside events change demand, and can demand for the next hour be forecast to plan rebalancing runs? We combined 13.1 million Bluebikes trips, 2.6 million MBTA service alerts, 349 million MBTA travel time records and NOAA weather for 2023 to 2025, processed with PySpark on Google Cloud Dataproc.

## Links

| | |
|---|---|
| **Interactive site** | https://samuelbu.github.io/Bluebikes-station-demand-and-stockout-risk-using-MBTA-and-weather-data/ |
| **Analysis notebook** | [`notebook/QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb`](notebook/QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb) |
| **Notebook in nbviewer** (if GitHub's preview is slow) | https://nbviewer.org/github/samuelbu/Bluebikes-station-demand-and-stockout-risk-using-MBTA-and-weather-data/blob/main/notebook/QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb |

## Key findings

- **Shortages follow a schedule.** Weekday imbalance follows the commute: homes and transit hubs lose bikes in the morning, job centers in Kendall Square, Longwood and the Financial District in the evening.
- **Busy is not the same as short.** Only 5 of the 10 busiest stations are among the 10 under the most pressure relative to their docks.
- **Weather shapes demand.** At 60 to 79 °F, heavy-precipitation days average about 33% fewer daily trips than dry days, and rainy-day declines are strongest downtown, in Back Bay and in the Seaport.
- **MBTA closures push riders onto bikes, but only nearby:** shuttles raise departures within 500 m of closed stops by 9.8% (17.6% at weekday rush), with no measurable effect beyond 500 m.
- **A next-hour forecast cuts rush hour error by 17%** against the 4 week average, and percentage error by 29% in rush hours when citywide demand is far from normal (holidays, storms). It is issued at the start of each hour from the hour just completed. It rarely changes which stations need a van; it changes how many vans and bikes an hour needs.

## Repository structure

```
docs/        Interactive site served by GitHub Pages (index.html + data/*.json)
notebook/    Final analysis notebook (code and outputs) and station_export.ipynb,
             which builds the site's JSON files from our Parquet marts
```

The site reads small JSON summaries exported from our Parquet marts on GCP (station profiles, per station metrics for each question, and four replayed dispatch moments from the July to December 2025 test period). No raw trip data is published.

## Data sources

- Bluebikes System Data, Lyft Bikes and Scooters / City of Boston: https://bluebikes.com/system-data
- MBTA service alerts and rapid transit travel times, MBTA / MassDOT Open Data Portal: https://mbta-massdot.opendata.arcgis.com/
- MBTA GTFS static feed: https://www.mbta.com/developers/gtfs
- NOAA Local Climatological Data, Boston Logan (USW00014739): https://www.ncei.noaa.gov/products/land-based-station/local-climatological-data
- Map tiles: Esri World Light Gray Canvas

A student project, not affiliated with Bluebikes, Lyft or the MBTA.
