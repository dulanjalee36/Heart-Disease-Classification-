<h1 align="center">❤️ Heart Disease Prediction System ❤️ </h1>
<h3>Project Overview</h3>

<p>The Heart Disease Prediction System is a machine learning-based application developed to predict whether a patient is likely to have heart disease based on clinical and demographic attributes. The project uses the Cleveland Heart Disease dataset and applies classification algorithms to assist in early detection of heart disease.</p><br>
<h3>Project work - flow</h3>

<h4>1.Data Collection 📥 </h4>
&ensp;-Load the Cleveland Heart Disease dataset.
<h4>2.Data Preprocessing 🧹 </h4>
&ensp;-Check missing values.<br>
&ensp;-Remove duplicates.<br>
&ensp;-Prepare data for machine learning.<br>
<h4>4.Exploratory Data Analysis (EDA)📊</h4>
&ensp;-Analyze patient characteristics.<br>
&ensp;-Visualize feature distributions.<br>
<h4>4.Feature Selection 🎯</h4>
&ensp;-Select important variables affecting heart disease.<br>
<h4>5.Train-Test Split ✂️</h4>
&ensp;-Split data into training and testing sets.<br>
<h4>6.Model Training 🤖</h4>
&ensp;-Train data set using machine leaning algorithms<br>
<h5>7.Model Evaluation 📈</h5>
&ensp;-Calculate Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.
&ensp;-select Best Model using Accuracy<br>
 <h5 align="center"> ⚙️⚙️Workflow Graph⚙️⚙️</h5>
Dataset → Data Preprocessing → EDA → Feature Selection → Train-Test Split → Model Training → Model Evaluation → Heart Disease Prediction

## 📚 Libraries Used

- 🐼 Pandas – Data manipulation and preprocessing
- 🔢 NumPy – Numerical computations
- 🤖 Scikit-learn – Machine learning algorithms and evaluation
- 📈 Matplotlib – Data visualization
- 🎨 Seaborn – Statistical data visualization
Prediction
Predict whether a patient has heart disease.

## 📊 Variable Summary

The dataset contains demographic, clinical, and diagnostic information used to predict the presence of heart disease.

| Variable | Description |
|-----------|-------------|
| **age** | Age of the patient in years |
| **sex** | Gender (0 = Female, 1 = Male) |
| **cp** | Chest pain type |
| **trestbps** | Resting blood pressure (mm Hg) |
| **chol** | Serum cholesterol level (mg/dl) |
| **fbs** | Fasting blood sugar > 120 mg/dl (1 = Yes, 0 = No) |
| **restecg** | Resting electrocardiographic results |
| **thalach** | Maximum heart rate achieved |
| **exang** | Exercise-induced angina (1 = Yes, 0 = No) |
| **oldpeak** | ST depression induced by exercise relative to rest |
| **slope** | Slope of the peak exercise ST segment |
| **ca** | Number of major vessels colored by fluoroscopy |
| **thal** | Thalassemia test result |
| **target** | Heart disease diagnosis (0 = No Disease, 1 = Disease) |

### 🎯 Target Variable

- **target = 0** → No Heart Disease
- **target = 1** → Heart Disease Present

###⭐ Exploratory Data Analysis (EDA)

<p>Understand distributions and relationships. To get the correlation of every variable with the target variable. A common rule is:</p>

| Correlation Value | Strength |
|------------------|-----------|
| > 0.50 or < -0.50 | Very Strong |
| 0.30 – 0.50 or -0.30 – -0.50 | Strong |
| 0.10 – 0.30 or -0.10 – -0.30 | Moderate |
| < 0.10 and > -0.10 | Weak |

## Correlation of Features with Target Variable

The table below shows the correlation coefficient between each feature and the target variable (`target`). Features with higher absolute correlation values are generally more influential in predicting heart disease.

| Feature | Correlation with Target | Strength |
|----------|----------:|-----------|
| thal | 0.5159 | Very Strong |
| ca | 0.4600 | Strong |
| exang | 0.4319 | Strong |
| oldpeak | 0.4245 | Strong |
| cp | 0.4144 | Strong |
| thalach | -0.4172 | Strong (Negative) |
| slope | 0.3392 | Strong |
| sex | 0.2768 | Moderate |
| age | 0.2231 | Moderate |
| restecg | 0.1692 | Moderate |
| trestbps | 0.1508 | Moderate |
| chol | 0.0852 | Weak |
| fbs | 0.0253 | Weak |

### Selected Features

Based on the correlation analysis, the following features were selected for model development due to their strong relationship with the target variable:

