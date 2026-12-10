# Predicting Bluebikes Station Demand and Stockout Risk

**Team 3 | QST843 Big Data Analytics for Business | Boston University Questrom School of Business | Fall 2026**

An analysis of where and when Bluebikes stations experience bike depletion pressure, how weather and MBTA disruptions relate to demand, and whether next-hour forecasts can improve rebalancing decisions across Greater Boston.

## Team and contributions

| Team member | Technical and analytical contributions |
| --- | --- |
| **Rahul Pujari** | Bluebikes data ingestion and profiling, Bluebikes and weather data cleaning, wet-weather demand analysis and MBTA rail slowdown analysis. |
| **Naky Kim** | MBTA data ingestion and profiling, data dictionaries, service alert analysis, weather sensitivity analysis, final notebook integration and execution. |
| **Nan Li** | MBTA service alert cleaning and validation, hourly demand analysis, station net outflow analysis, morning and evening imbalance analysis, and notebook integration. |
| **Enas Batarfi** | NOAA weather data ingestion and profiling, MBTA disruption analysis, capacity-adjusted rebalancing pressure analysis, historical demand predictability analysis and notebook organization. |
| **Samuel Buelvas** | Cloud and Spark infrastructure, MBTA travel-time data cleaning, spatial disruption analysis, predictive modeling and evaluation, restocking analysis, notebook consolidation and interactive website development. |

The final notebook combines the team's data preparation, exploratory analysis, modeling and interpretation into a single report.

## Project deliverables

