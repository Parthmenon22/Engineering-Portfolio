# Advanced Tensile Test Data Analysis Using Python

## 1. Project Overview

This project develops a Python-based workflow for analysing experimental tensile-test data and determining the mechanical properties of engineering materials.

A total of 11 tensile-test datasets representing five metallic materials were analysed. The workflow processes experimental measurements, calculates mechanical properties, compares results with reported reference values, and evaluates differences between materials.

The project focuses on combining experimental mechanics, numerical analysis, data validation and Python automation.

## 2. Project Objectives

The main objectives are:

- Import and process experimental tensile-test data from Excel files.
- Calculate engineering stress and strain.
- Determine Young's modulus using linear regression.
- Calculate 0.2% offset yield strength.
- Determine ultimate tensile strength (UTS).
- Convert engineering stress-strain data into true stress-strain values before necking.
- Evaluate selected ductility and strain-energy properties.
- Compare mechanical properties across different materials.
- Investigate experimental variability and data-quality issues.
- Validate calculated properties against reference measurements.
- Generate engineering plots and export numerical results.

## 3. Materials and Dataset

The analysis includes 11 tensile-test specimens representing five engineering materials.

| Material | Number of Specimens |
|---|---:|
| AISI 1018 Steel | 2 |
| AISI 4130 Steel | 2 |
| Aluminium | 2 |
| Brass | 3 |
| Copper | 2 |
| **Total** | **11** |

### Data Source

**Dataset:** FAIR Train: Tensile Testing Data

**Repository:** Zenodo

**Publication Year:** 2026

**DOI:** https://doi.org/10.5281/zenodo.19007867

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The original dataset contains experimental tensile-test measurements and reference mechanical properties.

Each Excel workbook includes:

**Sheet1: Specimen Information**

- Initial specimen dimensions
- Initial and final cross-sectional areas
- Initial and final gauge lengths
- Reported mechanical properties

**Sheet2: Experimental Measurements**

- Load (N)
- Crosshead displacement (mm)
- Extensometer displacement (mm)
- Time (s)

The experimental data were obtained from the published dataset. The analysis and Python workflow developed in this project are independent implementations.

## 4. Tools and Technologies

The project was developed using:

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 5. Methodology

### 5.1 Data Import and Preprocessing

The experimental Excel files were imported using Pandas.

Specimen dimensions were extracted individually from each workbook to account for geometric differences.

The measurements were converted into numerical values and inspected for missing values, negative strain readings and potential discontinuities.

### 5.2 Engineering Stress and Strain

Engineering stress was calculated using:

σe = F / A0

Engineering strain was calculated using:

εe = ΔL / L0

where:

- F = Applied tensile force
- A0 = Initial cross-sectional area
- ΔL = Extensometer displacement
- L0 = Initial gauge length

### 5.3 Young's Modulus

Young's modulus was estimated using linear regression of selected engineering stress-strain measurements.

The quality of each regression was evaluated using the coefficient of determination (R²).

Different candidate elastic fitting intervals were investigated because a single stress interval did not provide reliable estimates for every specimen.

### 5.4 Yield Strength

The 0.2% offset method was implemented to estimate the proof strength of each specimen.

The intersection between the experimental stress-strain curve and the offset line was determined numerically.

### 5.5 Ultimate Tensile Strength

Ultimate tensile strength was calculated from the maximum engineering stress recorded during each test.

The calculated values were compared with the reference results provided in the original workbooks.

### 5.6 True Stress and True Strain

Engineering stress-strain measurements were converted into true stress-strain values before necking using the conventional uniaxial relationships.

The conversion was restricted to the pre-necking region because local cross-sectional measurements would be required for reliable post-necking true stress determination.

### 5.7 Statistical Analysis

The mechanical properties were grouped by material.

Mean values and sample standard deviations were calculated to compare:

- Young's modulus
- 0.2% offset yield strength
- Ultimate tensile strength

The statistical results describe variability among the available specimens.

## 6. Key Results

### 6.1 Automated Analysis

The Python workflow successfully processed all 11 tensile-test datasets.

The program automatically extracted specimen geometry, calculated engineering stress-strain values and generated mechanical-property summaries.

### 6.2 Yield Strength Validation

The automated 0.2% offset yield-strength calculations produced:

| Validation Metric | Result |
|---|---:|
| Number of specimens | 11 |
| Average percentage difference | 0.63% |
| Maximum percentage difference | 1.54% |

The results showed close numerical agreement with the reference yield strengths.

