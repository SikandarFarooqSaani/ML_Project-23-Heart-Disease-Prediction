# ❤️ Heart Disease Prediction (10-Year Risk)

![Heart Icon](https://img.icons8.com/emoji/96/heart-suit.png)

---

## 📌 Project Overview  
This project predicts whether a person is at risk of developing **heart disease in the next 10 years** using machine learning models.  

The dataset is from Kaggle:  
👉 [Heart Disease Prediction Dataset](https://www.kaggle.com/datasets/dileep070/heart-disease-prediction-using-logistic-regression)

---

## ⚙️ Steps We Followed  

1. **Data Preprocessing**
   - Checked for **null values** and handled them properly.  
   - Removed **duplicate rows** for clean data.  

2. **Train-Test Split**
   - Divided the dataset into **training and testing sets**.  

3. **Applied Models**
   - 🔹 **Logistic Regression**  
   - 🔹 **Decision Tree**  
   - 🔹 **Random Forest**  

4. **Class Imbalance**
   - The dataset was **imbalanced** ⚖️ (more of one class than the other).  
   - Used `class_weight="balanced"` and **RandomizedSearchCV** to improve fairness.  

---

## 📊 Model Results  

### 🔹 Logistic Regression
- **Accuracy:** ~0.83 → 0.8396 (after feature dropping)  
- With **RandomizedSearchCV:** ~0.85  
- Confusion Matrix shows **decent balance**, but still some false negatives.  
-<img width="649" height="547" alt="23-l" src="https://github.com/user-attachments/assets/4d6dfb89-d3cd-451a-a507-592074441659" />


---

### 🔹 Decision Tree
- **Accuracy:** ~0.76 → ~0.73 after feature drops  
- With **RandomizedSearchCV:** ~0.65 → ~0.72  
- **Least false negatives** among models 🚀  
- 📷 <img width="649" height="547" alt="23-2" src="https://github.com/user-attachments/assets/50a2b17d-5b7b-48e1-bdad-7494d479e369" />

---

### 🔹 Random Forest
- **Accuracy:** ~0.83 → ~0.8125  
- With RandomizedSearchCV: almost same (~0.82–0.83)  
- Problem: **higher false negatives** ❌  
- 📷 <img width="649" height="547" alt="23-4-5" src="https://github.com/user-attachments/assets/edc00604-aaf8-4e64-90dd-2ad8efd80b5a" />

---

## 📝 Observations  

- Dropping some features slightly improved Logistic Regression.  
- **Decision Tree** was weaker in accuracy but caught more true positives.  
- **Random Forest** had good accuracy but struggled with false negatives.  
- **RandomizedSearchCV** helped fine-tune parameters and improved results.  
- The dataset imbalance made the task harder, but we tried techniques like `class_weight=balanced`.  

---

## 🚀 Conclusion  

This was a learning project where I tried **multiple models** and **hyperparameter tuning** to predict heart disease risk.  

👉 Logistic Regression turned out to be the **best performer** overall.  
👉 Decision Tree helped reduce **false negatives**.  
👉 Random Forest gave solid accuracy but needs more tuning.  

As I learn more techniques (like SMOTE, advanced feature engineering, or ensemble methods), I’ll keep improving this project. 💡  

---

## 📷 Confusion Matrix Results  

All confusion matrix images are attached in the project folder to visualize model performance.  

---
