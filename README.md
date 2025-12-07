# 🎗️ Breast Cancer Prediction Using KNN

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458)
![Plotly](https://img.shields.io/badge/Visualization-Plotly-green)

## 📌 Project Overview
This project builds a Machine Learning model to predict whether a breast cancer tumor is **Malignant (M)** or **Benign (B)** based on the **Breast Cancer Wisconsin (Diagnostic) Dataset**.

The model utilizes the **K-Nearest Neighbors (KNN)** algorithm. A key focus of this project was optimizing the model by analyzing feature correlations and removing redundant features to prevent distance bias and the "Curse of Dimensionality".

## 📂 Dataset
The dataset used is the **Breast Cancer Wisconsin (Diagnostic) Data Set**.
* **Features:** Computed from a digitized image of a fine needle aspirate (FNA) of a breast mass (e.g., radius, texture, smoothness).
* **Target:** Diagnosis (M = Malignant, B = Benign).

## ⚙️ Methodology & Workflow

### 1. Data Preprocessing
* **Cleaning:** Removed unnecessary columns (`id`, `Unnamed: 32`).
* **Encoding:** Converted categorical target labels (`M`/`B`) into numerical format (`1`/`0`).

### 2. Exploratory Data Analysis (EDA)
* Visualized data distributions using **Plotly**.
* Generated a **Correlation Matrix** to understand the relationships between features.

### 3. Feature Selection (Crucial Step)
* **Correlation Analysis:** Identified features with a correlation coefficient greater than **0.90**.
* **Dimensionality Reduction:** Dropped redundant features (e.g., `perimeter_mean`, `area_mean`, `radius_worst`) because they carried duplicate information relative to other features (like `radius`). This step significantly improved the KNN performance by reducing distance bias.

### 4. Feature Scaling
* Applied **StandardScaler** to normalize the data. This is essential for distance-based algorithms like KNN to ensure all features contribute equally to the distance calculation.

### 5. Model Training
* **Algorithm:** K-Nearest Neighbors (KNN).
* **Hyperparameters:** `n_neighbors = 7` (Selected based on performance), `metric = 'minkowski'` (Euclidean Distance).

## 📊 Model Evaluation
The model was evaluated using Accuracy Score and Confusion Matrix.

| Metric | Score |
| :--- | :--- |
| **Training Accuracy** | **95.60%** |
| **Testing Accuracy** | **94.74%** |

### Confusion Matrix (Test Set)
* **True Negatives:** 68
* **True Positives:** 40
* **False Positives:** 3
* **False Negatives:** 3

## 🛠️ Technologies Used
* **Python**
* **Pandas & NumPy:** For data manipulation.
* **Plotly & Seaborn:** For interactive data visualization.
* **Scikit-Learn:** For model building, preprocessing, and evaluation.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/samir-m0hamed/Breast-Cancer-Prediction-KNN.git](https://github.com/samir-m0hamed/Breast-Cancer-Prediction-KNN.git)
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn
   ```
3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook Breast_Cancer_Wisconsin.ipynb
   ```
## 📌 Author
**Samir Mohamed**
