# Google Play Store App Insights Analysis – Python EDA

## Project Overview

This project explores the Google Play Store apps dataset to identify patterns in app ratings, popularity, user engagement, pricing, app size, content ratings, genres, and update activity. The analysis is based on the **App Insights Unlocked: A Data Analytics Challenge** assignment brief.

The work is implemented in a Jupyter Notebook using beginner-friendly Python and common data-analysis libraries. It focuses on answering business questions with descriptive statistics, grouping and aggregation, correlation analysis, and visualizations.

## Business Problem

A mobile-app company wants to understand what characteristics are associated with app success on the Google Play Store. The analysis aims to help stakeholders—including app developers, product managers, the marketing team, and senior management—understand user preferences and make better app development, product, and marketing decisions.

The project explores questions such as:

- Which app categories and genres attract the most installs?
- How are app ratings distributed, and which categories have higher average ratings?
- How do installs, reviews, app size, and price relate to ratings and popularity?
- How does the app market differ between free and paid apps?
- What patterns can be observed in app update activity?

## Objectives

- Understand the overall distribution of Google Play Store apps.
- Measure app ratings, installs, and review activity.
- Compare free and paid apps.
- Explore app performance across categories, genres, and content-rating groups.
- Examine relationships between app size, price, installs, reviews, and ratings.
- Explore update trends and the sentiment-related fields available in the prepared dataset.
- Communicate findings through charts and summary statistics.

## Dataset

The assignment brief references the [Google Play Store Apps dataset on Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps).

The notebook uses a **pre-cleaned dataset** with 10,357 rows and 26 columns. It expects the prepared CSV file to be named `googleplaystore_cleaned.csv`.

The assignment's data dictionary describes fields including:

| Column | Description |
|---|---|
| `App` | Name of the app |
| `Category` | App category |
| `Rating` | Average user rating (0–5 scale) |
| `Reviews` | Number of user reviews |
| `Size` | App size in the source data |
| `Installs` | Number of installs |
| `Type` | Free or Paid |
| `Price` | App price, where applicable |
| `Content Rating` | Age group for which the app is appropriate |
| `Genres` | App genre |
| `Last Updated` | Date the app was last updated |
| `Current Ver` | Current app version |
| `Android Ver` | Minimum Android version required |

The notebook also uses prepared or derived fields such as `Size_MB`, `Installs_Tier`, and sentiment-related measures. These are expected to be present in the cleaned CSV; the notebook does not recreate the full data-cleaning workflow.

## Tools and Libraries

- **Python** – analysis and scripting
- **Pandas** – data loading, filtering, grouping, and aggregation
- **NumPy** – numerical operations
- **Matplotlib** – charts and plots
- **Seaborn** – statistical visualizations
- **Jupyter Notebook** – interactive analysis environment

## Project Structure

A suggested GitHub repository structure is:

```text
app-insights-analysis/
│
├── eda01-app-insights-analysis-python.ipynb
├── googleplaystore_cleaned.csv   # Add the dataset separately if permitted
└── README.md
```

The CSV is not included in this repository by default. Add it to the project folder if you are permitted to redistribute it, or download it from the dataset source and keep it locally.

## Analysis and Questions Covered

The notebook is organized into three difficulty levels.

### A. Basic-Level Analysis

1. What is the average rating of apps?
2. How many unique app categories are there?
3. What is the distribution of app sizes?
4. How many free and paid apps are there?
5. What is the most common content rating?
6. What are the five most-installed apps?
7. How many apps have a rating of 4.0 or above?
8. What is the average number of reviews for free and paid apps?
9. What is the average app size for each category?
10. How many apps were last updated in 2018?

### B. Medium-Level Analysis

1. What is the correlation between installs and app rating?
2. Which categories have the highest average rating?
3. How does app price relate to average rating among paid apps?
4. How are ratings distributed across content-rating groups?
5. Which genres have the most apps with over one million installs?
6. What is the relationship between app size and installs?
7. Which apps have the highest number of reviews, and what are their ratings and installs?
8. How does content-rating distribution differ between free and paid apps?
9. Which five categories have the most installs?

### C. Advanced-Level Analysis

1. What are the ten highest-rated apps, and how do their reviews and installs compare?
2. What trends can be observed in app update activity over time?
3. How does average rating vary across install tiers?
4. What sentiment-related patterns are visible across app categories?
5. How do average app ratings vary by genre?

**Scope note:** The assignment PDF also proposes calculating the average time between consecutive app updates. That calculation is not implemented in the current notebook. The PDF describes sentiment analysis using review text if available; the notebook instead summarizes pre-existing sentiment measures and review-count fields in the prepared dataset. It does not perform new NLP analysis on raw review text.

## Visualizations

The notebook uses visualizations to support the analysis, including:

- Histogram of app sizes
- Bar chart comparing free and paid apps
- Scatter plot of installs versus ratings, with installs on a logarithmic scale
- Box plot of ratings by content-rating group
- Bar chart of genres with more than one million installs
- Scatter plot of app size versus installs, with installs on a logarithmic scale
- Bar chart comparing free and paid apps across content-rating groups
- Bar chart of the top five categories by installs
- Bar chart of average ratings by install tier
- Bar chart of app update counts by month
- Bar chart of average ratings by genre

## How to Run the Notebook

### 1. Clone or download the repository

```bash
git clone <your-repository-url>
cd app-insights-analysis
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Add the cleaned dataset

Place `googleplaystore_cleaned.csv` in the project folder, alongside the notebook.

### 4. Update the CSV file path

The notebook currently contains a Kaggle-specific file path. For local execution, change the `pd.read_csv()` line to:

```python
df = pd.read_csv("googleplaystore_cleaned.csv")
```

If you are running the notebook on Kaggle, keep or update the path to match the location of your attached dataset.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `eda01-app-insights-analysis-python.ipynb` and run the cells in order, starting with the library imports and dataset-loading section.

## Key Learning Outcomes

Through this project, the analysis demonstrates practice with:

- Reading CSV files into pandas DataFrames.
- Inspecting dataset structure and dimensions.
- Calculating averages, counts, unique values, and correlations.
- Filtering and sorting records.
- Grouping data and calculating aggregate metrics.
- Creating cross-tabulations with `pandas.crosstab()`.
- Working with datetime values and extracting year and month.
- Building histograms, bar charts, scatter plots, and box plots.
- Interpreting app-market metrics in the context of business questions.

## Important Notes and Limitations

- The notebook assumes the CSV has already been cleaned and prepared. It is an analysis notebook, not a complete raw-data cleaning pipeline.
- The prepared columns used by the notebook—such as `Size_MB`, `Installs_Tier`, and sentiment measures—must exist in the CSV.
- The dataset represents the fields and observations available in the supplied snapshot; results should not be interpreted as current Google Play Store market statistics.
- Correlation indicates association, not causation.
- Install counts in the source dataset may be represented as ranges or tiers in the original data; the analysis relies on the numeric/prepared `Installs` field in the cleaned dataset.
- Sentiment results are based on fields already present in the prepared dataset, not a new analysis of individual review text.

## Reference

- Assignment: *App Insights Unlocked: A Data Analytics Challenge* (provided PDF)
- Dataset: [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

---

*This project was completed as a Python EDA exercise to develop practical data-analysis skills and derive insights from app-store data.*
