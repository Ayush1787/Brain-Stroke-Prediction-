# 🧠 Stroke Prediction System (Machine Learning + Flask)

## 📌 Project Overview

This project is a Machine Learning-based Stroke Prediction System that predicts whether a person is likely to have a stroke based on medical and lifestyle data.

The system uses a trained ML model integrated with a Flask web application to provide real-time predictions through a user-friendly interface.

---

## 🚀 Features

* 🧠 Predict stroke likelihood (Likely / Not Likely)
* 🌐 Web interface using Flask
* 📊 ML model trained on healthcare dataset
* ⚡ Real-time prediction
* 📦 Model stored using Joblib
* 🎯 User-friendly input form

---

## 🧠 Machine Learning Concepts Used

### 1. Supervised Learning

The model is trained using labeled data:

* Input → Patient details
* Output → Stroke (Yes/No)

---

### 2. Classification Problem

This is a **Binary Classification** task:

* 1 → Stroke Likely
* 0 → Not Likely

---

### 3. Data Preprocessing

Data cleaning and preparation steps include:

* Handling missing values
* Encoding categorical variables
* Feature transformation

---

### 4. Feature Engineering

Important features used:

* Age
* BMI
* Glucose level
* Hypertension
* Heart disease
* Smoking status

---

### 5. Encoding Techniques

Categorical data is converted into numeric form using encoding techniques.

---

### 6. Model Pipeline

A pipeline is used which includes:

* Preprocessing
* Feature transformation
* Model prediction

---

### 7. Model Saving

The trained model is saved using Joblib:

📁 `model.joblib`

---

## ⚙️ Tech Stack

* Python 🐍
* Flask 🌐
* Pandas 📊
* Scikit-learn 🤖
* Joblib 📦
* HTML/CSS (Bootstrap)

---

## 📂 Project Structure

```id="n7j3df"
stroke_prediction/
│
├── app.py
├── model.joblib
├── templates/
│   ├── index.html
│   └── result.html
├── train.csv
├── test.csv
├── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Install Dependencies

```bash id="8h8xbi"
pip install flask pandas scikit-learn joblib
```

---

### 2️⃣ Run Flask App

```bash id="r62vfk"
python app.py
```

---

### 3️⃣ Open in Browser

```id="i5vxxd"
http://127.0.0.1:5000/
```

---

## 🧾 Code Explanation

Main logic is implemented in:

📄 

### Key Steps:

* Load trained model using Joblib
* Take input from HTML form
* Convert input into DataFrame
* Apply preprocessing
* Predict using ML model
* Display result on result page

---

## 🌐 Frontend Pages

### 📄 Input Page

📄 

* User enters medical details

### 📄 Result Page

📄 

* Displays prediction result

---

## 📊 Dataset Information

Dataset includes:

* Age
* Gender
* BMI
* Glucose level
* Medical history
* Lifestyle factors

Target:

* Stroke (0/1)

---

## 🧪 Testing

You can test the system by:

* Entering data in the form
* Submitting inputs
* Viewing prediction result

---

## 💡 Future Improvements

* 📊 Add visualization dashboard
* 🌐 Deploy on cloud (Heroku / Render)
* 📱 Mobile compatibility
* 🔐 Add login system
* 📈 Improve model accuracy

---

## 🎓 Viva Questions

### Q1: What type of problem is this?

👉 Classification problem

### Q2: Why preprocessing is important?

👉 To clean and prepare data for better accuracy

### Q3: What is Flask?

👉 A Python web framework for building web apps

### Q4: What is Joblib?

👉 Used to save and load ML models

---

## 🏁 Conclusion

This project demonstrates:

* End-to-end ML pipeline
* Model deployment using Flask
* Real-time prediction system

---

## 👨‍💻 Author

**Ayush Kumar**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
