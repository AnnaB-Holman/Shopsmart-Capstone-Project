# Shopsmart-Capstone-Project
An analysis of Q4 marketing campaign using Google Sheets, sales performance using SQL, forecasting future revenue using Python machine learning, and building a dashboard in Power BI

## Campaign Performance Analysis
The Affiliate marketing channel generated over 50% more sales than Influencer, the second largest channel. C024 generated the highest sales with 1,350 sales, as compared to C023 with only 815, which is an increase of over 60%. The sales were highest for December, with a 58% increase from November. I recommend conducting analysis on why the Affiliate marketing channel had higher sales compared to the other marketing channels, and also I would recommend that the efforts used to market using the Affiliate marketing channel be continued and potentially increased in the next quarter.				

|  KPI  |  Value  | 
| :---: | :---: | 
| Total Sales | $ 1,020,355.88 |
| Total Profit |  $ 463,394.38 |
| Total Orders | 2,684 |
| Average Order Value | $ 380.16 |
| Total Quantity Sold | 5,161 |
| Profit Margin |  $ 0.45 |

The average customer spending is $1,520.44, while THE MAE is 988.19, which is 65% of how much the average customer spends. MSE is also quite high, at 1,717,404.37, which indicates that the model makes large mistakes. Both of these evaluation metrics indicate that the model is not suitable for business use, as it has a wide margin of error in predicting customer spending. I would recommend that more variable columns, such as device and customer_segment, be used to train the model to test if it becomes more reliable.

**Expected total revenue over the next 12 months:**  
______________________________________________________
The expected subscription revenue is $522,078.56 by December 2026, which is a 2% decrease from December 2025. 
______________________________________________________

**Seasonality:**  
______________________________________________________
The revenue shows strong signs of seasonality, where sales slowly rise in the first half of the year, increasing at the beginning of summer and decreasing in the fall, with a large increase during the holiday season.
