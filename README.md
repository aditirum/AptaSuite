# AptaSuite

### In Silico Modeling of DNA Aptamers Targeting RAD52 for Glioblastoma Therapy

**Researcher:** Aditi Tirumala

## Overview

AptaSuite is a computational research project investigating whether sequence-based and structural characteristics of DNA aptamers can predict molecular docking scores against RAD52, a protein involved in DNA repair.

## Research Objectives

- Investigate relationships between aptamer characteristics and predicted binding affinity.
- Evaluate machine learning approaches to computational aptamer screening.
- Identify limitations of predictive modeling with small biological datasets.

## Methodology

1. DNA aptamer sequence collection and preprocessing.
2. Secondary structure prediction using RNAfold and UNAfold.
3. Molecular docking using HDOCK.
4. Feature extraction, including GC content, sequence length, hydrogen bonding, and stem-loop characteristics.
5. Regression and Random Forest modeling.
6. Correlation analysis and model evaluation.

## Technologies

- Python
- pandas and NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook
- RNAfold and UNAfold
- HDOCK
- UCSF Chimera

## Results and Limitations

The analysis identified relationships between structural features and molecular docking scores, particularly hydrogen bonding. However, the predictive models demonstrated limited performance, highlighting challenges associated with small datasets, feature selection, and model generalizability.

Docking scores are computational estimates and do not establish experimentally validated binding affinity or therapeutic efficacy.

## Publication and Recognition

- Published in the International Journal of Science and Innovation, August 26, 2026.
- DOI: https://doi.org/10.63713/d2w81648
- Best Research Award 2026.
- Presented at the Sigma Xi Student Research Showcase.

## Future Directions

Future work includes expanding the dataset, improving molecular feature representation, evaluating alternative machine learning methods, and investigating experimental validation.
