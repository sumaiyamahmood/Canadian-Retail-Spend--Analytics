# 🇨🇦 Canadian Consumer Spend Analytics
**Executive Dashboard | Power BI | Data Modeling**

## 🎯 Business Problem
The objective of this project was to take unstructured, stacked transaction data and transform it into a relational model to identify spending habits across Canadian cities (Vancouver & Mississauga). 

## 🛠 Key Features
- **Advanced Data Cleaning:** Used Power Query to unpivot stacked records and label appropriate data types.
- **Star Schema Architecture:** Separated transactions into a central Fact table with related Dimension tables for Merchants and Dates.
- **Merchant Categorization:** Logically grouped entities (e.g., **Costco/Simons** as Retail, **Bamyan Kabob** as Dining, and **City of Vancouver** as Public Services).
- **Interactive KPIs:** Created DAX measures for Total Spend, Transaction Count, and Average Ticket Size.

## 📈 Key Insights Found
- **Retail Dominance:** Major retailers like Costco and Simons account for the highest total spend volume.
- **Public Service Cycles:** Payments to the City of Vancouver show clear cyclical patterns, likely related to municipal tax/utility deadlines.
- **Dining Trends:** "Fast Casual" spots like Quik Chik and Bamyan Kabob show high frequency, suggesting high customer loyalty but lower per-visit spend.

## 📂 Project Structure
- `/Data`: Raw CSV source files.
- `Dashboard_Preview.png`: Visual snapshot of the final report.
- `Project_Preview.pdf`: Full report pages for quick viewing.
- `.pbip`: Power BI Project source code.
