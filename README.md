
# 🩺 FemCare AI – PCOD Risk Prediction System

![Python](https://img.shields.io/badge/Python-Backend-blue)
![Flask](https://img.shields.io/badge/Flask-Framework-black)
![HTML5](https://img.shields.io/badge/HTML5-Frontend-orange)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-yellow)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-Machine_Learning-orange)
![Status](https://img.shields.io/badge/Status-Development-yellow)

---

## 📌 Overview

**FemCare AI** is an AI-powered healthcare platform designed to predict the potential risk of Polycystic Ovarian Disease (PCOD) using machine learning.

The system analyzes multiple health parameters, including physical measurements, hormonal indicators, symptoms, and lifestyle information, to assess potential PCOD risk.

It classifies users into **Low, Moderate, and High risk** categories and provides personalized preventive health guidance based on the prediction.

The platform aims to promote early risk awareness, encourage preventive healthcare practices, and make preliminary health assessment more accessible.

---

## 🧠 Key Idea

Traditional PCOD identification often depends on clinical evaluation and medical investigations, which may delay awareness and early screening.

FemCare AI aims to make preliminary risk assessment more accessible through:

- AI-based PCOD risk prediction.
- Analysis of physical, hormonal, symptomatic, and lifestyle factors.
- Automatic BMI and FSH/LH ratio calculation.
- Probability-based risk classification.
- Personalized diet and exercise recommendations.
- Medical consultation guidance for high-risk users.
- Data collection for future model improvement.

---

## ⚙️ Features

- 🩺 **PCOD Risk Prediction:** Predicts potential PCOD risk using machine learning.
- 📊 **Risk Classification:** Categorizes users into Low, Moderate, and High risk levels.
- 📈 **Probability Score:** Displays the estimated probability associated with the prediction.
- ⚖️ **Automatic BMI Calculation:** Calculates Body Mass Index using height and weight.
- 🧪 **FSH/LH Ratio Calculation:** Automatically calculates the hormonal ratio using blood test values.
- 🥗 **Personalized Diet Recommendations:** Suggests dietary improvements based on predicted risk.
- 🏃 **Exercise Recommendations:** Provides suitable exercise and lifestyle suggestions.
- 👩‍⚕️ **Medical Guidance:** Encourages professional medical consultation for high-risk users.
- 📍 **Nearby Gynecologist Recommendations:** Helps users identify nearby gynecologists.
- 📅 **Prediction History:** Stores previous predictions to track risk history over time.
- 🔄 **Self-Improving Data Collection:** Collects candidate data to support future dataset expansion and model retraining.

---

## 🏗️ System Architecture

```text
                    USER
                      |
                      v
              Web Application
             HTML, CSS, JavaScript
                      |
                      v
                Flask Backend
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Data Processing            MongoDB
          |                  User Data &
          |               Prediction History
          v
   Feature Engineering
          |
     +----+---------+
     |              |
     v              v
 Random Forest     SVM
 (Primary Model)  (Comparison)
     |
     v
 PCOD Risk Prediction
     |
     v
 Risk Classification
     |
  +--+----------+----------+
  |             |          |
  v             v          v
Low Risk     Moderate   High Risk
              Risk
  |             |          |
  v             v          v
Diet &       Preventive   Doctor
Exercise     Guidance     Consultation
Guidance
```

---

## 👥 User Assessment Parameters

The platform collects multiple categories of health-related information.

### Physical Parameters
- Height
- Weight
- BMI

### Hormonal Parameters
- FSH values
- LH values
- FSH/LH ratio

### Symptoms and Lifestyle Information
- Menstrual cycle-related information
- PCOD-related symptoms
- Lifestyle-related information

*The exact input fields depend on the implemented application.*

---

## 🧠 Machine Learning Approach

The system uses supervised machine learning algorithms to predict potential PCOD risk based on structured health-related input parameters.

### 🌳 Random Forest

Random Forest is the primary machine learning algorithm used for PCOD risk prediction.

- Combines multiple decision trees to generate predictions.
- Analyzes multiple health-related input features.
- Supports classification-based risk assessment.

### 📊 Support Vector Machine (SVM)

SVM is implemented as an alternative classification algorithm.

- Used for model benchmarking and comparison.
- Provides an alternative approach to classification.
- Helps evaluate different machine learning approaches.

### 🔄 Prediction Pipeline

1. Collect user health information.
2. Preprocess the input parameters.
3. Calculate derived features such as BMI and FSH/LH ratio.
4. Transform the processed data into the model's expected input format.
5. Pass the input features to the trained machine learning model.
6. Generate the prediction and probability score.
7. Classify the result into Low, Moderate, or High risk categories.
8. Provide relevant preventive health recommendations.

---

## 🔄 Application Workflow

1. **User Input:** Users enter physical measurements, symptoms, lifestyle details, and available hormonal blood test values.
2. **Data Processing:** The Flask backend receives and processes the submitted information.
3. **Automated Calculations:** BMI and FSH/LH ratio are calculated automatically.
4. **Feature Engineering:** Input parameters are prepared for machine learning prediction.
5. **Risk Prediction:** The trained Random Forest model analyzes the input features.
6. **Risk Assessment:** The application displays the predicted risk category and probability score.
7. **Personalized Guidance:** Relevant diet, exercise, and lifestyle recommendations are provided.
8. **Medical Guidance:** High-risk users are encouraged to consult healthcare professionals.
9. **Data Storage:** User information and prediction history are stored in MongoDB.

---

## 🛠️ Tech Stack

### 🎨 Frontend Development

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and user input forms |
| CSS3 | Styling, responsive layouts, and UI themes |
| JavaScript | Client-side interactivity and dynamic features |

### ⚙️ Backend Development

| Technology | Purpose |
|---|---|
| Python | Backend programming and ML integration |
| Flask | Application routing, authentication, and model inference |
| REST APIs | Communication between frontend, backend, and prediction services |

### 🗄️ Database

| Technology | Purpose |
|---|---|
| MongoDB | Storage of user information and prediction history |

### 🤖 Machine Learning

| Technology | Purpose |
|---|---|
| Random Forest | Primary PCOD risk prediction model |
| Support Vector Machine (SVM) | Model benchmarking and comparison |
| Scikit-learn | Model training, preprocessing, scaling, and evaluation |

### 🔧 Development Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code management |
| VS Code | Development environment |
| Postman | REST API testing, if used |

---

## 📦 Installation and Setup

### Prerequisites

- Python 3.x
- MongoDB
- Git
- Web Browser
- VS Code or any preferred code editor

### 1. Clone the Repository

```bash
git clone <YOUR_GIT_URL>
cd FemCare-AI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project directory and configure the required environment variables.

Example:

```env
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key
```

Do not commit actual credentials or secrets to GitHub.

### 6. Start MongoDB

Ensure that your MongoDB instance is running and the connection URI is correctly configured.

### 7. Run the Application

```bash
python app.py
```

Open the configured application URL in your browser.

---

## 🚀 Future Enhancements

- Integration with larger and more diverse healthcare datasets.
- Improved model validation and performance evaluation.
- Explainable AI for understanding important prediction factors.
- Enhanced personalized diet and exercise recommendations.
- Integration with healthcare professionals.
- Expansion of health monitoring and prediction history.
- Continuous model improvement using responsibly collected data.

---

## 🎯 Expected Impact

- Encourages early PCOD risk awareness.
- Supports preventive healthcare practices.
- Provides personalized diet and exercise guidance.
- Helps users understand potential health risk factors.
- Promotes accessible preliminary health assessment.
- Encourages timely consultation with healthcare professionals.

---

## ⚠️ Disclaimer

FemCare AI is intended for preliminary risk assessment and health awareness purposes only. It does not provide a medical diagnosis and should not replace professional medical consultation, clinical evaluation, laboratory investigations, or treatment.

---




