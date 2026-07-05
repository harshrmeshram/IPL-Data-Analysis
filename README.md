

# IPL-Data-Analysis

## Project Overview

**IPL-Data-Analysis** is a data analytics project that uses Apache Spark on **Databricks** to explore historical Indian Premier League (IPL) cricket data at scale. The repository provides structured exploration, insights, and visualizations using match and delivery-level data. The project is intended to be run on a Databricks workspace, allowing scalable data processing and interactive analysis notebooks.

This repository is useful for students, analysts, and developers learning distributed analytics and Spark through real-world sports data.

---

## Dataset

This project makes use of publicly available IPL datasets, typically including:

* **matches.csv** — Match-level details: teams, venue, result, toss, winners, etc.
* **deliveries.csv** — Ball-by-ball event details for every match.

These datasets are commonly obtained from open sources such as the IPL dataset on Kaggle or other hosted CSV archives.

---

## Tools and Technologies

| Component                     | Purpose                                           |
| ----------------------------- | ------------------------------------------------- |
| Databricks                    | Interactive cloud environment for Spark workloads |
| Apache Spark                  | Distributed data processing platform              |
| Python                        | Analysis and visualization language               |
| PySpark                       | Python interface for Spark                        |
| Pandas / Matplotlib / Seaborn | Data manipulation and visualizations              |

---

## Project Structure

```bash
IPL-Data-Analysis/
│
├── notebooks/
│   ├── 01_Data_Loading.ipynb
│   ├── 02_Team_Performance.ipynb
│   ├── 03_Player_Statistics.ipynb
│   └── 04_Visualizations.ipynb
│
├── data/
│   ├── matches.csv
│   └── deliveries.csv
│
├── scripts/
│   ├── load_data.py
│   ├── analyze_matches.py
│   └── visualize_results.py
│
├── README.md
```

---

## Setting Up on Databricks

Follow these steps to get started:

### 1. Create a Databricks Workspace

If you do not have one already, sign up at [https://databricks.com](https://databricks.com) and create a trial or workspace.

### 2. Upload Data

In your Databricks workspace:

1. Go to **Data**.
2. Click **Add Data**.
3. Upload `matches.csv` and `deliveries.csv`.

### 3. Create Notebooks

Import the notebooks provided in the `notebooks/` folder:

1. Go to **Workspace** → **Import**.
2. Upload the `.ipynb` notebooks.

### 4. Configure Cluster

Start a cluster with Python and Spark enabled. Typical configuration:

* **Runtime**: Latest Databricks Runtime with Spark
* **Worker Type**: Standard
* **Minimum Workers**: 1
* **Maximum Workers**: 4

### 5. Run Notebooks

Open each notebook in order:

1. `01_Data_Loading` — Loads the CSV files into Spark DataFrames.
2. `02_Team_Performance` — Analyzes team statistics and performance patterns.
3. `03_Player_Statistics` — Focuses on individual player metrics.
4. `04_Visualizations` — Contains insights and visual charts.

---

## Example Analysis Questions

With this setup, you can investigate:

* Which team has won the most matches?
* Does winning the toss affect match outcomes?
* Top run-scorers and wicket-takers.
* Venue performance and trends across seasons.
* Comparison of batting and bowling impact.

---

## Sample PySpark Code (Databricks)

Below is an example code snippet used in a Databricks notebook cell:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.getOrCreate()

# Load match data from DBFS
matches_df = spark.read.csv("/FileStore/tables/matches.csv", header=True, inferSchema=True)
deliveries_df = spark.read.csv("/FileStore/tables/deliveries.csv", header=True, inferSchema=True)

matches_df.createOrReplaceTempView("matches")
deliveries_df.createOrReplaceTempView("deliveries")

# Example: Count matches per team
team_wins = spark.sql("""
    SELECT winner, COUNT(*) AS wins
    FROM matches
    GROUP BY winner
    ORDER BY wins DESC
""")

display(team_wins)
```

---

## Future Enhancements

* Add machine learning models for match prediction
* Integrate more seasons and updated data sources
* Create dashboarding with Databricks SQL / Dash / Plotly
* Export results to cloud storage

---

## Contribution

Contributions are welcome. If you would like to extend this project:

1. Fork the repository.
2. Add your notebook or script.
3. Ensure code runs on Databricks environment.
4. Submit a pull request.

Please include clean documentation for any new additions.

---

## Author

**Harsh Rahul Meshram**
B.Tech – Artificial Intelligence and Data Science
Nagpur, Maharashtra, India
GitHub: [https://github.com/harshrmeshram](https://github.com/harshrmeshram)

---

## License

This repository is intended for educational and learning purposes. It is suitable for academic use and individual exploration of distributed analytics on Databricks.

---

