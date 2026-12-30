# Digitraffic-pipeline

A data pipline in Databricks that ingests Finnish train data (from the Digitraffic open API) and models it in bronze-, silver- and gold layers. The data is presented in the dashboard.

## What it answers 
- How delayed are trains per operator and day?
- Where are trains running "right now" (latest known prositions)?

## The architechtue
* Bronze-layer (notebook 01_bronze) contains raw JSON that is incrementally ingested with Auto Loader
* Silver-layer (notebook 02_silver) contains typed and deduplicated tables; nestled timetable rows are exploded
* Gold-layer (notebook 03_gold) does the aggregations; delay per operator and latest position per train 

Data quality checks (assertions) run at the end of silver and gold.

## Tech stack
Databricks Free Edition, PySpark, SQL, Delta Lake, Auto Loader, Git folders.

## Data source
Train data from [Digitraffic](https://www.digitraffic.fi/en/railway-traffic/) / Fintraffic

## Dashboard
![Dashboard](docs/dashboard.png)

## Current limitations 
* Free Edition restricts outbound internet access. Therefore JSON snapchots are fetched manually and uploaded to a volume, Auto Loader then ingests only new files 
* Delay averages are based on ony few snapshots (not representative)

## Possible next steps 
Scheduled jobs, unit tests (pytests) and direct API ingestion





