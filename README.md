# Gaming Behavior & Player Engagement Analysis

This project provides a comprehensive analysis of player gaming behavior using **SQL**, **Python**, and **Machine Learning**. It explores the intersection of player demographics, engagement levels, and habits, utilizing high-fidelity visualizations and predictive modeling to derive actionable insights for game development and platform retention.

---

## 🚀 Key Features

* **End-to-End Data Pipeline:** Utilized **SQLite** for robust database management and **Pandas** for complex data cleaning, transforming raw Kaggle datasets into structured, queryable analytical models.
* **Predictive Engagement Modeling:** Deployed a **Random Forest Classifier** to segment players into distinct engagement tiers, enabling the prediction of user churn-risk based on playtime and achievement data.
* **Custom Algorithm Development:** Engineered a manually implemented **Logistic Regression** model from scratch using **Gradient Descent**, providing deep transparency into the mathematical weights influencing player behavior.
* **Behavioral Visualization:** Developed sophisticated heatmaps, stacked charts, and regression plots using **Seaborn** to quantify how demographics like Age and Location impact in-game purchase frequency.

---

## 🛠️ Technical Stack

* **Core Languages:** Python (NumPy, Pandas), SQL (SQLite)
* **Machine Learning:** Scikit-learn (Random Forest, Logistic Regression, Model Evaluation)
* **Data Visualization:** Matplotlib, Seaborn
* **Documentation:** LaTeX (GamingProj.tex) for academic-grade technical reporting

---

## 📊 Strategic Insights & Analysis

* **Monetization Analysis:** Identified high-value demographic segments through **SQL aggregation**, revealing specific age groups and regions with the highest propensity for in-game microtransactions.
* **Engagement Drivers:** Quantified the correlation between `PlayTimeHours` and `AchievementsUnlocked`, defining the "Flow State" thresholds necessary to maintain long-term player interest.
* **Genre Optimization:** Benchmarked retention rates across various genres, providing data-backed recommendations on session duration and difficulty scaling to optimize player lifetime value (LTV).

---

## 📁 Project Structure

```text
├── src/              # Core processing logic
│   └── script.py     # Main Python script for ETL and ML modeling
├── plots/            # Exported visualizations and trend analysis
│   └── visualizations/ # Targeted behavioral insight graphs
├── GamingProj.tex    # Formal LaTeX research paper and methodology
├── README.md         # Detailed project documentation
└── data/             # SQLite database housing player demographics and session stats