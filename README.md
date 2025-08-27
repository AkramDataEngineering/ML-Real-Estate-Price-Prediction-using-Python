# ML-Real-Estate-Price-Prediction-using-Python
# 🏠 Real Estate Price Prediction (Python, ML)

## 📌 Overview
Real Estate Price Prediction estimates property values (houses, apartments, commercial) using historical data and ML.  
This project walks through data preparation, EDA, feature engineering, and a baseline **Linear Regression** model to predict **House price of unit area**.

---

## 📊 Dataset
Columns (7):
- **Transaction date** (object), **House age** (years)  
- **Distance to nearest MRT station** (meters)  
- **Number of convenience stores** (count)  
- **Latitude, Longitude** (geo)  
- **House price of unit area** (target)

**Notes**
- No missing values detected.
- Descriptive stats reveal wide spread in MRT distance and price.

---

## 🔎 EDA Highlights
- **Histograms**: Price is right-skewed; MRT distance has a long tail; convenience stores cluster at common counts (0, 5, 10).
- **Scatter Plots vs Price**:
  - MRT distance ⟶ **negative** trend (closer MRT ⇒ higher price)
  - Convenience stores ⟶ **positive** trend
  - House age ⟶ weak/nonlinear pattern
- **Correlations (with price)**:
  - **Distance to MRT:** ~ **-0.64** (strong negative)  
  - **Convenience stores:** ~ **+0.28** (moderate positive)  
  - **Latitude/Longitude:** weak; **House age:** near zero

---

## 🧪 Modeling
Baseline: **Linear Regression**

**Features**
- `Distance to the nearest MRT station`, `Number of convenience stores`, `Latitude`, `Longitude`

**Train/Test Split**
- 80/20 with `random_state=42`

**Evaluation**
- Plot **Actual vs Predicted**; points close to diagonal indicate good fit.
- Report **MSE / R²** (extend as needed).

---

## 🛠 Tech Stack
- **Python**: pandas, numpy  
- **Viz**: matplotlib, seaborn  
- **ML**: scikit-learn (LinearRegression, train_test_split, metrics)

---

## 🚀 How to Run
```bash
git clone https://github.com/your-username/real-estate-price-prediction.git
cd real-estate-price-prediction
pip install -r requirements.txt
jupyter notebook real_estate_price_prediction.ipynb

