# Predicting Airline Domestic Net Income Margins


**Introduction**

Research Question: To what extent can airlines' quarterly domestic net income margin be predicted using operational performance indicators, and which factors best predict changes in profitability?
We chose this research question as during a conversation about airline prices, Tiana and I wondered what exactly are the factors that make an airline profitable. We thought this was especially relevant given how high fuel costs have been recently. Our results indicate that Ridge Regression with airline-specific effects provides the strongest predictive performance, suggesting that accounting for differences between individual airlines is important when predicting profitability.

The data can be found and loaded at this google drive link: https://drive.google.com/drive/folders/1KuJbeqwkiuAIlRhh7n-hn31prsj_A8E4?usp=sharing

**Data Description**

For this project, we use quarterly financial and operational data from the Bureau of Transportation Statistics (BTS), specifically the T-100 Domestic Segment dataset and Form 41, Schedule P-1.2. Our analysis examines the relationship between airlines' domestic performance in operations and profitability. Rather than focusing on one airline, we include multiple U.S. carriers to compare patterns across airlines and account for differences between mainline and regional carriers. Our final cleaned dataset contains 354 airline quarter observations across 25 airlines, from 2023 Q1 to 2026 Q3. Our cleaning consisted of merging the datasets, removing one carrier whose data was not comparable (Everts Air Alaska), dropping one quarter with no reported flights, capping completion rates slightly above 100% at 100%, and excluding six airline-quarters with net margins beyond ±100%.

Our dependent variable is domestic net income margin, calculated by dividing domestic net income by domestic operating revenue and multiplying by 100 to make it a percentage. This measures profitability relative to the size of an airline's domestic operations.
We developed six operational predictors from the T-100 data:
1. Load Factor: Percentage of available seat capacity occupied by passengers.
2. Stage Length: Average distance flown, measured using available seat-miles divided by seats.
3. Aircraft Gauge: Average number of seats per completed departure.
4. Completion Rate: Percentage of scheduled departures that were completed.
5. Block Hours per Departure: Average gate-to-gate time per completed departure, from leaving the departure gate to arriving at the destination gate.
6. Ground Time Share: Proportion of block time spent on the ground rather than in the air.

We also included airline size, measured as the natural logarithm of available seat miles, a regional carrier indicator, and quarterly indicators to account for seasonal differences. 


**Models and Methods**

We first conducted exploratory data analysis to understand the distribution of domestic net income margins, compare regional and mainline carriers, examine trends over time, and explore relationships between operational indicators and profitability. We used histograms, boxplots, time series plots, and scatterplots to identify patterns that could inform our model selection.
We compared four predictive models against a benchmark model:
1. Baseline Model: Predicts each airline's margin using its margin from the same quarter in the previous year.
2. Linear Regression: Estimates a linear relationship between operational indicators and net income margin across all airlines.
3. Ridge Regression with Airline Effects: Uses regularization to reduce overfitting while incorporating airline-specific effects to account for differences between carriers.
4. Random Forest: Combines multiple decision trees to identify potentially complex and nonlinear relationships.
5. Gradient Boosting: Builds decision trees sequentially, with each tree attempting to improve on the predictions of the previous ones.

To evaluate predictive performance, we used a chronological train-test split rather than a random split. Models were trained on earlier quarters and tested on the final four quarters of the dataset, 2025 Q4 through 2026 Q3. 

We evaluated model performance using mean squared error (MSE), root mean squared error (RMSE), and R². To identify which predictors mattered most, we used permutation importance for the Ridge and gradient boosting models, which measures how much prediction error increases when each variable is randomly shuffled. We also ran a fixed-effects regression to examine how changes in operational indicators relate to changes in profitability within each airline, while accounting for seasonality.


**Results and Interpretation**

Ridge Regression with airline effects was the strongest-performing model, achieving an MSE of 155.9, an R² of 0.40, and an RMSE of approximately 12.5 percentage points. This outperformed the previous year baseline, which had an RMSE of approximately 16.5 percentage points.
The tree-based models also performed better than the baseline. Gradient Boosting achieved an R² of 0.26, while Random Forest achieved an R² of 0.22. On the other hand, Linear Regression performed worse than the baseline with an R² of -0.15.
These findings suggest that operational indicators can help predict airline profitability but a linear relationship across all airlines does not capture differences between carriers. However, the best model still leaves a substantial amount of variation unexplained. This is likely because net income is influenced by factors beyond operational performance, including fuel prices and one-time costs.

In terms of specific factors, we looked at the permutation importance results alongside a fixed-effects regression. Airline identity was by far the strongest predictor, which reflects differences in each carrier's business model, network, and cost structure. Among the operational indicators, measures of network and fleet structure (stage length, aircraft gauge, airline size, and block hours) were the most important. However, these indicators are highly correlated with each other, which makes it difficult to separate their individual effects. In the fixed-effects regression, block hours per departure was the only statistically significant predictor (p = 0.007), while load factor had a small positive effect that was borderline significant (p = 0.11). We also noted that measures like completion rate showed little relationship with profitability.


**Conclusion and Next Steps**

Overall, our analysis shows that operational performance indicators can predict quarterly domestic net income margins across U.S. airlines to a moderate extent. Ridge Regression with airline effects performed best, explaining 40% of the variation in unseen quarters with a typical error of about 12.5 percentage points, compared with 16.5 for the previous year baseline. This highlights the importance of accounting for differences between individual carriers when modeling profitability. Airline identity was the strongest predictor, and among the operational indicators, network and fleet structure carried the most signal, while reliability measures showed little relationship with margins.

There are some limitations to our analysis. Our sample only covers 15 quarters (2023–2026), and our test set covers four, so our accuracy estimates are uncertain. Several of our operational indicators are also highly correlated. We excluded six airline quarters with extreme margins, so our results describe normal operating periods rather than times of financial distress. Of note is that this is purely observational data, so our results show associations between these factors and profitability rather than causal effects.

In the future, we could incorporate additional market variables such as fuel prices or fares. A longer historical dataset could also help improve model reliability and capture a wider range of economic and industry conditions. We could also include each airline's previous margin as a predictor and model mainline and regional carriers separately, since their business models differ.
