# 🔹 Task 5 – Hypothesis Testing

### Problem
Test whether there is a significant difference in the **average engine power (KM)** of Tesla vs Audi EVs.

---

### Hypotheses
- **H₀ (Null):** No significant difference in average engine power
- **H₁ (Alt):** Significant difference in average engine power

---

### Approach
- Applied `scipy.stats.ttest_ind` (two-sample T-test)
- Compared Tesla vs Audi engine power

---

### Results
- T-statistic: 1.702  
- P-value: 0.117 (> 0.05)  

✅ Fail to reject H₀ → No significant difference in average engine power

---

### Insights
- Tesla and Audi are **comparable in engine power**
- Customers should focus on **range, efficiency, charging speed** rather than horsepower
