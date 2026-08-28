# Stack Overflow Developer Survey 2019 Analysis

An end-to-end exploratory data analysis of the Stack Overflow Developer Survey 2019 dataset (~88,000 respondents) using Python and pandas — uncovering patterns in developer salaries, language usage, job satisfaction, and career experience.

## 📊 What This Project Does

- Cleans and processes a large, real-world messy dataset (missing values, inconsistent types, multi-value fields)
- Explores relationships between compensation, professional experience, age, and job satisfaction
- Analyzes the most-used programming languages, frameworks, and tools among developers
- Visualizes findings with clear, annotated charts (including a salary/experience/age correlation matrix)
- Summarizes key insights in plain language

## 🔑 Analysis Overview

**1️⃣ Data Cleaning & Preparation**
- Handled missing values
- Processed multi-select columns using `split()` and `explode()`
- Simplified categorical columns for clearer analysis

**2️⃣ Basic Exploration**
- Total number of survey respondents
- Country-wise participation
- Average years of work experience
- Most commonly used programming languages

**3️⃣ Technology Usage Analysis**
- Programming languages popularity
- Platforms and tools used by developers
- Frequency analysis using bar charts

**4️⃣ Salary Analysis**
- Salary distribution using histograms
- Salary range binning (0–20k, 20–40k, 40–60k, etc.)
- Count of developers in each salary range
- Identification of salary spread and outliers

**5️⃣ Demographics Analysis**
- Age distribution of respondents
- Education level distribution
- Student vs professional participation

**6️⃣ Correlation Analysis**
- Correlation between salary & work experience, salary & age, and age & work experience
- Visualization using a correlation matrix heatmap

## 🔍 Key Insights

- Most developers fall into mid-level salary ranges, with a long tail of high earners
- Age and work experience show a strong positive correlation
- Salary has weak correlation with both age and experience at a global level
- External factors such as country, job role, and industry likely influence salary more than age or experience alone
- JavaScript and Python remain among the most widely used programming languages

## 🛠️ Tools & Libraries Used

- **Python** — core language
- **pandas** — data cleaning, transformation, and aggregation
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — data visualization
- **Jupyter Notebook** — analysis environment

## 📁 Project Structure

```
├── stackoverflow_2019_survey_analysis.ipynb   # Main notebook: cleaning, analysis, visualizations
├── results.csv                                 # Survey dataset
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 How to Run This Locally

1. Clone this repository:
   ```
   git clone https://github.com/YOUR_USERNAME/stackoverflow-2019-survey-analysis.git
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook:
   ```
   jupyter notebook
   ```