- `thal`
- `ca`
- `exang`
- `oldpeak`
- `cp`
- `thalach`
- `slope`

### Notes

- Positive correlation indicates that the feature value tends to increase as the likelihood of heart disease increases.
- Negative correlation indicates an inverse relationship with the target variable.
- Features with weak correlations (`chol` and `fbs`) may contribute less to prediction performance and can be considered for removal during feature selection.

 ## Correlation with Target Variable

![Correlation with Target](images/correlation_with_target.png)

### 🏆Find Best Machine Learning Algorithm<br>
<h4>1.Multiple Linear Regression</h4>
<p>&ensp;It is not the correct model for your heart disease dataset.Because target binary categorical variable, not a continuous numerical variable.</p>

<h4>1.Logistic Regression</h4>

## 📉 Logistic Regression Results

The Logistic Regression model achieved an accuracy of **87%** on the test dataset.

| Metric | Class 0 | Class 1 |
|----------|----------|----------|
| Precision | 0.90 | 0.83 |
| Recall | 0.85 | 0.89 |
| F1-Score | 0.88 | 0.86 |

### 🎯 Overall Performance

- Accuracy: **87%**
- Macro Average F1-Score: **0.87**
- Weighted Average F1-Score: **0.87**

### 📌 Conclusion

The Logistic Regression model demonstrated strong predictive performance, correctly classifying 87% of the test observations. The model achieved balanced precision, recall, and F1-scores across both classes, indicating that it is effective for heart disease prediction.

# 🌳 Decision Tree Classifier Results

## 📊 Model Performance Summary

The Decision Tree Classifier was trained using the selected features to predict the presence of heart disease. The model achieved an overall accuracy of **75%** on the test dataset.

### 🎯 Performance Metrics

| Metric | Class 0 (No Heart Disease) | Class 1 (Heart Disease) |
|----------|----------|----------|
| Precision | 0.82 | 0.70 |
| Recall | 0.70 | 0.82 |
| F1-Score | 0.75 | 0.75 |
| Support | 33 | 28 |

### 📈 Overall Results

| Metric | Value |
|----------|----------|
| Accuracy | **75%** |
| Macro Average Precision | 0.76 |
| Macro Average Recall | 0.76 |
| Macro Average F1-Score | 0.75 |
| Weighted Average F1-Score | 0.75 |

---

## 🔍 Interpretation

✅ The model correctly classified **75%** of the patients in the test dataset.

✅ The recall for the Heart Disease class (0.82) indicates that the model successfully identified **82% of patients with heart disease**.

⚠️ The precision for the Heart Disease class (0.70) suggests that some patients were incorrectly classified as having heart disease.

⚠️ Compared to Logistic Regression (87% accuracy), the Decision Tree model showed lower predictive performance.

---

## 📌 Conclusion

The Decision Tree Classifier achieved moderate performance with an accuracy of **75%**. While the model was effective at detecting heart disease cases, its overall accuracy and F1-score were lower than those obtained from Logistic Regression. Therefore, the Decision Tree model may not be the best-performing model for this dataset.

### 🌳 Model Status

- 🎯 Accuracy: 75%
- 📏 Precision: Moderate
- 🔄 Recall: Good for Heart Disease Detection
- ⚖️ F1-Score: 0.75
- 📊 Overall Performance: Acceptable

# 🏆 Model Comparison

| Model | Accuracy |
|---------|---------|
| 📉 Logistic Regression | 87% |
| 🌳 Decision Tree | 75% |
| 🌲 Random Forest | 87% |

Interpretation
📉 Logistic Regression = 87%
🌳 Decision Tree = 75%
🌲 Random Forest = 87%

### The Decision Tree performed the worst.

Both Logistic Regression and Random Forest achieved 87% accuracy.

However, Random Forest had a higher recall (93%) for heart disease patients, meaning it detected more actual heart disease cases.

# ❤️ Conclusion

This study developed machine learning models to predict heart disease using clinical and demographic features. Feature selection was performed using correlation analysis, and three classification algorithms were evaluated: Logistic Regression, Decision Tree, and Random Forest.

Among the evaluated models, Logistic Regression and Random Forest achieved the highest accuracy of **87%**, while the Decision Tree achieved **75%** accuracy. Random Forest demonstrated superior ability to identify heart disease cases, achieving a recall of **93%** for patients with heart disease.

Based on the experimental results, the Random Forest Classifier was selected as the best-performing model for heart disease prediction. The findings indicate that machine learning techniques can effectively support early detection of heart disease and assist healthcare professionals in clinical decision-making.
