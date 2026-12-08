# METABRIC Breast Cancer Analysis

## Overview

I built an end-to-end data analytics project using the METABRIC breast cancer clinical dataset. The goal was to turn raw clinical data into a clean, structured dataset and an interactive dashboard that makes patient, biomarker, treatment and outcome patterns easier to explore.

The project uses a simple Medallion architecture in Databricks, with Looker Studio for the final dashboard.

## Dataset

The clinical dataset was downloaded from [cBioPortal](https://www.cbioportal.org/study/clinicalData?id=brca_metabric).

It contains 2,509 patient records. During the initial Pandas exploration, I found 10,928 missing values across 97,851 cells, or approximately 11.17%.

Rather than removing every incomplete record, I retained the data and handled missing values in the relevant analysis so that the available information could still be used.

## Data pipeline

I built the pipeline in Databricks using PySpark and Delta tables.
This is the architecture used:
![[Pasted image 20261208142351.png]]

- **Bronze:** Loaded the source file from a Unity Catalog Volume, cleaned the column names and saved the raw data as a Bronze Delta table.

- **Silver:** Converted columns to appropriate data types and replaced the literal string `NA` with actual null values. (Reason: Pandas had correctly identified `NA` as a null value during exploration, while PySpark initially treated it as a regular string.)

- **Gold:** Selected the fields needed for analysis and added an age-group column to make age segmentation easier.

![[Pasted image 20261208142040.png]]

I also revisited the Bronze and Gold layers during dashboard development to correct data types and column names that caused issues in Looker Studio.

## Dashboard

I connected the Gold Delta table to Looker Studio through the Databricks SQL Warehouse connector and built a three-page dashboard.

### 1. Clinical Overview

![[Pasted image 20261207205938.png]]

The overview page summarizes the patient population and clinical characteristics.

- 2,509 patient records
- Average age at diagnosis: 60.42 years
- Average tumour size: 26.22 mm
- Average Nottingham Prognostic Index: 4.03

The dashboard shows the age distribution, tumour stage, histologic grade, molecular subtype distribution and average tumour size by stage. Stage 2 is the largest represented stage group in the chart, followed by stage 1. Luminal A is the most common molecular subtype shown.

### 2. Biomarkers & Treatment

![[Pasted image 20261207210002.png]]

This page explores ER, PR and HER2 status, alongside chemotherapy records and molecular subtype comparisons.

Among records with a known status, the dashboard reports:

- ER-positive: 73.92%
- PR-positive: 52.53%
- HER2-positive: 12.47%
- Chemotherapy recorded: 20.81%

The charts also compare molecular subtypes by ER and HER2 status. These views make it easier to explore how biomarker patterns vary across the recorded subtypes.

### 3. Patient Outcomes

![[Pasted image 20261207210600.png]]

The final page focuses on recorded survival and relapse outcomes.

The dashboard reports:

- Living: 42.25%
- Deceased: 57.75%
- Recurrence: 40.27%
- Average overall survival duration: 125.24 months

It also compares average recorded overall survival duration by tumour stage and molecular subtype, and displays recurrence rates across molecular subtypes.

These percentages are calculated from records with a known value for the relevant status field. They are descriptive summaries, not Kaplan–Meier survival estimates.

## What I learned

One of the main lessons was that missing-value handling can differ between tools. The `NA` issue meant my first PySpark null check did not match the Pandas exploration. Finding and fixing that early made the Silver layer more reliable.

I also learned how important it is to design the Gold layer around the questions the dashboard needs to answer, and to revisit data types and field names when connecting a data warehouse to a BI tool.

## Limitations

This is an exploratory analysis of an observational clinical dataset. Missing values reduce the number of records available for some metrics, and the dashboard percentages use the records with known values for each field. The results should not be interpreted as evidence that a treatment caused a particular outcome, or as clinical guidance.

## Conclusion

This project took the METABRIC clinical data from a raw file through a Bronze–Silver–Gold pipeline and into an interactive, three-page dashboard. It gave me practical experience with PySpark, Delta tables, data quality, Databricks SQL connectivity and BI reporting.
