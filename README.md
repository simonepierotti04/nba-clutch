# nba-clutch performance analysis

Do NBA players experience a drop of performance in field goal shooting during clutch moments?
This Data Science group project carried out at Case Western Reserve University had the purpose to answer this question
(this fork contains updated documentation and presentation assets for portfolio purposes).
A clutch moment is officially defined by NBA as the final five minutes of the game, when the score difference between the two teams is five points or fewer.
Data used in this project are play-by-play events from Kaggle.



METHODOLOGY:

- Load dataset
- Clean data and flag clutch events
- Extract made and missed field-goal attempts and classify shots as two-pointers or three-pointers
- Calculate player-level field-goal percentages and shot-type attempt rates in clutch and non-clutch situations
- Retain players observed in both situations with at least 25 clutch field-goal attempts
- Perform paired t-tests and estimate 95% confidence intervals for mean within-player differences. Observations missing the relevant metrics are excluded from each   comparison



RESULTS:

From more than 13.59 millions of events in the dataset, the extracted number of players with at least 25 field goal attempts is 1,031.
The following table summaries the results obtained about the drop of performance:
| Shot Type | Mean Shift (Clutch − Non-Clutch) | 95% Confidence Interval | Median Shift | Players Who Dropped |
| :--- | :---: | :---: | :---: | :---: |
| **Overall FG%** | **−3.60 pp** | [−3.97, −3.23] | −3.91 pp | 783 / 1,031 (75.9%) |
| **2-Point FG%** | **−2.84 pp** | [−3.31, −2.36] | −2.96 pp | 702 / 1,031 (68.1%) |
| **3-Point FG%** | **−4.52 pp** | [−5.32, −3.72] | −5.16 pp | 704 / 951 (74.0%) |



VISUALIZATIONS:

### Overall FG% Difference (Clutch − Non-Clutch)
![Overall FG% Difference](figures/hist_overall_fg_diff.png)

### 2-Point FG% Difference (Clutch − Non-Clutch)
![2PT FG% Difference](figures/hist_2pt_fg_diff.png)

### 3-Point FG% Difference (Clutch − Non-Clutch)
![3PT FG% Difference](figures/hist_3pt_fg_diff.png)



REPOSITORY STRUCTURE:
'''text
nba-clutch/
├── code/
│   ├── eda.py                 # Event processing and player-level aggregation
│   ├── stats_analysis.py      # Paired hypothesis tests and confidence intervals
│   └── visualizations.py      # Distribution plots
├── data/                     # Play-by-play CSV files
├── figures/                  # Generated histograms
└── output/                   # Player-level results
'''
