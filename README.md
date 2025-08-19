**Parkinson's Disease Prediction using Machine Learning**
**Overview** 
This repository contains machine learning models applied to the Parkinson's Disease dataset from the https://archive.ics.uci.edu/ml/datasets/parkinsons 
- Instances: 195
- Attributes: 23 (including biomedical voice features such as fundamental frequency, jitter, shimmer, etc.)
- Target: status (1 = Parkinson’s, 0 = Healthy)
The aim is to build the classification models to distinguish between healthy individuals and those affected by Parkinson's disease using biomedical voice measurements.

**Methods and models**
The following machine learning algorithms have been implemented and compared- 
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest

**Workflow**
1. Data Preprocessing (Load dataset, normalize the input features and then train-test split)
2. Model Training (Train multipple classification models)
3. Evaluation (Calculate accuracy, precision, recall, F1-score and confusion matrix for model comparison)

**Results**
Support Vector Machine (SVM) achieved the highest accuracy at 89.74%, followed by Random Forest and Logistic Regression. Gaussian Naive Bayes showed the lowest performance.

**Requirements**
pip install numpy pandas scikit-learn matplotlib seaborn jupyter





