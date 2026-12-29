# Beyond Bad Luck
## Analyzing Losing Streaks and Player Performance in Rainbow Six Siege

**DSA 210 – Data Science and Analytics | Term Project**

## 1. Project Overview

This project investigates whether losing streaks in Rainbow Six Siege occur in patterns consistent with random ordering and whether previous match outcomes and individual performance are associated with subsequent match results.

Using my personal gameplay history, I combined exploratory data analysis, statistical hypothesis testing, data visualization, and machine learning to investigate these relationships.

## 2. Motivation

As someone who has played Rainbow Six Siege, I have experienced situations where losing one match was followed by several consecutive losses. This made me wonder whether losing streaks occur randomly or whether previous losses are associated with changes in subsequent performance.

Competitive gaming players often describe frustration following consecutive losses as "tilt." Although psychological conditions cannot be directly measured using my dataset, statistical analysis can help identify observable patterns in gameplay performance.

## 3. Research Questions

- Does losing a match increase the probability of losing the next match?
- Are winning and losing sequences consistent with random ordering?
- Is losing streak length associated with individual player performance?
- Can historical match outcomes and individual performance predict subsequent match results?

## 4. Data Collection

The dataset was manually collected from my personal Rainbow Six Siege match history using R6 Tracker.

Since the required historical match-level data was not available to me in a downloadable CSV format, I manually organized the information into an Excel dataset.

| Dataset Information | Value |
|---|---|
| Total Matches | 158 |
| Wins | 75 |
| Losses | 83 |
| Overall Win Rate | 47.47% |
| Game Mode | Ranked |
| Data Period | March 11 – June 5, 2023 |

Data source: [R6 Tracker](https://r6.tracker.network/)

Dataset: [r6_matches.xlsx](r6_matches.xlsx)

## 5. Methodology

### Data Cleaning

- Checked missing values and duplicate observations.
- Converted match dates into datetime format.
- Sorted matches chronologically using match date and match order.

### Feature Engineering

Additional variables were created, including:

- Kill/Death Ratio
- Previous Match Result
- Losing Streak Length
- Losing Streak Group
- Previous Match Performance
- Rolling Win Rate over the Last Three Matches
- Rolling Average Kills and Deaths

Losing streak length was calculated using only matches preceding the current match.

### Exploratory Data Analysis

The analysis examined overall match outcomes, conditional probabilities, individual performance metrics, and win rates across different losing streak groups.

### Hypothesis Testing

Four statistical tests were conducted using a significance level of 0.05.

### Machine Learning

Logistic Regression and Random Forest were compared against a majority-class baseline.

A chronological 80/20 train-test split was applied, resulting in 124 training observations and 31 testing observations. Only historical information available before each predicted match was used as input.

## 6. Key Findings

### Previous Match Outcome

| Previous Result | Subsequent Win Rate | Subsequent Loss Rate |
|---|---:|---:|
| Loss | 49.40% | 50.60% |
| Win | 44.59% | 55.41% |

Contrary to the initial expectation, the observed probability of losing the next match was not higher following a loss.

### Losing Streak Analysis

| Losing Streak Group | Matches | Win Rate | Average K/D |
|---|---:|---:|---:|
| No Streak (0) | 75 | 45.33% | 0.64 |
| Short Streak (1–2) | 60 | 53.33% | 0.64 |
| Long Streak (3+) | 23 | 39.13% | 0.66 |

Long losing streaks were associated with a lower observed win rate than short losing streaks. However, average K/D ratios remained relatively stable across the three groups.

### Individual Performance

| Metric | No Streak | Short Streak | Long Streak |
|---|---:|---:|---:|
| Average Kills | 2.68 | 2.40 | 2.22 |
| Average Deaths | 4.83 | 4.58 | 4.61 |
| Average Assists | 1.29 | 1.45 | 1.52 |

Average kills decreased across losing streak groups, while average assists increased. These descriptive differences do not establish causality or statistical significance.

## 7. Statistical Hypothesis Testing

| Statistical Test | P-value | Decision |
|---|---:|---|
| Chi-Square: Previous Match Outcome | 0.5473 | Fail to Reject H0 |
| Wald-Wolfowitz Runs Test | 0.6083 | Fail to Reject H0 |
| Chi-Square: Losing Streak Groups | 0.4480 | Fail to Reject H0 |
| Kruskal-Wallis: K/D Ratio | 0.6349 | Fail to Reject H0 |

None of the four tests produced statistically significant results at the 5% significance level.

The results do not provide sufficient statistical evidence that previous match outcomes or losing streak lengths are associated with subsequent match outcomes or K/D performance.

The runs test also indicated that the observed sequence was consistent with random ordering. However, this does not prove that match outcomes are random.

## 8. Machine Learning Results

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Majority-Class Baseline | 51.61% | 0.3404 |
| Logistic Regression | 48.39% | 0.4561 |
| Random Forest | 38.71% | 0.3845 |

Neither machine learning model outperformed the majority-class baseline in terms of accuracy.

However, Logistic Regression achieved the highest Macro F1-score, indicating better balanced classification performance according to this metric.

Random Forest feature importance assigned the highest importance to recent average kills and deaths. Losing streak length ranked seventh among eight input features.

Given the limited predictive performance of Random Forest, these importance scores should be interpreted cautiously.

## 9. Limitations

- The dataset contains only 158 matches from a single player.
- Consecutive recorded matches are treated as a continuous sequence, including matches played on different days.
- Within-day match ordering requires verification against the original records.
- The losing streak group boundaries are exploratory analytical choices.
- Team performance, opponent skill, map information, and psychological conditions are unavailable.
- Consecutive observations may not be independent, limiting the interpretation of conventional statistical tests.
- The machine learning test set contains only 31 matches.
- The findings cannot be generalized to all Rainbow Six Siege players.

## 10. Conclusion

This project found descriptive differences in match outcomes and individual performance across losing streak groups. However, the statistical tests did not provide sufficient evidence of significant relationships under their respective assumptions.

Furthermore, historical performance variables did not provide sufficient predictive value to outperform a simple majority-class baseline in terms of accuracy.

Overall, losing streaks alone do not appear to be reliable predictors of future match outcomes within the analyzed dataset.

Rather than confirming the initial hypothesis, this project highlights the importance of using statistical evidence to evaluate assumptions about competitive gaming performance.

## 11. Future Work

Future research could include:

- Larger datasets and multiple players.
- Session-based losing streak analysis.
- Team and opponent performance indicators.
- Map-specific performance analysis.
- Psychological and behavioral variables.
- Time-series cross-validation.

## 12. Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Scikit-learn
- Google Colab
- Microsoft Excel
- GitHub

## 13. Project Files

- [Complete Analysis Notebook](Beyond_Bad_Luck_Analysis%20%281%29.ipynb)
- [Original Dataset](r6_matches.xlsx)

The analysis notebook contains all Python code, statistical tests, visualizations, machine learning models, and result interpretations.

## 14. Project Status

- [x] Research Question and Hypothesis Development
- [x] Data Collection
- [x] Data Cleaning
- [x] Feature Engineering
- [x] Exploratory Data Analysis
- [x] Data Visualization
- [x] Hypothesis Testing
- [x] Machine Learning
- [x] Model Evaluation
- [x] Final Conclusion

## 15. Key Visualizations

### Win Rate by Losing Streak Group

![Win Rate by Losing Streak Group](win_rate_by_streak.png)

### Individual Performance by Losing Streak Group

![Individual Performance by Losing Streak Group](performance_by_streak.png)

### Machine Learning Model Comparison

![Machine Learning Model Comparison](model_comparison.png)
