# world-happiness-statistical-analysis
# Factors Associated with Life Satisfaction Across Countries

This project analyzes the factors associated with life evaluation across countries using data from the World Happiness Report 2025.

## Dataset

The dataset contains 2024 country-level observations from the World Happiness Report.

It includes life evaluation and six explanatory variables:

- Log GDP per capita
- Social support
- Healthy life expectancy
- Freedom to make life choices
- Generosity
- Perceptions of corruption

## Methods

The analysis includes:

- Data cleaning
- Missing-value analysis
- Outlier detection using the 1.5 × IQR rule
- Descriptive statistics
- Pearson correlation
- Data visualization
- Multiple linear regression
- Model evaluation
- Five-fold cross-validation

## How to Run the Code

Open the file `world_happiness_analysis.ipynb` in Google Colab and run the cells from top to bottom.

## Main Results

- Test MAE: 0.455
- Test RMSE: 0.573
- Test R-squared: 0.783
- Mean cross-validated R-squared: 0.815

## Data Source

World Happiness Report 2025, Wellbeing Research Centre, University of Oxford.

## AI Use

Generative AI was used to assist with understanding the project requirements, planning the statistical analysis, drafting explanatory text, and developing the initial Python code. The analysis was reviewed and executed by the student.
