
# **📌 Machine Learning Healthcare Projects**

This repository contains two healthcare-focused machine learning applications developed during my internship:

1. **CKD–AKI Early Detection System**
2. **Thyroid Disorder Classification System**

Both projects use real clinical datasets, apply ML models for prediction/classification, and include simple **Streamlit interfaces** for demonstration.

---

# **📁 Project 1: CKD–AKI Early Detection System**

## **🔹 Objective**

To predict the risk of **Acute Kidney Injury (AKI)** in patients with **Chronic Kidney Disease (CKD)** using machine learning models, enabling early risk identification.

---

## **🔹 Features**

* Predicts AKI risk using clinical parameters
* Uses a trained **Decision Tree** model
* Clean and simple **Streamlit UI**
* Pre-filled sample inputs
* Instant prediction output (Low / High Risk)

---

## **🔹 Tech Stack**

* Python
* Scikit-learn
* Pandas, NumPy
* Streamlit
* Joblib (for model loading)

---

## **🔹 Dataset**

Standard CKD/AKI dataset containing patient health indicators such as:

* Blood pressure
* Creatinine
* Age
* Glucose
* Hemoglobin
* Other kidney function markers

---

## **🔹 How to Run**

```bash
cd ckd-aki-app
pip install -r requirements.txt
streamlit run app.py
```

---

## **🔹 Streamlit Demo (Example UI)**

* Minimal desktop-style layout
* Essential input fields only
* “Predict Risk” button
* Result box showing **“AKI Risk: Low”** or **“High”**

---

# **📁 Project 2: Thyroid Disorder Classification System**

## **🔹 Objective**

To classify whether a person is **Normal**, **Hypothyroid**, or **Hyperthyroid** using ML models based on thyroid hormone values.

---

## **🔹 Features**

* Classifies thyroid status from clinical input values
* Uses **SVM (Support Vector Machine)** model
* Simple Streamlit frontend
* Pre-filled example values
* Instant diagnostic output (e.g., “Normal”)

---

## **🔹 Tech Stack**

* Python
* Scikit-learn
* Pandas, NumPy
* Streamlit
* Joblib

---

## **🔹 Dataset**

Thyroid dataset containing:

* TSH
* T3
* T4
* TT4/FT4 values
* Age and related features

---

## **🔹 How to Run**

```bash
cd thyroid-classifier
pip install -r requirements.txt
streamlit run app.py
```

---

## **🔹 Streamlit Demo (Example UI)**

* Desktop-style interface
* Pre-filled hormonal readings
* “Classify Thyroid Condition” button
* Output label: **Normal / Hypo / Hyper**

---

# **📊 Model Performance**

| Project                | Model         | Accuracy (Approx.) |
| ---------------------- | ------------- | ------------------ |
| CKD–AKI Prediction     | Decision Tree | ~95–97%            |
| Thyroid Classification | SVM           | ~94–96%            |

*(Actual scores may vary based on preprocessing and train-test splits.)*

---

# **📦 Folder Structure**

```
project-root/
│
├── ckd-aki-app/
│   ├── app.py
│   ├── model.pkl
│   ├── requirements.txt
│   └── README.md
│
└── thyroid-classifier/
    ├── app.py
    ├── model.pkl
    ├── requirements.txt
    └── README.md
```

---

# **📌 Conclusion**

These two projects demonstrate practical implementation of machine learning in healthcare by combining:

* Data preprocessing
* Model training & evaluation
* And clean Streamlit deployment

They can be further extended into full production-level diagnostic tools.
