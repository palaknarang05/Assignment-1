# Medical Insurance Cost Prediction using Multiple Linear Regression

## Student Information

**Name:** Palak Narang  
**Registration Number:** 23BCE11819  
**Application Number:** IN26011657  
**Batch Number:** 1A  
**Program:** AI/ML Internship Program  
**Department:** Computer Science and Engineering  
**University:** VIT Bhopal University

---

## Objective

The objective of this project is to develop a **Multiple Linear Regression** model that predicts medical insurance charges based on demographic and health-related features. The project also demonstrates data preprocessing, exploratory data analysis, model training, prediction, and performance evaluation using standard regression metrics.

---

## Dataset

**Dataset:** Medical Cost Personal Insurance Dataset

- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/mirichoi0218/insurance

---

## Libraries Used

The following Python libraries were used in this project:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Methodology

### 1. Data Loading
- Loaded the insurance dataset using Pandas.
- Displayed the first five records for initial inspection.

### 2. Data Understanding
- Identified numerical and categorical features.
- Examined the dataset structure using `shape()`, `info()`, and `describe()`.
- Checked for missing values.

### 3. Data Preprocessing
- Encoded categorical variables (`sex`, `smoker`, and `region`) using One-Hot Encoding.
- Split the dataset into **80% training** and **20% testing** sets.

### 4. Exploratory Data Analysis
The following visualizations were created:
- Smoker distribution
- Insurance charges distribution
- Charges grouped by smoking status
- Correlation heatmap

### 5. Model Development
- Selected input features and target variable.
- Built a **Multiple Linear Regression** model using Scikit-learn.
- Trained the model using the training dataset.
- Predicted insurance charges for the testing dataset.

### 6. Model Evaluation
The trained model was evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

An **Actual vs Predicted Charges** scatter plot was also generated to visualize prediction accuracy.

---

## Results

- **Algorithm:** Multiple Linear Regression
- **R² Score:** Approximately **0.78**
- **Major Factors Influencing Insurance Charges:**
  - Smoking Status
  - Age
  - Body Mass Index (BMI)

The model demonstrated good predictive performance and effectively captured the relationship between the selected features and insurance charges.

---

## Conclusion

This project successfully developed a Multiple Linear Regression model to estimate medical insurance charges using demographic and health-related information. The model achieved an R² score of approximately **0.78**, indicating good predictive performance. The analysis revealed that smoking status, age, and BMI are among the most influential factors affecting insurance costs. Although the model performs well, it assumes a linear relationship between variables and may not capture complex non-linear interactions. Future work can explore advanced machine learning algorithms such as Random Forest and XGBoost to improve prediction accuracy.

---

## Repository Structure

```text
MPONLINE-Assignment-1/
│
├── Assignment-1.ipynb
├── README.md
└── .gitignore
```

---

## Author

**Palak Narang**

B.Tech Computer Science and Engineering  
VIT Bhopal University
