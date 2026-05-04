# 🏏 IPL Case Study Analysis

## 📌 Project Overview

This case study focuses on analyzing **team performance in the last overs (16–20)** of IPL matches.  
First the base is prepared upon Numpy, Matplotlib and Pandas.
The "death overs" are often the most crucial part of a T20 game, where batting teams aim to maximize runs and bowling teams try to restrict them.  
Our goal is to identify which teams consistently perform best during these overs.

---

## ⚙️ Tools & Libraries Used

1. **NumPy**
   - Used for numerical operations and handling arrays efficiently.
   - Provided the foundation for data manipulation and calculations.

2. **Pandas**
   - Used for data loading, cleaning, and transformation.
   - Allowed grouping, filtering, and aggregation of runs scored in overs 16–20.

3. **Matplotlib**
   - Used for visualizing team performances.
   - Created bar charts to compare total and average runs scored by teams in death overs.

---

## 📂 Dataset

- The analysis is based on **IPL ball-by-ball data** (CSV format).
- Typical columns include:
  - `match_id`, `inning`, `batting_team`, `bowling_team`, `over`, `ball`, `runs_off_bat`, `extras`, `total_runs`.

---

## 🚀 Steps in the Analysis

1. **Data Loading**
   - Imported the dataset using Pandas.

2. **Filtering Death Overs**
   - Selected overs 16–20 for analysis.

3. **Aggregating Runs**
   - Calculated total runs scored by each team in these overs.
   - Computed average runs per match for deeper insights.

4. **Visualization**
   - Plotted bar charts to compare team performances.
   - Highlighted both total and average runs in death overs.

---

## 📊 Key Insights

- Teams with strong finishers tend to dominate the last overs.
- Average runs per match in overs 16–20 provide a fairer comparison than total runs.
- Visualizations make it easy to spot consistent performers.

---

## ▶️ How to Run

1. Clone or download this repository.
2. Place the dataset (`matches.csv`) and ('deliveries.csv') in the project folder.
3. Open the Jupyter Notebook (`IPL_Death_Overs_Analysis.ipynb`).
4. Run all cells to reproduce the analysis and visualizations.

---

## 🎯 Future Work

- Extend analysis to **bowling performance** (which teams concede fewer runs in death overs).
- Compare **season-wise trends** to see how strategies evolved.
- Incorporate **player-level analysis** (finishers and death-over specialists).

---
