Student-Performance-Prediction
A supervised machine learning project that predicts students' final grades using classification algorithms such as Logistic Regression, Decision Tree, Random Forest, KNN, and SVM.

 📖 Project Overview

This project focuses on predicting students' final academic grades using supervised machine learning techniques. Various academic, demographic, and behavioral factors such as study hours, attendance, motivation, assignment completion, online learning participation, and stress level are analyzed to predict a student's **FinalGrade**. The project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and prediction.



📌 Problem Statement

Student academic performance is influenced by multiple factors, and identifying students who may struggle before their final examinations is an important challenge for educational institutions. Early prediction enables teachers and administrators to provide timely guidance and support.

The objective of this project is to build a supervised machine learning classification model that predicts a student's **FinalGrade** based on academic and personal attributes.



 📂 Dataset

Dataset Name: Student Performance and Learning Style Dataset

Source:Kaggle

Dataset Link:
https://www.kaggle.com/datasets/adilshamim8/student-performance-and-learning-style

Dataset Description

The dataset contains information about students' academic performance, learning behavior, demographic details, and educational resource usage. It is designed for machine learning tasks such as classification and performance prediction.

Features Used

StudyHours
Attendance
Resources
Extracurricular
Motivation
Internet
Gender
Age
LearningStyle
OnlineCourses
Discussions
AssignmentCompletion
ExamScore
EduTech
StressLevel
                                             Target Variable

FinalGrade (Classes: 0, 1, 2, 3)


 ⚙️ Methodology

 1. Data Collection

 Imported the Student Performance Dataset from a CSV file.

 2. Data Preprocessing

* Loaded the dataset using Pandas.
* Checked dataset information and data types.
* Detected and handled missing values.
* Removed duplicate records.
* Encoded categorical variables.
* Applied feature scaling using StandardScaler where required.

 3. Exploratory Data Analysis (EDA)

* Generated statistical summaries.
* Created histograms to analyze feature distributions.
* Generated a correlation heatmap.
* Visualized outliers using boxplots.

 4. Machine Learning Models

The following supervised classification algorithms were implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)

 5. Model Evaluation
Each model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

The best-performing model was selected based on the evaluation metrics.



 📊 Results

The project successfully predicts student performance using multiple supervised machine learning algorithms. A comparison of all models was performed using Accuracy, Precision, Recall, and F1-Score to determine the most effective model.

The repository also includes:

* Exploratory Data Analysis (EDA) plots
* Correlation Heatmap
* Confusion Matrix
* Feature Importance Graph
* Accuracy Comparison Graph
* Evaluation Metrics



🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Pickle
* GitHub



# 📁 Repository Structure

```text
Student-Performance-Prediction/
│
├── data/
│   └── student_performance.csv
│
├── model/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   ├── random_forest.pkl
│   ├── knn.pkl
│   └── svm.pkl
│
├── notebook/
│   └── Student_Performance_Prediction.ipynb
│
├── results/
│   ├── histogram.png
│   ├── correlation_heatmap.png
│   ├── boxplots.zip
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── accuracy_comparison.png
│   └── evaluation_metrics.csv
│
└── README.md
```

---

🚀 How to Run the Project

1. Clone the repository.
2. Install the required Python libraries.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Run all cells sequentially.
5. Train the machine learning models.
6. Evaluate the models using the provided metrics.
7. Use the best-performing model to predict student performance.



🎯 Conclusion

This project demonstrates a complete supervised machine learning workflow for predicting student performance. The dataset was preprocessed, explored through data visualization, and used to train multiple classification models. The models were evaluated using standard performance metrics, and the best-performing model was selected for prediction.

The project can assist educational institutions in identifying students who may require additional academic support, enabling timely interventions and improved learning outcomes.



# 📚 Future Scope

* Deploy the model as a web application using Flask or Streamlit.
* Collect real-time student data for continuous prediction.
* Improve prediction accuracy using advanced ensemble techniques.
* Develop an early warning system for at-risk students.
* Integrate the model into Learning Management Systems (LMS).



👩‍💻 Author

Name: Ritika Goyal
B.Tech CSE-AI
KIET DEEMED TO BE UNIVERSITY 

Project: Minor Project – Student Performance Prediction using Supervised Machine Learning