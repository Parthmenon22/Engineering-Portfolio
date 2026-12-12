# Flow Curve Analysis and Material Characterisation

## Overview

This project analyses experimental upsetting-test data using Python and Jupyter Notebook.

Experimental force-displacement measurements obtained during laboratory work at the Institute of Metal Forming (IBF), RWTH Aachen University were processed to determine the flow curve of the investigated material and perform material characterisation using the Hollomon equation.

## Objectives

- Import experimental force-displacement data
- Calculate logarithmic strain
- Calculate instantaneous cross-sectional area
- Determine flow stress
- Generate a flow curve
- Perform Hollomon curve fitting
- Determine constitutive material parameters
- Evaluate model quality using R²

## Data Source

Experimental data obtained during laboratory work at:

Institute of Metal Forming (IBF)
RWTH Aachen University

Experiment:
Flow Curve Determination by Upsetting Test

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Methodology

The workflow consisted of:

1. Importing experimental force-displacement data.
2. Determining compression stroke.
3. Calculating logarithmic strain.
4. Determining instantaneous specimen area.
5. Calculating flow stress.
6. Generating the flow curve.
7. Fitting the Hollomon equation.
8. Evaluating the fit using R².

## Key Results

| Parameter | Value |
|------------|---------|
| Strength Coefficient (K) | 391.67 MPa |
| Strain Hardening Exponent (n) | 0.2788 |
| Maximum Flow Stress | 365.75 MPa |
| Maximum Logarithmic Strain | 0.9612 |
| R² | 0.9069 |

## Project Structure

Flow Curve Analysis and Material Characterisation/
│
├── Flow Curve Analysis.ipynb
├── README.md
│
├── data/
│   └── experimental data.xlsx
│
├── figures/
│   ├── flow_curve.png
│   └── hollomon_fit.png
│
└── results/
    └── material_characterisation_results.csv

## Output

The project generates:

- Flow Curve
- Hollomon Fit
- Material Characterisation Parameters
- Results Summary Table
- Flow Curve Figures

## Conclusion

A flow curve was successfully generated from experimental upsetting-test data. Material characterisation was performed using the Hollomon equation, resulting in the determination of the strength coefficient K and strain-hardening exponent n.

The project demonstrates the application of Python for processing experimental metal-forming data and determining material parameters used in constitutive modelling and simulation applications.

## Author

Parth Menon

M.Sc. Materials Engineering

RWTH Aachen University