#  Mental Health Signal – Student Wellness Analytics

A Machine Learning-based web application that predicts a student's mental health score (0–10) based on their daily habits, academic routine, digital behavior, and lifestyle.

The project explores how factors such as screen time, social media usage, sleep, physical activity, study hours, and stress levels relate to student well-being.

## 🌐 Live Demo

**Try the application:**  
https://mental-health-211.onrender.com

**GitHub Repository:**  
https://github.com/sansiiiee/mental_health

---

## 📌 About the Project

Mental Health Signal is a student-focused Machine Learning project that uses lifestyle and digital behavior data to predict a mental health score.

Users fill out a form with information about their age, academic level, social media habits, screen time, sleep, physical activity, and stress levels. The application sends this information to a trained Machine Learning model and displays a predicted score.

I built this project to get practical experience with data preprocessing, Machine Learning, backend development, and connecting a trained model to a working web application.

## Features

- **Mental Health Score Prediction:** Generates a predicted score between 0 and 10 using a trained Machine Learning model.
- **Personal Information:** Collects age, gender, and country.
- **Academic Information:** Includes academic level and daily study hours.
- **Digital Habits:** Considers screen time, phone unlock frequency, and most-used social media platform.
- **Lifestyle Information:** Includes sleep duration and physical activity.
- **Stress Assessment:** Allows users to select their perceived stress level.
- **Interactive Interface:** Provides a simple form for entering information and viewing predictions.
- **Backend Integration:** Connects the frontend with the Machine Learning model through FastAPI.

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data handling and preprocessing |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning model |
| Joblib | Saving and loading the trained model |
| FastAPI | Backend development |
| Pydantic | Input validation |
| Uvicorn | Running the backend server |
| HTML | Frontend structure |
| CSS | Website styling |
| JavaScript | Frontend functionality |
| Render | Application deployment |
| Git & GitHub | Version control |

## Input Features

The application uses the following information to generate predictions.

### 1. Personal Information
- Age
- Gender
- Country

### 2. Academic and Digital Habits
- Academic Level
- Most Used Social Media Platform
- Primary Purpose of Social Media Usage
- Average Daily Screen Time
- Daily Phone Unlocks

### 3. Lifestyle and Stress
- Daily Study Hours
- Physical Activity Hours
- Sleep Hours Per Night
- Perceived Stress Level

These inputs are processed by the backend before being passed to the trained model.

## How the Application Works

The application connects a frontend, a backend API, and a trained Machine Learning model.

1. The user enters their information through the website.
2. JavaScript collects the form data.
3. The frontend sends the data to the FastAPI backend.
4. FastAPI validates the submitted information.
5. The backend prepares the input data for prediction.
6. The trained Machine Learning model processes the data.
7. The model generates a predicted mental health score.
8. The backend sends the prediction back to the frontend.
9. The result is displayed on the website.

### Application Workflow

```text
        User
          |
          v
   Student Information
          |
          v
   Frontend (HTML, CSS,
       JavaScript)
          |
          v
      FastAPI
       Backend
          |
          v
   Input Validation
       Pydantic
          |
          v
   Data Processing
        Pandas
          |
          v
   Trained ML Model
     Scikit-learn
          |
          v
   Predicted Score
        (0–10)
          |
          v
    Display Result
```

##  Machine Learning Model

The application uses a trained Machine Learning model saved in a pickle file:

`Mental_Health_Model.pkl`

The model is loaded using Joblib and used to generate predictions from the information submitted by the user.

The model was developed using student social media and mental health impact data.

**Dataset:** `Student Social Media And Mental Health Impact.csv`

The dataset contains information related to students' social media usage, academic habits, and lifestyle patterns.

The model uses numerical and categorical input features to generate a predicted mental health score.

## Project Structure

```text
mental_health/
│
├── mental_health/
│   ├── Mental_Health_Model.pkl
│   └── mental_health.ipynb
│
├── index.html
├── style.css
├── script.js
├── main.py
├── requirements.txt
│
└── README.md
```

### File Description

| File | Description |
|---|---|
| `index.html` | Contains the structure of the web application. |
| `style.css` | Handles the design and styling of the website. |
| `script.js` | Handles frontend interactions and communication with the backend. |
| `main.py` | Contains the FastAPI backend and prediction logic. |
| `Mental_Health_Model.pkl` | Stores the trained Machine Learning model. |
| `mental_health.ipynb` | Jupyter Notebook used for model development. |
| `requirements.txt` | Contains the Python dependencies. |
| `README.md` | Project documentation. |

## Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sansiiiee/mental_health.git
```

### Step 2: Open the Project Folder

```bash
cd mental_health
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Start the FastAPI Server

```bash
uvicorn main:app --reload
```

The backend should now be available at:

```text
http://127.0.0.1:8000
```

### Step 5: Open the Application

Open the frontend through the locally configured frontend setup. Make sure its API URL points to the local FastAPI server instead of the deployed URL.

**FastAPI Documentation:**

```text
http://127.0.0.1:8000/docs
```

## ☁️ Deployment

The application is deployed on Render and its source code is maintained on GitHub.

- **Live Website:** https://mental-health-211.onrender.com
- **Backend:** FastAPI
- **Hosting Platform:** Render
- **Version Control:** Git and GitHub

##  What I Learned

While working on this project, I got practical experience with:

- Understanding and preparing a dataset for Machine Learning.
- Working with Pandas and NumPy.
- Training and saving a Machine Learning model.
- Loading a trained model using Joblib.
- Building APIs using FastAPI.
- Validating user inputs using Pydantic.
- Connecting a frontend with a Python backend.
- Deploying a Machine Learning application using Render.
- Managing project files and versions using Git and GitHub.

##  Future Improvements
Some improvements I would like to work on in the future:

- Add visualizations to show the relationship between lifestyle habits and predicted scores.
- Experiment with different Machine Learning algorithms.
- Improve model performance through better preprocessing and evaluation.
- Add more detailed explanations of prediction results.
- Provide general lifestyle suggestions based on user inputs.
- Improve the mobile experience.

##  Disclaimer

This project is developed for educational and informational purposes only.

The predicted score is based on a Machine Learning model and should not be considered a medical diagnosis or professional mental health assessment.

It cannot replace advice from a qualified healthcare professional.

##  Author

**Sanskriti Pareek**

GitHub: https://github.com/sansiiiee

---

If you find this project interesting, feel free to explore the repository and give it a .

**Built with Python, Machine Learning, FastAPI, and JavaScript.**
