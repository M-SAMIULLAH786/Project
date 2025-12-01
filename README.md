# Sleep Health and Lifestyle Analysis

**Course:** Introduction to Data Science (IDS F24)  
**Instructor:** Dr. M Nadeem Majeed  
**Project Deadline:** December 10, 2025

---

## Project Overview

This project performs comprehensive analysis on the **Sleep Health and Lifestyle Dataset** to understand relationships between sleep patterns, lifestyle factors, and health outcomes. The project includes:

- **15+ EDA analyses** (summary stats, distributions, correlations, boxplots, pairplots, skewness, outliers, etc.)
- **Robust preprocessing pipeline** (imputation, encoding, scaling)
- **Machine learning model** (Random Forest Regressor with cross-validation)
- **Interactive Streamlit web application** with runtime predictions

---

## Dataset

- **Name:** Sleep Health and Lifestyle Dataset
- **Source:** [Add your dataset link/source here]
- **Description:** Contains features related to sleep quality, duration, lifestyle habits, and health metrics.

---

## Project Structure

```
IDS_Project/
├── app.py                              # Main Streamlit application
├── Sleep_health_and_lifestyle_dataset.csv  # Dataset file
├── sleep_health_banner.png             # Banner image for Introduction page (optional)
├── requirements.txt                    # Python dependencies
├── README.md                           # This file
├── sleep_pipeline.pkl                  # Saved ML pipeline (generated after training)
└── feature_meta.json                   # Feature metadata (generated after training)
```

---

## Installation & Setup

1. **Clone or download this project folder**

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Ensure the dataset file exists:**
   - Place `Sleep_health_and_lifestyle_dataset.csv` in the project root directory
   - Or upload your own CSV via the Streamlit sidebar

---

## Running the Application

```bash
streamlit run app.py
```

The app will open in your default browser at `http://localhost:8501`

---

## Features & Analyses

### 1. Introduction
- Project overview and goals
- Dataset description

### 2. Exploratory Data Analysis (15+ analyses)
- Dataset preview and summary statistics
- Missing value analysis
- Correlation heatmap (numeric features)
- Feature distributions (histograms with KDE)
- Boxplots for outlier visualization
- Pairwise feature relationships (pairplot)
- Skewness and kurtosis analysis
- Categorical value counts
- Grouped aggregations
- Outlier detection (IQR method)

### 3. Data Preprocessing
- Handled missing values via median (numeric) and mode (categorical) imputation
- Encoded categorical variables using OneHotEncoder
- Scaled numeric features using StandardScaler
- Built scikit-learn Pipeline with ColumnTransformer

### 4. Machine Learning Model
- **Model:** Random Forest Regressor (100 estimators)
- **Evaluation:** Train/test split (80/20), 3-fold cross-validation
- **Metrics:** Mean Squared Error (MSE), R² Score
- **Feature Importance:** Visualized top 15 important features

### 5. Runtime Predictions
- Dynamic input form based on feature types (numeric sliders, categorical dropdowns)
- Loads saved pipeline and feature metadata
- Real-time predictions on user input

### 6. Conclusion
- Key takeaways and insights
- Suggestions for future improvements

---

## Usage Instructions

1. **Launch the app** using `streamlit run app.py`
2. **Upload your dataset** via the sidebar (or use the default dataset)
3. **Explore EDA sections** to understand the data
4. **Train the model:**
   - Select target variable (e.g., `Sleep Duration`, `Quality of Sleep`)
   - Select feature columns
   - Click **Train Model**
   - View metrics, cross-validation scores, and feature importance
5. **Make predictions:**
   - Scroll to "Make Prediction" section
   - Enter feature values
   - Click **Predict** to see the result

---

## Key Technologies

- **Python 3.8+**
- **Streamlit** - Interactive web application framework
- **pandas** - Data manipulation and analysis
- **scikit-learn** - Machine learning pipelines and models
- **seaborn & matplotlib** - Data visualization
- **joblib** - Model persistence

---

## Project Requirements Checklist

- [x] Unique dataset selected and verified
- [x] 15+ EDA analyses performed
- [x] Data preprocessing (imputation, encoding, scaling)
- [x] Machine learning model trained and evaluated
- [x] Runtime predictions enabled in Streamlit app
- [x] Interactive Streamlit application with sections:
  - [x] Introduction
  - [x] EDA visualizations and insights
  - [x] Model training and evaluation
  - [x] Prediction interface
  - [x] Conclusion
- [x] Requirements.txt provided
- [x] README.md documentation

---

## Notes

- Ensure `Sleep_health_and_lifestyle_dataset.csv` exists in the project directory
- Train the model at least once to generate `sleep_pipeline.pkl` and `feature_meta.json`
- The app supports uploading custom CSV files via the sidebar

---

## Future Enhancements

- Add hyperparameter tuning (GridSearchCV)
- Compare multiple models (XGBoost, Linear Regression, etc.)
- Add SHAP explanations for predictions
- Deploy to Streamlit Cloud for public access
- Add download buttons for predictions and reports

---

## Contact

**Student Name:** [Your Name]  
**Email:** [Your Email]  
**Course:** IDS F24  
**Instructor:** Dr. M Nadeem Majeed

---

## License

This project is for educational purposes as part of the IDS F24 course.
