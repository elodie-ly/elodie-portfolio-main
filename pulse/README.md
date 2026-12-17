# Pulse | 5G Business Analytics & Decision Support

[Launch English demo](https://elodie-ly.github.io/elodie-portfolio-main/pulse/) · [中文演示](https://elodie-ly.github.io/portfolio_Liu_Yunyi/pulse/) · [中文说明与代码](https://github.com/elodie-ly/portfolio_Liu_Yunyi/tree/main/pulse) · [Portfolio](https://elodie-ly.github.io/elodie-portfolio-main/)

Yunyi (Elodie) Liu · Independent prototype developed with AI assistance. All data is synthetic. No telecom operator records are used.

## What can a flat revenue curve hide?

1. Open December 2025. Revenue across Hunan fell just 0.06% month over month. Sort the 14 regions by anomaly score or ask **Highest churn**.
2. Choose **Explore Yueyang**. Churn reached 3.16%, up 1.73 percentage points. Of the roughly CNY 1.44 million revenue decline, about CNY 1.39 million corresponds to lower average revenue per user (ARPU). Check plan changes and discounts before inferring a cause.
3. Set the recovery slider to 15%. The scenario retains 1,152 subscribers, representing about CNY 59,252 next month at unchanged ARPU. This excludes intervention costs and natural returns.

Click a metric for the year-over-year trend. The language switch preserves region, month, metric and recovery rate. CSV exports all clean records in base units. Export report opens the browser print dialog for PDF saving.

## Run and verify

Open `index.html` in a modern browser. The dashboard runs offline without credentials. Switching languages uses the other portfolio website.

From this directory, optionally rebuild with Python 3 and test with Node.js. No extra packages are needed.

```sh
python3 build.py
node verify.js
```

Python generates 339 rows. SQLite removes two duplicates and one invalid row. The script writes raw.csv and clean.csv and updates the embedded 336 rows covering 14 regions over 24 months. Fields are month, city, opening subscribers, additions, losses and revenue in CNY. December 2025 totals are CNY 150,275,252 and 2,640,718 closing subscribers.

## Model and limits

The browser standardizes churn, month-over-month ARPU growth and net subscriber growth using earlier months. It flags mean distances to five nearest neighbors above the 95th percentile of historical leave-one-out scores. Simulated anomalies demonstrate the workflow. Predictive accuracy on real data is unknown.

Revenue decomposition applies the previous ARPU to volume change and the current average subscriber count to price change. Rounded figures may differ slightly. Queries use local keyword rules without a language model.
