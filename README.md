# Heart Health Analysis and Machine Learning Classification

## 📌 Project Overview

This project explores heart health data to identify patterns and
relationships between reported heart attack history and demographic,
lifestyle, and health-related factors.

It combines **Exploratory Data Analysis (EDA), data cleaning,
statistical analysis, data visualization, and machine learning
classification**. Five classification algorithms are compared using
validation data, and the selected model is evaluated on an unseen test
dataset.

> **Important:** This is an educational data analysis project based on
> reported health information. It does not establish causation, predict
> an individual's future medical risk, or provide medical advice.

## 🎯 Project Objectives

-   Perform exploratory data analysis on heart health data.
-   Identify and handle missing values, duplicate records, and
    inconsistent categorical values.
-   Create visualizations to communicate analytical findings.
-   Train and compare multiple machine learning classification
    algorithms.
-   Select a model using validation performance and evaluate it on
    unseen test data.

## 📊 Dataset Information

**Dataset file:** `heart_2022_with_nans.csv`

The dataset contains demographic information, lifestyle characteristics,
and health-related responses.

Variables explored include:

-   Age category
-   Sex
-   State
-   General health
-   Smoking status
-   Physical activity
-   BMI
-   Sleep duration
-   Diabetes
-   Other reported health conditions
-   Physical health days
-   Mental health days
-   Heart attack history

**Target variable:** `HadHeartAttack`

The target represents respondents' reported heart attack history. The
notebook prepares this variable for binary classification.

*Make sure you have permission to use and redistribute the dataset
before uploading it to GitHub. If the dataset has a separate license or
source attribution requirement, include that information here.*

## 🛠️ Tools and Libraries

  Tool / Library                    Purpose
  --------------------------------- -----------------------------------------------
  Python                            Programming language
  Pandas                            Data manipulation and analysis
  NumPy                             Numerical operations
  Matplotlib                        Data visualization
  Plotly                            Interactive visualizations
  Scikit-learn                      Preprocessing, model training, and evaluation
  Jupyter Notebook                  Development environment

## 🔍 Project Workflow

### 1. Data Loading and Initial Inspection

-   Load the dataset using Pandas.
-   Inspect records, dimensions, columns, and data types.
-   Generate descriptive statistics.
-   Examine missing values and duplicate records.

### 2. Data Cleaning and Preprocessing

-   Clean column names and categorical text values.
-   Convert empty strings into missing values where appropriate.
-   Review categorical responses and numerical data.
-   Prepare the target variable for classification.
-   Create analysis groups such as BMI categories and sleep-duration
    groups.

### 3. Exploratory Data Analysis (EDA)

Explore reported heart attack history across relevant variables,
including:

-   Age groups
-   Sex
-   Smoking status
-   Physical activity
-   BMI categories
-   State
-   Sleep duration
-   General health
-   Diabetes and other reported health conditions
-   Physical and mental health days

### 4. Data Visualization

Use static and interactive visualizations to explore distributions and
compare groups.

Visualization methods include:

-   Bar charts
-   Grouped bar charts
-   Distribution plots
-   Missing-value visualizations
-   Percentage comparisons
-   Interactive Plotly charts

### 5. Machine Learning Models

The notebook implements and compares five classification algorithms:

1.  Logistic Regression
2.  Decision Tree Classifier
3.  Random Forest Classifier
4.  K-Nearest Neighbors (KNN)
5.  Support Vector Machine (SVM)

### 6. Preprocessing Pipeline

The machine learning workflow uses Scikit-learn preprocessing
components:

**Numerical features** - Median imputation for missing values. -
Standard scaling.

**Categorical features** - Constant-value imputation for missing
values. - One-hot encoding.

A `ColumnTransformer` and `Pipeline` are used to combine preprocessing
and classification steps.

### 7. Model Training and Evaluation

The notebook uses stratified training, validation, and test splits:

-   Training set: 60%
-   Validation set: 20%
-   Test set: 20%

Models are trained on the training set and compared on the validation
set.

**Evaluation metrics include:**

  Metric              What it measures
  ------------------- ---------------------------------------------------------
  Accuracy            Overall proportion of correct predictions
  Balanced Accuracy   Average recall across classes
  Precision           Proportion of predicted positives that are correct
  Recall              Proportion of actual positives identified
  F1 Score            Harmonic mean of precision and recall
  ROC-AUC             Ranking/discrimination across classification thresholds
  Average Precision   Summary of the precision-recall curve

The model-selection approach uses **Average Precision**, with **F1
Score** as a secondary ranking criterion. The selected model is then
retrained using the combined training and validation data and evaluated
on the held-out test set.

## 📈 Model Comparison

The notebook compares the five algorithms using validation metrics,
including:

-   Accuracy and balanced accuracy
-   Precision, recall, and F1 Score
-   ROC-AUC and Average Precision
-   Training and prediction time

The best-performing model should be identified from the notebook's
actual validation results. The final test metrics should be reported
separately and should not be used to choose the model.

> Add your actual validation comparison table and final test results
> here after running the notebook. Do not insert estimated or example
> scores.

## 📁 Suggested Repository Structure

``` text
heart-health-analysis-and-ml-classification/
│
├── Heart_Health_Analysis.ipynb
├── README.md
│
├── graphs/
│   └── main_comparison_graphs
│
└── reports/
    └── Detailed_Information_Only
```


## 🚀 How to Run the Project

### 1. Clone the repository

``` bash
git clone https://github.com/SangitaSingha073/heart-health-analysis-and-ml-classification.git
```

### 2. Navigate to the project directory

``` bash
cd heart-health-analysis-and-ml-classification
```

### 3. Install the required libraries

``` bash
pip install pandas numpy matplotlib plotly scikit-learn
```

If your notebook uses additional libraries, add them to
`requirements.txt` and install them as well.

### 4. Add the dataset

Download or obtain the dataset from its authorized source and place it
in the location expected by the notebook. Update the dataset path in the
notebook if necessary.

### 5. Run the notebook

Open `Heart_Health_Analysis.ipynb` in Jupyter Notebook or Google Colab
and execute the cells in order.


**Technologies:** Python · Pandas · NumPy · Matplotlib · Plotly ·
Scikit-learn · Machine Learning
