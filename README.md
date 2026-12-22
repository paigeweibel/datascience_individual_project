# The Shape of Migration: Exploring Hand-Wing Index Across Bird Species
Project description

This project investigates whether hand-wing index (HWI) differs between sedentary, partially migratory and migratory bird species, accounting for body mass, geographical latitude and primary lifestyle.

The analysis uses the AVONET dataset (Tobias et al., 2022) and was conducted in Python using Google Colab.

Files

datascience_project.ipynb – Jupyter Notebook containing the complete analysis, code, figures and results.

avonet.csv – Original dataset used in the analysis - obtained from: https://opentraits.org/datasets/avonet.html 

Dataset

The data were obtained from:

Tobias, J.A. et al. (2022). AVONET: morphological, ecological and geographical data for all birds. Ecology Letters, 25, 581–597.

https://doi.org/10.1111/ele.13898

The original dataset is available under a CC BY 4.0 licence.

Following data cleaning and exclusion of incomplete records, 9,840 species were retained for analysis.

Analysis

The notebook includes:

Data exploration, cleaning and visualisation.

Unadjusted and adjusted multiple linear regression.

Regression diagnostics and sensitivity analysis.

An alternative quadratic regression model.

Random Forest Regression to predict HWI, including model evaluation and feature importance.

Requirements

The following Python libraries are used:

pandas

numpy

matplotlib

statsmodels

scikit-learn

Install the packages using:

pip install pandas numpy matplotlib statsmodels scikit-learn

Running the analysis

Download datascience_project.ipynb and avonet.csv.

Open the notebook in Google Colab or Jupyter Notebook.

Upload avonet.csv to the working directory.

Run all notebook cells in order.

The notebook loads the dataset using:

df = pd.read_csv("avonet.csv")

References

Tobias, J.A. et al. (2022). AVONET: morphological, ecological and geographical data for all birds. Ecology Letters, 25, 581–597. https://doi.org/10.1111/ele.13898
