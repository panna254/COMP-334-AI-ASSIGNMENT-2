# Football Match Analysis

This repository contains a Jupyter notebook project that analyzes historical football match results from `results.csv`.

## Files Included

- `AI_assignment1.ipynb` - Jupyter notebook with data loading, analysis, and visualization.
- `results.csv` - Main dataset with match details such as date, teams, scores, tournament, city, and country.
- `goalscorers.csv` - Additional dataset with goalscorers information.
- `former_names.csv` - Additional dataset with former country/team names.
- `shootouts.csv` - Additional dataset with shootout match data.

## Project Overview

The notebook performs the following tasks:

1. Loads the match dataset using `pandas`.
2. Adds a `total_goals` column for each match.
3. Computes summary statistics such as:
   - total number of matches
   - earliest and latest match years
   - number of unique countries
   - most frequent home team
   - average goals per match
   - highest scoring match
   - total home vs away goals
   - most common total goals
   - home win percentage and home advantage insights
   - country with most wins
4. Visualizes the distribution of goals per match using `matplotlib`.

## Requirements

- Python 3.10+
- `pandas`
- `matplotlib`
- `seaborn`

## How to Run

1. Open `AI_assignment1.ipynb` in Jupyter Notebook or JupyterLab.
2. Run the notebook cells in order.
3. If necessary, install missing packages with:

```bash
pip install pandas matplotlib seaborn
```

## Notes

- Ensure the notebook kernel is using the same Python environment where packages are installed.
- If `results.csv` is not found, place it in the project root alongside the notebook.
