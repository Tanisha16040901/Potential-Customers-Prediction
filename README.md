# 🎯 Lead Conversion Prediction for EdTech Platform

## 🚀 Objective
Build a machine learning model to identify which leads are most likely to convert into paying customers, enabling efficient allocation of sales and marketing resources.

---

## 📌 Project Overview
The online education (EdTech) industry has seen rapid growth, with companies generating large volumes of leads through digital platforms such as websites, mobile apps, and social media.

However, not all leads convert.

This project focuses on helping ExtraaLearn, an EdTech startup, to:
- Predict high-potential leads  
- Understand factors influencing conversion  
- Improve targeting and resource allocation  

---

## 🧠 Problem Statement
With a large number of incoming leads, it becomes inefficient to treat all leads equally.

The goal is to:
- Classify leads as likely to convert or not convert
- Identify key drivers behind conversion
- Create a profile of high-value leads

---

## 📊 Dataset Overview
The dataset contains 4,612 leads with demographic, engagement, and interaction-history features. No missing values or duplicate rows.

### Key Features:
- Demographics: age, current_occupation  
- Interaction Source: first_interaction  
- Engagement Metrics:  
  - website_visits  
  - time_spent_on_website  
  - page_views_per_visit  
- Profile Completion: profile_completed  
- Last Activity: Email, Phone, Website interactions  
- Marketing Channels:  
  - digital_media  
  - print_media_type1, print_media_type2  
  - educational_channels, referral  

### Target Variable:
- status → Converted (1) / Not Converted (0) — 29.9% of leads convert.

---

## 🛠️ Approach
- Data cleaning and preprocessing (one-hot encoding, 80/20 train-test split)  
- Exploratory Data Analysis (EDA) — univariate and bivariate  
- Class-weighted Decision Tree and Random Forest models, tuned with `GridSearchCV`  
- Model evaluation using accuracy, precision, recall, and F1-score  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

See `requirements.txt` for exact packages.

---

## 📈 Results

| Model | Train Accuracy | Test Accuracy | Recall | Precision | F1 |
|---|---|---|---|---|---|
| Decision Tree | 78.69% | 79.74% | 89.13% | 61.04% | 72.46% |
| **Random Forest** | 83.76% | **82.99%** | 87.68% | 66.30% | 75.51% |

Both models are tuned to prioritize recall, since missing a convertible lead is more costly to the business than following up on one that doesn't convert. **Random Forest is the stronger model overall** — similar recall to the Decision Tree, but meaningfully better precision and F1, with no sign of overfitting (train/test accuracy are close for both models).

The most influential drivers of conversion: first interaction via the website (vs. mobile app), time spent on the website, and profile completion level. Marketing channels (print, digital, educational) contributed comparatively little to predictive performance.

---

## 🔍 Key Insights
- Professionals convert at the highest rate, followed by unemployed leads, then students.
- Leads with a fully completed profile convert far more often than those with a low-completion profile — profile completion is a strong signal of intent.
- Leads who first interact via the website convert more than those who first interact via the mobile app.
- Referral-sourced leads (only 2% of leads) convert at a substantially higher rate than non-referred leads.
- Time spent on the website is the numeric feature most correlated with conversion (r ≈ 0.30); visit count and page views per visit are weak predictors on their own.

---

## 💡 Business Impact
- Prioritize high-conversion leads → improved efficiency  
- Reduce time spent on low-quality leads  
- Improve marketing ROI through better targeting  

---

## ▶️ How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Ensure `ExtraaLearn.csv` is in the same directory as the notebook
3. Run `Learner Notebook - Full Code Version - Potential Customers Prediction.ipynb` top to bottom

---

## 👀 Status
Complete. Decision Tree and Random Forest models trained, tuned, and evaluated; results above.
