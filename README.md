![Nov Panhavath — Data Science and Data Engineering](assets/banner.svg)

## About Me

I'm **Nov Panhavath**, a final-year Data Science student in Phnom Penh who turns raw data into reliable pipelines, practical models, and clear reports. I focus on simple, reproducible engineering that helps teams make better day-to-day decisions.

- Final-year Data Science student, **Institute of Technology of Cambodia**.
- Former Data Analyst Intern, **MEATOPHUM Microfinance**.
- Focused on **Data Science** and **Data Engineering** roles.
- Exploring **AI Engineering**, production ML, and MLOps.

[novpanhvath070@gmail.com](mailto:novpanhvath070@gmail.com)

## Featured Projects

### [E-Commerce Data Pipeline](https://github.com/NPanhavath/ecommerce-pipeline-v2-pyspark)

Our team built a containerized pipeline that collects daily shopping data and serves product recommendations in a local dashboard. Implemented in **PySpark** and **[dbt](https://github.com/NPanhavath/ecommerce-pipeline-v1-dbt)** to compare architectures.

`Python` `SQL` `PySpark` `Airflow` `dbt` `PostgreSQL` `Docker`

<details>
<summary>Explore technical details</summary>

Both versions orchestrate daily DummyJSON API ingestion (`users`, `products`, `carts`) in Apache Airflow 3.2.1 with PostgreSQL 16, Redis, FastAPI (5 routers), and a local Streamlit dashboard (5 views), plus FP-Growth association rules (`mlxtend`).

- **v1 (`dbt-postgres`):** 4 staging models, 8 analytical marts, `ml_cart_features`, and automated `dbt test` checks.
- **v2 (`PySpark 3.5`):** `SparkSubmitOperator` executes Bronze-to-Silver and Silver-to-Gold batch jobs over PostgreSQL JDBC.
- **Limitations:** Uses mock DummyJSON data and runs locally via Docker Compose.

```mermaid
flowchart LR
    A["DummyJSON API"] --> B["Apache Airflow"]
    B --> C["PostgreSQL Raw"]
    C --> D1["v1: dbt Models & Tests"]
    C --> D2["v2: PySpark JDBC Jobs"]
    D1 --> E["Analysis Marts"]
    D2 --> E
    E --> F["FP-Growth ML"]
    F --> E
    E --> G["FastAPI"]
    G --> H["Streamlit Dashboard"]
```

</details>

---

### [Drought Severity Prediction](https://github.com/NPanhavath/Drought-Prediction-using-GRU-Neural-Network)

An academic prototype that joins **19.3M daily US weather records** with soil data to estimate drought severity through a local FastAPI prediction service.

`Python` `PySpark` `PyTorch` `Parquet` `FastAPI`

<details>
<summary>Explore technical details</summary>

PySpark joins `19,300,680` weather rows with `3,109` county soil rows on `fips`, scales 18 correlation-selected features, and saves partitioned Parquet files. A PyTorch GRU model serves predictions locally via FastAPI (`POST /predict`) with Pydantic validation.

- **Limitations (metrics withheld):** The initial notebook fitted `StandardScaler` before splitting, kept only weekly labeled rows without confirming consecutive daily spacing per county, and did not benchmark against a naive persistence baseline on the held-out test set. Performance metrics are excluded until those fixes are completed.

```mermaid
flowchart LR
    A["Weather (19.3M) & Soil CSVs"] --> B["PySpark Join & Scaling"]
    B --> C["Parquet Dataset"]
    C --> D["PyTorch GRU Model"]
    D --> E["FastAPI Endpoint"]
```

</details>

---

### [Weather Data ETL Pipeline](https://github.com/NPanhavath/weather-api-pyspark-version)

A personal Dockerized pipeline that fetches Phnom Penh weather data, removes implausible sensor values with PySpark, and stores clean records in PostgreSQL on schedule.

`Python` `PySpark` `Airflow` `PostgreSQL` `Docker`

<details>
<summary>Explore technical details</summary>

Custom Dockerfile on `apache/airflow:3.2.1` adding OpenJDK 17, `pyspark==3.5.0`, and official Airflow Spark provider constraints (`LocalExecutor`, `api-server`, `scheduler`, `dag-processor`).

- **Pipeline:** `PythonOperator` fetches OpenWeatherMap JSON → `SparkSubmitOperator` runs `spark_jobs/transform_weather.py` (null checks, text normalization, sensor bounds: `-60 < temp < 60`, `0 <= humidity <= 100`, `800 < pressure < 1100`) → `PythonOperator` inserts into PostgreSQL 16 `weather_raw`.
- **Limitations:** Runs locally via Docker Compose without a cloud scheduler or alerting.

```mermaid
flowchart LR
    A["OpenWeatherMap API"] --> B["Airflow Extract"]
    B --> C["PySpark Transform & Filter"]
    C --> D["PostgreSQL 16"]
```

</details>

---

### [Pothole Detection System](https://github.com/NPanhavath/pothole-detection)

A team computer vision app marking potholes in uploaded photos and videos locally, achieving **61% precision** and **52% recall** on 57 test images.

`Python` `PyTorch` `YOLO` `OpenCV` `Streamlit`

<details>
<summary>Explore technical details</summary>

Ultralytics YOLOv12s (`640x640`, 60 epochs, AdamW) trained on `1,209` images and validated on `115` images, packaged with `pyproject.toml` and `uv.lock`.

- **Held-out test set (57 images, 145 labeled potholes):** Precision `0.6103`, Recall `0.5184`, mAP50 `0.5680`, mAP50-95 `0.2705`.
- **Limitations:** Nearly half of labeled potholes were missed at default settings, so human review remains necessary. Inference runs locally via Streamlit with configurable confidence, IoU, FP16, and CPU/CUDA options.

</details>

## Technologies and Tools

**Programming & Databases** — Python, SQL, PostgreSQL  
<img src="assets/tech/python.svg" width="36" height="36" alt="Python" title="Python" />&nbsp;
<img src="assets/tech/sql.svg" width="36" height="36" alt="SQL" title="SQL" />&nbsp;
<img src="assets/tech/postgresql.svg" width="36" height="36" alt="PostgreSQL" title="PostgreSQL" />

**Data Engineering** — Spark, Airflow, dbt  
<img src="assets/tech/spark.svg" width="36" height="36" alt="Apache Spark" title="Apache Spark" />&nbsp;
<img src="assets/tech/airflow.svg" width="36" height="36" alt="Apache Airflow" title="Apache Airflow" />&nbsp;
<img src="assets/tech/dbt.svg" width="36" height="36" alt="dbt" title="dbt" />

**Data Science & ML** — pandas, NumPy, Scikit-learn, PyTorch, OpenCV  
<img src="assets/tech/pandas.svg" width="36" height="36" alt="pandas" title="pandas" />&nbsp;
<img src="assets/tech/numpy.svg" width="36" height="36" alt="NumPy" title="NumPy" />&nbsp;
<img src="assets/tech/scikit-learn.svg" width="36" height="36" alt="Scikit-learn" title="Scikit-learn" />&nbsp;
<img src="assets/tech/pytorch.svg" width="36" height="36" alt="PyTorch" title="PyTorch" />&nbsp;
<img src="assets/tech/opencv.svg" width="36" height="36" alt="OpenCV" title="OpenCV" />

**Development & Deployment** — Docker, Git, GitHub, FastAPI  
<img src="assets/tech/docker.svg" width="36" height="36" alt="Docker" title="Docker" />&nbsp;
<img src="assets/tech/git.svg" width="36" height="36" alt="Git" title="Git" />&nbsp;
<img src="assets/tech/github.svg" width="36" height="36" alt="GitHub" title="GitHub" />&nbsp;
<img src="assets/tech/fastapi.svg" width="36" height="36" alt="FastAPI" title="FastAPI" />

**Visualization & Reporting** — Power BI, Excel, Streamlit  
<img src="assets/tech/powerbi.svg" width="36" height="36" alt="Power BI" title="Power BI" />&nbsp;
<img src="assets/tech/excel.svg" width="36" height="36" alt="Excel" title="Excel" />&nbsp;
<img src="assets/tech/streamlit.svg" width="36" height="36" alt="Streamlit" title="Streamlit" />

## More Repositories

<details>
<summary>Browse additional public repositories</summary>

| Project | Domain | Purpose |
| :--- | :--- | :--- |
| [Khmer-Voice-To-Text-V1](https://github.com/Seakty/Khmer-Voice-To-Text-V1/tree/feature/data-acquisition-and-prep) | AI and NLP | Team Khmer speech recognition project (in progress); contributed audio standardization and TSV validation scripts. |
| [student-performance-streamlit](https://github.com/NPanhavath/student-performance-streamlit) | Data Science | Scikit-learn regression pipeline (`Test R²: 0.9858`) with a local Streamlit predictor for study habits and prior scores. |
| [car_plate_detection](https://github.com/NPanhavath/car_plate_detection) | Computer Vision | Team Flask app detecting license plates (YOLOv8) and extracting plate text (OpenCV, EasyOCR). |
| [Power-BI-Superstore-Sales-Dashboard](https://github.com/NPanhavath/Power-BI-Superstore-Sales-Dashboard) | Business Intelligence | Team Power BI Star Schema dashboard (2020–2023 retail data); contributed YoY DAX measures and regional margin analysis. |

</details>

## Experience

**Data Analyst Intern** · MEATOPHUM Microfinance *(July–October 2026)*

- Automated monthly income and expense reporting across **19 branches**.
- Added checks to skip irregular note tables and prevent duplicate entries.
- Replaced manual retyping with a one-click refreshable dashboard.

## Currently Learning

Studying **Docker and containerization**, **Production Machine Learning**, **LLM Engineering**, and **MLOps** to grow toward **AI Engineering**, separate from my core Data Science and Data Engineering project work.

## Contact

Open to internships, trainee programs, and entry-level roles in **Phnom Penh, Cambodia**.

[novpanhvath070@gmail.com](mailto:novpanhvath070@gmail.com) · [github.com/NPanhavath](https://github.com/NPanhavath)
