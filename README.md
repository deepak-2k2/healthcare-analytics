![Healthcare Analytics Dashboard](images/head.png)

# 🏥 Healthcare Analytics Dashboard (End-to-End Project)

An end-to-end healthcare analytics project analyzing **patients, insurance claims, financial performance, and pharmacy inventory**, delivered through an interactive **Power BI dashboard**.

This project follows a real-world analytics workflow:
**Exploratory Data Analysis → Business-rule data finalization → Dashboard storytelling**.

---

## 📌 Business Questions Answered

1. Who are the patients and what clinical patterns exist?
2. How do insurance claims progress through the lifecycle and where do they fail?
3. Where is revenue generated and where is it leaking?
4. Are pharmacy operations sustainable given medication demand and inventory levels?

---

## 🧱 Project Structure

```
healthcare-analytics/
│
├── data/
│   └── healthcare_final_for_powerbi.csv   # Final curated dataset
│
├── notebooks/
│   └── healthcare_analysis.ipynb           # EDA & data preparation
│
├── powerbi/
│   └── healthcare_analytics.pbix           # Interactive Power BI dashboard
│
├── images/
│   ├── patient_clinical_overview.png
│   ├── claims_funnel.png
│   ├── financial_performance.png
│   └── pharmacy_inventory.png
│
└── README.md
```

---

## 🧹 Data Preparation & Cleaning

Data preparation focused on **business-rule enforcement rather than over-cleaning**:

- Enforced financial hierarchy:
  - `approved_amount ≤ claim_amount ≤ billing_amount`
- Aligned claim logic with statuses (Approved / Denied / Pending)
- Preserved expected missing values based on business logic
- Standardized date and numeric data types for reporting
- Avoided unnecessary transformations on categorical fields (e.g., names)

The finalized, Power BI–ready dataset is stored as:
```
healthcare_final_for_powerbi.csv
```

---

## 📊 Dashboard Preview

### Patient & Clinical Overview
![Patient & Clinical Overview](images/patient_clinical_overview.png)

### Claims & Insurance Funnel
![Claims & Insurance Funnel](images/claims_funnel.png)

### Financial Performance
![Financial Performance](images/financial_performance.png)

### Pharmacy & Inventory
![Pharmacy & Inventory](images/pharmacy_inventory.png)

---

## 📈 Dashboard Pages & Key Insights

### 1️⃣ Patient & Clinical Overview
- Patient demographics (age, gender)
- Admission types (Emergency, Urgent, Elective)
- Common medical conditions
- Patient distribution across hospitals

**Insight:**  
Emergency admissions and a limited set of conditions drive the majority of patient volume.

---

### 2️⃣ Claims & Insurance Funnel
- Cumulative claims funnel from submission to payment
- Approval vs denial outcomes
- Denial reason analysis
- Denial rate by insurance provider

**Insight:**  
Most claims drop off before approval, with denials distributed across multiple operational and policy-related reasons.

---

### 3️⃣ Financial Performance
- Total billed vs approved amounts
- Revenue leakage and leakage percentage
- Revenue by hospital and insurance provider

**Insight:**  
A measurable gap exists between billed and approved amounts, highlighting revenue leakage opportunities.

---

### 4️⃣ Pharmacy & Inventory
- Pharmacy revenue by medication
- Quantity sold by medication
- Low-stock risk indicator
- Inventory level vs demand comparison

**Insight:**  
High-demand medications with low inventory levels represent potential operational risk.

---

## 🛠 Tools & Technologies

- **Python** (pandas, numpy) – Exploratory Data Analysis & data preparation  
- **Power BI** – Dashboard development & storytelling  
- **DAX** – Measures, KPIs, and funnel logic  

---

## 🧠 Analytics Techniques Used

- Exploratory Data Analysis (EDA)
- Funnel analysis using cumulative stage logic
- KPI design using measures (not calculated columns)
- Business-rule data validation
- Dashboard storytelling and UX design

---

## 🚀 How to Use

1. Clone the repository
2. Open `powerbi/healthcare_analytics.pbix` in Power BI Desktop
3. Ensure the data source points to:
   ```
   data/healthcare_final_for_powerbi.csv
   ```
4. Use global slicers (date, hospital, insurance provider) to explore insights

---

## 📌 Author

**Deepak**  
