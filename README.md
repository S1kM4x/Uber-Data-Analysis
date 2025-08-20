# 🚗 Uber Trip Data Analysis & Distance Prediction

## 📊 Project Overview
A comprehensive data science project analyzing 1,156 Uber trip records to predict trip distances using machine learning algorithms. This project demonstrates the complete data science workflow from exploratory data analysis to model evaluation.

## 🎯 Project Objectives
- Predict trip distances accurately using historical data
- Identify temporal patterns in Uber trip demand
- Evaluate multiple machine learning models for regression
- Provide insights for business operations optimization

## 📈 Key Results

### Model Performance
- **Best Model:** XGBoost with **76.34% accuracy** (R² Score: 0.7634)
- **Runner-ups:** 
  - Gradient Boosting: 70.20% accuracy
  - Random Forest: 66.81% accuracy
- **Feature Engineering Impact:** 25% performance improvement
- **Model Comparison:** 11 different algorithms tested

### Key Insights
- **Peak Demand:** Fridays show 18% higher trip volume
- **Business Dominance:** 90% of trips are business-related
- **Local Focus:** 92% of trips are under 10 miles
- **Time Patterns:** Peak hours between 12-6 PM (47.6% of daily trips)
- **Main Hub:** Fort Pierce accounts for 85% of trip origins/destinations
- **Data Quality:** 43.5% missing trip purposes (filled with 'Unknown')

## 🛠️ Technologies & Tools

### Programming Languages
- **Python 3.11**

### Libraries Used
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms
- **XGBoost** - Gradient boosting framework
- **LightGBM** - Light gradient boosting
- **CatBoost** - Categorical boosting

## 📁 Project Structure
```
uber-data-analysis/
│
├── data/                           
│   └── uber_trips_dataset.csv    # Raw dataset (1,156 trips)
│
├── notebooks/                      
│   ├── 01_data_exploration.ipynb # Exploratory Data Analysis
│   ├── 02_functions_guide.ipynb  # Model functions & explanations
│   └── catboost_info/            # CatBoost model information
│
├── reports/ 
│   └── uber_trip_analysis_capstone.pdf
│
└── README.md                      # Project documentation
```

## 📋 Dataset Information

### Features
- **START_DATE**: Trip start timestamp
- **END_DATE**: Trip end timestamp  
- **CATEGORY**: Business or Personal trip
- **START**: Starting location
- **STOP**: Ending location
- **MILES**: Trip distance (target variable)
- **PURPOSE**: Trip purpose (11 categories)

### Data Statistics
- Total Records: 1,156
- Features: 7 original + engineered features
- Time Period: January - December 2016
- Missing Values: 503 PURPOSE values (43.5%)

## 🔬 Methodology

### 1. Data Preprocessing
- Handled missing values (503 PURPOSE entries filled with 'Unknown')
- Converted date strings to datetime objects
- Removed 1 incomplete record
- Final dataset: 1,155 clean records

### 2. Feature Engineering
- Extracted temporal features (day_of_week, month, time_of_day)
- Created trip duration from timestamps
- Applied categorical encoding for machine learning models
- Outlier treatment using IQR method

### 3. Models Evaluated
| Model | Accuracy (%) | R² Score |
|-------|-------------|----------|
| **XGBoost** | **76.34** | **0.7634** |
| Gradient Boosting | 70.20 | 0.7020 |
| Random Forest | 66.81 | 0.6681 |
| CatBoost | 64.57 | 0.6457 |
| LightGBM | 64.42 | 0.6442 |
| AdaBoost | 64.41 | 0.6441 |
| Decision Tree | 61.09 | 0.6109 |
| KNN Regressor | 54.83 | 0.5483 |
| Linear SVR | 47.43 | 0.4743 |
| Linear Regression | 45.77 | 0.4577 |
| SVR | 19.60 | 0.1960 |

### 4. Evaluation Metrics
- Mean Squared Error (MSE)
- R² Score
- 80/20 train-test split
- Cross-validation for robust evaluation

## 📊 Key Visualizations
- Distance distribution histogram
- Temporal patterns (trips by day of week)
- Category analysis (Business vs Personal)
- Trip purpose distribution
- Monthly demand trends
- Outlier detection plots
- Model performance comparison

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/uber-data-analysis.git
cd uber-data-analysis
```

2. **Install required packages**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm catboost jupyter
```

3. **Run the notebooks**
```bash
jupyter notebook
```
- Start with `01_data_exploration.ipynb` for EDA
- Then explore `02_functions_guide.ipynb` for model details
- Review `uber_trip_analysis_capstone.pdf` for complete project summary and key findings

## 💡 Future Improvements
- Collect additional features (weather, traffic, events)
- Implement real-time prediction system
- Add more recent data for temporal analysis
- Include cost prediction models
- Develop interactive dashboard

## 📝 Lessons Learned
- Ensemble methods (XGBoost, Random Forest) significantly outperform linear models
- Feature engineering is crucial for model performance
- Business trips dominate the dataset, suggesting B2B focus
- Temporal patterns are strong predictors of trip behavior

## 👤 Author
Emilio Correa

## 📅 Date
August 2025

## 📄 License
This project is for educational purposes only.

---
*Note: This analysis was conducted using publicly available data for educational purposes. The findings and conclusions do not represent the views of Uber Technologies, Inc.*