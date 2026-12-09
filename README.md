# Eating Disorder Cohort Analysis Using Routine Mental Health EHR Data

## Overview

This project analyses electronic health records (EHRs) from a UK mental health service to identify and characterise patients with eating disorders using multiple ascertainment methods, including:

- Eating disorder referral records
- Structured diagnostic codes
- Natural language processing (NLP)-derived diagnoses

The project supports research into:

- Cohort identification and ascertainment
- Sociodemographic characteristics
- Service utilisation
- Health inequalities
- Clinical outcomes

---

## Project Structure

```text
.
├── cleaning_ed_all.Rmd             # Data cleaning and cohort construction
├── cleaning_ed_no_nlp.Rmd             # Cohort creation excluding NLP-derived cases
├── explore_and_summary.Rmd         # Descriptive analyses
├── modeling2.Rmd                   # Statistical modelling
├── modeling_viz.Rmd                # Visualisation of modelling results
├── validation_and_output.Rmd       # Validation and output generation
├── session_info.Rmd                # Reproducibility information
├── data_spec.txt                   # Data specification
├── description.txt                 # Project description
├── .gitignore                      # Git ignore rules
├── LICENSE                         # Repository licence
├── README.md
└── output/                         # Generated outputs (ignored by Git)
```

---

## Objectives

The primary objectives of this project are to:

1. Identify patients with eating disorders using multiple routine data sources.
2. Assess overlap and non-overlap between ascertainment methods.
3. Describe patient demographic and clinical characteristics.
4. Investigate inequalities in access to care and service utilisation.
5. Quantify associations between sociodemographic factors and outcomes using regression modelling.

---

## Cohort Definition

Patients are identified from one or more of the following sources:

1. Eating disorder referrals
2. Structured eating disorder diagnoses
3. NLP-derived eating disorder diagnoses extracted from clinical text

Analyses are conducted on individual ascertainment sources and the combined cohort.

---

## Analysis Workflow

### 1. Data Cleaning and Cohort Construction

Run:

```r
cleaning_ed_all.Rmd
```

Main tasks:

- Data import
- Data cleaning
- Variable derivation
- Cohort construction
- Source assignment

---

### 2. Cohort Construction Without NLP

Run:

```r
cleaning_ed_no_nlp.Rmd
```

Used for sensitivity analyses excluding NLP-derived case identification.

---

### 3. Descriptive Analysis

Run:

```r
explore_and_summary.Rmd
```

Produces:

- Cohort summaries
- Demographic characteristics
- Source-specific descriptive tables
- Cohort overlap statistics

---

### 4. Statistical Modelling

Run:

```r
modeling2.Rmd
```

Analyses may include:

- Logistic regression
- Health inequalities analyses
- Sociodemographic associations
- Adjusted outcome models

---

### 5. Visualisation

Run:

```r
modeling_viz.Rmd
```

Produces:

- Forest plots
- Cohort visualisations
- Trend figures
- Publication-ready graphics

---

### 6. Validation and Output Generation

Run:

```r
validation_and_output.Rmd
```

Produces:

- Validation summaries
- Final tables
- Exportable outputs

---

### 7. Session Information

Run:

```r
session_info.Rmd
```

Records package versions and software environment information to support reproducibility.

---

## Reproducibility

To reproduce the analyses:

1. Clone the repository.
2. Obtain approved access to the source data.
3. Execute the analysis scripts in workflow order.
4. Review generated outputs in the output directory.

Recommended execution order:

```text
cleaning_ed_all.Rmd
       ↓
cleaning_ed_no_nlp.Rmd
       ↓
explore_and_summary.Rmd
       ↓
modeling2.Rmd
       ↓
modeling_viz.Rmd
       ↓
validation_and_output.Rmd
       ↓
session_info.Rmd
```

---

## Data Governance

The data analysed in this project contain sensitive patient information and are not publicly available.

Access to the source data is subject to:

- Information governance approval
- Data sharing agreements
- Ethical and organisational approvals
- Relevant NHS data protection requirements

No patient-level data are stored in this repository.

---

## Outputs

Typical outputs include:

### Tables

- Cohort descriptive statistics
- Source-specific summaries
- Regression results
- Validation summaries

### Figures

- Cohort overlap visualisations
- Trend analyses
- Forest plots
- Exploratory graphics

Generated outputs are stored in the `output/` directory and are excluded from version control.

---

## License

This repository includes a `LICENSE` file that specifies how the code may be used, modified and distributed.

For an academic research project, the **MIT License** is often a sensible choice because it allows reuse while retaining attribution.

If you have not yet added one, GitHub can generate an MIT licence automatically, or you can add a file named:

```text
LICENSE
```

to the repository root.

---

## Author

**Ezekwesiri Nwanosike**  
Senior Research Associate  
Electronic Health Records Data, Epidemiology and Health Data Science

University of Bristol

---

## Disclaimer

This repository contains analysis code only. Data are not included. Results generated from these scripts may depend on local data extracts, governance approvals, data refreshes and preprocessing decisions.

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.