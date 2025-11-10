# 📱 Google Play Store EDA Project

## 📘 Overview
This project focuses on performing **Exploratory Data Analysis (EDA)** on the Google Play Store dataset to uncover insights about app categories, ratings, installs, reviews, and pricing.  
The goal is to clean and analyze the dataset to identify trends, patterns, and business insights that can help developers and marketers make data-driven decisions.

---

## 🧩 Project Workflow

### 1️⃣ Data Cleaning
- Handled missing and duplicate values  
- Standardized data types  
- Cleaned columns such as `Installs`, `Price`, and `Reviews`  
- Removed irrelevant or inconsistent entries

### 2️⃣ Exploratory Data Analysis (EDA)
- Distribution of app ratings  
- Most popular app categories  
- Relationship between app size, installs, and ratings  
- Pricing trends across categories  
- Insights into paid vs free apps  

### 3️⃣ Feature Engineering
- Extracted useful features for analysis  
- Converted categorical columns for better visualization and correlation  

### 4️⃣ Insights & Observations
- The dataset contained missing and duplicate records  
- Certain app categories dominate downloads  
- Free apps tend to have higher installs but not necessarily higher ratings  
- App size and reviews show interesting correlations with user ratings  

---

## 📊 Tools & Libraries Used
- **Python**
- **Pandas** – Data manipulation and cleaning  
- **NumPy** – Numerical operations  
- **Matplotlib & Seaborn** – Data visualization  
- **Jupyter Notebook** – Development environment  

---

## 📁 Dataset
The dataset contains app information from the Google Play Store including:
- App name  
- Category  
- Rating  
- Reviews  
- Size  
- Installs  
- Type (Free/Paid)  
- Price  
- Content Rating  

---

## 💡 Key Takeaways
- Identified which categories dominate the Play Store  
- Uncovered pricing trends and their effect on installs  
- Derived insights to improve app visibility and performance in the Play Store  

---

## 🚀 How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/vivek-3369/google-playstore-eda-project
   ```
2. Navigate to the project folder  
   ```bash
   cd google-playstore-eda-project
   ```
3. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
4. Open Jupyter Notebook and run:  
   ```bash
   jupyter notebook playstore-eda.ipynb
   ```
