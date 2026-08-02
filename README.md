# 🧪 Mineral Hardness Prediction (Data Mining Project)

A beginner-friendly Machine Learning project focused on predicting mineral hardness (**Mohs scale**) based on their atomic and chemical features. This project walks through the complete **Data Science / Data Mining pipeline**, from raw data processing to model evaluation and visualization.

---

## 🚀 Project Workflow
1. **Data Cleaning (`pandas`):** Removing unnecessary index columns and cleaning missing/raw formatting.
2. **Feature & Target Separation:** Separating chemical/atomic properties ($X$) from the actual Mohs hardness target ($y$).
3. **Train-Test Split (`scikit-learn`):** Splitting the dataset into an **80% training set** (for the model to learn patterns) and a **20% testing set** (for unbiased evaluation).
4. **Model Training:** Training a **Linear Regression** model to find linear correlations between chemical compositions and mineral hardness.
5. **Evaluation & Visualization (`matplotlib`):** Measuring performance using **$R^2$ (R-squared)** and **MSE (Mean Squared Error)**, accompanied by a clean scatter plot comparing actual vs. predicted values.

---

## 📊 Results & Performance
* **Model Used:** Linear Regression
* **$R^2$ Score:** $\approx 0.3987$ (~40% variance explained)
* **Mean Squared Error (MSE):** $\approx 1.7388$

*Note: A 40% $R^2$ score indicates that the relationship between chemical features and mineral hardness contains complex, non-linear patterns. Future improvements will explore advanced algorithms like **Random Forest** or **Decision Trees** for higher accuracy.*

---

## 🛠️ Tech Stack
* **Python**
* **Pandas & NumPy** (Data manipulation & mathematical calculations)
* **Scikit-Learn** (Machine Learning model & metrics)
* **Matplotlib** (Data visualization)

---

## 💻 How to Run the Code
1. Clone this repository or download the Jupyter Notebook file.
2. Make sure you have the required libraries installed:
   ```bash
   pip install pandas numpy scikit-learn matplotlib
