# Predicting Air Quality Using Machine Learning: AQI Analysis & Business Impact Assessment

This project explores how key pollutants influence the Air Quality Index (AQI) and uses machine learning to predict AQI levels. Through extensive EDA, hypothesis testing, and modeling, the project provides actionable insights for businesses seeking to manage environmental impact, ensure regulatory compliance, and protect workforce health.

---

## Project Overview
Air quality directly affects public health, business operations, and regulatory compliance. This project analyzes a multi‑city air pollution dataset to:
- Understand pollutant contributions to AQI  
- Explore seasonal and regional variations  
- Evaluate traffic‑related emissions  
- Build predictive models for AQI forecasting  
- Provide insights for business sustainability strategies  

The analysis combines statistical methods, visualization, and machine learning to uncover patterns and support data‑driven decision‑making.

---

## Dataset Description
The dataset includes **3,000+ observations** across multiple cities, containing:
### **Key Features**
- **Pollutants:** PM2.5, PM10, NO2, SO2, CO, O3  
- **Weather:** Temperature, humidity, wind speed/direction, visibility, pressure  
- **Temporal:** Hour, day of week, month, season, year  
- **Geographic:** City, latitude, longitude, region (derived)  
- **Target Variable:** AQI  

### **Data Characteristics**
- No missing values after preprocessing  
- Mix of continuous, categorical, and temporal features  
- Data collected from air quality monitoring stations and meteorological sources  

---

## Background & Motivation
Air pollution is a major global concern, with PM2.5 and NO2 strongly linked to respiratory and cardiovascular diseases. Businesses increasingly rely on data analytics to:
- Monitor environmental impact  
- Predict high‑pollution periods  
- Optimize operations (e.g., logistics, workforce scheduling)  
- Ensure compliance with environmental regulations  

Machine learning enables accurate AQI forecasting, helping organizations take proactive measures.

---

## Project Goals
1. **Analyze pollutant influence on AQI**  
2. **Study seasonal and regional AQI variations**  
3. **Develop machine learning models for AQI prediction**  
4. **Evaluate traffic‑related pollutant impact**  
5. **Provide actionable insights for businesses and policymakers**

---

## Analytical Approach
### **1. Exploratory Data Analysis (EDA)**
- Summary statistics  
- Distribution plots  
- Seasonal and regional comparisons  
- Outlier detection  
- Correlation heatmaps  

### **2. Feature Engineering**
- Encoding categorical variables  
- Creating derived features (season, region, hour)  
- Handling multicollinearity using VIF  

### **3. Machine Learning Models**
Models trained and evaluated:

- **Random Forest Regressor**  
- **XGBoost Regressor**  
- **Gradient Boosting Regressor**  
- **Weighted Least Squares (baseline)**  

**Evaluation Metrics:**
- R² Score  
- MAE  
- RMSE  

### **4. Data Preprocessing**
- Missing value handling  
- Label encoding & one‑hot encoding  
- Normalization of continuous features  
- Train‑test split  

---

## Hypothesis Testing
The project evaluates five hypotheses:

1. **PM2.5 is the most influential AQI predictor**  
   - Partially supported; important but not the top feature in all models  

2. **Winter months have higher AQI**  
   - Supported; heating emissions increase pollution  

3. **Northern industrial cities have higher AQI than southern coastal cities**  
   - Supported; industrial activity drives higher pollution  

4. **ML models can predict AQI with >95% accuracy**  
   - Not supported; R² values below 0.95  

5. **NO2 and SO2 strongly correlate with AQI during peak traffic hours**  
   - Supported; traffic emissions significantly raise AQI  

---

## Key Insights
- PM2.5, NO2, and SO2 are major contributors to AQI  
- Winter months show significantly higher pollution  
- Industrial northern cities consistently record higher AQI  
- Traffic emissions spike AQI during rush hours  
- Non‑linear ML models outperform linear models but do not reach 95% accuracy  

---

## Tools & Technologies
| Tool | Purpose |
|------|---------|
| **Python** | Data analysis & modeling |
| **Pandas / NumPy** | Data manipulation |
| **Matplotlib / Seaborn** | Visualization |
| **Scikit‑learn** | ML models & preprocessing |
| **XGBoost** | Advanced regression modeling |
| **Jupyter Notebook** | Interactive analysis |

---

## Project Structure
```
/AQI-Analysis-ML
│── data/                 # Raw and cleaned datasets
│── notebooks/            # EDA and modeling notebooks
│── src/                  # Preprocessing and model scripts
│── results/              # Visualizations and model outputs
│── README.md             # Project documentation
```

---

## Business Recommendations
- **Monitor AQI forecasts** to adjust operations on high‑pollution days  
- **Optimize fleet and logistics schedules** to reduce peak‑hour emissions  
- **Invest in cleaner technologies** in industrial regions  
- **Implement seasonal mitigation strategies**, especially in winter  
- **Use predictive analytics** to stay ahead of regulatory requirements  

---

## ⭐ If you find this project helpful, consider starring the repository!
