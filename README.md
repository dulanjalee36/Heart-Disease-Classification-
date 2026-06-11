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
