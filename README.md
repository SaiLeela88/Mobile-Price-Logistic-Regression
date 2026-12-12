# 📱 Mobile Price Prediction Using Logistic Regression

## 1. Project Overview

This project focuses on predicting mobile phone price ranges using Machine Learning. A Logistic Regression classification model is developed to classify mobile phones into four different price categories based on their hardware specifications and features.

The project uses Python and Scikit-learn to perform data exploration, preprocessing, feature scaling, model training, prediction, and performance evaluation.

The main objective is to understand how mobile phone specifications influence price categories and build a classification model that can predict the price range of a mobile phone.

## 2. Project Objective

- Analyze mobile phone specifications and their relationship with price categories.
- Perform Exploratory Data Analysis (EDA) to understand the dataset.
- Prepare and preprocess the data for Machine Learning.
- Implement Logistic Regression for multiclass classification.
- Evaluate the model using different classification metrics.
- Predict the price range of a new mobile phone using its specifications.
- Explore prediction probabilities and different classification thresholds.

## 3. Dataset Description

The project includes two CSV files:

- **train.csv:** Contains the training dataset used for data exploration and model development.
- **test.csv:** Additional test dataset included in the repository.

The training dataset contains **2,000 records and 21 columns**, including 20 input features and one target variable.

### Input Features

| Feature | Description |
|---|---|
| battery_power | Battery capacity of the mobile phone |
| blue | Bluetooth availability |
| clock_speed | Processor clock speed |
| dual_sim | Dual SIM availability |
| fc | Front camera megapixels |
| four_g | 4G connectivity availability |
| int_memory | Internal memory |
| m_dep | Mobile depth |
| mobile_wt | Mobile phone weight |
| n_cores | Number of processor cores |
| pc | Primary camera megapixels |
| px_height | Pixel resolution height |
| px_width | Pixel resolution width |
| ram | RAM capacity |
| sc_h | Screen height |
| sc_w | Screen width |
| talk_time | Battery talk time |
| three_g | 3G connectivity availability |
| touch_screen | Touchscreen availability |
| wifi | Wi-Fi availability |

### Target Variable

**price_range** is the target variable used to classify mobile phones into four categories:

| Value | Price Category |
|---|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

Each category contains 500 records in the original training dataset.

## 4. Technologies and Libraries Used

- **Python:** Programming language used for implementation.
- **Jupyter Notebook:** Development environment.
- **Pandas:** Data loading, manipulation, and analysis.
- **NumPy:** Numerical computations and probability handling.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization and confusion matrix.
- **Scikit-learn:** Data splitting, feature scaling, Logistic Regression, and model evaluation.

## 5. Project Workflow

### Step 1: Importing Libraries

Imported the required Python libraries for data analysis, visualization, preprocessing, model development, and evaluation.

### Step 2: Data Loading

Loaded the training dataset using Pandas.

- Read the CSV file.
- Displayed the first few records.
- Checked dataset dimensions.
- Inspected column names and data types.

### Step 3: Exploratory Data Analysis (EDA)

Performed initial data exploration to understand the dataset.

The following operations were performed:

- Checked the number of rows and columns.
- Inspected column names and data types.
- Generated descriptive statistical summaries.
- Examined the distribution of the target variable.
- Checked missing values.
- Identified duplicate records.

### Step 4: Data Cleaning

- Checked for missing values across all columns.
- Checked duplicate records.
- Removed duplicate records using `drop_duplicates()`.

The dataset contained no missing values or duplicate records in the notebook's initial checks.

### Step 5: Feature and Target Selection

Separated the independent variables and dependent variable.

- **X:** Contains the 20 mobile phone input features.
- **y:** Contains the target variable `price_range`.

The target variable represents the mobile phone price category.

### Step 6: Train-Test Split

Split the dataset into training and testing subsets using Scikit-learn's `train_test_split()`.

Parameters used:

- Test size: 20%
- Training size: 80%
- Random state: 42
- Stratification: Enabled

Dataset split:

| Dataset | Records |
|---|---:|
| Training data | 1,600 |
| Testing data | 400 |

Stratification was used to maintain the distribution of price categories in both subsets.

### Step 7: Feature Scaling

Applied `StandardScaler()` to standardize the input features.

- Fitted the scaler using the training data.
- Transformed the training data.
- Transformed the testing data using the same fitted scaler.

Feature scaling helps Logistic Regression work with features that have different numerical ranges.

### Step 8: Model Building – Logistic Regression

Implemented the Logistic Regression classification algorithm using Scikit-learn.

Model configuration:

- Algorithm: Logistic Regression
- Maximum iterations: 1000

The model was trained using the scaled training features and corresponding target labels.

