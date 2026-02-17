# 📊 Census Income Prediction – Machine Learning Project

## 📝 Project Overview
This project aims to predict whether an individual's annual income exceeds $50,000 using the **Adult Census Income dataset** from the UCI Machine Learning Repository.

The objective is to compare different tree-based machine learning models (Decision Tree vs Random Forest) and analyze their performance, with a strong focus on techniques to reduce overfitting and handle class imbalance.

---

## 📂 Dataset
* **Source:** UCI Machine Learning Repository
* **Dataset:** Adult (Census Income)

The dataset includes demographic and socio-economic attributes such as:
* `Age`, `Workclass`, `Education`
* `Marital Status`, `Occupation`, `Relationship`
* `Race`, `Sex`
* `Capital Gain` / `Capital Loss`, `Hours per Week`, `Native Country`

**Target variable:** `income` ∈ {<=50K, >50K}

---

## ⚙️ Methodology

### 1. Exploratory Data Analysis (EDA)
* Data type inspection & Missing value analysis.
* Class distribution analysis (Checking for imbalance).
* Correlation matrix for numerical features.
* Distribution analysis of key variables.

### 2. Data Preprocessing
* **Missing value imputation:** Median for numerical variables, Mode for categorical variables.
* **Encoding:** Transformation of categorical variables.
* **Splitting:** Train-test split.
* **Handling Imbalance:** Using `class_weight='balanced'` to ensure fair learning.

### 3. Modeling
I implemented and compared several approaches:

* **Decision Tree (Gini):** Uses Gini impurity, controlled depth, and balanced weights.
* **Decision Tree (Entropy):** Uses Information Gain for comparison.
* **Hyperparameter Tuning & Pruning:** Used `GridSearchCV` to optimize `max_depth`, `min_samples_split`, `min_samples_leaf`, and `ccp_alpha` (Cost Complexity Pruning) to reduce overfitting.
* **Random Forest:** Implemented ensemble learning with bootstrap sampling and feature sampling to improve stability.

---

## 📈 Model Evaluation
Models were evaluated using:
* **Accuracy**
* **Cross-validation**
* **Training time comparison**
* **Overfitting analysis**

**Result:** The **Random Forest** model demonstrated more stable performance and better generalization compared to a single Decision Tree.

---

## 🛠 Technologies Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

---

## 🚀 Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/you-bj/Census_Income_Project.git](https://github.com/you-bj/Census_Income_Project.git)
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the notebook:**
    ```bash
    jupyter notebook
    ```

---

## 💡 Key Insights
* **Decision Trees** are highly interpretable but prone to overfitting if not pruned.
* **Pruning (CCP Alpha)** significantly improves the model's generalization capabilities.
* **Random Forest** provides superior stability and overall performance by reducing variance.
* **Class Imbalance** heavily affects model behavior and must be handled properly (e.g., via class weights or resampling).
