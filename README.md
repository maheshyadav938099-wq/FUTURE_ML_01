# Task 1: Sales & Demand Forecasting for Businesses

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Ready-F2C811?logo=powerbi&logoColor=black)

**Internship:** Future Interns — Machine Learning Track (`FUTURE_ML_01`)  
**Author:** Mahesh Yadav (`maheshyadav938099-wq`)

---

## 📌 Project Overview
Accurate demand forecasting is critical for retail businesses to prevent stockouts, reduce overstock holding costs, and optimize supply chain planning. This project builds an end-to-end **Machine Learning forecasting pipeline** that predicts daily retail unit sales using historical transaction data, time-based feature engineering, and a `RandomForestRegressor` model.

---

## 📊 Dataset
- **Name:** Retail Store Inventory Forecasting Dataset
- **Source:** [Kaggle — Anirudh Singh Chauhan](https://www.kaggle.com/)
- **File Used:** `retail_store_inventory.csv`
- **Granularity:** Daily store/product-level records aggregated to total daily `Units Sold` (`Sales`).

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python
- **Environment:** Jupyter Lab
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (`RandomForestRegressor`, evaluation metrics)
- **Business Intelligence (Optional Export):** Power BI (`sales_forecast_output.csv`)

---

## ⚙️ Methodology & Workflow
1. **Data Cleaning & Aggregation**
   - Standardized column names and parsed `Date` into datetime objects.
   - Removed duplicates, sorted chronologically, and aggregated daily total `Units Sold`.
2. **Time-Based Feature Engineering**
   - **Calendar Features:** `Year`, `Month`, `Day`, `DayOfWeek`, and `IsWeekend`.
   - **Lag Features:** `Lag_1` (previous day's sales) and `Lag_7` (sales from the same day last week).
   - **Rolling Averages:** `Rolling_7` (7-day moving average) and `Rolling_30` (30-day moving average).
3. **Chronological Train/Test Split**
   - Used an **80% / 20% time-ordered split** (no random shuffling) to prevent data leakage from future dates into the training set.
4. **Model Training & Evaluation**
   - Trained a `RandomForestRegressor(n_estimators=200, random_state=42)` model.
   - Evaluated predictions using **MAE**, **RMSE**, and **R²** alongside residual error analysis.

---

## 📈 Model Evaluation Results
> *Note: Replace the bracketed values below with the exact output printed in Step 6 of your notebook.*

| Metric | Score | Description |
| :--- | :--- | :--- |
| **MAE** | `[Insert MAE]` | Average absolute error in units sold per day |
| **RMSE** | `[Insert RMSE]` | Root Mean Squared Error (penalizes larger forecast misses) |
| **R² Score** | `[Insert R²]` | Proportion of variance in daily sales explained by the model |

---

## 📉 Visual Outputs

### Actual vs. Forecasted Daily Sales
![Actual vs Predicted Sales](actual_vs_predicted.png)

### Forecast Error Distribution
![Error Distribution](error_distribution.png)

---

## 💡 Key Business Insights
- **Weekly Seasonality & Momentum:** Lag features (`Lag_1`, `Lag_7`) and rolling averages capture short-term demand shifts, helping inventory managers anticipate weekend vs. weekday volume changes.
- **Error-Aware Safety Stock:** The residual error distribution (`Actual - Predicted`) provides a practical baseline for setting safety stock buffers to minimize stockouts during peak demand.
- **BI-Ready Output:** The exported `sales_forecast_output.csv` enables stakeholders to plug forecast numbers directly into Power BI or Tableau for executive reporting.

---

## 📂 Repository Structure
```text
FUTURE_ML_01/
├── task1_sales_forecasting.ipynb   # Complete EDA, feature engineering, modeling & evaluation
├── actual_vs_predicted.png         # Actual vs. forecasted sales line chart
├── error_distribution.png          # Residual error distribution histogram
├── sales_forecast_output.csv       # Exported forecast results (Date, Sales, Predicted_Sales, Error)
└── README.md                       # Project documentation
```

---

## 🚀 How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/maheshyadav938099-wq/FUTURE_ML_01.git
   cd FUTURE_ML_01
   ```
2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab
   ```
3. Place `retail_store_inventory.csv` inside the folder.
4. Launch Jupyter Lab and run all cells in `task1_sales_forecasting.ipynb`:
   ```bash
   jupyter lab
   ```

---

## 🔮 Future Improvements
- Compare `RandomForestRegressor` against **XGBoost**, **Prophet**, and **SARIMA** models.
- Incorporate promotional indicators (`Discount`, `Price`, `Holiday/Promotion`) directly into the forecast features.
- Build an interactive **Power BI** or **Streamlit** dashboard for real-time store-level demand forecasting.

---

*Built as part of the **Future Interns Machine Learning Internship**.*