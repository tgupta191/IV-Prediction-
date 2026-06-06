# Implied Volatility Surface Prediction

## Overview

This project focuses on predicting missing values in an options implied volatility (IV) surface. The objective is to accurately reconstruct incomplete call (CE) and put (PE) volatility surfaces while maintaining a strictly causal pipeline that avoids look-ahead bias.

The solution uses:

* Log-moneyness transformation
* Secant-based slope estimation
* Akima interpolation for smooth local fitting
* Controlled wing extrapolation
* Causal temporal fallback imputation
* Cross-validation for performance evaluation

## Problem Statement

Options markets often contain missing implied volatility observations across different strike prices. The goal is to estimate these missing values as accurately as possible while preserving the natural shape and behavior of the volatility surface.

## Methodology

### 1. Data Processing

* Load option chain dataset
* Separate Call (CE) and Put (PE) volatility surfaces
* Extract strike prices from column names
* Forward-fill underlying spot prices using only past information

### 2. Surface Reconstruction

For each timestamp:

1. Convert strikes into log-moneyness space.
2. Identify available volatility observations.
3. Estimate local slopes using secant regression.
4. Apply Akima interpolation for smooth curve fitting.
5. Perform controlled extrapolation for missing wing regions.
6. Clip predictions to realistic volatility bounds.

### 3. Temporal Fallback

After cross-sectional reconstruction:

* Apply strictly causal forward filling across time.
* Replace any remaining missing values with a conservative default volatility level.
* Enforce valid volatility limits.

## Cross Validation

The notebook performs random masking of known values and reconstructs them using the complete pipeline.

Evaluation metrics:

* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* Mean Absolute Percentage Error (MAPE)

## Features

* No look-ahead bias
* Independent CE and PE surface modeling
* Smooth interpolation using Akima splines
* Robust wing extrapolation
* Automated submission file generation
* Reproducible validation framework

## Project Structure

```text
.
├── dataset.csv
├── notebook.ipynb
├── submission.csv
└── README.md
```

## Requirements

```bash
pip install pandas numpy scipy scikit-learn
```

## Running the Project

1. Place the dataset in the appropriate directory.
2. Update the dataset path if required.
3. Run all notebook cells.
4. The notebook will:

   * Load data
   * Reconstruct missing IV values
   * Evaluate performance through cross-validation
   * Generate `submission.csv`

## Output

The final output file contains:

```text
id,value
datetime||option_column,predicted_iv
```

which can be directly submitted to the competition platform.

## Technical Highlights

* Log-moneyness based modeling
* Akima spline interpolation
* Secant-regression slope estimation
* Convexity-aware extrapolation
* Causal data processing
* Competition-oriented optimization

## Author

Developed as part of an Implied Volatility Surface Prediction project for quantitative finance and machine learning applications.
