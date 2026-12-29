## Retail Sales Performance Analysis Using Python

## Project Overview
This project analyzes the sales performance of a Superstore dataset using Python. 
The goal is to identify revenue trends, profitability patterns, customer behaviour, regional performance, product performance, and business opportunities.

## Business Problem
Retail businesses face challenges in identifying the factors that influence sales performance and profitability across different products, customer segments, and geographical regions. Despite having access to transactional data, companies may struggle to translate this information into actionable insights that support strategic decision-making.

### Main Business Question

**How can historical retail sales data be used to evaluate sales performance, identify factors associated with profitability, and uncover opportunities to optimize pricing, product strategies, and operational efficiency?**

### Key Business Questions
**Sales Trends:** How do sales and profits vary over time?

**Product Performance:** Which product categories and subcategories generate the highest sales and profits?

**Regional Performance:** Which regions and customer segments contribute most to overall business performance?

**Discount Analysis:** How are discount levels associated with sales and profitability?

**Shipping Performance:** How do different shipping modes relate to sales performance and profitability?

**Business Opportunities:** What insights can support improvements in pricing strategies, product management, and operational efficiency?

## Dataset Description
The analysis uses the **Superstore Sales** dataset, publicly available on Kaggle.

**Dataset Source:** [Superstore Sales - Kaggle](https://www.kaggle.com/datasets/ishanshrivastava28/superstore-sales).

The dataset contains historical retail transactions, including information on sales, profits, discounts, product categories, customer segments, geographical regions, and shipping modes. These variables enable the exploration of sales trends, profitability patterns, customer purchasing behaviour, and potential opportunities for business improvement.

   
## Key Business Metrics
- Total Sales: $2,297,200.86
- Total Profit: $286,397.02
- Total Orders: 5,009
- Total Customers: 793
- Overall Profit Margin: 12.47%
- Average Discount: 15.62%
- Loss Transaction Rate: 18.72%

The results indicate that the business generated approximately $2.3 million in sales and $286,397 in profit, corresponding to an overall profit margin of 12.47%.
However, the loss transaction rate of 18.72% suggests that a considerable proportion of transactions were unprofitable, highlighting the importance of investigating profitability across products, discounts, and customer segments.

## Key Findings
### Sales and Profit Trends Over Time (2011–2014)
- Annual sales increased by approximately 52% between 2011 and 2014. (monthly_sales_profit_trend.png<img width="4153" height="1752" alt="monthly_sales_profit_trend" src="https://github.com/user-attachments/assets/14621c76-7f49-455b-9938-38b558078317" />
)
- Annual profits increased by approximately 88% over the same period. (<img width="2953" height="1752" alt="yearly_sales_profit" src="https://github.com/user-attachments/assets/d48d33b1-a9fc-4274-ba96-1567677c2612" />
)
- Both sales and profits reached their highest annual levels in 2014.
- Monthly fluctuations suggest potential seasonal patterns requiring further investigation.
- Sales growth did not always correspond to proportional profit growth.
- The category with the highest sales and the highest profit was: Technology.
- The category with the weakest profit performance was: Furniture.
- The region with the highest sales and the highest profit was: West.
- The region with the weakest profit performance was: Central.
- The best sub-category by profit was: Copiers.
- The worst sub-category by profit was: Tables.
- The correlation between discount and profit was: -0.2195.

## Business Recommendations
- Review discount strategies for low-profit products and regions.
- Focus growth efforts on the most profitable categories and regions.
- Investigate loss-making sub-categories and adjust pricing or discount policies.
- Use RFM analysis to target high-value customers with retention campaigns.
- Improve monitoring of products with high sales but low profitability.

## Tools used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- SciPy
- Jupyter Notebook

## Methodology
- Data loading and inspection.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Data visualization.
- Interpretation of results.

## Output Files
The project generates cleaned data, summary tables, and charts.

## Author
Cardeal Victor Foutinho

Biomedicine PhD student | Python & Data Science

## License

This project is licensed under the MIT License.
