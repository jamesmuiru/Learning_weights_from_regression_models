# Linear Regression with California Housing Dataset

This notebook demonstrates how to build and understand a **Linear Regression model** using the **California Housing dataset** from `scikit-learn`.

It is designed as a learning notebook for understanding both the **mathematics of linear regression** and its **implementation in Python**.

---

## Project Overview

The notebook walks through the complete machine learning workflow for a regression problem:

1. **Import required libraries**
2. **Load the California Housing dataset**
3. **Explore features and target values**
4. **Prepare the data**
5. **Split into training and testing sets**
6. **Train a Linear Regression model**
7. **Predict house prices**
8. **Evaluate model performance**
9. **Interpret model weights and coefficients**

---

## Dataset Used

This project uses the **California Housing dataset** available in `sklearn.datasets`.

### Features

The dataset contains housing-related variables such as:

* `MedInc` → Median income
* `HouseAge` → Median house age
* `AveRooms` → Average number of rooms
* `AveBedrms` → Average number of bedrooms
* `Population` → Population in the block
* `AveOccup` → Average occupancy
* `Latitude`
* `Longitude`

### Target

* `Median House Value`

---

## Technologies Used

* **Python**
* **NumPy**
* **Pandas**
* **Matplotlib**
* **Scikit-learn**
* **Jupyter Notebook / Google Colab**

---

## Mathematical Foundation

This notebook also connects code with the **Normal Equation**:

[
w = (X^T X)^{-1} X^T y
]

Where:

* (X) = feature matrix
* (X^T) = transpose of feature matrix
* ((X^T X)^{-1}) = inverse matrix
* (y) = target values
* (w) = model weights

Python equivalent:

```python
w = np.linalg.inv(X.T @ X) @ X.T @ y
```

---

## Learning Outcomes

By the end of this notebook, you should understand:

* how linear regression works
* how matrix operations are used in ML
* what weights and coefficients mean
* how to evaluate regression models
* how linear algebra connects to machine learning

---

## Author

**James Muiru**
GIS | Remote Sensing | Machine Learning | Python

---

## How to Run

```python
pip install numpy pandas matplotlib scikit-learn
```

Then open the notebook in **Jupyter Notebook** or **Google Colab** and run all cells.

---

## Future Improvements

Possible extensions:

* Multiple Linear Regression interpretation
* Gradient Descent implementation from scratch
* Feature scaling and normalization
* Comparison with Ridge and Lasso Regression
* Visualization of coefficients and predictions
