# beyond-accuracy
# Evaluating Classification Models on Imbalanced Data: Beyond Accuracy

## 📌 Overview
This project demonstrates why accuracy is not a reliable evaluation metric for imbalanced classification problems. Using a simple machine learning model, the tutorial explores how alternative metrics such as precision, recall, and F1-score provide a more meaningful understanding of model performance.

---

## 🎯 Objectives
- Understand the limitations of accuracy in imbalanced datasets  
- Explore evaluation metrics such as precision, recall, and F1-score  
- Visualise model performance using plots  
- Demonstrate how evaluation should be aligned with the problem context  

---

## 🧠 Methodology
- Created an imbalanced dataset using `make_classification`
- Split data into training and testing sets
- Trained a Logistic Regression model
- Evaluated model using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
- Generated visualisations:
  - Class distribution
  - Confusion matrix
  - Metrics comparison
  - ROC curve

---

## 📊 Results Summary
The model achieved high accuracy due to class imbalance, but recall and F1-score revealed weaker performance on the minority class. This shows that accuracy alone can be misleading and should not be used as the only evaluation metric.

---

## 📁 Repository Structure
