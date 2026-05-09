#  Diabetes Prediction System using Machine Learning

This is a Machine Learning–based project designed to predict whether a person is diabetic or non-diabetic using medical parameters. The system uses multiple ML algorithms and includes an interactive desktop GUI built with Tkinter.

---

##  Core Features

###  Diabetes Prediction
Predicts diabetes risk using medical inputs such as:
- Glucose Level  
- Blood Pressure  
- BMI  
- Insulin  
- Age  
- Pregnancies  

---

###  Machine Learning Models
Implemented and compared:
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Support Vector Classifier (SVC)  
- Decision Tree Classifier  
- Random Forest Classifier  
- Gradient Boosting Classifier  

---

###  Best Model
- Gradient Boosting Classifier  
- Accuracy: **76.62%**

---

###  GUI Application
Built using Tkinter with:
- User-friendly interface  
- Real-time prediction  
- Risk percentage display  
- Input validation  
- Alert system for diabetic cases  

---

##  Dataset
Pima Indians Diabetes Dataset

---

##  Model Performance

| Model | Accuracy |
|------|----------|
| Logistic Regression | 69.48% |
| KNN | 73.37% |
| SVC | 73.37% |
| Decision Tree | 68.18% |
| Random Forest | 72.72% |
| Gradient Boosting | 76.62% |

---

##  Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Tkinter  
- Joblib  

---

##  Setup Instructions

>  Make sure Python 3.8+ is installed before running the project.

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/diabetes-prediction-system.git
```

### 2. Navigate to Project Folder
```bash
cd diabetes-prediction-system
```

### 3️. Create Virtual Environment

#### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

### Mac / Linux
```bash
python3 -m venv venv
source venv/bin/activate
```
### 4️. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Project

```bash
python app.py
```

###  Optional: Run Jupyter Notebook

```bash
jupyter notebook
```

---

##  Future Improvements

- Web deployment using Flask or Streamlit  
- Deep Learning model integration  
- Cloud deployment  
- Mobile application version  
