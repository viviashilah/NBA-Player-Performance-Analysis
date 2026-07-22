# 🏀 NBA Player Performance Analysis

## 📌 Project Overview

This project analyzes NBA player performance data to evaluate scoring ability, shooting efficiency, team performance, and player contributions across multiple statistical metrics.

Using Exploratory Data Analysis (EDA) in Google Colab and an interactive dashboard in Google Looker Studio, this project provides insights that can support player evaluation, team performance assessment, and data-driven decision-making.

---

## 📂 Dataset

- **Dataset:** NBA Player Statistics Dataset
- **Source:** Kaggle
- **Records:** 582 player records
- **Features:**
  - Player
  - Team
  - Position
  - Games Played (GP)
  - Points (PTS)
  - Rebounds (TRB)
  - Assists (AST)
  - Field Goal Percentage (FG%)
  - Three-Point Percentage (3P%)
  - Free Throw Percentage (FT%)
  - Efficiency (EFF)
  - Other player performance statistics

---

## 🛠️ Tools & Technologies

- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Looker Studio
- Git & GitHub

---

## 📊 Dashboard Preview

![Dashboard Preview](images/dashboard.png)

The dashboard provides interactive insights into:

- Total Players
- Average Points
- Average Efficiency
- Team Performance
- Top Scorers
- Player Efficiency
- Shooting Performance
- Team Comparison
- Player Ranking

---

## ❓ Business Questions

This project answers the following questions:

1. Who are the highest-scoring players in the NBA?
2. Which players demonstrate the highest efficiency?
3. Is there a relationship between total points and player efficiency?
4. How do average shooting percentages compare across different shot types?
5. What relationships exist among key player performance metrics?
6. Which NBA teams have the highest average player efficiency?
7. How do players differ in terms of scoring and rebounding performance?
8. Which players deliver the best all-around performance based on multiple statistics?

---

## 🔍 Key Findings

- Luka Dončić recorded the highest total points among all players.
- Nikola Jokić achieved the highest overall efficiency rating.
- Higher-scoring players generally tend to have higher efficiency.
- Free Throw Percentage (FT%) had the highest average shooting accuracy, while Three-Point Percentage (3PT%) was the lowest.
- Points, rebounds, assists, and efficiency showed positive correlations, indicating that well-rounded players consistently perform across multiple metrics.
- Indiana Pacers recorded the highest average team efficiency.
- Players exhibit different performance profiles, highlighting diverse roles such as scorers, rebounders, and all-around contributors.

---

## 💡 Business Recommendations

Based on the analysis, the following recommendations are proposed:

- Evaluate players using multiple performance metrics rather than scoring alone.
- Prioritize player efficiency when making recruitment and roster decisions.
- Improve three-point shooting performance through targeted training programs.
- Use player archetype analysis to build balanced team compositions.
- Monitor team efficiency regularly to support coaching strategies and optimize player rotations.

---

## 📁 Repository Structure

```text
NBA-Player-Performance-Analysis/
│
├── dashboard/
│   ├── NBA_Dashboard.pdf
│   └── looker_studio_link.txt
│
├── data/
│   ├── raw/
│   │   └── nba_players.csv
│   └── processed/
│       └── nba_players_clean.csv
│
├── notebook/
│   └── NBA_Analysis.ipynb
│
├── images/
│   └── dashboard.png
│   └── score_analysis.png
│   └── shooting_analysis.png
│   └── correlation_heatmap.png
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/viviashilah/NBA-Player-Performance-Analysis.git
```

2. Open the notebook using **Google Colab**.

3. Upload the dataset (if it is not included in the repository).

4. Run all notebook cells to reproduce the analysis.

5. Open the Google Looker Studio dashboard using the provided link in:

```text
dashboard/
└── looker_studio_link.txt
```

---

## 📈 Dashboard Features

The interactive dashboard includes:

- KPI Cards
- Top Scorers
- Player Efficiency Ranking
- Shooting Percentage Comparison
- Team Performance Analysis
- Player Performance Distribution
- Correlation Analysis
- Interactive Filters by Team and Player

---

## 👤 Author

**Zulfianti Rahmawati Ashilah**

- Aspiring Data Analyst
- GitHub: https://github.com/viviashilah
- LinkedIn: https://linkedin.com/in/zulfianti-ashilah

---

⭐ If you find this project useful, feel free to star this repository!