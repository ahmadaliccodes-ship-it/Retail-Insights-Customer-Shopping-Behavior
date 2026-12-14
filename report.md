# Customer Shopping Behavior Analysis Report

## 1. Executive Summary

This project analyzes 3,900 customer purchases across 18 source fields to understand revenue, customer segments, products, subscriptions, discounts, shipping preferences, and demographics. The data is complete except for 37 missing review ratings, and all 3,900 customer IDs are unique.

The most important findings are:

- Total revenue is **$233,081** from **3,900 purchases**, for an average purchase of **$59.76**.
- Male customers contribute **$157,890 (67.74%)** of revenue, compared with **$75,191 (32.26%)** for female customers.
- Subscribers represent **27%** of customers and generate **$62,645**, while non-subscribers generate **$170,436**.
- Clothing is the largest category by revenue, contributing **$104,264 (44.73%)**, followed by Accessories at **$74,200 (31.84%)**.
- **839 transactions** from discount users have purchase amounts above the overall average of $59.76.
- Loyal customers are the largest segment, with **3,116 customers**, followed by 701 returning and 83 new customers.
- Express shipping has a higher average purchase amount than Standard shipping: **$60.48 vs. $58.46**.
- The average review rating is **3.75**, while the highest-rated product is **Gloves (3.86)**.

## 2. Project Assets and Reference

The project archive contains:

- `Data/Raw/customer_shopping_behavior.csv`: original 3,900-row dataset.
- `Data/Proccesed/clean_customer_shopping_behavior.csv`: cleaned and feature-engineered dataset.
- `Notebook/customer behavior.ipynb`: Python preparation and database-loading notebook.
- `customer_behavior.sql`: PostgreSQL business questions and analysis queries.
- `Customer_Shopping_Behavior_9.pbix`: Power BI report.
- `Customer_Shopping_Behavior_Theme_Minimal_Validated.json`: dashboard theme.
- `Images/`: dashboard exports.
- `Customer Shopping Behavior Analysis.pdf`: reference project presentation.

The PDF establishes the intended scope and presents ten SQL analyses, a Power BI dashboard, and five business recommendations. The metrics below are reproduced from the raw CSV and match the values presented in the PDF.

## 3. Dataset Profile

| Attribute | Result |
|---|---|
| Purchase records | 3,900 |
| Unique customer IDs | 3,900 |
| Source columns | 18 |
| Review-rating missing values | 37 |
| Duplicate rows | 0 |
| Product items | 25 |
| Product categories | 4 |
| Locations | 50 |
| Age range | 18-70 |
| Purchase range | $20-$100 |
| Mean purchase | $59.76 |
| Total revenue | $233,081 |
| Mean review rating | 3.75 |

The source fields cover customer demographics, purchase details, discount usage, subscription status, shipping, prior purchases, payment method, purchase frequency, and review ratings.

## 4. Data Preparation

The Python notebook performs the following transformations:

1. Loads the CSV with pandas.
2. Standardizes column names to snake case.
3. Checks data types and missing values.
4. Imputes 37 missing `Review Rating` values using the median rating for each product category.
5. Creates `aged_group` using four equal-count age quartiles:
   - Young Adult: ages 18-31
   - Adult: ages 32-44
   - Middle Aged: ages 45-57
   - Senior: ages 58-70
6. Maps purchase frequency labels to days:
   - Weekly: 7
   - Fortnightly/Bi-Weekly: 14
   - Monthly: 30
   - Quarterly/Every 3 Months: 90
   - Annually: 365
7. Confirms that `discount_applied` and `promo_code_used` are identical in every row, so the notebook removes the redundant promo-code field before database loading.
8. Loads the cleaned data into PostgreSQL for SQL analysis.

## 5. Business Analysis

### 5.1 Revenue by Gender

| Gender | Customers | Revenue | Share | Average Purchase |
|---|---:|---:|---:|---:|
| Male | 2,652 | $157,890 | 67.74% | $59.54 |
| Female | 1,248 | $75,191 | 32.26% | $60.25 |

Males account for most revenue because the dataset contains more male purchase records. The female average purchase is slightly higher, so a higher transaction volume rather than a higher per-order value explains the male revenue lead.

### 5.2 High-Spending Discount Users

The overall average purchase amount is $59.76. There are **839** transactions where a discount was applied and purchase amount was above that average.

This group should not be interpreted as 839 unique customers because the dataset contains one row per purchase and no separate customer-level consolidation is performed. Its purpose is to identify above-average spending while an incentive was used.

### 5.3 Product Ratings

| Rank | Product | Average Rating |
|---:|---|---:|
| 1 | Gloves | 3.86 |
| 2 | Sandals | 3.84 |
| 3 | Boots | 3.82 |
| 4 | Hat | 3.80 |
| 5 | Skirt | 3.78 |

The rating spread is narrow. Gloves lead by only 0.08 over Sandals and 0.16 over Skirts, so rating differences are less important than sales volume and margin when prioritizing promotions.

