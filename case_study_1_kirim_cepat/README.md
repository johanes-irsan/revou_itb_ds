# Case Study 1: Kirim Cepat Late Delivery Analysis
Kirim Cepat is a last-mile delivery startup. Over the last quarter, the on-time delivery rate dropped in one operating city, but it is not yet clear whether this is a real shift or normal weekly noise. Management wants a defensible read before acting (switching courier partners, adding fleet, etc.)

## Key findings
The problem is concentrated in **Antar Jaya's Surabaya deliveries**.
For the insights, see [`docs/insights.md`](docs/insights.md)

## Decision Brief and Recommendations
See [`cs1_brief.md`](cs1_brief.md)

## Definitions
- **On time:** `promised_time - actual_time >= 0`. Anything else is late.
- **Week:** ISO-8601 week of `promised_time`.
- **Missing delivery scan:** excluded from the analysis (about 1.34% of rows, no clear pattern found).

## Data
The dataset used in this project is synthetic.
- Source: Kirim Cepat order-management export, last quarter (1 June – 30 August 2026, 13 weeks) --> Synthetic
- CSV File: [`csv/kirim_cepat_delivery_events.csv`](csv/kirim_cepat_delivery_events.csv)
- Data Dcitionary: [`docs/data_dictionary.md`](docs/data_dictionary.md).

Step | Cleaning Step | Rows Remaining | %Rows from Raw Data |
---|---|---|---|
0 | Raw Data |	27,387 |	100%
1 | Removing rows with missing `actual_time`	| 27,020 |	98.66%
2	| Removing Identical Duplicates |	26,971	| 98.48%
3	| Removing Duplicates of order_id |	26,960	|	98.44%
4	| Removing negative distance_km |	26,955	|	98.42%
5 |	Removing city column (replaced with `city_fixed` |	26,955	|	98.42

City names are also standardized (e.g. `SBY` and `surabaya` become `SURABAYA`).

## Method
1. Data Validation and Cleaning
2. Exploratory Data Analysis by city, courier_partner, quarter, week, distance_km, package_type, etc.
3. Hypothesis Tests: one-tailed two-proportion z-tests and Welch's t-tests

## Full Analysis Notebook
See [`notebook/CS1_Lab.ipynb`](notebook/CS1_Lab.ipynb)

## Repository structure
```
case_study_1_kirim_cepat/
├── csv/kirim_cepat_delivery_events.csv   # raw data
├── docs/
│   ├── cs1_brief.md                      # decision brief and recommendations
│   ├── data_dictionary.md                # column definitions
│   └── insights.md                       # summary of findings
└── notebook/CS1_Lab.ipynb                # full analysis (narrative in Indonesian)
```

