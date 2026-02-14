# 📊 Superstore Sales Analytics Dashboard

Interactive Power BI dashboard analyzing 4 years of retail sales data to identify profitability drivers and optimization opportunities.

![Dashboard Preview](Screenshots/dashboard-main.png)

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
   git clone https://github.com/YOUR-USERNAME/superstore-powerbi-dashboard.git
```
3. Open `Superstore_Dashboard_v1.pbix` in Power BI Desktop
4. Explore the interactive dashboard!

### Alternative (No Installation):
- View the PDF version in the `Dashboard` folder
- Check `Screenshots` folder for visual previews

## 📸 Screenshots

### Executive Dashboard
![Executive Dashboard](Screenshots/dashboard-main.png)

### Key Insights
![Insights View](Screenshots/dashboard-insights.png)

### Data Model
![Data Model](Screenshots/data-model.png)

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
[LinkedIn](https://linkedin.com/in/YOUR-PROFILE) | [Portfolio](https://your-portfolio.com) | [Email](mailto:your.email@example.com)

## 🤝 Connect With Me

Found this project interesting? Let's connect!
- 💼 [LinkedIn](https://linkedin.com/in/YOUR-PROFILE)
- 📧 Email: your.email@example.com
- 🌐 Portfolio: your-portfolio.com

## ⭐ Acknowledgments

- Sample dataset from Tableau/Power BI community
- Inspiration from real-world business analytics challenges
- Power BI community for technical guidance

---

**⭐ If you found this project helpful, please consider starring the repository!**

Last Updated: February 2026
```

---

### **B. Create .gitignore File**

Create a file called **".gitignore"** (no extension, just .gitignore)

**Paste this content:**
```
# Power BI temporary files
*.tmp
~$*.pbix
*.pbix~

# Windows files
Thumbs.db
desktop.ini

# Mac files
.DS_Store

# Backup files
*.bak
*.backup

# Large video files (optional - remove if you want to upload videos)
*.mp4
*.mov
*.avi

# Personal notes
notes.txt
todo.txt
```

This prevents unnecessary files from being uploaded.

---

## **STEP 5: Create Repository on GitHub** (5 minutes)

### **Using GitHub Desktop:**

1. **Open GitHub Desktop**
2. Click **"File"** → **"New Repository"**
3. Fill in details:
   - **Name:** `superstore-powerbi-dashboard`
   - **Description:** "Interactive Power BI dashboard analyzing retail sales data - MSc Business Analytics project"
   - **Local Path:** Choose where your project folder is
   - **Initialize with README:** ✅ Check this (or use the README.md you created)
   - **Git Ignore:** None (you created custom .gitignore)
   - **License:** None (or MIT if you want)
4. Click **"Create Repository"**

✅ **Local repository created!**

---

## **STEP 6: Add Your Files** (5 minutes)

1. **Copy all your project files** into the repository folder that was just created

2. **In GitHub Desktop**, you'll see all files listed

3. **Review the files** - make sure:
   - ✅ README.md is there
   - ✅ .pbix file is there
   - ✅ Screenshots are there
   - ✅ No personal/sensitive data
   - ✅ File sizes are reasonable

4. **Commit the files:**
   - In bottom-left, see "Summary" field
   - Type: `Initial commit - Superstore Analytics Dashboard`
   - Description (optional): "Added Power BI dashboard, documentation, and screenshots"
   - Click **"Commit to main"**

✅ **Files committed locally!**

---

## **STEP 7: Publish to GitHub** (2 minutes)

1. Click **"Publish repository"** button (top right)

2. In the dialog:
   - ✅ Keep code private: **UNCHECK** (make it public for portfolio)
   - Organization: None
   - Description: Auto-filled
   - Click **"Publish Repository"**

3. Wait 10-30 seconds...

4. **Success!** Your project is now on GitHub!

✅ **Published to GitHub!**

---

## **STEP 8: View Your Repository Online** (1 minute)

1. In GitHub Desktop, click **"Repository"** → **"View on GitHub"**

2. Your browser opens to your GitHub repository!

3. **You should see:**
   - Your README.md displayed nicely
   - All your folders and files
   - Professional-looking project page

✅ **Live on GitHub!**

---

## **STEP 9: Enhance Your Repository** (10 minutes)

### **Add Topics/Tags:**

1. On your GitHub repository page
2. Click ⚙️ next to "About"
3. Add topics:
   - `power-bi`
   - `data-analytics`
   - `business-intelligence`
   - `dashboard`
   - `data-visualization`
   - `dax`
   - `retail-analytics`
   - `msc-project`
4. Save changes

### **Add Repository Description:**

In the "About" section, add:
```
Interactive Power BI sales analytics dashboard - MSc Business Analytics portfolio project
```

### **Add Website:**

Link to your portfolio or LinkedIn

✅ **Repository enhanced!**

---

# PART 2: 🌐 **PORTFOLIO WEBSITE INTEGRATION**

## **OPTION A: Add to LinkedIn** (Easiest - 5 minutes)

### **Method 1: Featured Section**

1. Go to your **LinkedIn Profile**
2. Scroll to **"Featured"** section
3. Click **"+ Add"** → **"Link"**
4. Paste your GitHub repository URL:
```
   https://github.com/YOUR-USERNAME/superstore-powerbi-dashboard