### 5.4 Shipping

| Shipping Type | Orders | Average Purchase |
|---|---:|---:|
| Express | 646 | $60.48 |
| Standard | 654 | $58.46 |

Express has a $2.02 higher average purchase. The difference should be tested for causality before assuming that shipping speed creates incremental spend.

### 5.5 Subscription Status

| Subscription | Customers | Average Spend | Total Revenue | Revenue Share |
|---|---:|---:|---:|---:|
| Yes | 1,053 | $59.49 | $62,645 | 26.88% |
| No | 2,847 | $59.87 | $170,436 | 73.12% |

Subscribers represent 27% of customers but deliver only 26.88% of revenue. Average spending is almost identical for subscribers and non-subscribers, indicating that subscription status is associated with customer count but not with a higher order value in this dataset.

### 5.6 Discount Dependence

Discount-dependent products are ranked by the percentage of purchases where `discount_applied = Yes`.

| Rank | Product | Discounted Purchase Rate |
|---:|---|---:|
| 1 | Hat | 50.00% |
| 2 | Sneakers | 49.66% |
| 3 | Coat | 49.07% |
| 4 | Sweater | 48.17% |
| 5 | Pants | 47.37% |

Overall, **1,677 purchases (43%)** used a discount. These products should be evaluated against margin and baseline demand before deciding whether discount reduction is viable.

### 5.7 Customer Segmentation

The segmentation rule is based on `previous_purchases`:

- New: 1 previous purchase
- Returning: 2-10 previous purchases
- Loyal: more than 10 previous purchases

| Segment | Customers | Share |
|---|---:|---:|
| Loyal | 3,116 | 79.90% |
| Returning | 701 | 17.97% |
| New | 83 | 2.13% |

The segment distribution is heavily loyal. A small New segment suggests that the data mainly represents existing customers or that the previous-purchase measure is right-skewed.

### 5.8 Top Products per Category

| Category | Rank | Product | Orders |
|---|---:|---|---:|
| Accessories | 1 | Jewelry | 171 |
| Accessories | 2 | Sunglasses | 161 |
| Accessories | 3 | Belt | 161 |
| Clothing | 1 | Blouse | 171 |
| Clothing | 2 | Pants | 171 |
| Clothing | 3 | Shirt | 169 |
| Footwear | 1 | Sandals | 160 |
| Footwear | 2 | Shoes | 150 |
| Footwear | 3 | Sneakers | 145 |
| Outerwear | 1 | Jacket | 163 |
| Outerwear | 2 | Coat | 161 |
| Outerwear | 3 | Hoodie | 151 |

The PDF's tabular export omits the third Outerwear row from its visible excerpt; the raw data analysis identifies **Hoodie** as third with 151 orders.

### 5.9 Repeat Buyers and Subscriptions

There are **3,476** customers or purchase rows with more than five previous purchases:

| Subscription | Repeat Buyers |
|---|---:|
| No | 2,518 |
| Yes | 958 |

Subscribers account for **27.56%** of repeat-buyers. Because the field represents a purchase record rather than a separately deduplicated customer activity log, this result can be used directionally but should not be treated as a customer-level repeat-purchase cohort analysis.

### 5.10 Revenue by Age Group

| Age Group | Age Range | Customers | Revenue | Average Purchase |
|---|---|---:|---:|---:|
| Young Adult | 18-31 | 1,028 | $62,143 | $60.45 |
| Middle Aged | 45-57 | 986 | $59,197 | $60.04 |
| Adult | 32-44 | 942 | $55,978 | $59.42 |
| Senior | 58-70 | 944 | $55,763 | $59.07 |

Young Adults generate the most revenue, while average order value varies only by about $1.38 across age groups.

## 6. Category and Season Analysis

### Revenue by Category

| Category | Orders | Revenue | Share | Average Purchase |
|---|---:|---:|---:|---:|
| Clothing | 1,737 | $104,264 | 44.73% | $60.03 |
| Accessories | 1,240 | $74,200 | 31.84% | $59.84 |
| Footwear | 599 | $36,093 | 15.48% | $60.26 |
| Outerwear | 324 | $18,524 | 7.95% | $57.17 |

### Revenue by Season

| Season | Orders | Revenue | Average Purchase |
|---|---:|---:|---:|
| Fall | 975 | $60,018 | $61.56 |
| Spring | 999 | $58,679 | $58.74 |
| Winter | 971 | $58,607 | $60.36 |
| Summer | 955 | $55,777 | $58.41 |

Fall has the strongest revenue and average purchase. Spring has the most transactions, but lower average spend. This suggests a volume-versus-value opportunity for seasonal campaigns.

## 7. Additional Product Revenue Ranking

