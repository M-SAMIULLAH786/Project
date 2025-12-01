# Quick Start Guide - IDS Project

## Setup (2 minutes)

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Verify your dataset file exists:**
   - Check that `Sleep_health_and_lifestyle_dataset.csv` is in the project folder
   - Or prepare to upload via the Streamlit sidebar

## Run the App (30 seconds)

```bash
streamlit run app.py
```

The app will open at: http://localhost:8501

## First-Time Usage (5 minutes)

### Step 1: Explore EDA
- Scroll through all EDA sections
- Review the 15+ analyses and visualizations

### Step 2: Train the Model
1. Scroll to **"Model Training - Random Forest with Pipeline"**
2. Select your **target variable** (e.g., `Quality of Sleep`, `Sleep Duration`)
3. Select **feature columns** (use the default selection or customize)
4. Click **Train Model**
5. Wait for training to complete (~10-30 seconds)
6. Review:
   - MSE and R² scores
   - Cross-validation results
   - Feature importance plot

✅ Model and metadata files are now saved!

### Step 3: Make Predictions
1. Scroll to **"Make Prediction"**
2. Enter values in the input fields:
   - Numeric fields: use sliders or type values
   - Categorical fields: select from dropdowns
3. Click **Predict**
4. View the predicted result

### Step 4: Review Conclusion
- Expand the **"Conclusion & Key Takeaways"** section
- Read the project summary

## Project Structure

```
IDS_Project/
├── app.py                              # ← Main Streamlit app (RUN THIS)
├── Sleep_health_and_lifestyle_dataset.csv  # Your dataset
├── requirements.txt                    # Python dependencies
├── README.md                           # Full documentation
├── project_report.ipynb                # Jupyter notebook for analysis
├── SUBMISSION_CHECKLIST.md            # Pre-submission checklist
├── QUICK_START.md                      # This file
├── sleep_pipeline.pkl                  # Saved model (after training)
└── feature_meta.json                   # Feature metadata (after training)
```

## What Your App Includes

### ✅ 15+ EDA Analyses
1. Dataset preview
2. Summary statistics
3. Missing values analysis
4. Correlation heatmap
5. Feature distributions (histograms)
6. Boxplots
7. Pairwise relationships (pairplot)
8. Skewness & kurtosis
9. Categorical value counts
10. Grouped aggregations
11. Outlier detection (IQR)
12. Data types display
13. Cross-validation scores
14. Feature importance
15. Model performance metrics

### ✅ Complete Pipeline
- Missing value imputation (median for numeric, mode for categorical)
- Categorical encoding (OneHotEncoder)
- Numeric scaling (StandardScaler)
- All wrapped in sklearn Pipeline

### ✅ Machine Learning
- Random Forest Regressor
- Train/test split (80/20)
- 3-fold cross-validation
- MSE and R² evaluation
- Feature importance visualization

### ✅ Runtime Predictions
- Dynamic input form based on feature types
- Loads saved pipeline automatically
- Real-time predictions on user input

## Troubleshooting

### "No trained model found"
→ Train the model first using the Streamlit UI

### "FileNotFoundError: dataset.csv"
→ Place your dataset in the project folder or upload via sidebar

### Import errors
→ Run: `pip install -r requirements.txt`

### App won't start
→ Verify you're in the correct directory: `cd c:\Users\User\Desktop\IDS_Project`

## Before Submission

- [ ] Add your dataset to the class form: https://forms.gle/GUQUvV1c92sLRuL68
- [ ] Update personal info in README.md and app.py
- [ ] Train the model at least once
- [ ] Test predictions with different inputs
- [ ] Review SUBMISSION_CHECKLIST.md

## Need Help?

Check the full documentation in `README.md` or review `SUBMISSION_CHECKLIST.md` for detailed instructions.

---

**Your app is ready! Just run `streamlit run app.py` and start exploring.** 🚀
