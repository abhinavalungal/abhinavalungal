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

<p align="center">
<a href="https://github.com/abhinavalungal/YouTube-Analytics-Data-Engineering-Pipeline"><img src="assets/tile-youtube.png" width="400" alt="YouTube Analytics Pipeline: S3, then Glue and Lambda, then Athena, then QuickSight"></a>
<a href="https://github.com/abhinavalungal/eua-report"><img src="assets/tile-eua.png" width="400" alt="EUA Report: noon reports, then FastAPI, then calculation, then report"></a>
<a href="https://github.com/abhinavalungal/geofueleu"><img src="assets/tile-geofueleu.png" width="400" alt="GeoFuelEU: turns IMOS, DNV and VPS data into one FuelEU compliance view"></a>
<a href="https://github.com/abhinavalungal/geoform-monitor"><img src="assets/tile-geomonitor.png" width="400" alt="GeoMonitor: tracks vessel reporting, data errors, handovers, regulatory status and deliverables"></a>
<a href="https://github.com/abhinavalungal/kris-assistant"><img src="assets/tile-kris.png" width="400" alt="K.R.1.S: answers fleet emissions questions from records, with charts and maps"></a>
<a href="https://github.com/abhinavalungal/autopilot"><img src="assets/tile-autopilot.png" width="400" alt="Report Autopilot: checks and approves vessel reports, and stops when something is wrong"></a>
<a href="https://github.com/abhinavalungal/Retail-Sales-ETL-Analytics-Project-"><img src="assets/tile-retail.png" width="400" alt="Retail Sales ETL: orders.csv, then pandas, then SQL Server, then SQL analysis"></a>
</p>

**Where the code is:** YouTube Analytics, Report Autopilot and Retail Sales are public, and GeoMonitor is partly public. EUA Report, GeoFuelEU and K.R.1.S are private, so their pages explain the design. K.R.1.S was a freelance project.

## Tools

<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/tools-small.png"><img src="assets/tools.png" width="100%" alt="Data: Python, SQL, PySpark, Delta Lake, dbt, Pandas. Databases and cloud: SQL Server, PostgreSQL, BigQuery, AWS, GCP. Build and test: FastAPI, Docker, pytest, GitHub Actions. Reporting and apps: Power BI, Excel, JavaScript, Node.js, Supabase, Netlify."></picture>
</p>
