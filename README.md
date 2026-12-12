# AptaSuite

### In Silico Modeling of DNA Aptamers Targeting RAD52 for Glioblastoma Therapy

## Project Overview

AptaSuite is an independent computational research project investigating the potential of DNA aptamers targeting RAD52, a DNA repair protein, for glioblastoma therapy.

The project explores whether sequence-based and structural characteristics of DNA aptamers can be used to predict molecular docking scores through machine learning and computational modeling.

## Research Objectives

- Analyze the sequence and structural properties of DNA aptamers.
- Investigate correlations between molecular features and docking scores.
- Develop and evaluate machine learning models for docking score prediction.
- Explore limitations related to dataset size, feature selection, and model generalizability.

## Technologies and Tools

| Tool | Purpose |
|---|---|
| Python | Data processing and computational analysis |
| Google Colab | Notebook development |
| scikit-learn | Machine learning |
| RNAfold | Secondary structure prediction |
| UNAfold | Nucleic acid structure analysis |
| HDOCK | Molecular docking |
| UCSF ChimeraX | Molecular visualization |

## Computational Methodology

### 1. Feature Extraction

The molecular features analyzed include:

- Sequence length
- GC content
- Hydrogen bond counts
- Paired and unpaired nucleotide counts
- Stem-loop characteristics
- Longest stem length

### 2. Exploratory Data Analysis

Correlation analysis and data visualization were used to investigate relationships between molecular characteristics and docking scores.

### 3. Machine Learning

Regression and Random Forest models were implemented to investigate whether molecular features could predict docking scores.

### 4. Model Evaluation

Predictive performance was evaluated using the coefficient of determination (R²). Alternative algorithms and feature combinations were explored to investigate model limitations.

## Research Findings and Limitations

The analysis identified relationships between certain molecular features and docking scores, particularly hydrogen bond counts.

However, the limited dataset size and complexity of molecular interactions presented challenges for predictive modeling. These findings highlight the importance of feature selection, dataset quality, and model generalizability in computational biology.

The results are computational predictions and do not establish experimentally validated binding affinity or therapeutic efficacy.

## Running the Project

The computational analysis was developed using Google Colab and Python.

The original research notebook will be available in this repository. Open it using Google Colab or Jupyter Notebook and follow the documented analysis workflow.

## Publication and Recognition

- Published in the International Journal of Science and Innovation, August 2026.
- Best Research Award, 2026.
- Accepted for presentation at the Sigma Xi Student Research Showcase.

**Publication DOI:**  
https://doi.org/10.63713/d2w81648

## Future Directions

- Expand the aptamer dataset.
- Explore additional molecular descriptors.
- Investigate alternative machine learning architectures.
- Improve predictive performance and model validation.

## Author

Aditi Tirumala

Independent computational research in machine learning, bioinformatics, and molecular modeling.
