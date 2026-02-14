# 📊 Superstore Sales Analytics Dashboard

Interactive Power BI dashboard analyzing 4 years of retail sales data to identify profitability drivers and optimization opportunities.

## 🎯 Project Overview

This project analyzes 9,994 retail transactions across 4 years (2014-2017) to uncover sales trends, profitability patterns, and strategic opportunities for a superstore business.

### Key Objectives:
- Track sales performance and profitability metrics
- Identify top-performing categories and products
- Analyze customer segmentation patterns
- Evaluate discount strategy effectiveness
- Provide actionable business recommendations

## 📈 Key Insights

### Business Metrics:
- **Total Revenue:** $2.3M across 5,009 orders
- **Profit Margin:** 12.5% overall
- **Customer Base:** 793 unique customers
- **Time Period:** 2014-2017 (4 years)

### Critical Findings:
1. 💡 **Technology Category:** Highest profitability at 17.4% margin
2. ⚠️ **Discount Impact:** $99K+ lost to excessive discounting (40%+ rates)
3. 📍 **Regional Variance:** 38% margin difference between top (NY: 23.8%) and bottom (TX: -15%) performing states
4. 📦 **Product Issues:** 301 products currently unprofitable
5. 👥 **Customer Segments:** Home Office segment shows highest margin (14%)

### Business Recommendations:
- Cap discount rates at 20% maximum → Est. $100K profit increase
- Exit or reprice 301 loss-making products → Est. $20K improvement
- Expand Technology category investment → High margin opportunity
- Implement regional pricing strategies → Address performance gaps
- Create VIP loyalty program for top customers → Improve retention

**Projected Impact:** 52% profitability improvement through data-driven optimization

## 🛠️ Tools & Technologies

- **Power BI Desktop** - Dashboard development and visualization
- **DAX** (Data Analysis Expressions) - Custom calculations and measures
- **Power Query (M)** - Data extraction, transformation, and loading (ETL)
- **Data Modeling** - Star schema with Calendar table
- **Microsoft Excel** - Data source management

## 📊 Dashboard Features

### Interactive Visualizations:
- **Executive KPIs:** Real-time cards showing Sales, Profit, Orders, Margin
- **Trend Analysis:** Time-series line charts with year-over-year comparison
- **Category Performance:** Bar charts comparing product categories
- **Geographic Distribution:** Map visualization of sales by state
- **Customer Segmentation:** Donut charts showing segment breakdown
- **Dynamic Filtering:** Interactive slicers for Year, Region, and Category

### Technical Implementation:
- 20+ Power Query transformation steps
- 10+ custom DAX measures
- Proper data modeling with relationships
- Date table for time intelligence
- Resolved data quality issues (dates, types, negatives)

## 📁 Repository Structure
```
├── Dashboard/
│   ├── Superstore_Dashboard_v1.pbix    # Main Power BI file
│   └── Superstore_Dashboard.pdf        # PDF export
├── Screenshots/                         # Dashboard screenshots
├── Documentation/                       # Project documentation
├── Data/                               # Original dataset
└── README.md                           # This file
```

## 🚀 Getting Started

### Prerequisites:
- Power BI Desktop (free download from Microsoft)
- Windows OS (Power BI Desktop requirement)

### Installation:
1. Download Power BI Desktop from [Microsoft's website](https://powerbi.microsoft.com/desktop/)
2. Clone this repository:
```bash
  [ git clone https://github.com/YOUR-USERNAME/superstore-powerbi-dashboard.git](https://anishjoelsamuelmani-dotcom.github.io/Superstore-PowerBI-Analytics/)
```
3. Open `Superstore_Dashboard_v1.pbix` in Power BI Desktop
4. Explore the interactive dashboard!

### Alternative (No Installation):
- View the PDF version in the `Dashboard` folder
- Check `Screenshots` folder for visual previews

## 💡 Key Learnings

This project enhanced my skills in:
- **Data Cleaning:** Handling messy real-world data with missing values and inconsistencies
- **ETL Processes:** Transforming raw data into analysis-ready format
- **Business Intelligence:** Translating data into actionable business insights
- **Data Visualization:** Creating intuitive, interactive dashboards
- **DAX Programming:** Writing efficient calculations and measures
- **Storytelling with Data:** Communicating insights to stakeholders

## 📊 Dataset Information

**Source:** Superstore Sales Sample Dataset  
**Scope:** Retail sales transactions  
**Period:** 2014-2017  
**Records:** 9,994 transactions  
**Fields:** 21 columns including:
- Order & Customer Information
- Product Details (Category, Sub-Category)
- Geographic Data (State, City, Region)
- Sales Metrics (Sales, Profit, Quantity, Discount)

## 🎓 Academic Context

This project was completed as part of my **MSc in Business Analytics** program, demonstrating competencies in:
- Data analysis and visualization
- Business intelligence tools
- Strategic decision-making
- Technical documentation
- Professional communication

## 📄 License

This project is licensed for educational and portfolio purposes.  
Dataset: Publicly available sample data

## 👤 Author

**Anish Joel Samuel Mani**  
MSc Business Analytics Student  
[LinkedIn] www.linkedin.com/in/anishjoel | [Portfolio] https://anishjoelsamuelmani-dotcom.github.io/My-portfolio/ | [Email] anishjoelsamuelmani@gmail.com

## 🤝 Connect With Me

Found this project interesting? Let's connect!
- 💼 [LinkedIn] (www.linkedin.com/in/anishjoel)
- 📧 Email: anishjoelsamuelmani@gmail.com
- 🌐 Portfolio: https://anishjoelsamuelmani-dotcom.github.io/My-portfolio/

## ⭐ Acknowledgments

- Sample dataset from Tableau/Power BI community
- Inspiration from real-world business analytics challenges
- Power BI community for technical guidance
