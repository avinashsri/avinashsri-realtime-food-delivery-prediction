# Realtime Food Delivery Time Prediction 

This project predicts **food delivery times** and shows how to run the model in a **real-time streaming pipeline** using **Apache Kafka** and **Spark Structured Streaming**.

It started as a university assignment and has been refactored into a portfolio project to demonstrate:

- End-to-end data processing with **PySpark**
- ML model training for **delivery time prediction**
- Realtime event streaming using **Kafka + Spark**
- Consuming and visualising predictions

---

## What this project shows 

This repository demonstrates that I can:

- Work with **big data tools** (Spark, Kafka)
- Build a **regression model** and evaluate it properly
- Design a **streaming architecture** for real-time predictions
- Write clean, modular notebooks and explain my approach

This is the project I reference in my resume as **“Food Delivery Time Prediction (PySpark, Kafka, Spark Streaming)”**.

---

## Project Overview

### 1. Batch ML Model (Offline Training)

Notebook: `notebooks/01_batch_food_delivery_ml.ipynb`

- Loads historical food delivery data into **PySpark DataFrames**
- Cleans and joins multiple tables (orders, drivers, restaurants, locations, etc.)
- Engineers features such as:
  - Time-based features (hour of day, day of week, peak hours)
  - Distance / location features (suburb, postcode, etc. if available)
  - Restaurant and driver characteristics
- Builds a Spark ML pipeline:
  - Encodes categorical variables
  - Assembles features into a vector
  - Trains regression models:
    - Random Forest Regressor
    - Gradient-Boosted Trees (GBT) Regressor
- Evaluates models using:
  - RMSE (Root Mean Squared Error)
  - MAE (Mean Absolute Error)
  - R² Score

**Result:**  
The **GBT Regressor** achieves the best performance and is selected as the final model for deployment in streaming.

---

### 2. Kafka Producer (Simulating Realtime Orders)

Notebook: `notebooks/02_kafka_producer.ipynb`

- Connects to a local **Kafka** cluster
- Publishes simulated events such as:
  - New orders
  - Driver status / location updates
- Serialises events as JSON and writes them to Kafka topics
  (for example: `orders-topic`, `drivers-topic`)

This simulates a **live food delivery platform** where orders and driver info are continuously streaming in.

---

### 3. Spark Structured Streaming (Realtime Prediction)

Notebook: `notebooks/03_spark_streaming_prediction.ipynb`

- Creates a **SparkSession** configured for Structured Streaming
- Consumes events from Kafka topics
- Parses JSON payloads into structured columns using predefined schemas
- Applies similar transformations and feature engineering as the batch pipeline
- Loads the trained ML pipeline and generates **predicted delivery times** for incoming orders
- Outputs predictions to:
  - The console (for debugging), and/or
  - Another Kafka topic (e.g. `predictions-topic`)

This part shows how to **take a batch ML model and use it in realtime**.

---

### 4. Kafka Consumer & Visualisation

Notebook: `notebooks/04_kafka_consumer_visualisation.ipynb`

- Connects as a **Kafka consumer** to the predictions topic
- Reads prediction messages
- Converts them into a pandas DataFrame
- Creates basic plots, for example:
  - Distribution of predicted delivery times
  - Changes in predicted times over time windows

This helps to **monitor the model in production** and understand how predictions behave.

---

## Tech Stack

- **Language:** Python
- **Big Data / ML:** PySpark (Spark SQL, Spark MLlib)
- **Streaming:** Apache Kafka, Spark Structured Streaming
- **Data handling:** pandas, NumPy
- **Visualisation:** matplotlib, seaborn
- **Development:** PyCharm, Git, GitHub

---

## Project Structure

```text
realtime-food-delivery-prediction/
├─ notebooks/
│  ├─ 01_batch_food_delivery_ml.ipynb
│  ├─ 02_kafka_producer.ipynb
│  ├─ 03_spark_streaming_prediction.ipynb
│  └─ 04_kafka_consumer_visualisation.ipynb
├─ requirements.txt
├─ .gitignore
└─ README.md
