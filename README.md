# Customer Behavior Data Analytics Project

## Overview

This project demonstrates an end-to-end data analytics workflow using Python, SQL, Power BI, and Gamma. The goal is to transform raw customer data into meaningful business insights through data cleaning, exploratory data analysis (EDA), SQL querying, dashboard creation, and reporting.

The project follows a structured analytics pipeline, making it suitable for showcasing practical data analysis skills.

---

## Dataset

The dataset contains customer shopping behavior information, including demographic details, purchasing patterns, product preferences, and transaction-related attributes.

### Key Features

* Customer ID
* Age
* Gender
* Category
* Purchase Amount
* Payment Method
* Location
* Season
* Review Rating
* Subscription Status
* Shipping Type
* Discount Applied
* Promo Code Used
* Previous Purchases

---

## Tools & Technologies

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn

* **SQL**

  * PostgreSQL
  * MySQL
  * SQL Server

* **Power BI**

  * Interactive dashboard creation
  * Data visualization

* **Gamma**

  * Presentation creation

* **Other Tools**

  * Jupyter Notebook
  * pgAdmin
  * Git & GitHub

---

## Project Workflow

### 1. Data Loading

* Imported the dataset into Python using Pandas.
* Performed an initial inspection of the data structure.

### 2. Exploratory Data Analysis (EDA)

* Analyzed distributions and relationships.
* Identified missing values and outliers.
* Created visualizations to understand customer behavior.

### 3. Data Cleaning

* Handled missing values.
* Removed duplicate records.
* Corrected data types.
* Created new features where required.

### 4. SQL Analysis

* Loaded the cleaned dataset into PostgreSQL, MySQL, and SQL Server.
* Wrote SQL queries to:

  * Retrieve customer insights
  * Perform aggregations
  * Analyze sales trends
  * Generate business reports
  * Practice joins, filtering, grouping, and sorting

### 5. Dashboard Development

* Imported the cleaned dataset into Power BI.
* Built interactive dashboards with filters and visualizations.
* Highlighted important business metrics and customer trends.

### 6. Reporting

* Summarized key findings from the analysis.
* Presented business insights in a structured report.

### 7. Presentation

* Created a professional presentation using Gamma to communicate project objectives, methodology, findings, and recommendations.

---

## Dashboard Highlights

The Power BI dashboard includes:

* Customer demographics
* Sales overview
* Purchase trends
* Product category performance
* Payment method analysis
* Seasonal purchasing patterns
* Geographic insights
* Interactive filters and slicers

---

## Results

The analysis provides insights into:

* Customer purchasing behavior
* Popular product categories
* Seasonal sales patterns
* Customer demographics
* Payment preferences
* High-value customer segments
* Business trends that support data-driven decision-making

---

## Project Structure

```text
Data-Analytics-Project/
│
├── dataset/
│   └── shopping_behavior.csv
│
├── notebooks/
│   └── EDA.ipynb
│
├── sql/
│   ├── postgresql_queries.sql
│   ├── mysql_queries.sql
│   └── sqlserver_queries.sql
│
├── powerbi/
│   └── Dashboard.pbix
│
├── reports/
│   └── Project_Report.pdf
│
├── presentation/
│   └── Gamma_Presentation.pdf
│
├── images/
│   └── dashboard_screenshots/
│
└── README.md
```

---

## How to Run

1. Clone this repository.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2
   ```
3. Open the Jupyter Notebook and run the data analysis notebook.
4. Import the cleaned dataset into PostgreSQL, MySQL, or SQL Server.
5. Execute the SQL scripts.
6. Open the Power BI dashboard (`.pbix`) file.
7. Review the project report and presentation.

---

## Future Improvements

* Add predictive analytics using machine learning.
* Automate the ETL pipeline.
* Connect Power BI directly to a live database.
* Deploy dashboards to the Power BI Service.
* Build an interactive web application for data exploration.

---

## Author

**P V Yaswanth Reddy**

**Skills Demonstrated**

* Data Cleaning
* Exploratory Data Analysis (EDA)
* SQL Querying
* Database Management
* Data Visualization
* Dashboard Development
* Business Reporting
* Presentation Design
* Power BI
* Python
