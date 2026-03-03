\# CIHI Youth Mental Health in Canada

\## End-to-End Data Science Portfolio Project



\*\*Data source:\*\* Canadian Institute for Health Information (CIHI) — Care for Children and Youth with Mental Disorders, 2018–2024  

\*\*Author:\*\* **Author:** Frank | MSc Data Science | Pharmacist 

\*\*Tools:\*\* Python, pandas, SQLite, scikit-learn, matplotlib, Jupyter



---



\## Project Overview



This project analyzes mental health emergency department visits and hospitalizations among Canadian children and youth (ages 5–24) across all provinces and territories from 2018 to 2024. It demonstrates a complete data science pipeline from raw Excel data to machine learning models and policy recommendations.



---



\## Key Findings



\- \*\*Geographic disparity:\*\* NWT and Nunavut have hospitalization rates 3–4x higher than provinces like Nova Scotia — a structural gap that persists across all 6 years

\- \*\*COVID-19 impact:\*\* All provinces saw a universal decline in ED visits in 2020, likely reflecting deferred care rather than genuine improvement

\- \*\*Nunavut outlier:\*\* The only jurisdiction with a rising trend — projected to reach 1,050 per 100,000 by 2026

\- \*\*Diagnosis patterns:\*\* Anxiety, mood disorders, substance use, and trauma drive the majority of ED visits; most peak at ages 15–17

\- \*\*Quebec declining fastest:\*\* Projected to achieve the lowest hospitalization rate among all provinces by 2026



---



\## Project Structure



| Notebook | Description |

|---|---|

| `01\_etl\_pipeline.ipynb` | Extract from Excel, transform to long format, load to SQLite |

| `02\_eda.ipynb` | Exploratory data analysis — distributions, trends, COVID impact |

| `03\_sql\_analytics.ipynb` | 5 analytical SQL queries — LAG, CTEs, CASE WHEN, window functions |

| `04\_ml\_models.ipynb` | Polynomial Ridge regression forecasting + KMeans clustering |

| `05\_report.ipynb` | Final dashboard and executive summary |



---



\## How to Run



1\. Clone the repository

2\. Install dependencies: `pip install pandas openpyxl scikit-learn matplotlib sqlite3`

3\. Download CIHI data from: https://www.cihi.ca

4\. Place as `cihi\_data.xlsx` in the project folder

5\. Run notebooks in order: 01 → 02 → 03 → 04 → 05



---



\## Dashboard Preview



!\[Dashboard](dashboard.png)



---



\## Policy Implications



This analysis supports evidence-based resource allocation for youth mental health services in Canada, with particular focus on remote and Indigenous communities in the territories.

