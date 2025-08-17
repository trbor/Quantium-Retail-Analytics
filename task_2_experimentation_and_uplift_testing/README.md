# Quantium Virtual Internship – Retail Analytics  
## Task 2: Experimentation and Uplift Testing  

### 📌 Project Overview  
This project is part of the **Quantium Retail Strategy & Analytics Virtual Internship**.  
In **Task 2**, the objective is to evaluate the performance of a **store trial experiment** that was conducted in three trial stores (**77, 86, 88**). The analysis aims to identify whether the trial stores showed a significant uplift in performance compared to matched **control stores**.  

---

### 🛠️ Steps Performed  
1. **Data Preparation**
   - Used the cleaned dataset (`QVI_data`) from **Task 1**.  
   - Extracted store-level monthly metrics:
     - Total Sales Revenue  
     - Total Number of Customers  
     - Average Transactions per Customer  

2. **Control Store Selection**
   - Identified potential control stores using:  
     - **Pearson Correlation** (similarity in historical sales patterns)  
     - **Magnitude Distance Measure** (to quantify similarity).  
   - Selected the best control store for each trial store.  

3. **Experimentation Analysis**
   - Compared **trial vs control store performance** during the trial period.  
   - Tested for **statistically significant differences** in:  
     - Sales Revenue  
     - Customer Count  
     - Transactions per Customer  

4. **Insights & Findings**
   - Checked if performance uplift in trial stores was driven by:  
     - More customers visiting the store, or  
     - Higher transactions per customer.  

5. **Visualization**
   - Used `matplotlib` and `seaborn` to plot:  
     - Monthly trends of trial vs control stores  
     - Distribution comparisons of sales and customer metrics.  

---

### 📊 Tools & Technologies  
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)  
- **Jupyter Notebook**  
- **Statistical Analysis** (Pearson correlation, hypothesis testing)  

---

### 📈 Key Outcomes  
- Control stores were successfully matched for each trial store.  
- Uplift testing indicated whether the store trials were successful.  
- Provided insights on whether uplift was customer-driven or transaction-driven.  

