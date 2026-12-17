# Sridhar R

I’m a B.Tech student in Artificial Intelligence and Data Science at Shreenivasa Engineering College. I use Python, SQL and Excel to study how teams can make better decisions about promotional offers, inventory and customer retention.

My goal is to lead data science teams. I start each project by defining the decision, choosing a baseline and identifying what evidence would change my recommendation.

[LinkedIn](https://www.linkedin.com/in/sridhar-r-688103325/) · [Decision dashboard](https://github.com/sridhar0709/lead-data-science-lab) · [All repositories](https://github.com/sridhar0709?tab=repositories)

## Three decisions I tested

The [Lead Data Science Lab](https://github.com/sridhar0709/lead-data-science-lab) brings these studies together in an interactive dashboard. Change the offer cost, forecast target or tolerance for model deterioration to see when each recommendation changes. All three studies use synthetic data.

### [Should we launch the offer?](https://github.com/sridhar0709/offer-experiment)

**Hold the rollout.** In a randomised experiment with 40,000 simulated users, conversion rose by 1.23 percentage points. The offer needed a 0.60-point lift to break even. The lower end of the 95% confidence interval was 0.584 points, so I’d run a follow-up experiment before committing the budget.

### [Which forecast should guide inventory?](https://github.com/sridhar0709/demand-forecasting)

**Pilot the new forecast.** A ridge regression model using trend and weekly seasonality beat a forecast that repeated the previous week in all five test periods. I’d track stockouts and excess inventory separately during the pilot because the two errors have different costs.

[![Mean absolute error fell from 13.33 to 9.85 units per day, a 26.1% reduction across five 28-day test windows.](forecast.svg)](https://github.com/sridhar0709/demand-forecasting/blob/main/results.json)

### [When should automated scoring stop?](https://github.com/sridhar0709/model-drift-monitoring)

**Pause scoring and review cases manually.** A change in the input distribution triggered an investigation. Once outcomes arrived, ROC AUC had fallen from 0.826 to 0.534 and Brier loss had more than doubled. I’d check the data pipeline and labels before testing a replacement on a later cohort.

## More selected work

| Project | What I built and checked |
| --- | --- |
| [Customer churn analysis](https://github.com/sridhar0709/customer-churn-analysis) | A logistic regression model and retention dashboard for 3,000 synthetic subscribers. On 750 held-out customers, ROC AUC was 0.795 and Brier loss was 0.145. |
| [Sales analytics dashboard](https://github.com/sridhar0709/Sales-Data-Analysis-Dashboard) | A SQL, Python and Excel analysis of 8,842 simulated orders across four regions. I reconciled revenue totals and checked profit against revenue minus cost on each row. |
| [Air quality regression](https://github.com/sridhar0709/Air-Quality-index-using-ML) | A Streamlit app that compares a random forest with a median baseline on the last 20% of uploaded records. A test checks that changing held-out labels leaves predictions unchanged. |
| [ScamAI Android](https://github.com/sridhar0709/ScamAI-Android) | An Android app with on-device screenshot text recognition. Users can review extracted text before scanning and keep the analysis offline. |

## Connect

I’m interested in data science and analytics opportunities, especially projects involving experimentation, forecasting or model evaluation. [Get in touch on LinkedIn](https://www.linkedin.com/in/sridhar-r-688103325/).
