# HR Employee Attrition Prediction — End-to-End Machine Learning

An end-to-end machine learning project for analyzing and predicting employee attrition. The project integrates employee data from Snowflake, performs Exploratory Data Analysis (EDA), trains a Random Forest classification model, and provides an interactive Streamlit dashboard for attrition analysis and prediction.

## Overview

This project demonstrates an end-to-end machine learning workflow for understanding employee attrition and predicting employee turnover:

1. Connect to Snowflake and retrieve employee data.
2. Perform data inspection and Exploratory Data Analysis (EDA).
3. Analyze attrition patterns across departments, overtime, and salary.
4. Clean the dataset and handle missing values.
5. Encode categorical features using Label Encoding.
6. Balance the training dataset using SMOTE.
7. Train and optimize a Random Forest Classifier using GridSearchCV.
8. Evaluate the model using classification metrics.
9. Save the trained model and encoding artifacts.
10. Deploy an interactive Streamlit dashboard for visualization and prediction.

## Key features

- Snowflake database integration
- Employee data extraction using SQL
- Exploratory Data Analysis (EDA)
- Data cleaning and missing-value handling
- Categorical feature encoding using LabelEncoder
- Class imbalance handling using SMOTE
- Random Forest Classification
- Hyperparameter tuning using GridSearchCV
- Model evaluation using Accuracy, Precision, Recall, F1-score, and Confusion Matrix
- Feature importance analysis
- Model and encoder serialization using Pickle
- Interactive Streamlit HR analytics dashboard
- Attrition prediction with probability scores
- Department and tenure-based dashboard filters
- Interactive Plotly visualizations

## Repository structure

```text
HR-Attrition/
│
├── src/
│   ├── connect_snowflake.py    # Snowflake database connection
│   ├── eda.py                  # Exploratory Data Analysis
│   └── train_model.py          # Model training and evaluation
│
├── models/
│   └── attrition_model.pkl     # Trained model and encoders
│
├── outputs/
│   ├── attrition_by_department.png
│   ├── attrition_by_overtime.png
│   └── salary_vs_attrition.png
│
├── app.py                      # Streamlit dashboard
├── main.py                     # Complete pipeline execution
├── requirements.txt
├── .env.example                # Environment variable template
└── README.md
```

## Requirements

- Python 3.10 or 3.11 recommended
- pip and virtual-environment support
- Snowflake account and database access
- Employee attrition dataset available in Snowflake
- Required Python libraries listed in `requirements.txt`

## Installation

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd HR-Attrition
```

### 2. Create and activate a virtual environment

**Windows**

```powershell
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and configure your Snowflake credentials:

```env
SNOWFLAKE_USER=your_username
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_ACCOUNT=your_account
SNOWFLAKE_WAREHOUSE=your_warehouse
SNOWFLAKE_DATABASE=your_database
SNOWFLAKE_SCHEMA=your_schema
```

Make sure your Snowflake database contains the employee attrition table:

```sql
SELECT * FROM hr_attrition_final;
```

The project uses the `hr_attrition_final` table for data extraction, analysis, and model training.

Do not commit `.env`, database passwords, or other sensitive credentials to GitHub.

## Run the complete pipeline

From the project root, execute:

```bash
python main.py
```

The main pipeline executes three steps:

1. **Snowflake Connection:** Connects to Snowflake and retrieves employee data.
2. **Exploratory Data Analysis:** Analyzes attrition patterns and generates visualizations.
3. **Model Training:** Preprocesses data, balances classes, tunes the Random Forest model, evaluates performance, and saves the trained model.

The trained model and encoders are saved to:

```text
models/attrition_model.pkl
```

## Exploratory Data Analysis (EDA)

The EDA process analyzes employee attrition patterns using Python, Pandas, Matplotlib, and Seaborn.

Key analysis includes:

- Overall employee attrition rate
- Attrition by department
- Attrition based on overtime
- Monthly income comparison between employees who stayed and left

Generated visualizations are saved in the `outputs/` directory.

## Model development

### Data preprocessing

- Removed the employee ID column.
- Encoded categorical variables using LabelEncoder.
- Converted the target variable (`ATTRITION`) into binary values.
- Handled missing values using median imputation.
- Split the dataset into 80% training and 20% testing data.

### Handling class imbalance

Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance the training dataset and improve minority-class learning.

### Model training

Implemented Random Forest Classifier with GridSearchCV for hyperparameter optimization.

**Hyperparameters tuned:**

- `n_estimators`: 100, 200, 300
- `max_depth`: 5, 10, 15, None
- `min_samples_split`: 2, 5, 10

The model uses 3-fold cross-validation with F1-score as the optimization metric.

### Model evaluation

The trained model is evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-score
- Confusion Matrix
- Feature Importance

Evaluation results are displayed during model training.

## Run the Streamlit application

After training the model, launch the dashboard:

```bash
streamlit run app.py
```

The application provides two main sections:

**1. HR Attrition Analytics Dashboard**

- Total employee count
- Employees who left the organization
- Overall attrition rate
- Average monthly income
- Attrition by department
- Attrition by overtime
- Age distribution by attrition
- Monthly income vs. attrition
- Job satisfaction vs. attrition
- Top factors influencing employee attrition
- Interactive department and tenure filters

**2. Predict Employee Attrition**

Allows users to enter employee details and predict attrition risk using the trained Random Forest model.

Prediction inputs include:

- Age
- Department
- Job Role
- Gender
- Marital Status
- Performance Rating
- Overtime
- Distance From Home
- Monthly Income
- Years at Company
- Job Satisfaction

The application displays the predicted attrition class along with its probability score.

## Model artifacts

The project generates and maintains the following artifacts:

```text
models/
└── attrition_model.pkl

outputs/
├── attrition_by_department.png
├── attrition_by_overtime.png
└── salary_vs_attrition.png
```

The Pickle file contains:

- Trained Random Forest model
- Label encoders for categorical features
- Model feature column names

These artifacts are required by the Streamlit application for employee attrition prediction.

## Deployment notes

For Streamlit deployment:

1. Push the project repository to GitHub.
2. Ensure all dependencies are listed in `requirements.txt`.
3. Include the trained model artifact or provide a secure way to access it.
4. Configure Snowflake credentials using Streamlit Secrets.
5. Set the application entry point to `app.py`.
6. Verify the Snowflake connection and database table availability.
7. Test dashboard visualizations and employee attrition predictions.

Never upload database credentials or sensitive employee information to a public repository.

## Limitations

- Model performance depends on the quality and distribution of employee data.
- Predictions are based on historical employee attrition patterns.
- SMOTE is applied only to the training dataset.
- The application requires an active Snowflake connection to load dashboard data.
- Model performance may change when new employee data or feature distributions are introduced.
- Production deployment requires model monitoring, secure data access, and periodic retraining.

## License

No license has been specified in this repository. Add a license file before distributing the project under explicit open-source terms.