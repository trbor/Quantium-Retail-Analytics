# 🧠 Quantium Virtual Internship – Task 1  
## 📊 Retail Strategy and Analytics: Customer & Transaction Analysis

This project is part of the **Quantium Virtual Internship (QVI) – Retail Analytics** program.  
The task involves analyzing a supermarket's transaction and customer data to uncover insights into chip purchasing behaviour, customer segments, and provide commercial recommendations.

---

## 🚀 Objectives
- Clean and prepare transaction and customer datasets  
- Conduct exploratory data analysis (EDA)  
- Create new features (brand, pack size)  
- Analyze customer segments by **Lifestage** and **Premium customer flag**  
- Perform statistical testing (t-test)  
- Deep dive into target customer segment for insights  
- Provide commercial recommendations  

---

## 🗂️ Dataset Description
1. **QVI_transaction_data.csv**  
   - Contains chip purchase transactions:  
   `DATE, LYLTY_CARD_NBR, PROD_NAME, PROD_QTY, TOT_SALES`  

2. **QVI_purchase_behaviour.csv**  
   - Contains customer demographics and purchase behaviour:  
   `LYLTY_CARD_NBR, LIFESTAGE, PREMIUM_CUSTOMER`

---

## 🔧 Tools & Libraries
- **Python 3.10+**  
- **Pandas, Numpy** – Data wrangling  
- **Matplotlib, Seaborn** – Visualizations  
- **Scipy** – Statistical tests  
- **Jupyter Notebook** – Analysis environment  

---

## 📊 Key Steps in Analysis
1. **Data Cleaning**
   - Converted `DATE` column to datetime format  
   - Removed non-chip products (e.g. Salsa)  
   - Detected and excluded outlier customers (bulk buyers)  
   - Standardized product names and extracted:
     - `PACK_SIZE` from product name
     - `BRAND` from product name  

2. **Feature Engineering**
   - Derived `PACK_SIZE` (in grams)  
   - Derived `BRAND` from product description  

3. **Merge Datasets**
   - Transaction data merged with customer demographics using `LYLTY_CARD_NBR`  

4. **Exploratory Data Analysis**
   - Sales trends over time  
   - Customer segmentation by **Lifestage** and **Premium Customer**  
   - Units per customer and average price per unit  

5. **Statistical Analysis**
   - Conducted t-tests to compare price sensitivity across segments  

6. **Deep Dive**
   - Focused on **Mainstream Young Singles/Couples** segment  
   - Identified brand and pack-size preferences  

---

## 📈 Insights
- **Key Customers:** Budget older families and mainstream young singles/couples are the largest contributors to chip sales.  
- **Pack Size:** 175g packs are the most popular across all segments.  
- **Brand Preference:** Kettle and Doritos are strongly preferred by young singles/couples.  
- **Seasonality:** Sales spike in December, especially before Christmas (shops closed on Christmas Day).  

---

## ✅ Recommendations
1. Focus marketing campaigns on **mainstream young singles/couples** and **budget older families**.  
2. Promote **175g pack sizes** more aggressively.  
3. Partner with popular brands like **Kettle** and **Doritos** for targeted campaigns.  
4. Run festive promotions in December to leverage sales spike.  
5. Explore bundling offers to increase basket size for lower-frequency buyers.  

---



## 🏆 Outcome
This analysis provides actionable insights for the retail client, enabling data-driven decisions on promotions, customer targeting, and inventory strategy.

---

