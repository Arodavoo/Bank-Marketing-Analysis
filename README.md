# Bank Marketing Campaign Analysis

An **Exploratory Data Analysis (EDA)** of a bank's telemarketing campaign to identify key drivers for **customer term deposit subscriptions**.  

This project moves from raw statistical profiling to **identifying high-value customer segments** using Python.

---

## Key Takeaways

- **The "Debt-Free" Advantage:** Customers without housing loans are **2x more likely to subscribe** than those with existing housing debt (15.3% vs 8.6%).  
- **Past Success is the Best Predictor:** Customers who previously subscribed have a **64.3% conversion rate** in the current campaign.  
- **Educational Correlation:** There is a **linear relationship between education and conversion**; tertiary-educated clients lead with a **14.3% success rate**.  
- **The "Whale" Outliers:** Account balances are extremely skewed (**6.59**), with a few high-net-worth individuals holding up to ₦71,188, while the median sits at only ₦443.  

---

## Data Insights

### Demographic Profile
- **Age:** Core customer base is aged 33–49. Distribution is moderately right-skewed (**0.70**), showing a concentration of middle-aged professionals.  
- **Employment:** Management (**21.4%**) and Blue-collar (**20.9%**) roles dominate the dataset.  

### Financial Status
- **Balance Skewness:** Significant gap between Mean (1,423) and Median (443) confirms that a small percentage of **"Whales"** inflate average wealth metrics.  
- **Subscription Link:** Successful conversions (`yes`) correlate with higher average balances (1,573 vs 1,403).  

### Campaign Performance
- **Engagement:** Success is heavily tied to **call duration**. Boxplot analysis shows that `yes` outcomes have significantly higher engagement times.  
- **Frequency:** There appears to be a **sweet spot for contact frequency**; increasing campaign calls beyond a certain point yields **diminishing returns**.  

---

## Recommendations

1. **Segment by Debt Status:** Prioritize leads without housing or personal loans for **higher ROI**.  
2. **Engagement Focus:** Train sales staff on **engagement quality**, not call volume, as duration is a primary success metric.  
3. **Target High-Education Demographics:** Focus on **tertiary-educated segments** for premium savings products.  

---

## Tools Used

- **Python** (pandas, numpy, matplotlib, seaborn)  
- **Jupyter Notebook**  
- **Excel** (for initial inspection and validation)  

