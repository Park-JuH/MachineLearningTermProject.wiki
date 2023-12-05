### Create Perfume recommendation system

This document outlines the process of analyzing perfume buyers and product data, encompassing steps like data preprocessing, exploratory data analysis (EDA), machine learning modeling, and result evaluation.

### 1. Dataset Overview
1.1 noon_perfumes_buyer_dataset.csv
<img width="985" alt="스크린샷 2023-12-04 오후 9 28 56" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/aaf43c4e-336e-4b33-82db-735e682d9aee">

<img width="981" alt="스크린샷 2023-12-04 오후 9 29 13" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/2b5cfccf-a4b3-4c98-b7df-e47399d7f563">

<img width="983" alt="스크린샷 2023-12-04 오후 9 29 23" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/63211a60-799f-4112-beed-2d50b3cd62c6">

<img width="983" alt="스크린샷 2023-12-04 오후 9 29 31" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/ff6b9ae6-7079-429d-99ae-44179aa0c08f">


1.2 noon_perfumes_dataset

<img width="984" alt="스크린샷 2023-12-04 오후 9 34 39" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/a3f4f314-80cb-4417-82a3-c72047ebf717">

<img width="985" alt="스크린샷 2023-12-04 오후 9 36 52" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/3ef69d70-1ad1-4b40-a326-26e3d3c568c7">

<img width="984" alt="스크린샷 2023-12-04 오후 9 37 04" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/6352fab8-3e58-43eb-8548-2a94d174c3e2">

<img width="982" alt="스크린샷 2023-12-04 오후 9 37 12" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/26781a6f-c867-4d85-99f7-9b2d3a02cca0">

<img width="984" alt="스크린샷 2023-12-04 오후 9 37 25" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/f58eb5ff-f638-4550-931f-8817047233b3">


### 2. Data Preprocessing
Removing Missing Values: Rows with missing values are removed using the .dropna() method.
Deleting Empty String Data: Rows with empty strings in specific columns are removed.
Feature Integration: brand and name are combined into a single feature.
One-Hot Encoding: Base notes and middle notes are one-hot encoded.

2.1 Buyer Dataset

<img width="988" alt="스크린샷 2023-12-04 오후 9 44 17" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/db70844f-dd32-4449-8110-c9454e12c799">

2.2 Perfume Dataset

<img width="991" alt="스크린샷 2023-12-04 오후 9 49 42" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/2d70dc2b-5503-4867-8560-77a9179f4d87">

<img width="988" alt="스크린샷 2023-12-04 오후 9 50 18" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/69431a4c-b3dc-466d-8efc-674648ccf0a5">


### 3. Collaborative Filtering-Based Perfume Recommendation System
KNN Model: A perfume recommendation model is trained using NearestNeighbors.
Recommendation Function: Provides perfume recommendations based on the input perfume name.


### 4. KNN Classification Model
Training and Evaluating KNN Classifier: The model is trained using KNeighborsClassifier, and evaluated with accuracy_score and classification_report.
Elbow Graph: An elbow graph is plotted to find the optimal value of K.
<img width="978" alt="스크린샷 2023-12-05 오후 3 22 32" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/897e1ef8-0cdd-4a6a-b403-61464503a1c4">

<img width="933" alt="스크린샷 2023-12-05 오후 3 22 44" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/c4794495-841e-4c65-b428-8a628658a049">


### Apply MinMaxScaler
<img width="979" alt="스크린샷 2023-12-05 오후 3 39 18" src="https://github.com/Park-JuH/MachineLearningTermProject/assets/83206160/49519c9f-f509-4434-8645-26c6a1580ef3">


### 5. Results and Analysis
Classification Report and Accuracy: The model's performance is summarized in a classification report, and its accuracy is calculated.
This structured documentation provides a clear overview of the analysis process, making it easier to understand and follow the steps involved in the data analysis project.