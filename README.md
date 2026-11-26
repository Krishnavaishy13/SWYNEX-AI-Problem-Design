# SWYNEX-AI-Problem-Design

**Project Title:** Automated Daily Vegetable Price & Stock Demand Classifier  
**Author:** Krishna Vaishy  

---

### 1. Problem Statement & Narrow AI Use Case
* **Use Case Type:** Tabular Classification & Automated Daily Summary.
* **Problem:** Small-scale local retail vegetable vendors track daily wholesale rates, leftover stock, and customer footfall manually. Without structured analysis, vendors over-purchase perishable items (leading to spoilage) or under-stock high-demand produce.
* **Goal:** Build a lightweight classification model that categorizes each vegetable item into three daily procurement tiers—**High Restock**, **Maintain Stock**, or **Reduce Order**—alongside a short automated daily summary.

### 2. Target User
* **Primary User:** Local retail vegetable store owners and daily market vendors who make procurement decisions early every morning before visiting wholesale markets (*mandis*).
* **User Need:** A fast, easy-to-read daily recommendation list that requires zero technical expertise to interpret.

### 3. Data Source & Features
* **Dataset:** A small structured CSV dataset (~500–1,000 rows) compiled from daily shop sales logs and local wholesale market price sheets over 30–60 days.
* **Input Features:**
  * `Item_Name` (e.g., Tomato, Onion, Potato, Spinach)
  * `Day_of_Week` & `Is_Weekend_or_Festival` (Boolean)
  * `Wholesale_Price_Per_Kg` (INR)
  * `Previous_Day_Sold_Kg` & `Unsold_Spoilage_Kg`
  * `Weather_Condition` (Clear, Rainy, Extreme Heat)
* **Target Label:** `Procurement_Action` (`High_Restock`, `Maintain`, `Reduce`).

### 4. Constraints & Limitations
* **Data Size:** Limited historical records (small dataset constraint), requiring simple, interpretable models (e.g., Decision Trees, Random Forest, or Logistic Regression) rather than deep neural networks to prevent overfitting.
* **Latency & Hardware:** Must run locally on standard consumer laptops (e.g., CPU-only execution in under 5 seconds) without requiring cloud GPUs or paid APIs.
* **Shelf-Life Sensitivity:** Leafy greens spoil within 24 hours, so false positives on `High_Restock` carry a higher financial penalty than root vegetables like potatoes.

### 5. Evaluation Approach
* **Primary Metrics:**
  * **Macro F1-Score:** Ensures balanced classification performance across all three procurement classes even if `Maintain` occurs more frequently than `Reduce`.
  * **Precision on `High_Restock`:** Minimizes financial loss from over-buying perishable stock that goes unsold.
* **Validation Strategy:** Time-based train/test split (e.g., first 45 days for training, last 15 days for testing) to reflect real-world forecasting without data leakage.
* **Success Criteria:** Achieve a Macro F1-Score ≥ 0.80 and reduce simulated daily unsold spoilage by at least 15% compared to baseline rule-of-thumb ordering.
