# Falcon 9 Landing Prediction (IBM Capstone)

[Portuguese (Brazil)](README.md)

Author: **Leonardo Henrique Ramos Ferreira**  
Course: **IBM Applied Data Science Capstone**

## Project Overview

This project analyzes whether the **Falcon 9 first stage** lands successfully.  
The workflow includes API data collection, web scraping, data wrangling, SQL and visual EDA, Folium geospatial analysis, a Dash dashboard, and classification models.

## Business Context

Reusable boosters reduce launch costs.  
By predicting landing success from mission variables (launch site, orbit, payload mass, booster version), it is possible to estimate operational risk more consistently.

## Data Sources

- Public SpaceX API
- Wikipedia launch tables (web scraping)
- Local processed datasets used in notebooks and dashboard

## Project Workflow (by notebook)

| Step | Notebook | Objective |
|---|---|---|
| 1 | `1. jupyter-labs-spacex-data-collection-api.ipynb` | Collect launch data through API |
| 2 | `2. jupyter-labs-webscraping.ipynb` | Extract complementary records via web scraping |
| 3 | `3. labs-jupyter-spacex-data-wrangling.ipynb` | Clean data and prepare analytical dataset |
| 4 | `4. jupyter-labs-eda-sql-coursera_sqllite.ipynb` | Perform EDA with SQL queries |
| 5 | `5. jupyter-labs-eda-dataviz.ipynb` | Perform visual EDA (patterns by site, payload, orbit) |
| 6 | `6. lab_jupyter_launch_site_location.ipynb` | Perform geospatial analysis with Folium |
| 7 | `7. SpaceX_Machine_Learning_Prediction_Part_5.jupyterlite.ipynb` | Train and evaluate classification models |

## Key Results

- SQL and visual EDA revealed different patterns across launch sites.
- Site, orbit, and payload mass influence landing outcome.
- Folium maps confirmed coastal concentration of launch infrastructure.
- Dash views (pie + scatter) improved comparison across sites and payload ranges.
- The models are **statistically tied under cross-validation** (about 0.81 to 0.85). **KNN** has the best mean (0.848); the Decision Tree, which looks best on the test set, is the worst in cross-validation (0.806). See the note below.

### Model Accuracy Comparison

| Model | Test accuracy (18 samples) | Cross-validation (mean +/- std) |
|---|---|---|
| Logistic Regression | 0.8333 | 0.8324 +/- 0.0727 |
| SVM | 0.8333 | 0.8333 +/- 0.0722 |
| Decision Tree | 0.9444 | 0.8057 +/- 0.0692 |
| KNN | 0.8333 | 0.8476 +/- 0.0512 |

> **How to read this:** the test set has only **18 samples**, so 0.9444 is 17 correct predictions,
> and one sample more or less moves the result by over 5 percentage points. Cross-validation uses
> more data and is the more reliable comparison: all four models are within each other's margin
> of error, with no clear winner.

## Repository Files

- `spacex_dash_app.py` - Interactive Plotly Dash app
- `spacex_launch_dash.csv` - Dataset used by the dashboard
- `spacex_launch_geo.csv` - Geospatial dataset used in Folium notebook
- `my_data1.db` - SQLite database created by notebook 4 (not versioned)
- `spacex_dash_app_screenshot.png` - Dashboard screenshot
- `ds-capstone-ibm-pt-br.pdf` - Final presentation in PDF (Portuguese)

## Dashboard Preview

![Dashboard Preview](spacex_dash_app_screenshot.png)

## How to Run Locally

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Open the notebooks with `jupyter notebook`. They need internet: notebook 1 uses the SpaceX API,
   notebook 2 uses Wikipedia, and notebooks 3 to 7 download their data from a copy of the course
   files hosted by IBM. Each notebook reads that copy, not the output of the previous one, so any
   of them can be run on its own; if the IBM address goes offline, those notebooks stop working.
3. Start the dashboard:

```bash
python spacex_dash_app.py
```

4. Open in your browser:

```text
http://127.0.0.1:8060
```

## Deliverables

- Final presentation (PDF, in Portuguese): `ds-capstone-ibm-pt-br.pdf`
- The editable presentation file (`.pptx`) is not included in this repository.

