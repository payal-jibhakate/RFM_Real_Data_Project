# RFM Customer Segmentation and Win-Back Plan

Which customers should a retailer spend its discount budget on? This project segments 5,839 real customers using RFM analysis, then attaches an action and an estimated revenue impact to every segment.

![Dashboard](images/dashboard.png)

## Business Problem
A marketing team has a limited coupon budget. Sending a discount to everyone wastes money, because some customers would buy anyway and some are gone for good. RFM (Recency, Frequency, Monetary) separates customers into groups so each group gets the right action.

## Data
- **Source:** [Online Retail II (UCI)](https://archive.ics.uci.edu/dataset/502/online+retail+ii), real transactions of a UK online gift retailer
- **Period:** 1 Dec 2009 to 9 Dec 2011
- **Size:** 1,067,371 rows, 8 columns (Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country)
- **Analysis date:** 10 Dec 2011 (one day after the last transaction). Recency is measured from this date, not from today.

The raw file is not included in this repo because of its size. Download it and place it in `data/online_retail_II.csv` to reproduce the results.

## Data Cleaning
| Step | Rows removed | Why |
|---|---|---|
| Missing Customer ID | 243,007 | Guest purchases cannot be linked to a customer |
| Cancelled invoices (start with C) | 18,744 | The purchase did not happen |
| Quantity or Price <= 0 | 71 | Errors and adjustments |
| Non-product codes (postage, bank charges, manual entries) | 2,917 | Not real customer purchases |
| Exact duplicate rows | 26,055 | Same row recorded twice |
| Orders that were later cancelled | 6,089 (£543,449) | Matched each cancellation to the latest earlier order with the same customer, product, quantity and price |

**Result:** 1,067,371 rows reduced to 770,488 rows, covering 5,839 customers and £16.5M revenue.

The last step matters. One customer showed £77,353 spent, but that order was cancelled. After the fix the same customer shows £169.

## Method
1. **Clean** the transactions (table above) with pandas
2. **Build the RFM table**, one row per customer:
   - Recency = days between the analysis date and the customer's last purchase
   - Frequency = number of unique invoices (orders), not rows
   - Monetary = total spend (Quantity x Price)
3. **Score** each metric from 1 to 5 using quintiles (5 = best). Recency is reversed because fewer days is better
4. **Segment** customers with business rules on the scores
5. **Plan actions** per segment and estimate the revenue impact in three scenarios
6. **Visualise** the results in a one-page Power BI dashboard

### Segment rules
| Segment | Rule (R, F, M scores) |
|---|---|
| Champions | R >= 4, F >= 4, M >= 4 |
| Loyal | R >= 3, F >= 4 |
| New Customers | R = 5, F = 1 |
| Potential Loyalists | R >= 4, F <= 3 |
| At Risk | R <= 2, F >= 3 |
| Lost | R <= 2, F <= 2 |
| Need Attention | Everyone else |

Rules are checked in this order and the first match wins.

## Key Findings
1. **Champions are 21.9% of customers but bring 69.1% of revenue.** Protecting them matters most.
2. The top 20% of customers by spend bring **76.7%** of revenue.
3. **At Risk:** 824 customers, 370 days silent on average, £1,430,053 spent in the past. The best target for a win-back offer.
4. **Lost customers are 25.9% of customers but only 3.9% of revenue**, so a low-cost email is enough.

| Segment | Customers | % of customers | % of revenue |
|---|---|---|---|
| Champions | 1,278 | 21.9 | 69.1 |
| Loyal | 705 | 12.1 | 11.0 |
| At Risk | 824 | 14.1 | 8.7 |
| Potential Loyalists | 819 | 14.0 | 3.9 |
| Lost | 1,512 | 25.9 | 3.9 |
| Need Attention | 648 | 11.1 | 3.2 |
| New Customers | 53 | 0.9 | 0.1 |

## Recommended Actions and Estimated Impact
| Segment | Action | Coupon | Assumed response |
|---|---|---|---|
| Champions | Reward: early access, no discount | 0% | 0% |
| Loyal | Loyalty points and coupon | 10% | 10% |
| At Risk | Win-back email and coupon | 20% | 10% |
| Potential Loyalists | Nudge on next order | 10% | 8% |
| Need Attention | Reminder email and coupon | 10% | 5% |
| New Customers | Welcome offer on 2nd order | 15% | 20% |
| Lost | Low-cost email only | 0% | 2% |

Response = share of targeted customers who place one extra order, worth the segment's average order value.

| Scenario | Response rates | Estimated net revenue |
|---|---|---|
| Low | x 0.5 | £44,583 |
| Base | x 1.0 | £89,466 |
| High | x 1.5 | £134,685 |

At Risk gives the highest net revenue in the base case (£22,954). Even the high scenario is under 1% of total revenue, so protecting Champions is a bigger lever than any campaign.

## Dashboard
A one-page Power BI dashboard with total customers, total revenue, estimated net revenue, customer share vs revenue share, net revenue by segment, the action plan table and the three scenarios. The file is in `dashboard/RFM_Dashboard.pbix`.

## Limitations
- **Response rates and discounts are assumptions, not measured values.** A real A/B test (coupon to half of the At Risk customers, nothing to the other half) would give the true rate.
- The numbers are extra **revenue**, not profit, because the data has no cost information.
- Cancelled orders are removed only when they match an order exactly (same customer, product, quantity and price). Partial cancellations stay in the data.
- Many customers have only one order, so score ties are broken by row order (`rank(method="first")`).
- Segment rules are my own choice, not a fixed standard.
- RFM ignores product, country and returns. Data ends on 9 Dec 2011, a partial month.

## Tools
Python (pandas, numpy, matplotlib), Jupyter Notebook, Power BI, Git and GitHub

## Project Structure

    RFM_Real_Data_Project/
    ├── data/            segment summary and action plan files (raw data not included)
    ├── notebooks/       RFM_Real_Data.ipynb
    ├── dashboard/       RFM_Dashboard.pbix
    ├── images/          dashboard screenshot
    └── README.md

## How to Reproduce
1. Download Online Retail II and save it as `data/online_retail_II.csv`
2. Open `notebooks/RFM_Real_Data.ipynb` and run all cells from top to bottom
3. Open `dashboard/RFM_Dashboard.pbix` in Power BI Desktop

## Author
**Payal Jibhakate**
[GitHub](https://github.com/payal-jibhakate) | [LinkedIn](https://linkedin.com/in/payal-jibhakate)
