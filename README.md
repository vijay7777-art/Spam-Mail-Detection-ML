# Spam Mail Detection using Machine Learning

##  Project Overview
In this project, I built a Machine Learning model to classify SMS messages as Spam or Ham (Not Spam). 
The goal was to apply Natural Language Processing (NLP) techniques and build a text classification system.

##  Dataset
- Total Messages: 5572
- Categories:
  - Spam (0)
  - Ham (1)

The dataset contains real SMS messages labeled as spam or non-spam.

##  Technologies & Tools Used
- Python
- Pandas & NumPy (Data Handling)
- Scikit-learn (Machine Learning)
- TF-IDF Vectorizer (Feature Extraction)
- Logistic Regression (Classification Model)

##  Project Workflow
1. Data Loading and Cleaning
2. Converting text data into numerical form using TF-IDF
3. Splitting data into training and testing sets
4. Training Logistic Regression model
5. Evaluating model performance
6. Testing model with custom input messages

##  Model Performance
- Training Accuracy: 96.7%
- Test Accuracy: 96.6%

The model performs well in distinguishing spam and non-spam messages.

## How to Run
1. Clone this repository
2. Install required libraries (pandas, numpy, scikit-learn)
3. Open and run the Jupyter Notebook

##  Future Improvements
- Experiment with other models (Naive Bayes, SVM)
- Hyperparameter tuning
- Deploy the model using Streamlit or Flask
