# Customer Purchase Behavior Analysis: Retail Fashion

An end-to-end Excel project analyzing 3,900 retail fashion purchases to support decisions on marketing, inventory planning and product recommendations.

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346)

## Problem Statement

A retail fashion company wants to understand how its customers buy:

- Which customer segments contribute the most revenue?
- How do sales vary by product category, season and purchase frequency?
- How do shipping types, discounts and promo codes relate to purchases?
- How do payment method, subscription status and location relate to customer preferences?

## Key Metrics

| Total Revenue | Total Purchases | Average Purchase | Average Rating |
|:---:|:---:|:---:|:---:|
| **$233,081** | **3,900** | **$59.76** | **3.75 / 5** |

## Dashboard

The interactive dashboard is built with PivotTables, PivotCharts and slicers for **Age Group, Gender, Category and Season**.

<!-- Save a screenshot as images/dashboard.png, then remove the comment markers around the next line -->
<!-- ![Dashboard](images/dashboard.png) -->

It contains KPI cards and nine charts:

- Revenue by category, season, age group and gender
- Revenue by shipping type, payment method and purchase frequency
- Revenue with and without discounts or promo codes
- Review rating distribution
- Customer loyalty (previous purchases vs. revenue)

## Dataset

[Customer Purchase Dataset](https://drive.google.com/file/d/1ZAa2JQe7cfmFI5l6ex1P_D0bcwR30tZ9/view?usp=sharing): 3,900 rows and 18 columns, one row per customer.

| Group | Columns |
|---|---|
| Customer | Customer ID, Age, Gender, Location |
| Product | Item Purchased, Category, Size, Color, Season |
| Transaction | Purchase Amount (USD), Payment Method, Shipping Type, Discount Applied, Promo Code Used |
| Behavior | Review Rating, Subscription Status, Previous Purchases, Frequency of Purchases |

## Workflow

1. **Data loading:** imported the data and checked column names, types and structure.
2. **Data cleaning:** checked for missing values and duplicates (none found) and converted the data into an Excel Table.
3. **Preprocessing:** added three calculated columns:
   - `Age Group`: Young (25 and under), Adult (26–50), Senior (over 50)
   - `Revenue`: equal to Purchase Amount (USD)
   - `Subscription Flag`: 1 for Yes, 0 for No
4. **Analysis:** summarized the data with PivotTables.
5. **Visualization:** built the dashboard.
6. **Insights:** documented findings and recommendations.

## Insights and Recommendations

| Area | Insight | Recommendation |
|---|---|---|
| Category | Clothing leads with $104,264 (44.7%), followed by Accessories with $74,200 (31.8%). Outerwear is lowest at $18,524 (7.9%). | Keep Clothing well stocked, cross-sell Accessories and test targeted offers for Outerwear. |
| Season | Fall is highest ($60,018) and Summer lowest ($55,777). | Plan inventory and campaigns around Fall and use promotions to lift Summer. |
| Age group | Adults bring in $109,971, Seniors $88,480 and Young customers $34,630. | Prioritize Adults and develop offers that attract younger shoppers. |
| Gender | Male customers generate 67.7% of revenue because they make 68% of purchases. Average spend is similar for both genders. | Run campaigns aimed at growing the number of female customers. |
| Shipping | Free Shipping has the highest revenue ($40,777), though all six options are close. | Use free shipping as a conversion and retention incentive. |
| Payment | The top three are close: Credit Card ($40,310), PayPal ($40,109) and Cash ($40,002). | Keep checkout smooth across all methods. |
| Promotions | Purchases without a promo code total $133,670 and those with one $99,411. Average spend is similar ($60.13 vs. $59.28). | Test whether discounts bring enough extra sales to justify their cost. |
| Frequency | Quarterly and "Every 3 Months" customers together generate the most ($68,859). Weekly customers generate the least ($31,786). | Encourage repeat buying with reminders and loyalty rewards. |
| Ratings | The average rating is 3.75 out of 5. | Collect feedback to find and fix common complaints. |
| Loyalty | Previous purchases show almost no relationship with purchase amount. | Segment customers on more than purchase history. |

## Data Limitations

- Frequency labels overlap (`Quarterly` / `Every 3 Months` and `Fortnightly` / `Bi-Weekly`). The dashboard shows them separately.
- `Discount Applied` and `Promo Code Used` are identical in every row, so their effects cannot be separated.
- No female customer in the data has a discount or a subscription, so comparisons involving these fields are affected by gender.
- The data has no transaction dates, so trends over time cannot be analyzed.

## Repository Structure

```
├── customer_purchase_analysis_project.xlsx
├── Customer_Purchase_Behavior_Analysis_Retail_Fashion.docx   # Project brief
└── README.md
```

The workbook has five sheets:

| Sheet | Contents |
|---|---|
| `original data` | Raw dataset |
| `cleaned data` | Excel Table with calculated columns |
| `Pivot Analysis` | PivotTables behind the charts |
| `Dashboard` | KPI cards, charts and slicers |
| `Insights & recomendations` | Findings and suggested actions |

## How to Use

1. Clone or download this repository.
2. Open `customer_purchase_analysis_project.xlsx` in Microsoft Excel (desktop version recommended for slicers).
3. Go to the `Dashboard` sheet and use the slicers to filter.

## Skills Demonstrated

Data cleaning · Excel Tables and formulas · PivotTables and PivotCharts · Dashboard design · Business insight generation

## Author

**Your Name**
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
