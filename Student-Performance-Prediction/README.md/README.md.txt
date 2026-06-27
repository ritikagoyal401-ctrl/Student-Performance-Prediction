Student Performance Prediction using Supervised Machine Learning

📌 Problem Statement

Student academic performance is influenced by several factors such as study hours, attendance, motivation, online learning participation, assignment completion, and stress level. Predicting a student's final grade in advance can help educational institutions identify students who may require additional academic support and improve learning outcomes.

The objective of this project is to build a supervised machine learning model that predicts the ""FinalGrade"" of a student based on various academic and personal attributes.

 📂 Dataset

Dataset Name : Student Performance Dataset
Source : https://www.kaggle.com/datasets/adilshamim8/student-performance-and-learning-style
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



🛠️ Methodology

1. Data Collection

 Imported the Student Performance Dataset (.csv).

2. Data Preprocessing

Loaded the dataset using Pandas.
Checked dataset information.
Detected and handled missing values.
Removed duplicate records.
Encoded categorical features.
Applied feature scaling using StandardScaler where required.

3. Exploratory Data Analysis (EDA)

  Statistical Summary
  Histograms
  Correlation Heatmap
  Boxplots
 Data Visualization

4. Machine Learning Models

The following supervised classification algorithms were implemented:

 1.Logistic Regression
 2.Decision Tree Classifier
 3.Random Forest Classifier
 4.K-Nearest Neighbors (KNN)
 5.Support Vector Machine (SVM)

5. Model Evaluation

The models were evaluated using:

1. Accuracy
2. Precision
3. Recall
4. F1-Score
5. Confusion Matrix

The best-performing model was selected based on the highest accuracy.



📊 Results

The project successfully predicts student performance using multiple supervised machine learning algorithms. After comparing the evaluation metrics, the model with the highest accuracy was selected as the final model for prediction.

The repository also includes:

1. Exploratory Data Analysis (EDA) plots
2.Correlation Heatmap
3.Feature Importance Graph
4.Confusion Matrix
5.Accuracy Comparison Graph
6.Evaluation Metrics



💻 Technologies Used

   Python
  Google Colab
  Pandas
  NumPy
  Matplotlib
  Seaborn
  Scikit-learn
  Pickle
  GitHub


📁 Project Structure

""text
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
│   ├── confusion_matrix.png
│   ├── feature_importance.png
│   ├── accuracy_comparison.png
│   └── evaluation_metrics.csv
│
└── README.md
""



🎯 Conclusion

This project demonstrates the complete workflow of a supervised machine learning classification system for predicting student performance. The dataset was preprocessed, analyzed through exploratory data analysis, and used to train multiple classification models. The models were evaluated using standard performance metrics, and the best-performing model was selected for predicting students' final grades.

This system can assist educational institutions in identifying students who may be at academic risk, enabling timely interventions and improved educational outcomes.



👩‍💻 Author

Name : Ritika Goyal
B.Tech CSE-AI
KIET DEEMED TO BE UNIVERSITY
Project : Minor Project – Student Performance Prediction using Supervised Machine Learning
