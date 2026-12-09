# Double Oxide Perovskite Bandgap Prediction

## Overview

This project explores the application of machine learning techniques to predict the bandgap properties of double oxide perovskite materials.

Bandgap is an important material property that influences the electronic and optical behaviour of a material. Predicting it using computational methods can support the analysis and preliminary screening of materials for potential applications.

The project uses Python-based data analysis and machine learning techniques to investigate material properties and develop predictive models.

## Objectives

- Explore and analyse double oxide perovskite material data.
- Investigate relationships between material properties and bandgap values.
- Apply machine learning regression techniques for bandgap prediction.
- Compare the performance of different predictive models.
- Examine the potential of data-driven approaches in materials science.

## Dataset

The repository includes the dataset used for the project.

**File:** `double_perovskites_gap.xlsx`

**Location:** `Dataset/double_perovskites_gap.xlsx`

**Format:** Microsoft Excel (`.xlsx`)

The dataset contains double oxide perovskite material data used for exploratory analysis, feature processing, and machine learning-based bandgap prediction.

The dataset is included in the repository so that the data analysis and modelling workflow can be explored alongside the notebook.

## Tools and Technologies

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, LazyPredict |
| Model Interpretation | SHAP |
| Visualization | Matplotlib, Seaborn |

## Repository Structure

```text
double-oxide-perovskite-bandgap-prediction/
│
├── Dataset/
│   ├── double_perovskites_gap.xlsx
│   └── placeholder
│
├── README.md
└── perovskite-material-property-prediction.ipynb
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/RajarajeswariSaravanakumaran/double-oxide-perovskite-bandgap-prediction.git
```

### 2. Install dependencies

```bash
pip install pandas numpy scikit-learn lazypredict shap matplotlib seaborn jupyter openpyxl
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `perovskite-material-property-prediction.ipynb` to explore the project implementation.

## Project Focus

The project investigates how machine learning models can estimate the bandgap properties of double oxide perovskite materials using material-related features. It combines data analysis, predictive modelling, model comparison, and interpretation to explore data-driven approaches in materials science.