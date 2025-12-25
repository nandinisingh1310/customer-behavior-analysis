📊 Customer Shopping Behavior Analysis

End-to-End Data Analytics Project (Python | SQL | Power BI)

📌 Overview

This project is an end-to-end customer behavior analysis designed to simulate a real-world data analytics workflow used in retail and e-commerce companies.

The objective of the project is to analyze customer shopping data to uncover spending patterns, customer segments, subscription impact, discount effectiveness, and product performance, and to present these insights in a clear, business-friendly format.

The project covers the complete analytics lifecycle:

Data cleaning and preprocessing using Python

KPI calculation and business analysis using SQL

Interactive visualization using Power BI

Insight communication through a report and presentation

🎯 Business Problem Statement

A retail company wants to better understand its customers’ shopping behavior in order to:

Improve sales performance

Increase customer satisfaction

Strengthen long-term customer loyalty

The management team is particularly interested in understanding:

How customer demographics impact spending

Whether subscriptions and discounts influence purchase behavior

Which products and categories drive the most revenue

How repeat customers differ from new customers

Key Question:

How can customer shopping data be leveraged to identify trends, improve engagement, and optimize marketing and product strategies?

📁 Dataset Description

The dataset represents customer-level transaction data, where each row corresponds to a purchase made by a customer.

Key Attributes:

Demographics: Gender, Age Group

Purchase Details: Product, Category, Purchase Amount

Behavioral Data: Previous Purchases, Subscription Status

Promotions: Discount Applied

Logistics: Shipping Type

Customer Feedback: Review Ratings

The dataset contains approximately 3,900 transactions, making it suitable for SQL-based analysis and dashboarding.

🛠️ Tools & Technologies

Python (Jupyter Notebook)
Used for data loading, cleaning, preprocessing, and exploratory data analysis (EDA)

SQL (MySQL)
Used for KPI calculation, aggregations, customer segmentation, and business analysis

Power BI
Used to build an interactive dashboard for stakeholder-friendly insights

Gamma
Used to create a structured presentation summarizing insights and recommendations

🔄 Project Workflow
1️⃣ Data Cleaning & Preprocessing (Python)

Loaded the raw dataset into Jupyter Notebook

Cleaned inconsistent categorical values (uppercase/lowercase standardization)

Handled missing values and data inconsistencies

Renamed columns and ensured schema consistency

Performed basic EDA to understand distributions and patterns

This step ensured that downstream SQL analysis and BI visuals were accurate and reliable.

2️⃣ Data Transfer from Python to MySQL

After cleaning, the dataset was transferred directly from Python to MySQL using SQLAlchemy.

Key steps included:

Creating a SQLAlchemy engine

Connecting Python to MySQL

Writing the cleaned DataFrame into a SQL table

This simulates a real analytics pipeline where processed data is stored in a relational database for analysis.

3️⃣ Business Analysis Using SQL

SQL was used as the core analysis layer to derive insights and KPIs.

Analysis Covered:

Total and average revenue metrics

Revenue comparison by gender and age group

Subscription vs non-subscription spending behavior

Discount usage and its impact on purchase value

Product and category-level performance

Customer segmentation into New, Returning, and Loyal

Repeat buyer behavior and subscription likelihood

Advanced SQL concepts such as CTEs, subqueries, and window functions were used to perform ranking and segmentation.

4️⃣ Dashboard Development (Power BI)

The analyzed data was visualized using Power BI to create an interactive Customer Behavior Dashboard.

Dashboard Includes:

KPI cards (total customers, average purchase amount, average rating)

Sales and revenue by category

Revenue by age group

Subscription status breakdown

Interactive slicers for:

Gender

Category

Shipping type

Subscription status

The dashboard is designed to be intuitive and accessible for non-technical stakeholders.

5️⃣ Reporting & Presentation

Key insights were summarized into a structured analytical report

A professional presentation was created using Gamma

The presentation focuses on:

Business insights

Visual storytelling

Actionable recommendations

📊 Key Insights & Results

Subscribed customers have higher average spend and total revenue contribution

Loyal and repeat customers are more likely to hold active subscriptions

Certain products rely heavily on discounts, indicating margin risk

Express shipping customers tend to spend more per purchase

Specific age groups and product categories consistently drive revenue

💡 Business Recommendations

Strengthen subscription programs for high-spending customers

Introduce loyalty rewards to convert returning customers into loyal ones

Apply discounts strategically to protect profit margins

Focus marketing efforts on high-revenue age groups and categories

▶️ How to Run the Project

Open the Jupyter Notebook to review data cleaning and EDA steps

Use the provided Python script to load cleaned data into MySQL

Execute the SQL queries to generate KPIs and insights

Open the Power BI file to explore the interactive dashboard

Review the report and presentation for summarized insights
