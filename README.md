# NIBM Lab 04 — Workflow orchestration

### Overview

This lab implements workflow orchestration for the NYC Taxi data engineering pipeline using Apache Airflow, PostgreSQL, Python, dbt and Docker.

### Pipeline Architecture

preflight → ingest → build_models → reconcile

### Airflow Configuration

- DAG ID: nyc_taxi_pipeline
- Schedule: Every two minutes
- Ingestion retries: 1
- Retry delay: 15 seconds
- Catchup: Disabled
- Maximum active runs: 1

### Experiment Results

| Experiment | Ingestion Action | Status | Trips | Total Fare |
|---|---|---|---|---|
| Initial ingestion | LOAD all months | Success | 7 | 130.00 |
| Unchanged replay | SKIP all months | Success | 7 | 130.00 |
| Intentional failure | Failed after retry | Failed as expected | 7 | 130.00 |
| Failure recovery | REPLACE January | Success | 6 | 103.00 |
| Scheduled execution | SKIP all months | Success | 6 | 103.00 |

### Final Verification

- All 12 unit tests passed.
- All five dbt models were built successfully.
- Idempotency was verified without duplicate records.
- Automatic retry behavior was verified.
- Transaction rollback preserved previously committed data.
- Both intentional ingestion failures were recorded.
- The corrected January dataset was successfully processed.
- Raw, fact and report totals reconciled successfully.
- Automatic scheduling was verified.
- The DAG was paused after successful scheduled execution.

### Final Warehouse Results

| Metric | Result |
|---|---|
| Taxi zones | 3 |
| Total trips | 6 |
| Total fare | 103.00 |
| Successful file ledger records | 3 |
| Failure ledger records | 2 |

### Conclusion

The NYC Taxi pipeline was successfully orchestrated using Apache Airflow. The implementation demonstrated task dependencies, automatic retries, idempotent ingestion, transaction rollback, failure recovery, dbt reconciliation and automatic scheduling.
Continue Lab 03 using Apache Airflow 3.1.8 and the three bundled synthetic TLC-style CSVs.
The previous ETL and dbt code is complete; implement the four-task DAG in `airflow/dags/taxi_pipeline.py`.
Use the separate LMS instructions. No TLC downloads, external object storage or full backfill.

Requirements: Git, Docker Engine/Desktop and Compose v2, network for first image build only.
The disposable warehouse and Airflow metadata use separate databases in the Compose PostgreSQL instance.
The web UI is bound to localhost:8085; no PostgreSQL host port is published.
Copy `.env.example` to `.env` before starting; these are local classroom credentials only.

```bash
docker compose up -d --build
docker compose exec airflow /opt/airflow/etl-venv/bin/python /opt/lab/etl/cli.py setup
```

Do not trigger the starter DAG until all tasks and dependencies are implemented.
Only edit the DAG for the core lab. After any edits to the baked adapter/ETL/dbt code, rebuild the image.
Never run `docker compose down -v` unless explicitly resetting this disposable lab stack.
Do not commit credentials, raw working files, PDFs or LMS submission documents.
