# DSA210-Beyond-Bad-Luck
A data-driven analysis of my Rainbow Six Siege match history to explore whether losing streaks occur randomly or follow a statistical pattern, and how previous losses relate to individual performance.
# DSA210-Project

# Analyzing Losing Streaks and Player Performance in Rainbow Six Siege

For my DSA210 Term Project, I want to investigate the relationship between consecutive match outcomes and individual player performance in Rainbow Six Siege using my personal historical gameplay data. Through a data-driven approach, I aim to understand whether losing streaks are random or whether previous match results are associated with future outcomes and changes in individual performance.

## Motivation

Competitive online games require concentration, decision-making, teamwork, and individual performance. As someone who has played Rainbow Six Siege, I have experienced situations where losing one match was followed by several consecutive losses. This made me wonder whether these losing streaks occur randomly or whether there is a measurable relationship between previous match outcomes and subsequent performance.

Players often describe this experience as "tilt," a situation in which frustration may negatively affect their gameplay. Although psychological factors cannot be directly measured using my dataset, statistical analysis can help identify whether there are observable performance patterns during losing streaks.

To summarize, with this project I hope to:

- Investigate whether losing a match increases the probability of losing the next match.
- Understand the relationship between losing streak length and individual player performance.
- Analyze whether individual performance changes as more matches are played throughout the day.
- Compare performance indicators such as kills, deaths, assists, and K/D ratios between winning and losing matches.
- Explore whether previous match outcomes and performance indicators can be used to predict subsequent match results.

## Project Goal

**Null Hypothesis (H₀):** There is no statistically significant relationship between previous match outcomes and subsequent match outcomes.

**Alternative Hypothesis (H₁):** There is a statistically significant relationship between previous match outcomes and subsequent match outcomes.

The main goal of this project is to investigate whether consecutive losses in Rainbow Six Siege are independent events or whether previous match outcomes are associated with future results.

In addition to match outcomes, I aim to examine how individual performance changes during losing streaks. By analyzing different performance indicators, I hope to identify patterns that may explain why losing streaks occur and whether performance tends to decrease as consecutive losses accumulate.

Through statistical analysis, data visualization, and potentially machine learning methods, this project aims to provide a better understanding of performance patterns in competitive gaming.

## Data Sources and Collection

The primary data source for this project is my personal Rainbow Six Siege match history, obtained from R6 Tracker.

One of the main challenges I encountered during the data collection process was accessing historical match data in a downloadable format. Since I could not obtain the required match-level data directly as a CSV file, I manually collected the information from my historical match records and organized it into an Excel dataset.

The dataset currently consists of 158 ranked matches played between March 11 and June 5, 2023. Only ranked matches were included to maintain consistency, since different game modes may have different competitive environments and gameplay conditions.

The main variables collected for this project include:

- Match ID
- Match date
- Match order
- Match result (Win/Loss)
- Match score
- Kills
- Deaths
- Assists
- Kill/Death ratio (K/D)
- Headshot percentage (HS%)

Additional variables will be created during the feature engineering process, such as previous match result, consecutive losses, consecutive wins, and the number of matches played throughout the day.

Data source: [R6 Tracker](https://r6.tracker.network/)

## Data Analysis

To analyze the data for this project, I plan to follow several steps:

1. **Data Cleaning:** I will check the dataset for missing values, duplicate observations, inconsistent records, and potential errors that may have occurred during manual data collection.

2. **Feature Engineering:** I will create additional variables representing previous match outcomes, losing streak length, winning streak length, and match order within each day.

3. **Exploratory Data Analysis (EDA):** I will use descriptive statistics to examine overall win rates, losing streak distributions, and individual performance indicators. Visualizations such as histograms, box plots, bar charts, and line graphs will be used to identify potential patterns.

4. **Probability Analysis:** I will calculate the conditional probability of losing a match after a previous loss and compare it with the probability of losing after a previous win.

5. **Hypothesis Testing:** I will investigate the relationship between consecutive match outcomes using chi-square analysis as an initial exploratory test. I will also consider t-tests or other appropriate statistical methods to compare individual performance under different conditions, taking into account the dependence between consecutive observations.

6. **Machine Learning:** If the dataset is suitable, I will explore machine learning methods such as Logistic Regression and Random Forest to investigate whether information available before a match can help predict its outcome.

7. **Interpretation:** I will evaluate the findings and discuss whether the observed patterns support the initial hypotheses.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Microsoft Excel
- GitHub

## Limitations and Future Work

There are several limitations to this project. Firstly, the dataset consists entirely of my personal gameplay history. Therefore, the findings may not represent the behavior or performance of other Rainbow Six Siege players.

Secondly, Rainbow Six Siege is a team-based competitive game, meaning that match outcomes depend not only on individual performance but also on teammates, opponents, communication, and other external factors. These variables are not directly available in my dataset.

Another limitation is that exact match timestamps and psychological conditions are not available. Although changes in performance throughout the day can be analyzed, it is difficult to determine whether these changes are caused by fatigue, frustration, or other factors.

In future research, this project could be expanded by collecting data from multiple players, including additional gameplay variables, and examining longer periods of match history. This could provide a broader understanding of losing streaks and performance patterns in competitive online games.

## Expected Outcomes

Through this project, I expect to gain a better understanding of the relationship between consecutive match outcomes and individual player performance.

Regardless of whether the results support the alternative hypothesis, the project aims to demonstrate how personal gaming data can be used to investigate behavioral and performance-related questions through statistical analysis and data science methods.

## Project Status

- [x] Project topic selection
- [x] Research question and hypothesis development
- [x] Data collection
- [ ] Data cleaning
- [ ] Feature engineering
- [ ] Exploratory data analysis
- [ ] Hypothesis testing
- [ ] Machine learning exploration
- [ ] Final conclusions
