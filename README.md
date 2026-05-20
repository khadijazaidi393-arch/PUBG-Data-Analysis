# PUBG Match Data Analysis

Exploratory data analysis on a PUBG match dataset to uncover gameplay patterns and identify factors that influence winning placement.

---

## Overview

This project walks through the full data analysis pipeline — from raw data assessment and cleaning through to feature engineering, visualization, and player archetype classification. The goal is to understand what separates winning players from the rest by analyzing combat stats, movement behavior, and item usage.

---

## Dataset

- **File:** `pubg.csv`
- **Source:** PUBG match statistics (player-level)
- **Key columns:** `kills`, `damageDealt`, `headshotKills`, `walkDistance`, `rideDistance`, `swimDistance`, `boosts`, `heals`, `weaponsAcquired`, `matchType`, `winPlacePerc`

---

## Project Structure

```
├── codes.ipynb       # Main analysis notebook
├── pubg.csv          # PUBG match dataset
└── README.md
```

---

## Workflow

### 1. Data Assessment
- Checked dataset shape, data types, and null values
- Validated numeric columns for correct types
- Detected negative values and logical inconsistencies (e.g. `headshotKills > kills`)
- Filtered valid match types: `solo`, `duo`, `squad-fpp`
- Identified outliers using the IQR method across all numeric columns

### 2. Data Cleaning
- Coerced non-numeric values and dropped invalid rows
- Clamped negative values to zero
- Fixed rows where `headshotKills` exceeded `kills`
- Removed rows with missing `winPlacePerc`
- Capped outliers using IQR bounds (Winsorization)

### 3. Feature Engineering

| Feature | Description |
|---|---|
| `totalDistance` | Sum of walk, swim, and ride distance — proxy for activity level |
| `headshotRate` | Ratio of headshot kills to total kills — measures aim precision |
| `itemsUsed` | Sum of boosts and heals — indicates item dependency |
| `travelStyle` | Categorical: `walker`, `vehicle`, or `balanced` |
| `archetype` | Categorical: `aggressive`, `survivalist`, or `balanced` |

### 4. Analysis & Visualizations

- **Win % by Travel Style** — Bar chart comparing average `winPlacePerc` across walkers, vehicle users, and balanced players
- **Kill Distribution by Match Type** — Box plots of kill counts across solo, duo, and squad-fpp modes
- **Correlation Heatmap** — Seaborn heatmap showing feature correlations with `winPlacePerc`
- **Win % by Player Archetype** — Bar chart comparing mean win placement across aggressive, survivalist, and balanced archetypes

---

## Key Findings

- Players who predominantly walk have a higher average win percentage than those who rely on vehicles
- Total distance travelled and walk distance show strong positive correlation with winning placement
- Aggressive players (high kills/damage) and survivalists (high distance/items) both outperform balanced players on average
- Kill counts are distributed similarly across all three match types

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Usage

1. Place `pubg.csv` in the same directory as the notebook
2. Open `codes.ipynb` in Jupyter Notebook or JupyterLab
3. Run all cells in order
