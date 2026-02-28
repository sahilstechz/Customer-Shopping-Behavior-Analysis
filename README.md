# Customer Shopping Behavior Analysis

## Overview
The **Customer Shopping Behavior Analysis** project aims to analyze customer shopping data to uncover insights into customer behavior and support strategic business decisions. By examining purchasing patterns, demographics, and feedback, the analysis helps segment customers and identify trends that can improve sales and customer satisfaction.

## Dataset
The analysis uses the `customer_shopping_behavior` dataset, which contains **3,900 rows** and **18 columns**. It includes customer demographics, purchase details, and feedback.

Key fields include:
- **Age:** Customer age in years.
- **Gender:** Customer gender.
- **Item Purchased:** Name or category of the item bought.
- **Purchase Amount:** Amount spent on the purchase.
- **Subscription Status:** Whether the customer has a subscription service (yes/no).
- **Discount Used:** Indicates if a discount was applied.
- **Review Rating:** Customer review rating of the purchase.

Additional fields cover shipping speed, loyalty status, and more.

## Tools Used

The following tools and technologies were used:
- **VS Code** – Integrated development environment for coding.
- **Python** – Used for data analysis with libraries like `pandas`, `matplotlib`, and `seaborn`.
- **MS SQL Server** – Relational database to store and query the cleaned data.
- **Power BI** – Tool for creating interactive dashboards and data visualizations.
- **Gamma** – Software for creating presentation slides and summarizing results.

## Steps Performed

The analysis consisted of the following steps:
- **Data Cleaning:** Loaded the raw data using Python and cleaned it (handled missing values and inconsistent entries).
- **Exploratory Analysis:** Examined basic statistics and distributions to understand trends and created new calculated fields for deeper analysis.
- **Data Storage:** Imported the cleaned data into MS SQL Server to organize it in a database.
- **SQL Queries:** Ran business-focused queries on the database, such as revenue by gender, top-rated products, and customer segments.
- **Dashboard Creation:** Built an interactive Power BI dashboard to visualize key metrics (for example, revenue by age group and top product categories).
- **Reporting:** Compiled the findings and strategic recommendations into a slide deck using Gamma for presentation.

## Dashboard

The Power BI dashboard includes visuals such as:
- **Revenue by Age Group:** Shows total purchase amount per age bracket.
- **Subscription Status:** Displays the proportion of subscribed vs. non-subscribed customers.
- **Top Categories:** Highlights the product categories with the highest sales.
- **Review Ratings:** Charts the distribution of customer feedback ratings.
- **Discount Usage:** Visualizes how frequently discounts are used by different customer segments.

## Results

Key business insights from the analysis include:
- **Higher Spending by Subscribers:** Customers with subscriptions or express shipping tend to spend more on purchases.
- **Young Adults Driving Revenue:** The 18–35 age group generates the highest overall revenue.
- **Loyalty Program Impact:** Offering loyalty programs and discounts can improve customer retention.
- **Popular Products:** A few product categories contribute a large share of sales, suggesting focus areas for marketing.

## How to Run

- **Python Script:** Open the Python data-processing script in VS Code and run it to clean and prepare the data.  
- **Database:** Use MS SQL Server to set up a database (for example, `CustomerShoppingDB`) and import the cleaned data. Then run the provided SQL queries to generate analysis tables.  
- **Power BI Dashboard:** Open the provided Power BI file in Power BI Desktop to view and interact with the dashboard visualizations.  
- **Presentation:** Finally, open the Gamma presentation file to review the summarized results and recommendations.
