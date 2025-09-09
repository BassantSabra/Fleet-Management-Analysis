# Fleet-Management-Analysis
# Fleet Management Dashboard

## 📊 Project Overview
This project is a **Fleet Management Dashboard** built using **Power BI**.  
It provides insights into **Revenue, Costs, Driver Performance, and Truck Utilization**, enabling better decision-making in logistics and fleet operations.

The dashboard is divided into three main sections:
1. **Fleet Management Summary (Revenue & Orders)**
2. **Cost Analysis**
3. **Drivers and Trucks Performance**

---

## 🔧 Steps Followed


### 1. Data Cleaning
Performed using **Power Query**:
- Removed duplicates and null values.
- Standardized column names.
- Fixed incorrect data types (e.g., dates, currency, numeric fields).
- Handled missing values in truck usage and cost entries.
- Derived calculated columns such as **Fuel Efficiency (KM/Liter)** and **Fuel Consumption (L/KM)**.

### 2. Data Modeling
- Created a **Star Schema**
 
- Relationships were established between fact and dimension tables for consistent analysis.
  
  <img width="1018" height="528" alt="Screenshot 2025-09-09 034623" src="https://github.com/user-attachments/assets/90dff16d-7eae-4985-af96-30af9a85c969" />


### 3. DAX Measures
Created custom measures to enhance insights:
- **Revenue Metrics**  
  - Net Revenue  
  - Revenue Variance vs. Last Year  
- **Cost Metrics**  
  - Total Cost, Fixed Cost, Variable Cost  
  - Cost per KM, Cost per Ton  
- **Driver & Truck Performance**  
  - Fuel Efficiency (KM/Liter)  
  - Fuel Consumption (L/KM)  
  - Total Fuel Cost  
  - Total Maintenance Cost  
  - Total KM Traveled  

---

## 📈 Insights Generated

<img width="836" height="458" alt="Screenshot 2025-09-08 214005" src="https://github.com/user-attachments/assets/563a9017-0d8a-41a4-9dba-c11c54097892" />


<img width="762" height="394" alt="Screenshot 2025-09-08 214041" src="https://github.com/user-attachments/assets/bc3b736d-022e-4cfd-92ee-5bc55e933fb9" />


<img width="605" height="251" alt="Screenshot 2025-09-08 214901" src="https://github.com/user-attachments/assets/860f4628-eb44-4b43-a7ac-a3784e752512" />



<img width="782" height="409" alt="Screenshot 2025-09-08 215238" src="https://github.com/user-attachments/assets/ccd62f40-266d-48c4-b181-bef85919b203" />




### 1. Fleet Management Summary
- **Net Revenue:** $485M  
- **Orders:** 92K  
- **Total Weights (Tons):** 664.17K  
- **Total KM Traveled:** 456K  
- **Key Trends:**  
  - Monthly revenue trends show seasonal peaks (Feb–June).  
  - Revenue breakdown by truck type & trailer type helps optimize utilization.  
  - Geographic analysis shows which states contribute most to revenue.

### 2. Cost Analysis
- **Total Cost:** $1.42M  
  - Fixed Cost: $969K  
  - Variable Cost: $448K  
- **Cost Efficiency Metrics:**  
  - $2.13 Cost per Ton  
  - $3.10 Cost per KM Traveled  
- **Truck Type Analysis:**  
  - Breakdown of fuel cost and maintenance cost per truck type.  
  - Helps identify high-cost vehicles and optimize usage.  
- **Scatter Analysis:** KM Traveled vs. Fuel & Maintenance Cost reveals correlation between distance and expenses.

### 3. Drivers and Trucks Performance
- Individual driver tracking (example: **Maheen Nicholls**)  
  - **41,280 KM Traveled**  
  - **9,728 Liters Consumed**  
  - **Fuel Efficiency: 4.24 KM/L**  
  - **Fuel Cost: $33,864**  
  - **Maintenance Cost: $5,674**  
- Comparison across drivers & truck types identifies:  
  - Efficient drivers with lower fuel consumption.  
  - Trucks requiring high maintenance.  
  - Optimal truck-trailer combinations.

---

## 🚀 Key Benefits
- Provides **real-time tracking** of revenue, cost, and utilization.  
- Identifies **high-performing drivers** and **cost-intensive trucks**.  
- Supports **data-driven decision-making** for cost reduction and fleet optimization.  
- Helps management **forecast future performance** and set operational KPIs.

---

## 📌 Tools & Technologies Used
- **Power BI** (Dashboard & Visuals)  
- **Power Query** (Data Cleaning & Transformation)  
- **SQL (AdventureWorks DB)** (Data Source)  
- **DAX** (Measures & KPIs)  

---

## 📂 Project Structure
