# Elevate Labs AI & ML Internship — Task 2
## Exploratory Data Analysis (EDA)

### Objective
Understand data using descriptive statistics and visualizations.

### Dataset
This project uses the **same synthetic Titanic-inspired practice dataset as Task 1**, copied from the Task 1 GitHub repository. It contains 250 rows and 9 columns. It is not the original Titanic passenger manifest.

### Tools
- Python
- Pandas
- Matplotlib
- Seaborn
- Plotly

### Work performed
1. Inspected dataset dimensions, data types, and missing-value counts.
2. Generated count, mean, median, standard deviation, minimum, maximum, and quartiles.
3. Created histograms and boxplots for numerical features.
4. Used a pairwise scatter matrix and correlation heatmap to explore feature relationships.
5. Compared sample survival rates by sex and passenger class, and mean fare by passenger class.
6. Flagged potential Fare anomalies using the Interquartile Range (IQR) rule.
7. Created an interactive Plotly scatterplot and saved summary tables under `outputs/`.

### Missing values in the raw dataset
- Age: 29
- Fare: 5
- Embarked: 7

### How to run
1. Install the dependencies: `pip install -r requirements.txt`.
2. Open `Task_2_Exploratory_Data_Analysis.ipynb` in Google Colab or Jupyter.
3. Keep `data/titanic_sample.csv` in the `data/` folder alongside the notebook.
4. In Colab, select **Runtime → Run all**.

### Important note
This is a synthetic practice dataset. Patterns must not be generalized to real Titanic passengers. Correlation does not prove causation. Potential outliers are flagged for investigation, not automatically removed.

### Outputs
When the notebook is run, it creates:
- `outputs/summary_statistics.csv`
- `outputs/correlation_matrix.csv`
- `outputs/feature_level_findings.csv`
