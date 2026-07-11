# 🎬 CineScope Analytics: Predicting Movie Success from IMDb Data

An end-to-end Data Science project that transforms raw IMDb movie data into actionable insights using Web Scraping, Data Analysis, Machine Learning, and Interactive Dashboarding.

---

## 📌 Project Overview

The entertainment industry generates massive amounts of movie-related data, but extracting meaningful insights from this data can be challenging.

This project demonstrates a complete real-world data science workflow by:

- Scraping movie data from IMDb
- Cleaning and preprocessing raw data
- Performing exploratory data analysis
- Building machine learning models to predict IMDb ratings
- Creating an interactive Power BI dashboard for business insights

The goal is to identify the factors that influence movie ratings and predict movie success using historical IMDb data.

---

## 🎯 Business Problem

Can movie characteristics such as:

- Genre
- Runtime
- Release Year
- Number of Votes
- Metascore
- Certification

be used to predict IMDb ratings and uncover the drivers behind successful movies?

---

# 🛠 Tech Stack

### Programming & Analysis
- Python
- Jupyter Notebook
- Pandas
- NumPy

### Visualization
- Matplotlib
- Seaborn
- Power BI

### Machine Learning
- Scikit-Learn
- Random Forest Regression
- Linear Regression
- Decision Tree Regression

### Web Scraping
- Requests
- BeautifulSoup
- Selenium
- IMDb GraphQL API

---

# 📂 Project Structure

```text
CineScope_Analytics
│
├── data
│   ├── raw
│   ├── processed
│   └── dashboard
│
├── notebooks
│   ├── phase1_scraping.ipynb
│   ├── phase2_cleaning.ipynb
│   ├── phase3_eda.ipynb
│   ├── phase4_modeling.ipynb
│   └── phase5_dashboard.ipynb
│
├── models
│
├── dashboard
│
├── reports
│
├── Images
│
└── requirements.txt
```

---

# 📊 Dataset Information

- Source: IMDb
- Records Collected: 1,000+
- Final Cleaned Records: 990
- Features: 21

### Important Features

- Release Year
- Runtime
- Genre
- Vote Count
- Metascore
- Certificate
- IMDb Rating
- Rating Category
- Decade
- Genre Count

---

# 🔄 Project Workflow

## Phase 1 – Web Scraping
- Extracted movie information from IMDb
- Collected 1,000+ records
- Stored raw data in CSV format

## Phase 2 – Data Cleaning & Preprocessing
- Removed duplicates
- Handled missing values
- Feature engineering
- Data transformation and standardization

## Phase 3 – Exploratory Data Analysis
- Genre analysis
- Rating trends
- Correlation analysis
- Outlier detection
- Distribution analysis

## Phase 4 – Machine Learning
Models Built:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

### Best Model
Enhanced Random Forest Regressor

Performance:

- RMSE: 0.462
- MAE: 0.334
- R² Score: 0.689

---

# 📈 Key Insights

### Top Drivers of Movie Ratings
- Vote Count
- Metascore
- Release Year
- Runtime

### Interesting Findings
- Movies with higher Metascores generally receive better IMDb ratings.
- Certain genres consistently achieve higher average ratings.
- Recent movies dominate the dataset.
- Audience engagement strongly influences movie ratings.

---

# 📊 Dashboard Features

The Power BI dashboard includes:

✅ KPI Cards

✅ Rating Trends

✅ Genre Analysis

✅ Movie Distribution by Decade

✅ Interactive Filters

✅ Drill-through Analysis

✅ AI Visuals

✅ Bookmarks & Sync Slicers

---

# 📸 Dashboard Preview

*(Add dashboard screenshots here)*

```markdown
![Dashboard](Images/dashboard.png)
```

---

# 🚀 Future Improvements

- Include Box Office collection data
- Integrate streaming platform information
- Deploy as a Streamlit application
- Build recommendation systems
- Predict commercial success in addition to ratings

---

# 🏆 Project Outcomes

This project demonstrates:

- Web Scraping
- Data Cleaning
- Exploratory Data Analysis
- Machine Learning
- Data Visualization
- Business Intelligence
- End-to-End Data Science Workflow

---

# 👨‍💻 Author

**Ananthakrishna Nair**


---

## ⭐ If you found this project interesting, feel free to star the repository.