| Rank | Product | Orders | Revenue | Average Purchase |
|---:|---|---:|---:|---:|
| 1 | Blouse | 171 | $10,410 | $60.88 |
| 2 | Shirt | 169 | $10,332 | $61.14 |
| 3 | Dress | 166 | $10,320 | $62.17 |
| 4 | Pants | 171 | $10,090 | $59.01 |
| 5 | Jewelry | 171 | $10,010 | $58.54 |
| 6 | Sunglasses | 161 | $9,649 | $59.93 |
| 7 | Belt | 161 | $9,635 | $59.84 |
| 8 | Scarf | 157 | $9,561 | $60.90 |
| 9 | Sweater | 164 | $9,462 | $57.70 |
| 10 | Shorts | 157 | $9,433 | $60.08 |

Blouse is the revenue leader in this transaction-level view despite being tied with Pants and Jewelry for 171 orders.

## 8. Dashboard Interpretation

The PDF's dashboard presents:

- 3,900 customers or transactions
- $233,081 total revenue
- $59.76 average purchase
- 3.75 average review rating
- A 27% subscription / 73% non-subscription split
- Revenue of $157.9K for Males and $75.2K for Females
- Clothing as the largest category at $104.3K
- Young Adults as the largest age group in revenue at $62.1K

The displayed slicers cover subscription, gender, category, shipping type, and payment method. The reference dashboard uses a rose, cream, and burgundy visual theme, while the supplied theme JSON specifies a navy, teal, amber, and light-gray corporate style.

## 9. SQL Quality Review

The SQL file contains all ten intended business questions.

Observed considerations:

- **Redundant fields:** `discount_applied` and `promo_code_used` are identical across all 3,900 rows.
- **Customer versus transaction semantics:** `customer_id` is unique in this dataset, so repeating customer behavior is represented by the `previous_purchases` field rather than a separate customer history table.
- **Repeat-buyer query:** `previous_purchases > 5` counts purchase rows and does not distinguish whether a customer had repeat visits after the current transaction.
- **Segmentation boundary:** previous purchases of exactly 1 are New; 2-10 are Returning; more than 10 are Loyal.
- **Age group:** the notebook uses equal-count quartiles; SQL simply aggregates the resulting `aged_group` field.
- **SQL type casting:** PostgreSQL numeric casting is appropriate for the average-rating and shipping outputs.
- **High-spending discount query:** it uses the strict condition `purchase_amount > AVG(purchase_amount)`, producing 839 rows.

## 10. Business Recommendations

### 10.1 Grow Subscriptions

Test a clear subscription proposition with benefits such as early access, free shipping thresholds, or member-only bundles. Track:

- Subscription conversion
- Retention by cohort
- Average order value
- Revenue per subscriber
- Incremental repeat purchases

Subscription currently does not correlate with higher average spend, so the proposition should focus on retention and convenience rather than assumed higher-order-value benefits.

### 10.2 Strengthen Loyalty Programs

The Loyal segment is 79.90% of records. Use it for retention and cross-sell campaigns, while creating stronger onboarding for the small New segment. The Returning segment is the best audience for controlled escalation into loyalty benefits.

Relevant KPIs include repeat-purchase rate, time between purchases, repeat revenue, segment migration, and reward redemption.

### 10.3 Optimize Discounts

Prioritize profitability testing for Hats, Sneakers, Coats, Sweaters, and Pants. For these products:

- Compare discounted and non-discounted conversion.
- Measure gross margin after discount.
- Estimate baseline demand.
- Replace blanket promotions with targeted thresholds or member-only offers.

Avoid cutting discounts that drive incremental demand until baseline demand and margin are known.

### 10.4 Improve Product Positioning

Blouse, Shirt, Dress, Pants, and Jewelry lead product revenue. Gloves, Sandals, and Boots lead ratings. A combined strategy should promote high-volume, high-rating products and investigate quality or messaging for lower-rated items before increasing exposure.

### 10.5 Refine Targeted Marketing

Test campaigns by age quartile and category rather than relying on overall averages. Prioritize Young Adults for revenue growth, Clothing for total revenue impact, Fall for seasonal demand, and Express shipping as a potential premium option.

Campaign KPIs should include conversion rate, revenue per visitor, average order value, gross margin, discount redemption, and incrementality.

## 11. Limitations

1. The data is a cross-sectional transaction or purchase snapshot, not a date-stamped transaction ledger.
2. No cost or profit field is available, so discount and category recommendations cannot be evaluated on margin.
3. Customer IDs are unique, while repeat purchasing is inferred from `previous_purchases`; a true time-sequenced cohort analysis is not possible.
4. Missing review ratings were imputed using category medians, which may reduce variance and should be disclosed in downstream analysis.
5. The gender split is highly unbalanced, and an overall male revenue lead should not be confused with gender effect on average spend.
6. Several SQL queries are descriptive; they do not establish causality or incremental lift.

## 12. Final Conclusion

The project is a complete descriptive analytics workflow: Python prepares and validates data, PostgreSQL answers ten business questions, and Power BI presents the result in an interactive dashboard. The strongest opportunities are to grow the subscription base, improve segment migration, reduce blanket discount dependency, and prioritize product-category combinations that show strong revenue and rating performance.
