<div align="center">

![Restaurant Sales Analysis — Power BI Dashboard](Screenshot/Sales_Overview.png)

# 🍽️ Restaurant Sales & Performance Analysis

**An interactive Power BI project exploring restaurant revenue, customer ordering patterns, menu performance, and meal-wise demand to guide business decisions.**

**Power BI** · **DAX** · **Power Query** · **Microsoft Excel** · **Data Visualization**

[📊 Power BI Dashboard](Dashboard/Sales_Analysis.pbix) · [📁 Excel Dataset](Data/Project%20Sales%20Data%20%281%29.xlsx) · [📽️ Project Presentation](Presentation/Restaurant_Sales_Analysis_Updated.pptx)

</div>

---

## 📌 Project Overview

This project examines restaurant transaction data to find the most and least ordered items, assess sales by meal type, compare pricing and quantities, and identify opportunities for inventory planning and menu optimization. It was developed as a Power BI data analytics project using an Excel dataset and interactive report visuals.

## 🎯 Business Questions

- Which menu items sell the most and the least?
- Are more units purchased per order line for lower-priced or higher-priced items?
- How do item demand and sales contribution differ across breakfast, lunch, evening snacks, and dinner?
- Which three items perform best and worst in each meal type, by quantity and by sales amount?
- Which items are ordered across multiple meal periods?
- Which menu decisions may reduce waste or improve revenue?

## 📊 Sales Summary

| KPI | Result |
|---|---:|
| Total Revenue | ₹46,820 |
| Total Orders | 351 |
| Units Sold | 573 |
| Average Order Value | ₹133.39 |
| Unique Menu Items | 22 |
| Meal Types | 4 |

> Figures are from the accompanying project analysis. If you refresh or modify the source data, these values may change.

## 🖥️ Dashboard Preview

![Power BI Sales Overview](Screenshot/Sales_Overview.png)

The report combines key metrics with revenue trends, meal-wise comparisons, top-selling items, and slicers for interactive analysis.

## 🔎 Key Findings

- **Lunch** has the highest revenue contribution (approximately **42.65%**).
- **Tea and coffee** are among the most frequently ordered menu items.
- **Chicken Biryani** is a leading contributor to item-wise revenue.
- Lower-priced items show a higher average number of units per order line than higher-priced items in the project analysis.
- Several menu items are ordered during more than one meal period, informing meal-time menu planning.

## 💡 Business Recommendations

1. **Plan inventory around demand:** Prioritize stock and operational readiness for high-volume periods and popular dishes.
2. **Review low-demand items:** Consider smaller preparation batches or limited meal-time availability before deciding to remove an item.
3. **Use meal-wise promotions:** Test targeted combinations or offers during lower-revenue periods.
4. **Retain revenue-driving products:** Protect availability and service quality for high-demand, high-revenue menu items.
5. **Measure profitability properly:** Capture ingredient, labor, and operating costs before making claims about margins or profit improvement.

## 🧰 Tools and Skills

| Tool | Use |
|---|---|
| Power BI Desktop | Interactive report and charts |
| DAX | Measures for revenue, orders, quantities, and KPIs |
| Power Query | Data cleaning and transformation |
| Microsoft Excel | Source transaction dataset |
| PowerPoint | Project findings and presentation |

## 📂 Repository Structure

```text
Restaurant-Sales-Analysis-PowerBI/
├── Dashboard/
│   └── Sales_Analysis.pbix
├── Data/
│   └── Project Sales Data (1).xlsx
├── Presentation/
│   └── Restaurant_Sales_Analysis_Updated.pptx
├── Screenshot/
│   └── Sales_Overview.png
└── README.md
```

## 🚀 Explore the Project

1. Download or clone this repository.
2. Open [`Dashboard/Sales_Analysis.pbix`](Dashboard/Sales_Analysis.pbix) in **Power BI Desktop**.
3. If prompted, update the Excel source location in Power Query to the downloaded dataset.
4. Refresh the data and use the available visuals and filters to explore the report.
5. Review the [project presentation](Presentation/Restaurant_Sales_Analysis_Updated.pptx) for detailed analysis and recommendations.

## ⚠️ Limitations and Data Privacy

- The source data covers a short observation period, so findings should not be generalized to the restaurant's long-term performance without further data.
- Sales revenue is **not profit**. Without ingredient, staffing, and operating costs, actual profitability and savings cannot be calculated.
- **Privacy notice:** The currently uploaded Excel workbook contains customer names and contact numbers. A sanitized copy should replace the publicly shared workbook. The PBIX should also be checked for imported personal information.

## 👨‍💻 Project Author

**Joydeep Mullick**  
[GitHub Profile](https://github.com/joydeepmullick6291-dot)

*Project based on an Anudip Power BI assignment.*
