# Exam-Score-Prediction

Predicted exam scores using Linear Regression, Data Cleaning and model training ,prediction and evaluating using Mean Absolute error and R2 Scores. 


## Dataset:

File: `ml_student_scores_v1.csv`

## Columns used:

- study_hours_per_week
- attendance_pct
- sleep_hours
- practice_tests_taken
- previous_score
- final_score (target)

## steps:

1. First Load the CSV file.
2. Handling missing values using sum.
3. Splitting data into 80% Training  and 20% Testing.
4. Trained Linear Regression model.
5. Calculating MAE and R2 Score.
6. Creating Predicted vs Actual plot.
7. Checking the largest prediction error.

## Results:

- Mean Absolute Error: 5.42
- R2 Score: 0.69

## Library:

NumPy, Pandas, Matplotlib and Scikit Learn.

## Conclusion:
This model should not be used to decide pass/fail, grades, or scholarships. It is only an estimate and can be wrong. It should only be used to find students who may need extra help.