- [Interactive project website](https://samuelbu.github.io/Bluebikes-station-demand-and-stockout-risk-using-MBTA-and-weather-data/)
- [Final analysis notebook](notebook/QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb) ([nbviewer version](https://nbviewer.org/github/samuelbu/Bluebikes-station-demand-and-stockout-risk-using-MBTA-and-weather-data/blob/main/notebook/QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb))
- [Final presentation](presentation/QST843-Bluebikes-Team-Presentation.pdf)
- [Notebook figures](figures/)

## Table of contents

- [Project overview](#1-project-overview)
- [Data sources and scale](#2-data-sources-and-scale)
- [Data engineering](#3-data-engineering)
- [Exploratory data analysis](#4-exploratory-data-analysis)
- [Next-hour demand forecasting](#5-next-hour-demand-forecasting)
- [Business recommendations](#6-business-recommendations)
- [Interactive website](#7-interactive-website)
- [Limitations and future work](#8-limitations-and-future-work)
- [Repository structure and reproducibility](#9-repository-structure-and-reproducibility)
- [References and AI disclosure](#10-references-and-ai-disclosure)

## 1. Project overview

Bluebikes operates a shared bicycle network with a finite number of bikes and docks. When a station runs out of bikes or available docks, riders cannot complete their intended trips. These missed trips are not recorded in historical trip data, making it difficult to estimate unmet demand directly.

Rebalancing moves bikes from stations with a surplus to stations experiencing depletion. Our project examines how historical patterns and external conditions can support those decisions before the next rush hour.

### Research questions

1. When does demand peak, and which stations experience repeated net outflow?
2. Does high demand necessarily indicate high rebalancing pressure once dock capacity is considered?
3. How do temperature and precipitation relate to Bluebikes demand across the network?
4. Are MBTA closures, delays and travel-time slowdowns associated with changes in nearby bike departures?
5. How predictable is demand across stations and rider types?
6. Can next-hour forecasts improve demand estimates and identify restocking priorities compared with historical averages?

### Main results

| Finding | Result |
| --- | --- |
| Recurring weekday depletion | Top morning drains lose bikes on 92–99% of weekday mornings; top evening drains on 95–99% of weekday evenings in the pooled study period. |
| Demand vs. pressure | Only 5 of the 10 busiest stations are also among the 10 with the highest capacity-adjusted pressure. |
| Weather | At 60–79°F, heavy-precipitation days average approximately 33% fewer trips than dry days. |
| Transit closures | Shuttle periods are associated with 9.8% higher departures within 500 m of affected stops, rising to 17.6% during weekday rush hours. |
| Forecast accuracy | Gradient boosted trees reduce rush-hour departure MAE by 17% against a four-week historical average. |
| Unusual demand | Rush-hour WAPE falls from 72% to 51% when previous-hour citywide demand is outside 85–115% of normal. |

**Scope:** We predict completed-trip demand and measure stockout pressure using net outflow. We do not observe actual stockouts or estimate stockout probabilities.

## 2. Data sources and scale

The source datasets cover January 2023 through December 2025. Most station-level comparisons begin in April 2023 because the earlier Bluebikes files use a different station-ID scheme. All analysis times are Boston local time.

| Dataset | Source | Clean records | Purpose |
| --- | --- | ---: | --- |
| Bluebikes trip history | [Bluebikes System Data](https://bluebikes.com/system-data) | 13,058,452 | Departures, arrivals, rider type and station-level demand |
| MBTA service alerts | [MBTA / MassDOT Open Data](https://mbta-massdot.opendata.arcgis.com/) | 2,551,280 | Shuttles, suspensions, delays and affected stops |
| MBTA rapid transit travel times | [MBTA / MassDOT Open Data](https://mbta-massdot.opendata.arcgis.com/) | 348,896,384 | Rail slowdown detection |
| Boston Logan weather | [NOAA Local Climatological Data](https://www.ncei.noaa.gov/products/land-based-station/local-climatological-data) | 1,096 daily records | Temperature, precipitation and hourly weather features |
| Bluebikes station list | [Bluebikes System Data](https://bluebikes.com/system-data) | Reference dataset | Dock capacity and station coordinates |
| MBTA GTFS stops and historical stop references | [MBTA GTFS](https://www.mbta.com/developers/gtfs) | Reference datasets | Spatial matching and transit catchments |

The travel-time dataset alone occupies 43.67 GB in CSV format and was reduced to approximately 3.1 GB of Parquet. The source datasets exceed the course's five-gigabyte requirement.

## 3. Data engineering

### Technology stack

| Technology | Role |
| --- | --- |
| Google Cloud Storage | Raw data, cleaned Parquet files, reference datasets and intermediate marts |
| Google Cloud Dataproc | Distributed processing environment |
| Apache Spark / PySpark 3.5.3 | Cleaning, aggregation, joins, window functions and feature engineering |
| Spark MLlib | Linear regression and gradient boosted tree regression |
| Python / Jupyter Notebook | Analysis, visualization and documentation |
| GitHub Pages | Interactive presentation of exported analysis results |

### Processing workflow

```mermaid
flowchart TD
    A[Bluebikes trips] --> E[Raw data in Google Cloud Storage]
    B[MBTA alerts and travel times] --> E
    C[NOAA weather] --> E
    D[Station and transit references] --> F
    E --> F[PySpark cleaning and schema alignment]
    F --> G[Clean Parquet datasets]
    G --> H[Temporal and spatial integration]
    H --> I[Station-hour and disruption marts]
    I --> J[Exploratory analysis]
    I --> K[Next-hour feature engineering and MLlib]
    J --> L[Notebook figures and findings]
    K --> L
    I --> M[Exported JSON summaries]
    M --> N[Interactive website]
```

### Data quality and integration

- Aligned two Bluebikes trip schemas and two MBTA travel-time layouts.
- Removed invalid trip durations and duplicate ride IDs while retaining and flagging trips longer than 24 hours.
- Standardized missing alert values, validated alert start and end times, and handled MBTA service-day rollover.
- Verified that MBTA timestamps with a `Z` suffix represent Boston wall-clock time in these source files; stored them as `TIMESTAMP_NTZ` and set the Spark session time zone to `America/New_York` for trip data.
- Preserved trace precipitation and verified weather measurement units against source observations.
- Joined datasets using dates, hours and geographic proximity because they do not share a common identifier.
- Used haversine distance to connect Bluebikes stations to affected MBTA stops.

Rejection rates were below 0.02% across the cleaned datasets. Detailed dictionaries, cleaning code and quality checks are retained in the notebook appendices.

### Analysis marts

| Mart | Description |
| --- | --- |
| `station_hour` | 5,516,215 active station-hour records across 616 stations |
| `station_hour_model` / `station_hour_model_1h` | Approximately 7.96 million rows each, including zero-activity hours for 339 eligible stations |
| `weather_hourly_lag1` | 26,301 hourly weather records with lagged observations |
| `disruption_distance` | Disruption comparisons by distance band and time of day |

Intermediate results were saved to Parquet to reduce repeated processing and avoid executor memory failures. Partition filtering reduced the amount of travel-time data read for each analysis.

## 4. Exploratory data analysis

The analysis follows four operational questions: when depletion pressure builds, which stations deserve priority, and how weather and transit disruptions change expected demand. These findings motivate the next-hour forecasting model in Section 5.

### 4.1 Where and when does depletion pressure build?

We use **net outflow = departures − arrivals** as an indicator of depletion pressure. Positive values indicate that riders remove more bikes than they return, while negative values indicate that a station gains bikes through rider activity.

![Weekday net outflow heatmap](figures/02-weekday-net-outflow-heatmap.png)

Residential and transit stations tend to lose bikes at 7–9 AM, while employment centers in Kendall Square, Longwood Medical and the Financial District lose bikes at 4–6 PM. Ames St at Main St loses an average of approximately 31 bikes at 5 PM. The strongest drains repeat on most weekdays, although annual rates and available history vary.

**Business implication:** Plan recurring rebalancing around the morning and evening commute, with station-specific timing. Knowing when bikes leave is the first step; deciding which stations need attention also requires knowing their capacity.

### 4.2 Which stations should be prioritized?

We compared average hourly departures with positive net outflow relative to dock capacity using 2025 trip data and the station reference list. Median thresholds separate stations into four relative priority groups.

![Station demand versus rebalancing pressure](figures/04-station-demand-vs-rebalancing-pressure.png)

| Result | Finding |
| --- | --- |
| High demand / high pressure | 261 stations |
| Low demand / low pressure | 261 stations |
| Low demand / high pressure | 25 potentially overlooked stations |
| High demand / low pressure | 25 stations |

Only five stations overlap between the top-ten demand and pressure rankings. Longwood Ave at Binney St ranks 35th in demand but second in pressure. Somerville Hospital is another example of a station that ranks higher in pressure than demand.

**Business implication:** Rebalancing priorities should account for dock capacity and net outflow, rather than relying on popularity alone. The median thresholds are relative analytical categories, not confirmed stockout thresholds.

### 4.3 How does weather change demand?

We compared daily departures across temperature bands and precipitation categories.

![Temperature and precipitation](figures/05-temperature-and-precipitation.png)

At 60–79°F, average daily departures fall from approximately 17,700 on dry days to 11,900 on heavy-precipitation days, a decrease of about 33%. Demand generally increases with temperature before leveling off at higher temperatures. Extreme-temperature precipitation groups contain few observations and should be interpreted cautiously.

**Business implication:** Adjust expected demand using weather conditions rather than assuming the same demand on every day.

### 4.4 How do MBTA disruptions change nearby demand?

![Demand by distance to disrupted stops](figures/08-demand-by-distance-to-disrupted-stop.png)

We compared stations near affected stops with matched baselines and far-station controls at least 3 km away, using the first seven days of each disruption.

| Disruption condition | Change within 500 m | 95% interval |
| --- | ---: | --- |
| Shuttle, all hours | +9.8% | +6.4% to +13.4% |
| Suspension, all hours | +8.2% | +4.5% to +12.4% |
| Shuttle, weekday rush | +17.6% | +11.8% to +23.6% |
| Shuttle, off peak | +6.7% | +2.9% to +10.3% |

There is no clear overall effect beyond 500 m or for delay alerts. The estimates describe associations, not causal evidence of riders changing transportation modes.

Unlike closures, rail travel-time slowdowns did not show a clear increase in bike demand as severity rose. This distinction matters: not every transit disruption warrants a change in bike supply.

**Business implication:** Planned rail closures can trigger targeted monitoring, additional bike supply and free-dock checks within 500 m of affected stops, particularly during weekday rush hours.

Historical demand patterns provide a useful starting point, but changing conditions make a fixed schedule insufficient for every hour. The next section evaluates whether recent activity and external signals improve forecasts.

## 5. Next-hour demand forecasting

### 5.1 Modeling approach

The objective is to forecast departures and arrivals for the next hourly interval at each station. Their difference provides the predicted net outflow used for restocking priorities.

The modeling dataset contains 7,957,008 station-hours for 339 stations active on at least 900 days, representing 86.4% of departures. Zero-activity hours are explicitly included.

Features include historical station and calendar patterns, recent demand from the previous one to three hours, station demand relative to normal, previous-hour citywide demand, lagged hourly weather and nearby MBTA closure indicators. For a forecast issued at the start of hour `h`, observed features use the completed hour `h−1` or earlier.

### 5.2 Training and evaluation

| Split | Period | Approximate rows |
| --- | --- | ---: |
| Training | Apr 29, 2023 – Dec 31, 2024 | 4.99M |
| Validation | Jan – Jun 2025 | 1.47M |
| Test | Jul – Dec 2025 | 1.50M |

We use chronological splits rather than random sampling. Station-level historical averages used as model features are calculated from training data only. Spark MLlib linear regression and gradient boosted trees (GBT) are each trained separately for departures and arrivals.

### 5.3 Forecast performance

Mean absolute error (MAE) is measured in departures per station-hour on the held-out test period.

| Predictor | All hours MAE | Weekday rush MAE |
| --- | ---: | ---: |
| Same as last hour | 1.17 | 1.93 |
| Four-week historical average | 1.00 | 1.59 |
| Linear regression | 0.86 | 1.33 |
| **Gradient boosted trees** | **0.85** | **1.32** |

GBT reduces rush-hour departure MAE by approximately 17% compared with the four-week average. Arrival MAE also improves, from 1.54 to 1.29.

The largest relative improvement occurs when the previous completed hour's citywide demand is outside 85–115% of its normal level. This applies to 355 of the 792 test rush hours.

| Rush-hour condition | Baseline WAPE | Model WAPE |
| --- | ---: | ---: |
| Normal previous-hour demand | 48% | 45% |
| Unusual previous-hour demand | 72% | 51% |

The unusual-hour reduction is approximately 29% relative to the baseline. Holidays and storms are possible explanations for unusual demand, not separately evaluated event groups.

![Station-level model performance](figures/14-model-station-level-performance.png)

The model improves forecast error at 327 of 339 stations. Improvements are typically 10–30% at stations with meaningful demand, though the busiest stations can still be under-forecast during peaks.

### 5.4 From forecasts to restocking decisions

To evaluate operational usefulness, we rank stations by predicted net outflow and compare the top 20 picks with the observed station imbalances across 792 test weekday rush hours.

| Restocking metric | Four-week average | Linear regression |
| --- | ---: | ---: |
| Top-20 hit rate, ties accepted | 46.5% | 49.3% |
| Share of top-20 observed imbalance covered | 67% | 70% |
| Strict station hit rate | 40.4% | 43.1% |
| Strict hit rate with 400 m allowance | 55.3% | 55.3% |

The model improves demand estimates more substantially than station selection. GBT performs best for estimating trip volume, while linear regression ranks restocking priorities slightly better. Historical patterns already identify many recurring commuter drains.

## 6. Business recommendations

| Recommendation | Operational use |
| --- | --- |
| Establish recurring weekday rebalancing plans | Restock residential and transit stations before 7 AM and employment centers before 4 PM. Check stations that drain or fill during both rush periods. |
| Prioritize pressure rather than popularity alone | Combine positive net outflow, dock capacity and current inventory to avoid overlooking smaller stations. |
| Incorporate weather | Adjust expected demand during heavy precipitation and account for differences across station locations. |
| Monitor planned MBTA closures | Focus additional attention within 500 m of affected stops, especially during weekday rush hours. |
| Use next-hour demand forecasts | Estimate the volume of bikes to move, especially when recent citywide activity differs from the usual pattern. |
| Combine forecasts with operational constraints | Use live bike and dock availability, truck capacity, travel time and local crew knowledge before dispatching vehicles. |

These recommendations could complement Bluebikes' existing live station data and Bike Angels incentives. The study does not evaluate an actual truck-routing or dispatch system.

## 7. Interactive website

The [interactive project website](https://samuelbu.github.io/Bluebikes-station-demand-and-stockout-risk-using-MBTA-and-weather-data/) provides a station-level view of the analysis and illustrates how the findings can inform rebalancing decisions.

The website uses small JSON summaries exported from the team's Parquet marts, including station profiles, station-level analysis metrics and four replayed dispatch moments from the July–December 2025 test period. The website is a historical analysis and demonstration, not a live production forecasting service. No raw trip data is published through the site.

## 8. Limitations and future work

### Limitations

- **Unobserved unmet demand:** Completed trips do not reveal riders who could not find a bike or dock.
- **No historical inventory or truck movement data:** Net outflow measures rider-driven depletion pressure rather than actual stockouts.
- **Historical capacity approximation:** A 2026 station reference list is used for historical capacity and location comparisons.
- **Observational analysis:** Weather and transit estimates may reflect confounding factors, despite matched comparisons.
- **Forecast coverage:** The model focuses on 339 consistently active stations and can underpredict peaks at high-volume stations.
- **Operational evaluation:** Restocking rankings do not account for truck capacity, travel time, loading time or routing constraints.

### Future work

1. Add historical and live GBFS station status data to estimate actual stockout probabilities.
2. Incorporate advance MBTA closure announcements and hourly weather forecasts as planned model inputs.
3. Improve prediction of unusually high demand at busy stations.
4. Evaluate rebalancing strategies with realistic vehicle capacity, routing and inventory constraints.
5. Measure operational outcomes such as avoided empty or full station periods and potential recovered trips.

## 9. Repository structure and reproducibility

```text
.
├── README.md
├── QST3-Analysis-Template.ipynb
├── notebook/
│   ├── QST3-Predicting-Bluebikes-Station-Demand-And-Stockout-Risk.ipynb
│   └── station_export.ipynb
├── presentation/
│   └── QST843-Bluebikes-Team-Presentation.pdf
├── figures/
│   └── 01–15: original notebook figures (PNG)
└── docs/
    ├── index.html
    └── data/                 # Exported website summaries
```

The final analysis notebook contains executed code, output tables, visualizations, methodology, interpretations, data dictionaries and cleaning appendices. It can be read without a Spark cluster using GitHub or nbviewer.

To rerun the analysis:

1. Set up a Google Cloud project, Cloud Storage bucket and Dataproc cluster with PySpark 3.5.3 or a compatible environment.
2. Obtain the source data from the publishers in Section 2 and prepare the required reference datasets.
3. Reproduce the cleaning and intermediate data preparation using the notebook's documented paths and appendices. Replace `gs://ingestion-team3` with your accessible bucket as needed.
4. Execute the main analysis and modeling sections in order, retaining the required intermediate Parquet marts.
5. Use `notebook/station_export.ipynb` to rebuild website summaries where the required marts are available.

The notebook uses prepared team-bucket files; access to that bucket is not guaranteed. Some appendix cleaning code is retained for reference rather than as an exact reconstruction of every stored input, and some intermediate analyses rely on saved Dataproc job outputs. A full independent rerun therefore requires recreating or obtaining those dependencies.

## 10. References and AI disclosure

- [Bluebikes System Data](https://bluebikes.com/system-data)
- [MBTA / MassDOT Open Data Portal](https://mbta-massdot.opendata.arcgis.com/)
- [MBTA GTFS](https://www.mbta.com/developers/gtfs)
- [NOAA Local Climatological Data](https://www.ncei.noaa.gov/products/land-based-station/local-climatological-data)
- [Bluebikes Bike Angels](https://bluebikes.com/bike-angels)
- [Bluebikes Media Kit](https://bluebikes.com/about/media-kit)
- Map tiles: Esri World Light Gray Canvas.

The complete reference list is included in Section 11 of the final notebook.

Generative AI tools (Anthropic Claude and OpenAI ChatGPT) were used to support scoping, data quality checks, PySpark coding and debugging, notebook consolidation and documentation. The team reviewed and validated AI-assisted work. See Section 12 of the notebook for the full disclosure.

---

*Academic project for QST843, Fall 2026. Not affiliated with Bluebikes, Lyft or the MBTA.*
