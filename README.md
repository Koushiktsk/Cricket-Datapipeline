Cricket Data Analytics Pipeline
Automated end-to-end pipeline for ingesting, processing, and visualizing real-time cricket data using modern cloud technologies.

🏗️ Architecture Overview
Data Source: Live cricket match data from Cricbuzz API.

ETL Orchestration: Python scripts managed by Google Cloud Composer (Apache Airflow).

Storage: Data is staged in Google Cloud Storage.

Transformation: Cloud Functions trigger Dataflow jobs for scalable data transformations.

Warehouse: Cleaned data loaded into BigQuery for analytical queries.

Visualization: Insights shared on dashboards via Looker.

📊 Example Dashboard
Features:

Top ODI player rankings table with country flags.

Interactive country-based filter for easy analysis.

Pie chart showing country-wise distribution of top players.

🚀 Pipeline Flow
API Data Collection:

Python script calls Cricbuzz API for match/players/rankings data.

Data handed off to Cloud Composer DAG for workflow automation.

Cloud Storage:

Raw data stored securely for downstream processing.

Data Transformation:

Triggered Cloud Function and Dataflow jobs perform cleaning, enrichment, and type conversions.

BigQuery Load:

Transformed cricket data ingested into BigQuery tables for fast SQL queries.

Looker Visualization:

Dashboards built to analyze player rankings, country stats, and match insights.

🧰 Tech Stack
Python, Cricbuzz API

Google Cloud Composer (Apache Airflow)

Google Cloud Storage

Google Cloud Functions & Dataflow

Google BigQuery

Looker

🌐 How to Run
Set up GCP project and enable required APIs

Implement API data collector in Python

Create Airflow DAG in Cloud Composer

Configure Cloud Storage and BigQuery datasets

Set up Dataflow pipeline & Cloud Functions triggers

Build and deploy Looker dashboards

☑️ Features
Real-time cricket analytics

Automated cloud workflows

Interactive dashboard with filters and charts

Scalable data processing (Dataflow)

SQL-based analytics in BigQuery
