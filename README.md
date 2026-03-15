# Flight Data Analysis using PySpark

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square)
![PySpark](https://img.shields.io/badge/PySpark-Distributed-orange?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

> Large-scale flight data analysis using Apache Spark's distributed computing engine to uncover delay trends, airline performance patterns, and route-level insights.

---

## Problem Statement

Traditional data processing tools struggle with large flight datasets containing millions of records. This project uses PySpark to process and analyze flight data at scale — identifying which airlines, routes, and time periods are most prone to delays.

---

## Key Insights Found

- Certain airlines consistently show higher average departure and arrival delays
- Strong correlation exists between departure delay and arrival delay across all routes
- Specific days of the week and time periods show significantly higher delay rates
- Delay patterns vary considerably across routes — some routes are structurally more delayed than others

---

## Features

- Loading and processing large CSV datasets using PySpark DataFrames
- Data cleaning — handling nulls, incorrect values, and type mismatches at scale
- Delay statistics aggregated by airline, route, and date
- Airline performance comparison using average delay metrics
- Visualizations using Matplotlib and Seaborn on aggregated Spark outputs

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.x |
| Distributed Processing | Apache PySpark |
| Data Manipulation | PySpark DataFrames, Pandas |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |

---

## Dataset

| Column | Description |
|---|---|
| `FlightDate` | Date of the flight |
| `Airline` | Airline name or code |
| `Origin` | Departure airport code |
| `Destination` | Arrival airport code |
| `DepDelay` | Departure delay in minutes |
| `ArrDelay` | Arrival delay in minutes |
| `Distance` | Flight distance in miles |
| `Cancelled` | Whether the flight was cancelled |

- **Files:** `flights_100k.csv` (full), `flights_sample_10000.csv` (sample for quick testing)

---

## Project Structure

```
flight-data-analysis-pyspark/
│
├── Task1_Flights_PySpark.ipynb     # Main analysis notebook
├── flights_100k.csv                # Full dataset
├── flights_sample_10000.csv        # Sample dataset
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/cthejal/flight-data-analysis-pyspark.git
cd flight-data-analysis-pyspark

# 2. Install dependencies
pip install pyspark pandas matplotlib seaborn

# 3. Launch Jupyter and open the notebook
jupyter notebook Task1_Flights_PySpark.ipynb
```

> Tip: Use `flights_sample_10000.csv` for faster local testing before running on the full dataset.

---

## Key Learnings

- Working with PySpark DataFrames and understanding lazy evaluation
- Aggregating and grouping large datasets efficiently using Spark SQL operations
- Bridging PySpark and Pandas for visualization (`.toPandas()`)
- Understanding the performance advantages of distributed computing for large datasets

---

## Future Improvements

- [ ] Deploy analysis on a cloud Spark cluster (AWS EMR or Databricks)
- [ ] Add real-time streaming analysis using Spark Structured Streaming
- [ ] Build an interactive dashboard for delay insights using Streamlit

---

## Author

**Thejal C Kotian**
[LinkedIn](https://linkedin.com/in/thejalckotian2003) · [GitHub](https://github.com/cthejal) · thejalck@gmail.com
