# Wine Quality Prediction

A machine learning project that analyzes the chemical properties of wine samples to predict their overall quality score using regression pipelines. The project scales multi-range chemical laboratory metrics and evaluates multiple tree-based and boosting algorithms.

---

## 📊 Performance Summary

The dataset was split into a 70% training set and a 30% testing set. All chemical features were normalized using a standard scaler (`StandardScaler`).

| Machine Learning Model | MAE | MSE | R² Score | RMSE |
| :--- | :--- | :--- | :--- | :--- |
| **Linear Regression** | 0.50 | 0.42 | 0.3341 | 0.65 |
| **Decision Tree Regressor** | 0.49 | 0.58 | 0.0886 | 0.76 |
| **Random Forest Regressor** | 0.43 | 0.32 | 0.4921 | 0.57 |
| **XGBoost Regressor** | **0.47** | **0.37** | **0.4093** | **0.61** |

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python
* **Environment:** Jupyter Notebook
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Algorithms:** Scikit-Learn (Linear Regression, Decision Trees, Random Forests), XGBoost

---

## 🗂️ Workspace Layout

```text
Wine-Quality-Predection/
│
├── winequality-red.csv                  # Chemical Properties Dataset
├── Wine_Quality_Prediction.ipynb        # Fully Executed Notebook Pipeline
└── README.md                            # Project Documentation

🚀 How To Run Locally
Clone the Repository:
Clone this repository to your local system using your terminal or Git bash:

Bash
git clone [https://github.com/Likhith1201/Wine-Quality-Predection.git](https://github.com/Likhith1201/Wine-Quality-Predection.git)

Verify File Alignment:
Ensure your local project directory structure looks exactly like this, with the dataset file sitting side-by-side with your code file:
Wine-Quality-Predection/
├── winequality-red.csv
├── Wine_Quality_Prediction.ipynb
└── README.md

Install Dependencies:
Open your terminal inside this project folder and install the required core machine learning and visualization modules by running:
pip install xgboost scikit-learn pandas numpy matplotlib seaborn

Launch and Execute:
Open Jupyter Notebook or your preferred local editor, open Wine_Quality_Prediction.ipynb, and run the cells sequentially to reproduce the identical performance metric configurations.