### Step 9: Model Prediction

Used the trained model to predict the price categories of the test dataset.

Created a comparison DataFrame containing:

- Actual Values
- Predicted Values

This helped compare the actual price categories with the model predictions.

## 6. Model Evaluation

Evaluated the Logistic Regression model using the following classification metrics:

- Accuracy Score
- Confusion Matrix
- Precision Score
- Recall Score
- F1 Score
- Classification Report

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 96.50% |
| Weighted Precision | 96.50% |
| Weighted Recall | 96.50% |
| Weighted F1 Score | 96.50% |

### Confusion Matrix

The confusion matrix was generated to compare actual and predicted price categories.

| Actual / Predicted | Class 0 | Class 1 | Class 2 | Class 3 |
|---|---:|---:|---:|---:|
| Class 0 | 98 | 2 | 0 | 0 |
| Class 1 | 1 | 96 | 3 | 0 |
| Class 2 | 0 | 2 | 94 | 4 |
| Class 3 | 0 | 0 | 2 | 98 |

The confusion matrix shows how correctly and incorrectly the model classified mobile phones across the four price categories.

### Classification Report

| Class | Precision | Recall | F1 Score |
|---|---:|---:|---:|
| 0 – Low Cost | 0.99 | 0.98 | 0.98 |
| 1 – Medium Cost | 0.96 | 0.96 | 0.96 |
| 2 – High Cost | 0.95 | 0.94 | 0.94 |
| 3 – Very High Cost | 0.96 | 0.98 | 0.97 |

## 7. Confusion Matrix Visualization

Created a heatmap using Seaborn to visualize the confusion matrix.

The visualization helps identify:

- Correctly classified mobile phones.
- Incorrect predictions between price categories.
- Classification performance for individual classes.

## 8. Prediction Probability Analysis

Used the `predict_proba()` method to calculate the probability of a mobile phone belonging to each price category.

Created a probability DataFrame with four columns:

- Low Cost
- Medium Cost
- High Cost
- Very High Cost

This provides additional information about the model's confidence in its predictions.

## 9. Classification Threshold Experimentation

Experimented with different probability thresholds:

- 0.2
- 0.3
- 0.4

Analyzed the predicted class distribution and accuracy for each threshold.

The notebook reported 96.5% accuracy for all three threshold experiments.

## 10. Prediction on New Mobile Data

Created a new mobile phone record with sample specifications, including:

- Battery power: 1500
- RAM: 2500
- Internal memory: 32
- Processor cores: 4
- Screen resolution: 800 × 1200
- Battery talk time: 15

Applied the previously fitted StandardScaler and used the trained Logistic Regression model to predict its price category.

**Sample prediction result:**

- Predicted class: 2
- Predicted category: High Cost Mobile

The model also generated probability estimates for all four price categories.

## 11. Key Skills Demonstrated

- Python Programming
- Data Loading and Manipulation
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Data Preprocessing
- Feature Selection
- Train-Test Splitting
- Feature Scaling
- Logistic Regression
- Multiclass Classification
- Model Training and Prediction
- Confusion Matrix Analysis
- Classification Metrics
- Prediction Probability Analysis
- Data Visualization

## 12. Repository Structure

```text
Mobile-Price-Logistic-Regression/
│
├── Mobile Price Logistic Regression.ipynb
├── train.csv
├── test.csv
├── README.md
└── .gitignore
```

## 13. How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/SaiLeela88/Mobile-Price-Logistic-Regression.git
```

**Step 2:** Navigate to the project folder.

```bash
cd Mobile-Price-Logistic-Regression
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Mobile Price Logistic Regression.ipynb` and run the notebook cells sequentially.

Ensure that `train.csv` is available in the same working directory as the notebook.

## 14. Conclusion

In this project, I successfully developed a Logistic Regression model to predict mobile phone price ranges based on different hardware specifications.

I performed data loading, exploratory data analysis, data cleaning, feature selection, train-test splitting, and feature scaling before training the model.

The model achieved **96.5% accuracy**, with a weighted F1 score of approximately 96.5% on the test split.

I also evaluated the model using a confusion matrix, precision, recall, and classification report. Additionally, I explored prediction probabilities, experimented with different classification thresholds, and tested the model using a new mobile phone record.

Through this project, I gained practical experience in implementing Logistic Regression for multiclass classification and understanding the complete Machine Learning workflow.

---

**Project:** Mobile Price Prediction Using Logistic Regression  
**Algorithm:** Logistic Regression  
**Language:** Python  
**Repository:** [GitHub – Mobile Price Logistic Regression](https://github.com/SaiLeela88/Mobile-Price-Logistic-Regression)
