# 🔹 Task 2 – Outlier Detection

### Problem
Identify outliers in **mean energy consumption [kWh/100 km]** using the **IQR method**.

---

### Approach
- Calculated Q1, Q3, and IQR
- Applied the rule:
  - Lower Bound = Q1 – 1.5 * IQR
  - Upper Bound = Q3 + 1.5 * IQR
- Filtered values outside this range

---

### Insights
- ✅ No significant outliers detected
- The dataset is consistent, suggesting reliable measurements of EV energy efficiency
