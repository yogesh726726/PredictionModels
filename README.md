# Prediction Models: Graduate Admissions Chances and Credit Risk Assessment

- Applied Linear Regression to predict graduate admission chances based on GPA, test scores, and institutional rating; used
metrics like root mean square (RMSE) and mean square error (MSE) for evaluation.

- Built a Logistic Regression model to predict loan default chances using borrower characteristics such as income, credit
score, and past defaults. Evaluated performance using sklearn metrics confusion matrix, accuracy, and ROC curve for
classification.

- Implemented an 80/20 train-test split to evaluate model performance on dataset while avoiding overfitting.

- Performed exploratory data analysis (EDA) using pandas, seaborn to find trends and normalized input features using sklearn
features

- The graduate admissions project usses dataset "jamboree.csv" available on kaggle. The file "credit_risk_dataset.csv" is used for the logistic regression model also availablel on kaggle

- The purpose of the project is to gain exposure into the world of Machine Learning. Linear Regression and Logistic Regression are part of two important classes of Machine Learning Algorithms, namely regression and classification.

- Regression involves predicting the target variable which can take a range of values (in this case is the chance of admission into a graduate university which is between 0 to 1) basaed on multiple feature variables.

- The classification problem in credit risk assessment is of whether the borrower will default or not default on loan based on characteristics mentioned in the dataset. 

## Detailed Data Description of Credit Risk Dataset

| Feature Name                   | Description                          |
|-------------------------------|--------------------------------------|
| `person_age`                  | Age                                  |
| `person_income`               | Annual Income                        |
| `person_home_ownership`       | Home ownership                       |
| `person_emp_length`           | Employment length (in years)         |
| `loan_intent`                 | Loan intent                          |
| `loan_grade`                  | Loan grade                           |
| `loan_amnt`                   | Loan amount                          |
| `loan_int_rate`               | Interest rate                        |
| `loan_status`                 | Loan status (0 is non-default, 1 is default) |
| `loan_percent_income`         | Percent income                       |
| `cb_person_default_on_file`   | Historical default                   |
| `cb_preson_cred_hist_length`  | Credit history length                |
