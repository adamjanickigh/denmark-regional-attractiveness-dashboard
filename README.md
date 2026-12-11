# Denmark Regional Attractiveness Dashboard

An end-to-end Business Intelligence project built with Python, Statistics Denmark API and Power BI.

The project evaluates Danish regions using salary, employment and demographic indicators and introduces a custom Regional Attractiveness Score.

## Solution Architecture

![Architecture](images/architecture.png)

```text
Statistics Denmark API
            ↓
     Data Extraction
        (Python)
            ↓
      Data Cleaning
        (pandas)
            ↓
     Data Modelling
      (Star Schema)
            ↓
 KPI & Score Calculation
            ↓
        Power BI
```

The solution retrieves official Danish statistics through the Statistics Denmark API, prepares and transforms the data in Python, calculates business KPIs, and delivers interactive analytics through Power BI.

---

## Data Model

A star schema approach was implemented to ensure a clean analytical model and prevent duplicated aggregations.

### Dimension Table

#### dim_region

| Column |
|----------|
| Region |
| Population |
| Latitude |
| Longitude |
| RegionLocation |

### Fact Table

#### fact_regional_metrics

| Column |
|----------|
| Region |
| Year |
| AverageSalary |
| EmploymentRate |
| SalaryScore |
| EmploymentScore |
| PopulationScore |
| AttractivenessScore |

The fact table stores both historical labour market metrics and business scoring indicators used for regional comparison and ranking.

---

## Regional Attractiveness Score

The project introduces a custom business KPI designed to compare Danish regions from an investment and labour market perspective.

### Scoring Methodology

```text
Salary Score      = 40%
Employment Score  = 40%
Population Score  = 20%
```

```text
Attractiveness Score
=
0.4 × Salary Score
+
0.4 × Employment Score
+
0.2 × Population Score
```

Scores are normalized using Min-Max scaling before the final weighted score is calculated.

The methodology combines:

- Labour market strength
- Salary competitiveness
- Market size

into a single comparable indicator.

All score calculations are performed in Python before loading the data into Power BI.

---

## Dashboard Pages

### Executive Overview

Provides:

- Population overview
- Labour market KPIs
- Salary indicators
- Regional ranking
- Attractiveness Score methodology

![Executive Dashboard](images/executive_dashboard.png)

---

### Trend Analysis

Provides:

- Employment trends (2017–2025)
- Salary trends (2017–2025)
- Regional comparison
- Salary vs Employment scatter analysis

![Trend Analysis Dashboard](images/trend_analysis.png)

---

### Detailed Analysis

Provides:

- Interactive region selection
- Detailed KPI review
- Historical performance analysis
- Region-level data exploration

![Detailed Analysis Dashboard](images/detailed_view.png)
---

## Repository Structure

```text
denmark-regional-attractiveness-dashboard
│
├── README.md
│
├── data
│   ├── raw
│   │   ├── population.csv
│   │   ├── salaries.csv
│   │   └── employment.csv
│   │
│   └── processed
│       ├── dim_region.csv
│       └── fact_regional_metrics.csv
│
├── notebooks
│   ├── 01_population_extraction.ipynb
│   ├── 02_salary_extraction.ipynb
│   ├── 03_employment_extraction.ipynb
│   ├── 04_data_model.ipynb
│   └── 05_business_metrics.ipynb
│
├── powerbi
│   └── Denmark_Regional_Attractiveness.pbix
│
└── images
    ├── executive_dashboard.png
    ├── trend_analysis.png
    └── detailed_view.png
```

---

## Skills Demonstrated

- REST API Integration
- Python Data Processing
- pandas Data Transformation
- ETL Development
- Data Quality Validation
- Star Schema Data Modelling
- Business KPI Design
- Analytical Storytelling
- Power BI Development
- DAX Measures
- Interactive Dashboard Design