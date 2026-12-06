# 🏏 IPL Data Analysis

Exploratory data analysis of IPL cricket data (2008–2019) using Python, Pandas, NumPy, Matplotlib and Seaborn.

## 📊 Analyses Performed

### Batting
- **Top Run Scorers** — all-time leading run scorers, split into batting first vs chasing
- **Chasing vs Batting First** — which batsmen score noticeably more when chasing, and which when setting a target
- **Boundary Percentage** — batsmen who score the highest share of their runs in fours and sixes

### Bowling
- **Top Wicket Takers** — all-time leading wicket takers, split into bowling first vs defending

### Teams and Matches
- **Team Win Percentage** — win rates of all franchises (after fixing an inconsistent team name in the data)
- **Toss Impact** — does winning the toss help, and is batting or fielding first the better choice?
- **Powerplay Score vs Win Probability** — how a batting-first team's score in the first 6 overs changes its chance of winning

### Trends
- **Runs Per Over** — how scoring changes across the 20 overs

## 🔍 Key Insights
- Virat Kohli is the all-time leading run scorer in the data, followed by Suresh Raina
- SL Malinga leads all bowlers with 170 wickets, split almost evenly between bowling first (84) and defending (86)
- SP Narine scores 79.70% of his runs in boundaries, the highest among batsmen with 500+ runs
- RV Uthappa has the biggest gap in favour of chasing (800 more runs), AB de Villiers the biggest in favour of batting first (817 more)
- Toss winners win 51.98% of matches, only slightly better than a coin flip
- After winning the toss, teams that chose to field won 55.94% of their matches vs 45.73% for those that chose to bat
- Teams batting first win 44.31% of matches overall. A powerplay of 35–55 runs changes little (44–45%), 55–65 lifts it to 56.57%, and 65+ to 71.43% (only 35 matches). Under 35 drops it to 30.25%

## 🧹 Data Cleaning
- "Rising Pune Supergiant" and "Rising Pune Supergiants" were the same team under two spellings; standardised across `team1`, `team2`, `winner` and `toss_winner`

## 🛠️ Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, JupyterLab

## 📁 Dataset
[IPL dataset on Kaggle](https://www.kaggle.com/datasets/ramjidoolla/ipl-data-set)
- `matches.csv` — 756 matches
- `deliveries.csv` — 179,078 ball-by-ball records

## ▶️ How to Run
1. Download the dataset from Kaggle and place `matches.csv` and `deliveries.csv` in a `data/` folder
2. Open `notebooks/ipl_analysis.ipynb` in JupyterLab and run all cells
