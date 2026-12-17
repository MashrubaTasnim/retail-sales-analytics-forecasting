# Retail Sales Analytics & Demand Forecasting

End-to-end analysis of the UCI Online Retail dataset (541,909 transactions, 2010-12-01 to 2011-12-09): data cleaning, SQL analysis, RFM customer segmentation, weekly demand forecasting and a Power BI data model.

**Tools:** Python (pandas, Google Colab), SQL, Power BI

## Key results

| Metric | Value |
|---|---|
| Rows after cleaning | 522,537 (9,288 cancelled rows saved separately) |
| Revenue | GBP 9,962,596 |
| Invoices | 19,770 |
| Known customers | 4,333 |
| Products | 3,798 |
| Mean / median order value | 503.92 / 302.20 |
| UK share of revenue | 84.7% |

## SQL findings (10 queries)

- 1,505 customers (34.7%) ordered only once.
- Customers with 11+ orders are 7.7% of customers but give 50.8% of known revenue.
- Top 10% of customers give 60.2% of known revenue.
- Product return rate is 2.31% after filtering (9.0% unfiltered, which is misleading).

## RFM segmentation

Rule-based RFM (reference date 2011-12-10, known revenue 8,452,604). K-means was not run.

| Segment | Customers | % customers | % revenue |
|---|---|---|---|
| Champions | 664 | 15.3 | 60.6 |
| Loyal | 950 | 21.9 | 19.3 |
| At Risk | 506 | 11.7 | 9.5 |
| Promising | 757 | 17.5 | 5.0 |
| Hibernating | 1,218 | 28.1 | 4.7 |
| Recent One-time | 238 | 5.5 | 0.9 |

## Demand forecasting

Weekly units, one week ahead. Train: 44 weeks. Test: 8 weeks from 2011-10-10. Method chosen on validation MAE and compared with a naive last-week baseline.

| Product | Chosen method | Test MAE | Naive MAE | RMSE | MAPE |
|---|---|---|---|---|---|
| 22423 | 4-week moving average | 41.9 | 93.8 | 55.2 | 23.2% |
| 85099B | Simple exponential smoothing | 408.9 | 705.9 | 518.3 | 38.9% |
| 21931 | 4-week moving average | 115.8 | 165.2 | 133.5 | 48.3% |

The forecasts beat the naive baseline but miss demand spikes. All test biases were negative, meaning the models over-forecast on average. For 21931, SES scored a lower test MAE (105.6), but the method was chosen on validation MAE and not switched after seeing the test result.

## Power BI

The star-schema data model is built (fact_sales, dim_product, dim_date) and reconciles with the Python results: total revenue 9,962,596 and all 13 monthly revenue totals match. Dashboard pages are in progress.

## Data

UCI Online Retail dataset: https://archive.ics.uci.edu/dataset/352/online+retail

The raw and cleaned transaction files are not stored here because of their size. Run the notebooks in order (01 to 06) in Google Colab to reproduce the outputs. Small result files (RFM table and forecast results) are included.

## Limitations

- Guest rows (no CustomerID) are 25.1% of rows and 15.2% of revenue, so customer analysis covers known customers only.
- Returns are not netted against sales.
- The data covers about one year, so seasonality is not proven.
- Only 8 test weeks were used, so forecast metrics are noisy.
- Sales are not true demand, because stock-outs are unknown.
- RFM thresholds are rules I chose.

## Author

Mashruba Tasnem, BSc in Computer Science and Engineering, IUBAT
