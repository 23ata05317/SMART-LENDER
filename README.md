# Smart Lender - Loan Approval Prediction System

## 📌 Overview

Smart Lender is a Machine Learning-based web application that predicts whether a loan application is likely to be approved or rejected based on applicant details. The project uses multiple machine learning algorithms and deploys the best-performing model through a Flask web application.

---

## 🚀 Features

- Predicts loan approval status
- User-friendly web interface
- Data preprocessing and cleaning
- Feature encoding and scaling
- SMOTE for handling imbalanced data
- Multiple Machine Learning models
- Flask-based deployment

---

## 🛠 Technologies Used

- Python
- Flask
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Imbalanced-learn
- HTML
- CSS

---

## 📂 Project Structure

```
SMART-LENDER/
│
├── dataset/
│   └── loan_prediction.csv
│
├── model/
│   └── model.pkl
│
├── static/
│   └── style.css
│
├── templates/
│   ├── home.html
│   ├── predict.html
│   └── submit.html
│
├── app.py
├── preprocessing.py
├── train_model.py
├── model_training.py
├── requirements.txt
└── README.md
```

---

## 📊 Machine Learning Workflow

1. Data Collection
2. Data Analysis
3. Data Preprocessing
4. Missing Value Handling
5. Feature Encoding
6. Data Balancing using SMOTE
7. Feature Scaling
8. Train-Test Split
9. Model Training
10. Model Evaluation
11. Model Saving
12. Flask Web Deployment

---

## 🤖 Models Used

- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Gradient Boosting / XGBoost

The best-performing model is saved as:

```
model/model.pkl
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/23ata05317/SMART-LENDER.git
```

Move into the project directory

```bash
cd SMART-LENDER
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Open your browser and visit

```
http://127.0.0.1:5000
```

---

## 📋 Input Features

- Gender
- Married
- Dependents
- Education
- Self Employed
- Applicant Income
- Coapplicant Income
- Loan Amount
- Loan Amount Term
- Credit History
- Property Area

---

## 🎯 Output

- ✅ Loan Approved
- ❌ Loan Rejected

---

## 📈 Dataset

Loan Prediction Dataset containing applicant information such as income, education, loan amount, and credit history.


---

## 📜 License

This project is developed for educational purposes.