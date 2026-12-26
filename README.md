![Nov Panhavath — Data Science and Data Engineering](assets/banner.svg)

I'm **Nov Panhavath**, a final-year Data Science student at the Institute of Technology of Cambodia. I'm looking for **Data Science and Data Engineering** internships, trainee programs, and entry-level roles in Phnom Penh.

[Email me](mailto:novpanhvath070@gmail.com) · [Projects](#selected-projects) · [Skills](#skills)

## Experience

**Data Analyst Intern · MEATOPHUM Microfinance**  
Finance Department · July–October 2026

I built a reporting workbook that combined monthly income and expense reports from **19 branches**. Finance staff could refresh the dashboard in one click instead of retyping each branch’s figures.

<details>
<summary>How the reporting workflow works</summary>

I used Python and pandas to turn spreadsheet exports into consistent rows, with automatic checks to skip stray undated note tables. Power Query combined the monthly files, and Power Pivot and DAX calculated income, expenses, and profit margins. A VBA button refreshed the workbook.

```mermaid
flowchart LR
    A["Monthly Branch Exports"] --> B["Python & pandas Cleaning"]
    B --> C["Power Query Folder Combine"]
    C --> D["Power Pivot & DAX"]
    D --> E["One-Click Excel Dashboard"]
```

</details>

## Selected projects

### Which products often appear in the same cart?

Our team built a system that collects sample shopping data on a schedule and finds products that shoppers might buy together. A dashboard lets users explore those patterns and see suggested products.

[PySpark version](https://github.com/NPanhavath/ecommerce-pipeline-v2-pyspark) · [dbt version](https://github.com/NPanhavath/ecommerce-pipeline-v1-dbt)

<details>
<summary>Compare the two data pipelines</summary>

Both versions use Apache Airflow to collect mock customer, product, and cart records from DummyJSON. The dbt version transforms and tests the data in PostgreSQL. The PySpark version runs the transformations as Spark jobs.

Both produce tables for analysis. FP-Growth finds frequent product combinations, and FastAPI serves the results to a Streamlit dashboard.

```mermaid
flowchart LR
    A["DummyJSON API"] --> B["Apache Airflow"]
    B --> C["PostgreSQL Raw"]
    C --> D1["dbt (SQL Models & Tests)"]
    C --> D2["PySpark (Spark Jobs)"]
    D1 --> E["Analysis Tables"]
    D2 --> E
    E --> F["FP-Growth ML"]
    F --> E
    E --> G["FastAPI"]
    G --> H["Streamlit Dashboard"]
```

</details>

### Can weather records help predict drought severity?

I processed **19.3 million daily US weather records** and built a prototype that estimates drought severity from a sequence of seven weather observations. A local prediction API returns a drought severity estimate from weather inputs.

[View the drought forecasting project](https://github.com/NPanhavath/Drought-Prediction-using-GRU-Neural-Network)

<details>
<summary>Model and evaluation limits</summary>

I used PySpark to combine weather and soil data, trained a GRU model in PyTorch, and built a local prediction endpoint with FastAPI.

The initial notebook scaled the data before splitting it, kept only weekly labeled rows, and could mix counties within a sequence. I need to fit the scaler on training data only, verify seven observations per county on the intended cadence, and compare the best checkpoint with a simple baseline on held-out data before reporting performance.

```mermaid
flowchart LR
    A["Weather (19.3M) & Soil CSVs"] --> B["PySpark Join & Scaling"]
    B --> C["Parquet Dataset"]
    C --> D["PyTorch GRU Model"]
    D --> E["FastAPI Endpoint"]
```

</details>

### Finding potholes in road photos and videos

I built a local app that marks possible potholes in uploaded photos and videos. Reviewers can adjust the detection threshold to see how it changes which areas the app highlights.

[View the pothole detection project](https://github.com/NPanhavath/pothole-detection)

<details>
<summary>Model and test results</summary>

I trained a YOLO model and used OpenCV and Streamlit for the app. On 57 test images containing 145 labeled potholes, the model achieved 61% precision and 52% recall. At that setting it missed nearly half the labeled potholes, so a reviewer still needs to check the images.

</details>

## Skills

- **Data engineering** — Python, SQL, PostgreSQL, PySpark, Airflow, dbt, Docker
- **Data science** — pandas, NumPy, scikit-learn, PyTorch, OpenCV
- **Reporting and applications** — Excel, Power BI, Streamlit, FastAPI

<details>
<summary>More projects</summary>

- [Khmer speech recognition](https://github.com/Seakty/Khmer-Voice-To-Text-V1/tree/feature/data-acquisition-and-prep) — I contributed scripts to standardize audio files and check training data for this team project.
- [Regional sales analysis](https://github.com/NPanhavath/Power-BI-Superstore-Sales-Dashboard) — I wrote year-over-year calculations and analyzed regional profit margins for a team report.
- [Student performance](https://github.com/NPanhavath/student-performance-streamlit) — I built an interactive app that shows how predicted scores change with study hours and past grades.

</details>

**Contact** · [novpanhvath070@gmail.com](mailto:novpanhvath070@gmail.com) · Phnom Penh, Cambodia
