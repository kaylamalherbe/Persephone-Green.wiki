# Description

# Code

```
import pandas as pd
# 1 read bunched csvs and add to df
trial_names = ["data_half_t_slow.csv", "data_half_t_rand.csv", "data_half_t_fast.csv", "data_score_fast.csv", "data_score_slow.csv", "data_score_rand.csv", "data_scrum_adv_slow.csv", "data_scrum_adv_fast.csv", "data_scrum_adv_rand.csv"]
dfs = []
for csv in trial_names:
  df = pd.read_csv(csv)
  dfs.append(df)
training_data = pd.concat(dfs, ignore_index=True)
print(training_data.columns)

mapping = {0: "no action", 1: "score", 2: "half"}

# 2 window data
window = 24
windowed_csv = window_data_set(training_data, window)
print("data windowed to size: ", window)

# 3 add new features
formated_data = increase_features(windowed_csv)
print("Formatted data with increased features saved in: ", formated_data)

# 5 train model
classifier = train_classifier(formated_data)
print("Created classifier: ", classifier)

# 6 evaluate model
```
![image](https://github.com/user-attachments/assets/19eaaea7-62a8-454a-9332-901c768aeb0d)

Trial Window Size:  24
Accuracy: 0.97

Classification Report:
               precision    recall  f1-score   support

           0       0.97      0.97      0.97       555
           1       0.97      0.97      0.97       205
           2       0.95      0.96      0.96       152
           3       0.96      0.96      0.96       166

    accuracy                           0.97      1078
   macro avg       0.96      0.97      0.96      1078
weighted avg       0.97      0.97      0.97      1078

Feature Scores
Ay_8      0.044780
Ay_7      0.038133
Ay_9      0.029810
Ay_11     0.026368
Ax_9      0.026067
            ...   
Gy_15     0.000517
Gy_17     0.000511
Gx_17     0.000500
Gz_max    0.000499
Gy_18     0.000468

![image](https://github.com/user-attachments/assets/4e2c2571-055b-414e-9096-3d6ecba77a3a)


Attempting last model with removed raw data and only training on processed data:
```
# 7 try model with removed features
csv = 'wd_24_enhanced.csv'
data = pd.read_csv(csv)
data = data.drop(columns=data.loc[:, 'Ax_1':'Gz_24'].columns)
data.to_csv("data_reduced.csv", index=False)
classifier = train_classifier("data_reduced.csv")
print("Created classifier: ", classifier)
```
![image](https://github.com/user-attachments/assets/5a281662-57cd-4da9-9cb9-ab2bfed9faf1)

Trial Window Size:  24
Accuracy: 0.94

Classification Report:
               precision    recall  f1-score   support

           0       0.93      0.96      0.94       535
           1       0.95      0.94      0.95       193
           2       0.96      0.92      0.94       171
           3       0.95      0.93      0.94       179

    accuracy                           0.94      1078
   macro avg       0.95      0.94      0.94      1078
weighted avg       0.94      0.94      0.94      1078

Feature Scores
Gz_mean        0.109317
Ax_mean        0.098832
Ay_mean        0.080652
Ay_min         0.051511
Ay_std         0.042903
Gx_mean        0.041040
Ax_iqr         0.038559
Gz_min         0.032630
Gy_std         0.031816
Ay_iqr         0.030576
Ax_min         0.028218
SMA            0.028120
Gx_min         0.027245
Gy_mean        0.025367
Gz_std         0.022557
Gz_max         0.021653
Ax_std         0.021256
Az_mean        0.017696
Az_std         0.017297
Ax_max         0.017231
Ax_ar_coeff    0.016782
Gx_iqr         0.016431
Gz_iqr         0.016237
Az_max         0.014637
Gy_iqr         0.014272
Gx_std         0.013431
Ay_ar_coeff    0.012667
Ay_entropy     0.012076
Gy_min         0.012022
Az_min         0.010903
Az_ar_coeff    0.010077
Gx_max         0.009647
Gy_max         0.008886
Az_iqr         0.008385
Gz_entropy     0.008228
Ax_entropy     0.007196
Az_entropy     0.007019
Gy_entropy     0.006776
Gx_entropy     0.006755
Ay_max         0.003098

![image](https://github.com/user-attachments/assets/ec7381dc-abbe-438a-afcc-29fc0b1f1ace)


# Final Training Classifier
```

def train_classifier(csv_formatted):
  sensor_data = pd.read_csv(csv_formatted)

  # # Drop rows with missing 'Category' values
  # sensor_data = sensor_data.dropna(subset=['Category'])
  sensor_data = shuffle(sensor_data)

  X, y = sensor_data.iloc[:, :], sensor_data['Category'].iloc[:]
  # Calculate the correlation matrix
  correlation_matrix = X.corr()

  # Create the heatmap
  plt.figure(figsize=(12, 10))
  sns.heatmap(correlation_matrix, cmap='coolwarm', fmt=".2f")
  plt.title('Correlation Matrix')
  plt.show()

  X = X.drop(columns=['Category'])
  # print(y['Category'].tolist())
  X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.1, random_state=42)
  # Split data into training and testing sets
  # Filter rows with NaN values
  rows_with_na = X[X.isna().any(axis=1)]
  cols_with_na = rows_with_na.columns[X.isnull().any()]

  # Print rows with NaN
  print(rows_with_na)
  print(cols_with_na)

  X_train.shape, y_train.shape

  # Initialize RandomForestClassifier
  rf_classifier = RandomForestClassifier(n_estimators=100, random_state=42)

  # Fit the classifier to the training data
  rf_classifier.fit(X_train, y_train)

  # Make predictions
  y_pred = rf_classifier.predict(X_test)

  # Calculate accuracy and classification report
  accuracy = accuracy_score(y_test, y_pred)
  classification_rep = classification_report(y_test, y_pred)

  # Print the results
  print("Trial Window Size: ", window)
  print(f"Accuracy: {accuracy:.2f}")
  print("\nClassification Report:\n", classification_rep)

  # view the feature scores

  feature_scores = pd.Series(rf_classifier.feature_importances_, index=X_train.columns).sort_values(ascending=False)
  print("Feature Scores")
  print(feature_scores)
```

Created classifier:  ./RF_wd_24.joblib