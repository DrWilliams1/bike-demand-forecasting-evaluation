# Bike Rental Demand Forecasting

A self-contained notebook using **17,379 real Capital Bikeshare observations** from 2011–2012 (UCI Bike Sharing). The compressed original hourly CSV is embedded in the notebook and verified with SHA-256. No API key, internet data download, GPU, external project module, or paid dataset is required.

## Read the project on GitHub

Open the [executed notebook](Bike_Rental_Demand_Databricks.ipynb) to see the code, explanations, charts and measured results. **No Databricks account is needed to review this project.** The notebook is also available in [Databricks source format](Bike_Rental_Demand_Databricks.py).

The business question is whether recent rental history and calendar information can improve next-hour rental forecasts enough to inform aggregate operations planning. The experiment compares two seasonal baselines with Ridge regression and gradient boosting.

![Test results](results/test_results.png)

## Optional: run in Databricks

1. In Databricks, choose **Workspace → Import** and import `Bike_Rental_Demand_Databricks.ipynb`.
2. Attach existing notebook compute and choose **Run all**. Databricks Free Edition supports a no-cost learning workflow subject to quotas. No subscription or cloud resources are created by this notebook.
3. If needed, add `pandas`, `numpy`, `scikit-learn>=1.2`, `matplotlib`, and `threadpoolctl` in the notebook Environment pane. **Do not install PySpark into Databricks.** The `.py` file is an alternative source-format import of the same notebook.

The primary notebook contains actual locally executed outputs. Databricks workspace execution has not been performed; optional MLflow tracking and Delta service writes remain disabled and untested against workspace services. Classic Databricks autologging is explicitly disabled before fitting models.

## Optional: reproduce locally without Databricks

Use Python 3.12 and Java 17 or newer. The recorded run used Java 21. From a terminal in this repository:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-local.txt
python run_local.py
```

On Windows, activate with `.venv\Scripts\activate` instead. The runner supplies a local Spark session and executes all notebook code cells in order. It saves a newly executed notebook and fresh results under `artifacts/local_<timestamp>/`; committed results stay unchanged. No Databricks login or cloud API is used. The first dependency installation requires internet access; data loading and model execution use the embedded public snapshot.

## What you build

- Explicit-schema Spark ingestion, data quality checks and Spark SQL exploration.
- Hourly calendar and past-rental features with future-target leakage checks.
- Yesterday/week-ago baselines, Ridge regression and histogram gradient boosting.
- Chronological train, validation and test evaluation, with selection locked before test inspection.
- Charts, error analysis, business interpretation and auditable prediction exports.
- Optional MLflow results logging and opt-in Delta output to a new table.

## Recorded results

Selection used validation MAE. The chosen method was **Gradient boosting**. Test metrics use the same **2,818 hours** for all methods.

| Method | MAE (rentals/hour) | RMSE | WAPE |
|---|---:|---:|---:|
| Same hour yesterday | 79.27 | 132.61 | 32.70% |
| Same hour last week | 67.57 | 114.08 | 27.87% |
| Ridge | 48.64 | 72.87 | 20.06% |
| Gradient boosting | 31.34 | 50.38 | 12.93% |

The chosen method reduced test MAE by **53.6%** versus the week-ago baseline. This is a historical forecasting comparison; it does not establish financial savings, station inventory performance or present-day accuracy.

## Protocol and limitations

Train: before May 1, 2012. Validation: May–August 2012. Test: September–December 2012. Models are refit on train+validation with unchanged settings before test scoring. Earlier test totals become available as each hour passes; this is repeated one-step forecasting, not a fixed four-month forecast.

The source has 165 missing clock labels, which remain unknown. The test score covers 2,818 of 2,888 recorded hours (97.58%); 70 recorded hours lack required history. Timestamps have no timezone offsets, so lags are original calendar-hour offsets and cannot guarantee exact elapsed UTC hours around DST. The target is recorded rentals rather than unmet demand. Target components and contemporaneous weather are excluded.

## Files

- `Bike_Rental_Demand_Databricks.ipynb`: import this; real embedded data and measured outputs.
- `Bike_Rental_Demand_Databricks.py`: equivalent Databricks source-format notebook.
- `data/hour.csv`: original readable UCI data.
- `data/Readme.txt`: original dataset documentation.
- `results/`: measured metrics, all 11,272 test prediction rows, coverage, error summaries, configuration and environment.
- `validation.json`: exact local verification scope.
- `requirements-local.txt` and `run_local.py`: complete local reproduction path.
- `requirements-tested.txt`: measured modeling-library versions; do not replace Databricks' built-in Spark.
- `DATA_ATTRIBUTION.md`: dataset source, license and attribution.

## Business application

Use the forecast as an input to system-wide staffing or dispatch planning. Validate acceptable error and reporting delays with an operations owner before acting. Station-level rebalancing requires station inventory, capacity, trip origins/destinations and decision costs that are absent here. The notebook includes questions you can use to explain these trade-offs in a portfolio review.

## References

- [UCI Bike Sharing](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
- [Databricks notebook import](https://docs.databricks.com/aws/en/notebooks/notebook-export-import)
- [Serverless dependencies](https://docs.databricks.com/aws/en/compute/serverless/dependencies)
- [Free Edition limits](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)

## License

Project code is available under the [MIT License](LICENSE). Dataset files retain their [CC BY 4.0 attribution and license](DATA_ATTRIBUTION.md).
