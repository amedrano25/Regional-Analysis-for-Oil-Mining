# 🛢️ Machine Learning in Business: Oil Well Profit Forecasting

## 📌 Project Overview
This project simulates a real-world task at **OilyGiant Mining Company**: selecting the most profitable location for a new oil well.  
Using **machine learning** and **statistical risk analysis**, I built a model to predict oil reserves and determine which region offers the highest expected profit with minimal risk.

---

## 🎯 Objective
- Build a predictive model for oil well reserves.
- Estimate profit potential of each region.
- Use **bootstrapping** to quantify risk and expected returns.
- Recommend the optimal region for development.

---

## 📊 Dataset
Three synthetic datasets (geo_data_0.csv, geo_data_1.csv, geo_data_2.csv) containing:
- `id`: unique oil well identifier  
- `f0, f1, f2`: feature variables  
- `product`: volume of reserves (in thousand barrels)

---

## 🔧 Methodology
1. **Data Preparation**
   - Cleaned and split data (75% train / 25% validation).
   - Ensured consistency across regions.

2. **Model Training**
   - Trained **Linear Regression** models (business constraint).
   - Evaluated performance using **RMSE** and mean predicted reserves.

3. **Profit Calculation**
   - Applied business constraints:  
     - Budget = $100M for 200 wells  
     - Revenue = $4.5k per thousand barrels  
   - Selected top 200 predicted wells per region.
   - Calculated expected profit.

4. **Risk Analysis**
   - Implemented **Bootstrapping (1000 iterations)** to simulate profits.
   - Measured:
     - Average profit
     - 95% confidence interval
     - Risk of losses (target < 2.5%)

---

## 💡 Key Findings
- Only regions meeting risk < 2.5% were considered.
- Among them, the region with **highest average profit** was selected.
- Final recommendation: **[Insert chosen region + justification here]**.

---

## 🛠️ Tools & Libraries
- Python (pandas, NumPy, scikit-learn, matplotlib)
- Bootstrapping for statistical simulation

---

## 📂 Project Structure
├── data/
│ ├── geo_data_0.csv
│ ├── geo_data_1.csv
│ ├── geo_data_2.csv
├── notebooks/
│ └── oil_well_profit_forecasting.ipynb
├── README.md


---

## ✅ Conclusion
This project demonstrates how **machine learning models** can be combined with **business rules** and **risk analysis** to make informed investment decisions in resource exploration.
