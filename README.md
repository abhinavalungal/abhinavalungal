<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/hero-small.png"><img src="assets/hero.png" width="100%" alt="Abhinav Alungal, Data Engineer. I turn inconsistent data into reliable, analytics-ready datasets. Diagram: CSV files, JSON and REST APIs are cleaned and checked, bad rows are set aside with the reason, and the rest goes to a warehouse and reports."></picture>
</p>

<p align="center">
<a href="https://www.linkedin.com/in/abhin4v/"><img src="assets/btn-linkedin.png" width="400" alt="LinkedIn"></a>
<a href="mailto:alungalabhinav004@gmail.com"><img src="assets/btn-email.png" width="400" alt="Email"></a>
</p>

I build data pipelines that turn inconsistent operational data into reliable, analytics-ready datasets. My work covers API ingestion, incremental processing, data quality, dimensional modelling and automated reporting.

At **GeoServe**, I work in the maritime domain on data integration, data quality and reporting systems. Previously at **Corsearch**, I built Python, dbt and BigQuery pipelines supporting brand-protection analytics across APAC.

## Featured project: RawToReady

**One PySpark and Delta Lake pipeline for clients who all send their data differently.** Adding a client means adding configuration, not writing another script.

<a href="https://github.com/abhinavalungal/raw-to-ready"><img src="assets/rawtoready.png" width="100%" alt="RawToReady dashboard: 72 raw rows from four sources, with 5 repeats dropped, 10 rows held back with the reason, and 20 voyages ready to report"></a>

| What it does | See the code |
|---|---|
| **Incremental processing:** reads only new rows, keeps the latest version and merges it, so a late old record never overwrites a newer one | [`silver.py`](https://github.com/abhinavalungal/raw-to-ready/blob/main/src/lakehouse/layers/silver.py) |
| **Data quality:** 31 checks across four sources, and every rejected row is kept with the reasons it failed | [`validator.py`](https://github.com/abhinavalungal/raw-to-ready/blob/main/src/lakehouse/quality/validator.py) |
| **API ingestion:** pagination, authentication, and retries that respect the server's wait time | [`rest_api.py`](https://github.com/abhinavalungal/raw-to-ready/blob/main/src/lakehouse/sources/rest_api.py) |
| **Dimensional modelling:** fact, dimension and report tables written in SQL | [`sql/gold`](https://github.com/abhinavalungal/raw-to-ready/tree/main/sql/gold) |
| **Testing:** 51 automated tests, run on every push to main | [`tests`](https://github.com/abhinavalungal/raw-to-ready/tree/main/tests) · [CI runs](https://github.com/abhinavalungal/raw-to-ready/actions) |

*A personal project with made-up data. It runs locally on Spark; the Databricks notebooks have not been run on a live workspace yet.*

## More projects

| Project | What it does |
|---|---|
| **[YouTube Analytics Pipeline](https://github.com/abhinavalungal/YouTube-Analytics-Data-Engineering-Pipeline)** | Turns raw CSV and JSON in S3 into partitioned Parquet, ready for SQL and dashboards.<br><sub>AWS S3, Glue, Lambda, Athena, PySpark · Code: public</sub> |
| **[EUA Report](https://github.com/abhinavalungal/eua-report)** | An API that replaces a manual Excel report: reads from SQL, transforms, checks and returns the result. Working prototype on sample data.<br><sub>Python, FastAPI, SQL, Docker · Code: private, design explained</sub> |
| **[GeoFuelEU](https://github.com/abhinavalungal/geofueleu)** | A daily pipeline that brings three data sources into one reporting app. I worked on the app and its reporting, and helped consolidate the data.<br><sub>Python, pandas, PostgreSQL, JavaScript · Code: private, design explained</sub> |
| **[GeoMonitor](https://github.com/abhinavalungal/geoform-monitor)** | Scheduled API syncs, data quality tracking and dashboards for an operations team. I shaped the main views, built three features and contributed to the sync and validation.<br><sub>JavaScript, Node.js, PostgreSQL · Code: partly public</sub> |
| **[K.R.1.S](https://github.com/abhinavalungal/kris-assistant)** | A chat assistant that answers questions from a company's own records. Freelance project, built from database to chat window.<br><sub>Node.js, PostgreSQL, language model API · Code: private, design explained</sub> |
| **[Report Autopilot](https://github.com/abhinavalungal/autopilot)** | A browser tool that checks incoming reports, approves the clean ones and stops when something is wrong.<br><sub>JavaScript · Code: public</sub> |
| **[Retail Sales Pipeline](https://github.com/abhinavalungal/Retail-Sales-ETL-Analytics-Project-)** | Cleans retail orders and loads a SQL Server star schema. 23 automated tests.<br><sub>Python, T-SQL, Docker · Code: public</sub> |

## Tools

<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/tools-small.png"><img src="assets/tools.png" width="100%" alt="Data: Python, SQL, PySpark, Delta Lake, dbt, Pandas. Databases and cloud: SQL Server, PostgreSQL, BigQuery, AWS, GCP. Build and test: FastAPI, Docker, pytest, GitHub Actions. Reporting and apps: Power BI, Excel, JavaScript, Node.js, Supabase, Netlify."></picture>
</p>
