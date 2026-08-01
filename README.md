# 🎗️ Breast Cancer Prediction using Machine Learning

A Machine Learning classification project that predicts whether a breast tumor is **Malignant** or **Benign** using the Breast Cancer Wisconsin Diagnostic Dataset available in Scikit-learn.

The project demonstrates a complete machine learning workflow, including data preprocessing, feature scaling, model training, evaluation, cross-validation, ROC curve analysis, and comparison of multiple classification algorithms.

---

# 📌 Project Objective

The objective of this project is to build an accurate machine learning model that can classify breast tumors as **Malignant** or **Benign** based on various diagnostic features extracted from digitized images of breast tissue.

---

# 🚀 Features

* Load the Breast Cancer Wisconsin dataset
* Exploratory Data Analysis (EDA)
* Data preprocessing
* Feature scaling using StandardScaler
* Train Logistic Regression model
* Train Random Forest Classifier
* Compare multiple classification models
* Evaluate model performance using Accuracy, Classification Report, and Confusion Matrix
* Perform 5-Fold Cross Validation
* Plot ROC Curve
* Calculate Area Under the Curve (AUC)

---

# 🛠 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

# 📂 Project Structure

```text
Breast_Cancer_Prediction/
│
├── Breast_Cancer_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📊 Dataset Information

This project uses the **Breast Cancer Wisconsin Diagnostic Dataset** provided by Scikit-learn.

Dataset Summary:

* Total Samples: **569**
* Total Features: **30**
* Target Classes:

  * **0 → Malignant**
  * **1 → Benign**

The dataset contains numerical features extracted from breast mass images, including:

* Mean Radius
* Mean Texture
* Mean Perimeter
* Mean Area
* Mean Smoothness
* Mean Compactness
* Mean Concavity
* Mean Symmetry
* Worst Radius
* Worst Texture
* Worst Perimeter
* Worst Area

...and several additional diagnostic measurements.

---

# 🔄 Machine Learning Workflow

The following steps were performed:

1. Load Dataset
2. Create Pandas DataFrame
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Feature Scaling using StandardScaler
6. Train Logistic Regression
7. Train Random Forest Classifier
8. Model Evaluation
9. Cross Validation
10. ROC Curve Analysis
11. AUC Score Calculation

---

# 🤖 Machine Learning Models

The following classification models were implemented:

* Logistic Regression
* Random Forest Classifier

---

# 📈 Model Performance

| Model                    | Test Accuracy | 5-Fold Cross Validation | ROC-AUC Score |
| ------------------------ | ------------: | ----------------------: | ------------: |
| Logistic Regression      |    **97.37%** |              **97.36%** |    **0.9974** |
| Random Forest Classifier |       **96%** |              **96.26%** |    **0.9964** |

**Best Performing Model:** Logistic Regression

---

# 📊 Evaluation Metrics

The project evaluates each model using:

* Accuracy Score
* Classification Report
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC Curve
* Area Under the Curve (AUC)
* 5-Fold Cross Validation

---

# 📉 Visualizations

The notebook includes the following visualizations:

* Target Class Distribution
* Confusion Matrix Heatmap
* ROC Curve
* Model Performance Comparison

---

# ▶️ How to Run

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Navigate to the project folder.

```bash
cd Breast_Cancer_Prediction
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook and run all cells.

---

# 📚 Concepts Practiced

This project demonstrates practical experience with:

* Classification Problems
* Exploratory Data Analysis
* Feature Scaling
* Logistic Regression
* Random Forest Classification
* Cross Validation
* ROC Curve Analysis
* AUC Score
* Model Evaluation
* Performance Comparison

---

# 💡 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Feature selection techniques
* Save trained models using Joblib
* Build a prediction interface using Streamlit or Flask
* Compare additional classifiers such as Support Vector Machine (SVM), K-Nearest Neighbors (KNN), Decision Tree, and XGBoost

---

# 🎯 Learning Outcome

This project strengthened my understanding of binary classification and model evaluation techniques. It provided hands-on experience in preprocessing data, training multiple machine learning models, validating performance through cross-validation, and interpreting classification results using ROC curves and AUC scores.

---

# 👨‍💻 Author

**B. Ibrahim**

Computer Science Graduate

Aspiring Machine Learning Engineer
