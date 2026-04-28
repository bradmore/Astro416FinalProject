# Astro 416 Final Project

## Overview
This project investigates whether machine learning can be used to predict galaxy cluster richness using weak lensing shear profiles.

## Contents
FinalProject416.ipynb: Main Jupyter notebook with query structure, data processing and culls, and ML models. Ridge Regression, Random Forest, and Gradient Boosting are all used, and evaluated via 5-fold cross-validation using R², RMSE, MAE.

## Data
This project uses publicly available data from the Dark Energy Survey (DES), accessed via the NOIRLab Data Lab.
It also takes advantage of the redMaPPer Y1A1 cluster catalog.
Key quantities used include cluster richness (λ), galaxy ellipticities (e1, e2), photometric redshifts (mean_z), and sky coordinates (RA, Dec).
Due to file size constraints, raw datasets are not included in this repository.
