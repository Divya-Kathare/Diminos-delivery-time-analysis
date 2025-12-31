# 🍕 Diminos Delivery Time Analysis  
### Percentile-Based SLA & Operational Risk Assessment

---

## 🧩 Problem Statement
Diminos evaluates franchise performance using a strict service-level agreement (SLA):
> **95% of orders must be delivered within 31 minutes.**

Failure to meet this percentile-based metric can result in penalties or loss of franchise rights.  
This project analyzes real delivery-time data to assess store performance, identify risks, and
derive actionable insights to maintain SLA compliance.

---

## 📁 Dataset Overview
- **File:** `diminos_data.csv`
- **Granularity:** One record per order
- **Key Metric:** Delivery time (in minutes)

### Key Columns
| Column | Description |
|------|------------|
| order_id | Unique identifier for each order |
| order_placed_at | Timestamp when order was placed |
| order_delivered_at | Timestamp when order was delivered |
| delivery_minutes | Total delivery duration (minutes) |
| order_hour | Hour of the day when order was placed |

---

## 🧠 Analytical Approach
The analysis follows a business-first, data-driven workflow:

1. **Data Validation & Cleaning**
   - Verified timestamps and delivery duration
   - Removed invalid or anomalous records

2. **Core KPI Evaluation**
   - Mean and median delivery time
   - **95th percentile delivery time (primary SLA metric)**
   - Percentage of orders breaching 31 minutes

3. **Root Cause Analysis**
   - Hour-wise delivery performance
   - Peak-load vs delay relationship
   - Identification of tail-risk orders (slowest 5%)

4. **Visualization & Interpretation**
   - Delivery time distribution
   - Long-tail behavior beyond SLA threshold

---

## 📈 Key Insights
- Average and median delivery times appear healthy, but **averages are misleading**.
- A **small subset of late orders (≈5%)** disproportionately impacts the 95th percentile.
- Delivery delays are strongly correlated with **peak order hours**, indicating capacity constraints.
- Controlling tail delays is far more effective than optimizing already-fast orders.

---

## 🛠 Tools & Technologies
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Jupyter Notebook**

---

## ▶️ How to Run the Project
1. Clone the repository
2. Open the notebook:Diminos_Store.ipynb
3. Run all cells sequentially to reproduce the analysis and insights

---

## 🎯 Business Outcome
This project demonstrates how percentile-based KPIs require a fundamentally different
analysis approach than average-based metrics. By focusing on tail-risk orders, the store
can implement targeted operational changes to protect franchise compliance and profitability.

---

## 📌 Real-World Relevance
Applicable to:
- Food delivery & quick-commerce platforms
- SLA / SLO monitoring
- Operations analytics
- Performance risk assessment

---

🙋‍♂️ Author

Divya Kathare
SQL • Data Analyst • Data Science Enthusiast

GitHub: https://github.com/Divya-Kathare

LinkedIn: https://www.linkedin.com/in/divya-kathare-41323a3a0
---

⭐ If you find this project useful, consider starring the repository.