However, these values remain provisional because the calculations depend on the selected elastic modulus, strain-zero convention and numerical intersection method.

### 6.3 Young's Modulus Investigation

The analysis demonstrated that elastic fitting-region selection significantly affects the calculated Young's modulus.

Three specimens were investigated using alternative candidate fitting intervals.

| Specimen | Calculated E (GPa) | Reference E (GPa) | Difference |
|---|---:|---:|---:|
| Copper 1 | 99.10 | 102.79 | 3.59% |
| AISI 4130 Steel 1 | 192.57 | 276.95 | 30.47% |
| Brass 2 | 98.35 | 97.93 | 0.43% |

The investigated intervals improved agreement for Copper 1 and Brass 2.

A substantial discrepancy remained for AISI 4130 Steel 1.

These findings demonstrate the importance of validating fitting assumptions rather than relying exclusively on regression quality.

### 6.4 Material Strength Comparison

The calculated ultimate tensile strengths ranged approximately from 208.60 MPa to 486.16 MPa.

The AISI 4130 steel specimens exhibited the highest tensile strengths among the investigated materials.

Material comparisons were performed using stress-strain curves, mean mechanical properties and standard-deviation error bars.

## 7. Data Quality Assessment

The experimental measurements were examined for:

- Missing numerical values
- Negative engineering strain readings
- Potential extensometer discontinuities
- Differences between crosshead and extensometer measurements
- Sensitivity of Young's modulus to fitting-region selection

No missing values remained in the processed stress-strain columns.

Negative strain readings were identified in all 11 datasets.

A preliminary discontinuity check was performed using changes in consecutive extensometer measurements.

These checks were exploratory and do not constitute a complete experimental uncertainty assessment.

## 8. Project Outputs

The project generates engineering figures and numerical result tables.

### Figures

- Engineering stress-strain comparison of 11 specimens
- Material strength comparison with standard deviation
- Young's modulus validation
- 0.2% offset yield-strength validation

### Results

- Mechanical-property summary
- Material comparison statistics
- Young's modulus validation
- Yield-strength validation
- Data-quality summary

## 9. Project Structure

The project is organised as follows:

- Advanced Tensile Test Analysis.ipynb
- README.md
- data/
  - 11 experimental Excel files
- figures/
  - engineering_stress_strain_comparison.png
  - material_strength_comparison.png
  - youngs_modulus_validation.png
  - yield_strength_validation.png
- results/
  - mechanical_properties_summary.csv
  - material_comparison_statistics.csv
  - youngs_modulus_validation.csv
  - yield_strength_validation.csv
  - data_quality_summary.csv

## 10. How to Run the Project

1. Download or clone the repository.
2. Install Python and the required libraries.
3. Open the project folder in JupyterLab.
4. Ensure the 11 Excel files are available in the data folder.
5. Open Advanced Tensile Test Analysis.ipynb.
6. Run the notebook cells sequentially.
7. Review the generated figures and numerical results.

The workflow uses specimen-specific geometry extracted from the original experimental workbooks.

## 11. Limitations

The current analysis has several limitations:

- Young's modulus estimates depend on the selected elastic fitting intervals.
- Some modulus estimates differ substantially from reported reference values.
- Automated yield-strength calculations remain provisional.
- Extensometer measurements may contain noise or other measurement limitations.
- Only two or three specimens are available for each material.
- Measurement uncertainty has not been fully quantified.
- The workflow requires further validation before use in engineering design or material certification.

The reported results should therefore be interpreted as preliminary engineering estimates.

## 12. Future Improvements

Potential future developments include:

- Automated selection of physically meaningful elastic fitting regions.
- Improved strain-zero correction.
- More advanced experimental anomaly detection.
- Measurement uncertainty and error propagation analysis.
- Automated calculation of additional fracture and ductility properties.
- Improved validation against independently reported experimental results.
- Development of an interactive interface for new tensile-test datasets.
- Automated generation of technical PDF reports.

## 13. Conclusion

This project demonstrates the application of Python to experimental tensile-test data analysis and mechanical-property determination.

The developed workflow processes multiple specimens, calculates mechanical properties, evaluates experimental variability and compares numerical results with reference measurements.

The analysis also highlights the importance of measurement quality, appropriate fitting-region selection and engineering validation.

The project provides a foundation for further development of automated materials-testing and mechanical-characterisation tools.

## 14. Author

Parth Menon

M.Sc. Materials Engineering

Specialisation: Structural Integrity

RWTH Aachen University