# ✈️ Global Airline Network Intelligence Platform

An end-to-end Data Engineering and Analytics platform built on the Databricks Lakehouse to analyze global airline networks, evaluate hub efficiency, and predict route demand using machine learning.

The platform processes aviation datasets using Medallion Architecture (Bronze → Silver → Gold) and produces analytics dashboards and predictive insights.
## ⭐ Project Highlights

- Built an end-to-end airline analytics platform using **Databricks Lakehouse**
- Implemented **Medallion Architecture (Bronze → Silver → Gold)**
- Designed **Star Schema with SCD Type-2 dimensional modeling**
- Developed **ML model to predict airline route demand**
- Delivered insights through **interactive Databricks SQL dashboards**
## 📊 Project Objectives

This project aims to:

1. Analyze global flight connectivity

2. Identify high-traffic airline hubs

3. Evaluate airline route efficiency

4. Predict route demand categories (Low / Medium / High) using machine learning

5. Deliver insights through interactive analytics dashboards

## 🏗 System Architecture

Raw Data Sources (OpenFlights datasets)
          
          ↓
Bronze Layer - Raw Ingestion

          ↓
Silver Layer - Cleaned Data + SCD Type-2 Dimensions
          
          ↓
Gold Layer - Business Analytics Tables

          ↓
Machine Learning - Route Demand Prediction

          ↓
Dashboards – Hub and Airline Insights

## 📂 Dataset Overview

The platform processes aviation datasets from OpenFlights.

| Dataset  | Description             |
| -------- | ----------------------- |
| airports | Global airport metadata |
| airlines | Airline information     |
| routes   | Flight route network    |
| planes   | Aircraft information    |


#### Dataset scale:

- 3,000+ airports

- 600+ airlines

- 100K+ global routes

## 🥉 Bronze Layer — Raw Data

The Bronze layer stores raw ingested data with minimal transformations.

##### Bronze Tables

- airline_bronze.airports
- airline_bronze.airlines
- airline_bronze.routes
- airline_bronze.planes

##### Key Features

- Raw ingestion
- Schema inference
- Ingestion timestamp tracking
- Delta Lake storage

## 🥈 Silver Layer — Clean & Modeled Data

The Silver layer performs data cleaning, transformations, and dimensional modeling.

#### Key Transformations

- Remove invalid airport IDs
- Standardize city and country names
- Filter inactive airlines
- Join route, airport, and airline metadata
- Feature engineering for analytics

## ⭐ Data Modeling

The project follows a Star Schema data model.

## ⭐ Dimension Tables

Dimension tables store descriptive attributes.

| Table           | Description          |
| --------------- | -------------------- |
| silver_airports | Airport metadata     |
| silver_airlines | Airline metadata     |
| silver_planes   | Aircraft information |


These tables implement SCD Type-2 modeling to track historical changes.

Example attributes:
- airport_id
- airport_name
- city
- country
- latitude
- longitude
- effective_from
- effective_to
- is_current
## 
## ⭐ Fact Table

Fact tables store transactional route-level data.

| Table         | Description                 |
| ------------- | --------------------------- |
| silver_routes | Global flight route network |


##### Key attributes:
- src_airport_id
- dst_airport_id
- airline_id
- stops
- equipment

## 🥇 Gold Layer — Analytics Tables

Gold tables provide business-ready datasets for analytics and dashboards.

#### Hub Performance Table

Analyzes airport connectivity.

###### Metrics include:
- total_routes
- unique_destinations
- airlines_operating
- avg_distance_km
- incoming_routes
- total_traffic

#### Airline Efficiency Table

Evaluates airline network reach.

###### Metrics include:

- routes_per_airline
- countries_served
- avg_route_distance
- network_size

#### Route Popularity Table

Measures demand characteristics.

###### Metrics include:

- route_frequency
- distance_category
- airline_competition

## 🤖 Machine Learning Layer

A machine learning model predicts route demand categories.

#### Prediction Classes
1. Low Demand

2. Medium Demand

3. High Demand

##### Features Used
- route_frequency
- avg_distance_km
- airlines_operating
- distance_category

### Model Output

1. prediction

2. prob_low

3. prob_medium

4. prob_high

Predictions are stored in a Gold ML table for analytics.

## 📊 Dashboards

Interactive dashboards were built using Databricks SQL.

### Dashboard 1 — Global Hub Performance
[link](https://dbc-e305a4ca-5a36.cloud.databricks.com/dashboardsv3/01f10db7a1e61ac29e51723a08f88186/published?o=785236715781134)
Shows:
- Airport connectivity
- Route density
- Traffic flow

### Dashboard 2 — Airline Efficiency
[Link](https://dbc-e305a4ca-5a36.cloud.databricks.com/dashboardsv3/01f10dbd738917be93e831d2e6dbd5da/published?o=785236715781134)
Shows:

- Top airlines by route coverage
- Average route distance
- Network reach

### Dashboard 3 — Route Demand Prediction
[Link](https://dbc-e305a4ca-5a36.cloud.databricks.com/dashboardsv3/01f10debc59a1ff29b4d7958affadd16/published?o=785236715781134)
Shows:

- Predicted demand distribution
- Model confidence
- Feature impact on predictions

## 🛠 Technologies Used
| Category         | Tools                    |
| ---------------- | ------------------------ |
| Data Platform    | Databricks               |
| Processing       | PySpark                  |
| Storage          | Delta Lake               |
| Architecture     | Medallion Architecture   |
| Modeling         | Star Schema + SCD Type-2 |
| Machine Learning | Spark MLlib              |
| Visualization    | Databricks SQL           |

## 🚀 Skills Demonstrated
#### Data Engineering

- Medallion architecture
- PySpark ETL pipelines
- Delta Lake modeling
- Dimensional modeling

#### Data Modeling

- Fact and dimension tables
- SCD Type-2 implementation

#### Machine Learning

- Feature engineering
- Route demand classification

#### Analytics

- Hub performance analysis
- Airline network insights
- Interactive dashboards

## 📈 Key Results & Insights
The Airline Network Intelligence Platform generated several analytical insights from global aviation datasets.
- Processed **3,000+ airports, 600+ airlines, and 60,000+ routes**
- Identified **major hub airports with high route connectivity**
- Analyzed airline network coverage and route density patterns
- Predicted **route demand categories (Low / Medium / High)** using Spark ML
- Generated probability-based demand insights for airline route analysis
## 🔮 Future Improvements

Potential enhancements for the platform include:

- Implementing **graph analytics** to analyze airport network centrality
- Adding **real-time streaming ingestion using Auto Loader**
- Integrating **flight delay or pricing datasets** for richer analytics
- Deploying the ML model for **real-time demand prediction**