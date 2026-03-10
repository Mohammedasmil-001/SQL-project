# SQL-project
# BMW Worldwide Sales Analysis (2010–2024)

## 📊 Project Overview

This project analyzes **BMW worldwide car sales from 2010 to 2024** to identify trends in customer preferences, regional demand, pricing patterns, and model performance. The analysis combines **SQL queries and Excel-based data processing** to generate insights that support data-driven business decisions.

The goal is to understand how factors such as **fuel type, pricing, region, transmission, and vehicle models** influence BMW's global sales performance.

---

## 🎯 Business Problem

BMW operates in a highly competitive automotive market where customer preferences and regional demand change rapidly. Without structured data analysis, it becomes difficult to understand:

* Which regions generate the highest sales
* Which BMW models perform best
* How pricing varies across regions
* How fuel type, engine size, and transmission affect sales
* What customer preferences drive demand

This project provides a data-driven analysis to help improve **marketing strategies, production planning, and regional sales performance**. 

---

## 🗂 Dataset Information

**Source:** Kaggle – BMW Worldwide Sales Records
**Time Period:** 2010 – 2024

### Dataset Columns

* Model – BMW car model
* Year – Year of sale
* Region – Sales region
* Colour – Car colour
* Fuel Type – Petrol, Diesel, Hybrid, Electric
* Transmission – Manual / Automatic
* Engine Size – Engine capacity
* Mileage (km)
* Price (USD)
* Sales Volume – Units sold
* Sales Classification – High / Low

---

## 🧹 Data Cleaning

The dataset was cleaned and prepared using the following steps:

* Removed duplicate records
* Handled missing values
* Standardized column names
* Converted numerical data types
* Normalized categorical values
* Treated outliers

---

## 🗄 Data Model

The project uses a **fact-dimension data model**.

**Fact Table**

* `Fact_bmw_sales`

**Dimension Tables**

* `dim_model`
* `dim_regions`
* `dim_colors`
* `dim_fuel_types`
* `dim_transmission`

Each dimension table has a **1-to-many relationship** with the fact table, enabling structured analysis of sales data. 

---

## 🔍 Key Analysis Questions

The project answers several important business questions:

1. How have **electric vehicle sales changed over time** compared to petrol and diesel?
2. What is the **price range of BMW cars in each region**?
3. How has the **average BMW car price changed each year**?
4. What is the **total sales volume per year**?
5. Which **BMW models generate the highest revenue**?
6. Which **regions have the highest sales volume**?
7. What are the **top 5 BMW models by sales volume**?
8. Which **car colours are most preferred by customers**?
9. What is the **most preferred transmission type**?
10. How do **sales vary by fuel type**?

---

## 📈 Key Insights

### Market Trends

* Electric vehicle sales show **steady growth**, especially after 2020.
* Petrol and diesel sales are **declining or stagnating**.
* Average BMW car price **gradually increases over time**.

### Sales Performance

* Sales peaked in certain years such as **2022**, indicating strong demand cycles.
* Some regions dominate total sales volume while others show lower market penetration.

### Customer Preferences

* Certain BMW models consistently appear in the **top 5 by sales volume**.
* Popular colours include **red, silver, and white**.
* Manual transmission shows slightly higher preference than automatic.
* Hybrid vehicles currently hold the **largest share of fuel-type sales**.

---

## 💡 Business Recommendations

### 1. Expand Electric Vehicle Strategy

* Increase EV production in regions with rising adoption.
* Offer incentives to accelerate EV market growth.

### 2. Region-Based Pricing Strategy

* Promote premium models in high-income markets.
* Offer affordable models in price-sensitive regions.

### 3. Promote High Revenue Models

* Focus marketing campaigns on top-performing models.
* Introduce upgraded variants of successful models.

### 4. Strengthen Weak Regions

* Improve dealer networks and local marketing.
* Introduce region-specific promotions.

### 5. Align Inventory with Customer Demand

* Stock more popular colors and models.
* Maintain strong hybrid lineup while transitioning toward EVs.

---

## 🛠 Tools & Technologies

* SQL
* Excel
* Power Query
* Data Cleaning
* Data Modeling
* Data Analysis

---

## 📌 Conclusion

This analysis highlights how **customer preferences, fuel types, pricing, and regional demand influence BMW's global sales performance**. The insights can help guide strategic decisions related to production, pricing, marketing, and electric vehicle expansion. 

---

## 👨‍💻 Author

**Mohammed Asmil**

If you found this project useful, feel free to ⭐ the repository.
