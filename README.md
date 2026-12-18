# Diabetes Exploratory Data Analysis

Exploratory analysis of the Pima Indians Diabetes dataset: 768 patients, eight clinical
measures (pregnancies, glucose, blood pressure, skin thickness, insulin, BMI, diabetes
pedigree function and age) and a diabetes outcome. The notebook looks at how each measure
differs between patients with and without diabetes and how the measures relate to each other.

## What the notebook covers

* Summary statistics and a first look at the data
* Pair plot of every feature, colored by outcome
* Correlation heatmap
* Joint and regression plots of glucose, insulin and skin thickness
* Box plots comparing glucose, insulin and skin thickness by outcome

## Tech stack

Python, pandas, seaborn, matplotlib, Jupyter.

## Running it

1. Install the libraries: `pip install -r requirements.txt`
2. Save the dataset as `data/diabetes.csv` (the dataset is not included in this repository).
3. Open `Diabetes Notebook P3.ipynb` in Jupyter and run all cells.

## Author

Steven Gonçalves, data scientist. Portfolio: [srgportfol.io](https://srgportfol.io).
