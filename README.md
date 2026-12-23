# Bike Sales: Excel Data Cleaning & Interactive Dashboard

Cleaning a customer dataset in **Excel** and building an interactive dashboard to understand which customers are most likely to buy a bike.

> Built by following the Excel project in Alex the Analyst's Data Analyst Bootcamp, then extended with my own additional analysis (car ownership and region).

![Dashboard](dashboard.png)

---

## Dataset
- **Records:** 1,026 raw rows → **1,000** after removing 26 duplicates
- **Fields:** ID, marital status, gender, income, children, education, occupation, home owner, cars, commute distance, region, age, purchased bike

## Tools
Microsoft Excel: Remove Duplicates, Find & Replace, nested `IF` formulas, pivot tables, pivot charts, slicers

---

## 1. Data cleaning
All work was done on a **separate working sheet**, keeping the raw data untouched.
- Removed **26 duplicate rows**.
- Replaced coded values with readable labels (`M`/`S` → Married/Single, `M`/`F` → Male/Female).
- Standardised income as a whole-number currency format.
- Grouped ages into brackets with a nested `IF` formula so they're easier to compare and chart.

## 2. Analysis & dashboard
Pivot tables and charts answering:
- How does average income differ between buyers and non-buyers, by gender?
- How does commute distance affect bike purchases?
- Which age groups buy the most bikes?
- *(Extension)* How does car ownership affect purchases?
- *(Extension)* Which regions buy the most?

The dashboard uses **slicers connected to every pivot table**, so all charts can be filtered at once by marital status, region and education.

## Key findings
- **48%** of the 1,000 customers bought a bike.
- **Buyers earn more on average:** men £60.1k vs £56.2k for non-buyers; women £55.8k vs £53.4k.
- **Commute distance matters:** 55–59% of people commuting 0–5 miles bought a bike, compared with **30%** of those commuting over 10 miles.
- **31–54 year olds are the strongest buyers** (55%), well ahead of younger (35%) and older (31%) customers.
- **Car ownership is the strongest signal:** **61%** of customers with no car bought a bike, compared with about **36%** of those with two or more cars.
- **The Pacific region has the highest purchase rate** (59%); North America the lowest (43%).

## Limitations
- The dataset is a training dataset, so findings show method rather than real-market conclusions.
- Purchase rates show association, not cause (e.g. owning fewer cars and buying a bike may both be driven by something else, like living in a city).

## What I learned
- Why you always work on a copy of the raw data.
- How pivot tables are essentially `GROUP BY` with a visual interface, and why you **refresh them** after the data changes.
- How to connect slicers across multiple pivot tables to build an interactive dashboard.
- Writing chart titles that state the finding, not just the topic.
