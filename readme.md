# Ensemble Learning using Scikit-learn

## 📌 Overview

This project demonstrates the implementation of three popular **Ensemble Learning** techniques using Python and Scikit-learn:

- 🌳 Bagging (Bootstrap Aggregating)
- 🚀 Boosting (AdaBoost)
- 🏗️ Stacking (Stacked Generalization)

The project uses the **Iris Dataset** to compare different ensemble methods and understand how combining multiple models can improve classification performance.

---

## 📂 Project Structure

```
.
├── Ensemble_Learning.ipynb
└── heart.csv
└── README.md

```

---

## 🚀 Ensemble Techniques Implemented

### 1. Bagging (Bootstrap Aggregating)

Bagging trains multiple instances of the same base model on randomly sampled subsets of the training data and combines their predictions through majority voting.

**Implementation Steps**
- Import required libraries
- Load the Iris dataset
- Split data into training and testing sets
- Create a Decision Tree classifier
- Train a Bagging Classifier
- Predict and evaluate accuracy

---

### 2. Boosting (AdaBoost)

Boosting trains weak learners sequentially. Each new learner focuses more on the samples that were incorrectly classified by previous models.

**Implementation Steps**
- Import required libraries
- Load the Iris dataset
- Split the dataset
- Define a weak learner (Decision Tree)
- Train an AdaBoost classifier
- Predict and evaluate accuracy

---

### 3. Stacking (Stacked Generalization)

Stacking combines multiple machine learning models by using their predictions as input to a final meta-model. This approach often achieves better performance by leveraging the strengths of different algorithms.

**Implementation Steps**
- Define multiple base classifiers
- Train each base learner
- Use predictions from base learners as input features
- Train a meta-classifier
- Evaluate the stacked model

---

## 📊 Dataset

This project uses the built-in **Iris Dataset** from Scikit-learn.

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target Classes

- Setosa
- Versicolor
- Virginica

---

## 🛠 Technologies Used

- Python 3.x
- Jupyter Notebook
- Scikit-learn
- NumPy
- Pandas (if used)

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/ensemble-learning.git
cd ensemble-learning
```

Install the required packages:

```bash
pip install scikit-learn numpy pandas jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Ensemble_Learning.ipynb
```

---

## ▶️ How to Run

1. Install the required libraries.
2. Open the notebook in Jupyter Notebook.
3. Run all cells sequentially.
4. Observe the performance of Bagging, Boosting, and Stacking classifiers.

---

## 📈 Expected Output

The notebook demonstrates:

- Data preprocessing
- Model training
- Predictions on the test dataset
- Accuracy comparison of different ensemble methods

---

## 📚 Concepts Covered

- Ensemble Learning
- Bootstrap Sampling
- Bagging
- AdaBoost
- Stacking
- Decision Trees
- Meta Learning
- Train-Test Split
- Model Evaluation
- Accuracy Score

---

## 🎯 Learning Objectives

By completing this project, you will learn:

- What Ensemble Learning is.
- Difference between Bagging, Boosting, and Stacking.
- How Bagging reduces variance.
- How Boosting reduces bias.
- How Stacking combines multiple models for improved performance.
- How to implement ensemble methods using Scikit-learn.

---

## 🔍 Comparison of Ensemble Methods

| Method | Approach | Main Benefit |
|---------|----------|--------------|
| Bagging | Parallel training of multiple models | Reduces variance |
| Boosting | Sequential training of weak learners | Reduces bias |
| Stacking | Combines predictions of multiple models using a meta-model | Improves overall performance |

---

## 📖 References

- Scikit-learn Documentation: https://scikit-learn.org/
- Ensemble Learning Guide: https://scikit-learn.org/stable/modules/ensemble.html

---

