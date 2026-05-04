# Member Churn Prediction and Explainable AI Pipeline

This repository contains the anonymized code pipeline developed as part of the master thesis:

	**From Prediction to Action: Designing and Evaluating an Explainable ML-Based Artefact for Churn Decision Support in a Professional Association**

The project demonstrates an end-to-end workflow for membership churn prediction, explainable AI, and dashboard-ready decision support.
The pipeline covers data extraction, cleaning, point-in-time feature engineering, model training, evaluation, SHAP-based explainability, and export preparation for Power BI.


## Purpose

The purpose of this repository is to document the technical implementation behind the thesis artefact.
The pipeline was developed to support retention work by ranking members according to predicted churn risk and explaining model outputs in a way that can support actionable and defensible decisions.

The broader thesis follows a Design Science Research approach and studies how machine learning, explainable AI, and dashboard interaction can be integrated into a decision-support artefact for membership-based retention.


## Confidentiality note

This is a public and anonymized version of the original project repository. The original project used real organizational membership data. For privacy, confidentiality, and data protection reasons, this repository does **not** include:

raw data files
processed datasets
member-level prediction outputs
Power BI export files
database credentials
server names
internal source-system details
operational dashboard files

Some names, paths, database references, and internal details have been anonymized or replaced with placeholders. Because the data is not included, the notebook is not intended to be fully executable from scratch in this public repository.


## Main notebook

The main pipeline notebook is located here:

notebooks/Artefact_Data_Model_XAI_Pipeline.ipynb


## Repository structure

```text
member-churn-prediction-xai-thesis/
│
├── README.md
├── requirements.txt
└── notebooks/
    └── Artefact_Data_Model_XAI_Pipeline.ipynb
```

## Environment

The project was developed using:

| Component      | Version / Library                        |
| -------------- | ---------------------------------------- |
| Python         | 3.12.10                                  |
| pandas         | Data manipulation                        |
| NumPy          | Numerical operations                     |
| matplotlib     | Visualization                            |
| seaborn        | Exploratory visualization                |
| scikit-learn   | Preprocessing, modelling, and evaluation |
| XGBoost        | Gradient boosting                        |
| SHAP           | Explainable AI                           |
| pyodbc         | SQL Server connectivity                  |
| azure-identity | Azure authentication                     |
| openpyxl       | Excel export                             |


## Re-running the project

This public version cannot be fully re-run without access to the original organizational data sources.

To re-run the pipeline in an equivalent environment, access would be required to:

the original membership and activity data sources
Microsoft Fabric / SQL Server connection details
Azure authentication
the required local data and output folder structure
adjusted configuration values for database, schema, source objects, and file paths

The repository is therefore intended as an anonymized technical appendix and documentation of the pipeline used in the thesis, not as a standalone reproducible public dataset project.


