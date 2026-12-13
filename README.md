# Post-Pandemic Health Analysis

**Data Analysis & Visualization (DAV) Major Project** · Joshiitha Reddy, B24DS009 · B.Tech DSAI, IIT Bhilai

An end-to-end data analysis of a primary survey of ~100 people (collected at Aadarana Clinic and City Neuro Hospital) on how health changed after COVID-19 and vaccination. The project cleans messy free-text survey responses, groups respondents by age + gender, visualizes symptom, mental-health and lifestyle patterns, and uses K-Means clustering to find groups of health behavior.

## Project structure

```
B24DS009_Joshiitha_DAV_MajorProject/
├── post_pandemic_health_analysis.csv   # Raw survey data (100 responses)
├── DataCleaning.ipynb                  # Step 1: clean + feature engineering -> cleaned_data.csv
├── cleaned_data.csv                    # Output of step 1 (input to steps 2 and 3)
├── Visualizations.ipynb                # Step 2: EDA, descriptive stats, charts
├── ml.ipynb                            # Step 3: K-Means clustering + PCA
├── B24DS009_Project.pptx               # Presentation (11 slides)
└── ACM_Conference_Proceedings_...pdf   # Research-paper style write-up (ACM template)
```

## What each notebook does

### 1. `DataCleaning.ipynb`
- Loads the raw CSV, strips column names, fills missing values with `"Unknown"`, drops the `Timestamp` column.
- Standardizes `Gender` (`m`/`f` -> `male`/`female`).
- Builds a **`Category`** feature combining age group and gender (e.g. *Teen Boy, Adult Female, Middle Age Male, Elderly Female*) using a custom function.
- Cleans the free-text **`Symptoms`** column: splits multi-symptom entries on `;`, lowercases, fixes spelling (`cholestrol` -> `cholesterol`), removes repeated words (`pain pain` -> `pain`) with regex, maps variants to standard labels (e.g. anything containing "joint pain" -> `joint pain`), and removes duplicates per person.
- Produces a list-valued **`Symptoms_processed`** column and saves `cleaned_data.csv`.

### 2. `Visualizations.ipynb`
| Analysis | Chart / method |
|---|---|
| Overall health vs. pre-COVID, by Category | Stacked bar (Plotly) |
| Overall health distribution | Pie chart (Plotly) |
| Stress level mean / median / mode | Descriptive statistics (pandas) |
| First appearance vs. reappearance of symptoms | Overlaid histogram (Plotly) |
| Stress, depression, patience loss by Category | Grouped bar (Plotly, `groupby` + `melt`) |
| Symptoms vs. Category | Heatmap (Seaborn, `crosstab`) |
| Symptom count vs. vaccine doses | Violin plot (Seaborn) |
| Exercise / diet / treatment effectiveness by Category | Grouped bar (Matplotlib) |

### 3. `ml.ipynb`
- Encodes exercise, diet and treatment answers as binary features and combines them with stress level.
- Runs **K-Means (k=3)** to cluster respondents by health behavior.
- Reduces to 2 components with **PCA** and plots the clusters.

## Key findings
- Many respondents reported new symptoms (fatigue, stress, joint pain, hormonal imbalance) after the pandemic.
- Symptoms were often not stable: they appeared (~9 months), disappeared, and reappeared (~18 months) for many people.
- More vaccine doses were associated with more reported symptoms in this sample (a correlation in a small survey, not a causal claim).
- Middle-aged males reported the highest stress/depression/patience-loss scores.
- Respondents who kept up exercise, diet and treatment reported better recovery.

## How to run

**Requirements:** Python 3.9+ and Jupyter.

```bash
# 1. (optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. install dependencies
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter

# 3. start Jupyter from the project folder
cd B24DS009_Joshiitha_DAV_MajorProject
jupyter notebook
```

Run the notebooks **in this order** (all files must stay in the same folder, since paths are relative):

1. `DataCleaning.ipynb` -> *Run All* (reads `post_pandemic_health_analysis.csv`, writes `cleaned_data.csv`)
2. `Visualizations.ipynb` -> *Run All* (reads `cleaned_data.csv`)
3. `ml.ipynb` -> *Run All* (reads `cleaned_data.csv`)

A ready-made `cleaned_data.csv` is included, so steps 2 and 3 work even without re-running step 1.

## Tech stack
Python · pandas · NumPy · Matplotlib · Seaborn · Plotly · scikit-learn (K-Means, PCA) · regex · Jupyter

## Data note
The dataset contains names of survey respondents. If you publish this repository publicly, remove or anonymize the `Name` column first.
