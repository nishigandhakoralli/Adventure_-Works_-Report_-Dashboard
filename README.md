# Adventure_-Works_-Report_-Dashboard
An interactive Power BI Executive Dashboard for Adventure Works, transforming raw sales data into actionable business insights using DAX, Star Schema modeling, and advanced data visualization.
# Project Overview: Adventure Works Business Intelligence
This repository contains a comprehensive Power BI report that transforms raw sales, product, and customer data into a functional business tool. The report is designed to help stakeholders track performance across different regions and product categories.
# Key Dashboard Pages
Executive Dashboard: Tracks high-level KPIs including ₹18.5M Revenue, ₹7.9M Profit, and a 2.1% Return Rate. It features a revenue trend line and identifies "Tires and Tubes" as the most ordered product category.

Geospatial Map: A global view of sales performance using bubble maps to visualize regional density across North America, Europe, and the Pacific.

Product Detail: Offers deep-dives into specific products (like the Road Tire Tube) with Gauge charts comparing performance vs. targets and a Price Adjustment slider for "What-If" analysis.

Customer Detail: Analyzes customer segments, identifying the top customer (Mr. Maurice Shan) and breaking down orders by occupation and income level.
# Technical Implementation
Data Modeling: Established a Star Schema with centralized lookup tables for Customers, Products, and Calendar.

Advanced DAX: Created measures for Monthly Revenue vs. Target, MoM growth, and Adjusted Profit based on dynamic price changes.

UX/UI Design: Utilized consistent branding, custom tooltips, and navigation buttons to ensure a seamless user experience.
# Key Business Insights
Revenue Growth & Seasonality: Total revenue has reached ₹18.5M, showing a strong upward trend particularly in the latter half of the reporting period.

Product Performance: The "Tires and Tubes" category is the highest volume driver, appearing as both the "Most Ordered" and "Most Returned" product type, suggesting a need for quality control or fitment guide improvements.

Global Sales Distribution: High sales density is concentrated in the United States (specifically the West Coast) and Australia, while European markets like France and Germany show room for expansion.

Customer Profiling: The business serves a high-value customer base, with an average revenue of ₹1.4K per customer and a total of 17.4K unique customers.

Target Achievement: In the Product Detail view, current performance for items like the Road Tire Tube is being tracked against targets, with revenue (₹1,668) currently trailing the set goal of ₹1,804.

# Advanced Features Used
What-If Parameters: Implemented a Price Adjustment slider (currently set at 0.10) to allow stakeholders to forecast how profit margins change with price fluctuations.

Custom Tooltips: Enhanced the user experience by including a Category Tooltip page for on-hover data exploration.

Dynamic Filtering: Integrated a "Start of Quarter" and "Start of Month" slicer to allow for granular time-series analysis.
