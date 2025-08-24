EXPERIMENT — DATA IMPORTING AND VISUALIZATION

OBJECTIVE
Introduce exploratory data analysis practices: importing or creating datasets, basic inspection and cleaning, and visual techniques to reveal distributions, trends, and relationships.

RATIONALE
Exploratory Data Analysis (EDA) establishes understanding of data quality and structure. Visual inspection uncovers skewness, outliers, missingness, and correlations that inform preprocessing and modeling decisions.

THEORY SUMMARY
	•	Histogram: shows distribution of a single numeric variable; useful for detecting skewness and modes.
	•	Scatter plot: visualizes relationship between two numeric variables and can indicate correlation or heteroscedasticity.
	•	Bar chart and pie chart: summarize counts or proportions for categorical variables.
	•	Correlation heatmap: shows pairwise linear correlation (Pearson r) among numeric features; helps spot multicollinearity.
	•	Derived features: creating additional features (for example, Salary derived from Income) can capture nonlinear or multiplicative effects.

DATA USED
Synthetic dataset created in the notebook containing Income, Age, Gender, and a derived Salary column. The notebook includes instructions to replace synthetic data with a CSV file.

STEP-BY-STEP PROCEDURE
	1.	Import libraries: numpy, pandas, matplotlib, seaborn.
	2.	Generate or load the dataset and inspect it with head, describe, and info.
	3.	Create derived features as needed.
	4.	Produce visualizations: histograms, scatter plot (Age vs Income), pie chart and bar chart for Gender, and a correlation heatmap.
	5.	Interpret findings and document observations relevant to downstream modeling.

HOW TO RUN
Open the notebook in Google Colab, upload any external dataset if used, and execute cells sequentially.

EXPECTED OUTPUT
	•	Histograms for Age and Income distributions.
	•	Scatter plot showing Age versus Income relationship.
	•	Pie and bar charts for gender distribution.
	•	Correlation heatmap for numeric variables.

PRACTICAL NOTES
	•	Use plt.tight_layout() to prevent label overlap.
	•	For very large datasets, sample before plotting.
	•	Consider log scaling for heavily skewed variables.
	•	Save important figures at high DPI for inclusion in reports.
