# Food Delivery Business Performance — Data Visualization Portfolio

**Assignment:** Day 14 — Food Delivery Data Visualization Portfolio (100 marks)

## What's in this repo

- `Food_Delivery_Visualization_Portfolio.ipynb` — the full notebook: data
  loading, prep, 13 visualizations (line, bar, scatter, histogram, box,
  violin, count plot, and a correlation heatmap) built with Matplotlib and
  Seaborn against the real assignment dataset, each with a short written
  interpretation, plus a closing summary of findings.
- `Day14_Food_Delivery_Visualization_Dataset.csv` — the dataset from the LMS
  "Study Material" tab (each row is a daily order "batch" — a
  city/cuisine/order-channel/weather combination for a given date, with
  aggregated metrics for that batch).

## Visualizations included

1. Monthly orders & revenue over time (line plot, dual axis)
2. Total revenue by city (bar chart)
3. Orders & average order value by cuisine (bar charts)
4. Marketing spend vs. revenue (scatter + trend line)
5. Delivery time vs. customer rating (scatter + trend line)
6. Distribution of delivery times (histogram)
7. Delivery time by city (box plot)
8. Customer rating distribution by cuisine (violin plot)
9. Batch frequency by weather condition (count plot)
10. Delivery time & rating by weather (box plots)
11. Orders by channel, weekday vs. weekend (bar chart)
12. Discounts vs. repeat-customer % (bonus scatter)
13. Correlation heatmap of all numeric metrics

## How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Food_Delivery_Visualization_Portfolio.ipynb
```

Then: **Kernel → Restart & Run All** to regenerate every chart from scratch.

## Submitting

Push this repo (or a copy of it) to a **public** GitHub repository, then
paste the repo link into the LMS submission box.
