# METABRIC Breast Cancer Analysis

This is a data analytics project created using the METABRIC clinical dataset. I built a Bronze–Silver–Gold pipeline in Databricks with PySpark, then I connected the Gold table to Looker Studio to create an interactive dashboard.

![[Pasted image 20261208142351.png]]
## Dashboard

The dashboard has three pages:

- **Clinical Overview:** This contains patient demographics, tumor characteristics and molecular subtypes.
- **Biomarkers & Treatment:** It contains statistics such as ER, PR and HER2 status, chemotherapy records and subtype comparisons.
- **Patient Outcomes:** This sections displays the recorded survival and relapse summaries.

## Pipeline

1. **Bronze:** I ingested the source data from a Unity Catalog Volume, the I cleaned and properly formatted the column names and stored the result as a Delta table.
2. **Silver:** In this layer, I type casted data types and converted literal `NA` strings into proper null values.
3. **Gold:** Selected the fields to use and created an age groups field for segmenting the patients into bins by age.

## Tools

- Python and Pandas 
- PySpark
- Databricks, Unity Catalog and Delta tables
- Looker Studio

## Repository contents

- `notebooks/` — Databricks pipeline notebooks
- `docs/` — development journal and case study
- `screenshots/` — dashboard screenshots

## Data source

The clinical dataset is available through [cBioPortal – METABRIC](https://www.cbioportal.org/study/clinicalData?id=brca_metabric).

## Notes

This is an exploratory analysis of observational clinical data, not a clinical tool. Missing values affect the available records for individual metrics, and the dashboard does not establish causal relationships between treatments and outcomes.
