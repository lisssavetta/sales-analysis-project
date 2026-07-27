# Sales Data Analysis

Exploratory data analysis of a retail sales dataset, focused on uncovering business insights around profitability, geography, and product relationships — not just describing the data, but asking what it means for business decisions.

## Dataset

The dataset contains 17,273 individual retail orders (electronics and accessories), including product, quantity, price, order date, and shipping city.

Source: [Kaggle – Sales Data Analysis](https://www.kaggle.com/datasets/beekiran/sales-data-analysis) (originally compiled from [KeithGalli's Pandas Data Science Tasks](https://github.com/KeithGalli/Pandas-Data-Science-Tasks))

## Tools

Python, Pandas, NumPy, Matplotlib, Jupyter Notebook

## Data Cleaning

- Removed an unnecessary index column (`Unnamed: 0`)
- Removed 1 row with missing values across multiple columns
- Converted `Order Date` from text to datetime format
- Identified and removed 31 duplicate records (same `Order ID`) — approx. 0.18% of the dataset
- Removed `Month` and `Hour` columns after verifying they were fully redundant with `Order Date` (derivable via `.dt.month` / `.dt.hour`)

Final dataset: 17,241 rows, 8 columns.

## Feature Engineering

The dataset does not include actual product cost, only sale price. To enable profit analysis, an assumed cost margin of 60% of the sale price (i.e., a 40% profit margin) was applied — a reasonable estimate for retail electronics and accessories. This is an estimation for analytical purposes, not actual company financial data.

Products were also manually grouped into 6 categories (Laptops, Phones, Monitors, Audio, Accessories, Appliances) to enable category-level analysis.

## Key Insights

### 1. Order Volume vs. Profitability (by Category)

Accessories account for the largest share of orders (45.7%, 7,884 orders) but generate the lowest total revenue ($77,418) and minimal average profit per order (approx. $3.93). Laptops, by contrast, represent only 4.7% of orders (814 units) yet generate the highest total revenue ($1,126,896) and the highest average profit per order (approx. $553.76).

**Takeaway:** order volume alone is a misleading indicator of business value — a small, high-margin category can outperform a high-volume, low-margin one by a wide margin.

![Order count vs profit by category](images/category_analysis.png)

### 2. Profit by City

Average profit per order is relatively consistent across all cities (approx. $70-77), with no city standing out as inherently more profitable per customer. Differences in total profit between cities are driven almost entirely by order volume (market size/demand).

**Takeaway:** growing total profit depends more on increasing order volume in a given market than on targeting cities based on assumed customer profitability.

![Total profit by city](images/city_profit.png)

### 3. Frequently Bought Together

Out of 17,241 total orders, 614 (approx. 3.6%) included more than one product. Among these, the most common combinations are phones paired with their matching charger (e.g., Google Phone + USB-C Cable — 88 times, iPhone + Lightning Cable — 78 times) and phones paired with headphones.

**Takeaway:** while multi-item orders are a small share of total sales, the pattern is consistent and logical, suggesting a genuine cross-selling opportunity — recommending a matching charger or headphones when a customer buys a phone could increase average order value.

![Top 10 frequently bought together products](images/top_product_pairs.png)

## Notes

- Estimated cost/profit figures are based on an assumed margin, not actual company financials.
- Analysis and full code available in ([`analysis.ipynb`](analysis.ipynb)).

## Time Series Exploration

A secondary notebook ([`Time_Series_Exploration.ipynb`](Time_Series_Exploration.ipynb))
explores daily and weekly sales patterns. Reliable forecasting wasn't 
feasible, as the dataset covers only ~1 month (December 2019) — too 
short a history to distinguish real trends from random variation. 
The notebook instead documents this limitation and highlights a 
preliminary (unconfirmed) day-of-week pattern, with Tuesdays showing 
the highest average sales and Wednesdays the lowest.

## Note: Product Classification Considered and Rejected

A product-category classification task was considered (predicting 
category from price), but the dataset contains only 19 unique 
products — far too few to train a meaningful ML model. This task 
was set aside in favor of using a dataset better suited for 
classification, in a separate project.