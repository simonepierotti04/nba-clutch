# NBA-CLUTCH PERFORMANCE ANALYSIS

Do NBA players experience a drop in performance in field goal shooting performance during clutch moments?
This Data Science group project carried out at **Case Western Reserve University** aims to answer this question.
(This fork contains updated documentation and presentation assets for portfolio purposes).

A clutch moment is officially defined by NBA as the final five minutes of the 4th quarter or overtime, when the score difference between the two teams is five points or fewer.
Data used in this project consists of historical play-by-play events sourced from Kaggle.

## Methodology:
- Load the raw play-by-play dataset
- Clean data and flag clutch events
- Extract made and missed field-goal attempts and classify shots as two-pointers or three-pointers
- Calculate player-level field-goal percentages and shot-type attempt rates in clutch and non-clutch situations
- Retain players observed in both situations with at least 25 clutch field-goal attempts
- Perform paired t-tests and estimate 95% confidence intervals for mean within-player differences      (excluding observations missing the relevant metric for each comparison).

## Results:

Across more than **13.59 million events** in the dataset, filtering to players with at least **25 clutch field-goal attempts** yields **1,031 qualified players**.
The following table summarizes the observed drop in shooting efficiency:

| Shot Type | Mean Shift (Clutch − Non-Clutch) | 95% Confidence Interval | Median Shift | Players Who Dropped |
| :--- | :---: | :---: | :---: | :---: |
| **Overall FG%** | **−3.60 pp** | [−3.97, −3.23] | −3.91 pp | 783 / 1,031 (75.9%) |
| **2-Point FG%** | **−2.84 pp** | [−3.31, −2.36] | −2.96 pp | 702 / 1,031 (68.1%) |
| **3-Point FG%** | **−4.52 pp** | [−5.32, −3.72] | −5.16 pp | 704 / 951 (74.0%) |

## Visualization:

Overall FG% Difference (Clutch − Non-Clutch)
![Overall FG% Difference](figures/hist_overall_fg_diff.png)

2-Point FG% Difference (Clutch − Non-Clutch)
![2PT FG% Difference](figures/hist_2pt_fg_diff.png)

3-Point FG% Difference (Clutch − Non-Clutch)
![3PT FG% Difference](figures/hist_3pt_fg_diff.png)

## Repository Structure:

```text
nba-clutch/
├── code/
│   ├── eda.py              # Event processing and player-level aggregation
│   ├── stats_analysis.py   # Paired hypothesis tests and confidence intervals
│   └── visualizations.py   # Distribution plots
├── data/                   # Play-by-play CSV files
├── figures/                # Generated histograms
└── output/                 # Player-level results
```

## How to Run:

1. Install dependencies: `pip install pandas numpy scipy matplotlib`
2. Run the scripts in order:
   ```bash
   python code/eda.py
   python code/stats_analysis.py
   python code/visualizations.py
   ```
