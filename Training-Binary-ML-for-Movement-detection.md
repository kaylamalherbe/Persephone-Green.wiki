# Intro
Before building a multi-classifying model, we tried to first build a model to detect between no movement and movement data. The aim of this was to familarise ourselves with using raw collected data and investigating the best approaching for preprocessing and loading data. The main goals this test training was to determine the best method to window the continuous data and if the model could be trained only from raw values or processing should occur.

# Method
Transform Data to windowing:
The following method was used to take the raw data into format data for training the model. We want to look at series data rather than individual points, so we set a window size and transform the data to be a series of values. 

```
#Applying example code to acceleromotor code
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report
import warnings
import matplotlib.pyplot as plt
warnings.filterwarnings('ignore')

# load in test data set
csv = "raw_data.csv"
sensor_data = pd.read_csv(csv)

# Create new df based on input data to apply windowing
window = 24
df = pd.DataFrame()
df['Category'] = sensor_data['Category'][(window-1):]
col = 1
while col <= window:
  df['Ax_' + str(col)] = sensor_data['Ax'][(col-1):-(window -  1)]
  df['Ay_' + str(col)] = sensor_data['Ay'][(col-1):-(window -  1)]
  df['Az_' + str(col)] = sensor_data['Az'][(col-1):-(window -  1)]
  df['Gx_' + str(col)] = sensor_data['Gx'][(col-1):-(window -  1)]
  df['Gy_' + str(col)] = sensor_data['Gy'][(col-1):-(window -  1)]
  df['Gz_' + str(col)] = sensor_data['Gz'][(col-1):-(window -  1)]
  col += 1

df.to_csv('test_train_data_wd' + str(window) + '.csv', index=False)
```

Initial Training:
Initially, while using M5Core data collected was non-moving data and moving data.
The t-sne visualisation of this data is as follows:
![image](https://github.com/user-attachments/assets/f99e402f-4c86-437d-995b-10eafe1035cb)
The issue with this initial training was we recorded two data sets, one moving and one none moving and then categorised the first data set as moving and the second all as non moving however within the moving data there were stationary points. So as we see in the t-sne graph there is a lot of overlapping between the characteristics of moving and non0moving data as they are not accurately categorised. To fix this in the next training model we will add a button to record exactly when the movement is occurring and all other data will be categorised differently. 

Anyways this data was still used for initial training
This is the combined data for accelerometer. First half is no movement and second half is movement data
![image](https://github.com/user-attachments/assets/26f2d876-63dc-4d06-8bb0-b4941002cd62)



New Data:
![image](https://github.com/user-attachments/assets/a3f50695-4ab0-41b3-8b26-b70571c78c6b)

Test output trialling different window sizes:
Trial Window Size:  10
Accuracy: 0.83

Classification Report:
               precision    recall  f1-score   support

           0       0.78      0.92      0.84        72
           1       0.90      0.73      0.81        71

    accuracy                           0.83       143
   macro avg       0.84      0.82      0.82       143
weighted avg       0.84      0.83      0.82       143

Predicted: No movement

(288, 2)
0
288 288

Trial Window Size:  20
Accuracy: 0.78

Classification Report:
               precision    recall  f1-score   support

           0       0.79      0.82      0.81        79
           1       0.75      0.72      0.74        60

    accuracy                           0.78       139
   macro avg       0.77      0.77      0.77       139
weighted avg       0.78      0.78      0.78       139

Predicted: Move

(282, 2)
0
282 282

Trial Window Size:  24
Accuracy: 0.78

Classification Report:
               precision    recall  f1-score   support

           0       0.77      0.80      0.79        69
           1       0.79      0.77      0.78        69

    accuracy                           0.78       138
   macro avg       0.78      0.78      0.78       138
weighted avg       0.78      0.78      0.78       138

Predicted: Move

(279, 2)
0
279 279

## Updated Category Classificaiton using BTN
Results:
Trial Window Size:  10
Accuracy: 0.90

Classification Report:
               precision    recall  f1-score   support

           0       0.86      0.99      0.92        67
           1       0.98      0.80      0.88        55

    accuracy                           0.90       122
   macro avg       0.92      0.89      0.90       122
weighted avg       0.91      0.90      0.90       122

Predicted: No movement

(247, 2)
0
247 247


Trial Window Size:  20
Accuracy: 0.91

Classification Report:
               precision    recall  f1-score   support

           0       0.92      0.93      0.92        70
           1       0.90      0.88      0.89        49

    accuracy                           0.91       119
   macro avg       0.91      0.90      0.90       119
weighted avg       0.91      0.91      0.91       119

Predicted: Move

(240, 2)
0
240 240


Trial Window Size:  24
Accuracy: 0.94

Classification Report:
               precision    recall  f1-score   support

           0       0.96      0.95      0.95        76
           1       0.91      0.93      0.92        42

    accuracy                           0.94       118
   macro avg       0.93      0.94      0.94       118
weighted avg       0.94      0.94      0.94       118

Predicted: No movement

(237, 2)
0
237 237


## Result Analysis:
Best result was with window 24
![image](https://github.com/user-attachments/assets/ddaa1fd8-776c-47b1-bf93-37852f5c658a)

![image](https://github.com/user-attachments/assets/b4edaf42-aff2-4f57-982f-1ff3431adf03)


This is because the movements were recorded with about 20-30 datapoints each. When we look at the final data sets we will set this window size to the  average time of the movements.


## Testing based on unseen data
![image](https://github.com/user-attachments/assets/c43a5f82-1f14-42f1-9e8b-f7b4895eb22d)


Trial Window Size:  24
Accuracy: 0.97

Classification Report:
               precision    recall  f1-score   support

           0       0.97      0.97      0.97        70
           1       0.96      0.96      0.96        484

    accuracy                           0.97       118
   macro avg       0.96      0.96      0.96       118
weighted avg       0.97      0.97      0.97       118

Accuracy for unseen data: 0.84

Classification Report  for unseen data:
               precision    recall  f1-score   support

           0       0.92      0.83      0.87       722
           1       0.75      0.87      0.81       419

    accuracy                           0.84      1141
   macro avg       0.83      0.85      0.84      1141
weighted avg       0.86      0.84      0.85      1141

![image](https://github.com/user-attachments/assets/794fce12-cc4b-4345-baaa-c42709de2ebf)


![image](https://github.com/user-attachments/assets/de540acf-34f1-4928-8bbc-50ec56ff1409)


We can see that accuracy goes down from 0.97 to 0.84 which isn't too bad but is still undesirable. The brainstormed solution is to try train it on a larger dataset and then test it on live data.

# Processing the data
Training off winding alone was accurate but the next step was to process the windowed data to reduce the number of features inputted into the algorithm. To reduce the other number of all features we first need to increase the number of features by added mathematical calculations of mean, max, SMA, IQR, correlation coefficients, std and entropy. It was found that correlation coefficients between the XYZ axis had no good correlation coefficents to other features so this was remove from the preprocessing.

## Preprocessing Feature code:
```
import pandas as pd
import numpy as np
# Function to calculate SMA (Signal Magnitude Area)
def calculate_sma(row):
    accel_cols = [col for col in row.index if 'A' in col]
    gyro_cols = [col for col in row.index if 'G' in col]

    accel_values = row[accel_cols]
    gyro_values = row[gyro_cols]

    sma_accel = np.mean(np.sqrt(accel_values**2)) if not accel_values.empty else 0
    sma_gyro = np.mean(np.sqrt(gyro_values**2)) if not gyro_values.empty else 0

    return sma_accel + sma_gyro

# Function to calculate IQR (Interquartile Range)
def calculate_iqr(series):
  return series.quantile(0.75) - series.quantile(0.25)

# Function to calculate Entropy
def calculate_entropy(series):
  # For accelerometer data, we can use value counts to estimate probability distribution
  value_counts = pd.cut(series, bins=10).value_counts(normalize=True)
  entropy = -np.sum(value_counts * np.log2(value_counts + 1e-9)) # Add small epsilon to avoid log(0)
  return entropy

# Function to calculate Correlation between x, y, and z
def calculate_correlation(row, axes):
  cols = [col for col in row.index if any(axis in col for axis in axes)]
  if len(cols) < 2:
      return 0
  values = row[cols]
  if values.nunique() < 2: # Need at least two unique values to compute correlation
      return 0
  return values.corr(values.shift(1)).iloc[0, 1] if values.corr(values.shift(1)).shape == (2, 2) else 0 # Using lagged correlation as a proxy

def increase_features(csv):
  data = pd.read_csv(csv)

  # Group columns by sensor and axis
  accel_x_cols = [col for col in data.columns if col.startswith('Ax_')]
  accel_y_cols = [col for col in data.columns if col.startswith('Ay_')]
  accel_z_cols = [col for col in data.columns if col.startswith('Az_')]

  # Calculate statistical features for each axis
  data['Ax_mean'] = data[accel_x_cols].mean(axis=1)
  data['Ax_std'] = data[accel_x_cols].std(axis=1)
  # data['Ax_mad'] = data[accel_x_cols].mad(axis=1)
  data['Ax_max'] = data[accel_x_cols].max(axis=1)
  data['Ax_min'] = data[accel_x_cols].min(axis=1)
  data['Ax_iqr'] = data[accel_x_cols].apply(calculate_iqr, axis=1)
  data['Ax_entropy'] = data[accel_x_cols].apply(calculate_entropy, axis=1)
  data['Ax_ar_coeff'] = data[accel_x_cols].apply(calculate_ar_coeff, axis=1)


  data['Ay_mean'] = data[accel_y_cols].mean(axis=1)
  data['Ay_std'] = data[accel_y_cols].std(axis=1)
  # data['Ay_mad'] = data[accel_y_cols].mad(axis=1)
  data['Ay_max'] = data[accel_y_cols].max(axis=1)
  data['Ay_min'] = data[accel_y_cols].min(axis=1)
  data['Ay_iqr'] = data[accel_y_cols].apply(calculate_iqr, axis=1)
  data['Ay_entropy'] = data[accel_y_cols].apply(calculate_entropy, axis=1)
  data['Ay_ar_coeff'] = data[accel_y_cols].apply(calculate_ar_coeff, axis=1)

  data['Az_mean'] = data[accel_z_cols].mean(axis=1)
  data['Az_std'] = data[accel_z_cols].std(axis=1)
  # data['Az_mad'] = data[accel_z_cols].mad(axis=1)
  data['Az_max'] = data[accel_z_cols].max(axis=1)
  data['Az_min'] = data[accel_z_cols].min(axis=1)
  data['Az_iqr'] = data[accel_z_cols].apply(calculate_iqr, axis=1)
  data['Az_entropy'] = data[accel_z_cols].apply(calculate_entropy, axis=1)
  data['Az_ar_coeff'] = data[accel_z_cols].apply(calculate_ar_coeff, axis=1)


  # Calculate SMA
  data['SMA'] = data.apply(calculate_sma, axis=1)

  # Calculate Correlation between Accelerometer axes (using mean values across window)
  # data['Accel_XY_corr'] = data[['Ax_mean', 'Ay_mean']].corr(method='pearson').iloc[0, 1] if data[['Ax_mean', 'Ay_mean']].nunique().min() > 1 else 0
  # data['Accel_XZ_corr'] = data[['Ax_mean', 'Az_mean']].corr(method='pearson').iloc[0, 1] if data[['Ax_mean', 'Az_mean']].nunique().min() > 1 else 0
  # data['Accel_YZ_corr'] = data[['Ay_mean', 'Az_mean']].corr(method='pearson').iloc[0, 1] if data[['Ay_mean', 'Az_mean']].nunique().min() > 1 else 0

  # do the same for Gyroscope data
  # Group columns by sensor and axis
  gyro_x_cols = [col for col in data.columns if col.startswith('Gx_')]
  gyro_y_cols = [col for col in data.columns if col.startswith('Gy_')]
  gyro_z_cols = [col for col in data.columns if col.startswith('Gz_')]

  # Calculate statistical features for each axis
  data['Gx_mean'] = data[gyro_x_cols].mean(axis=1)
  data['Gx_std'] = data[gyro_x_cols].std(axis=1)
  # data['Ax_mad'] = data[gyro_x_cols].mad(axis=1)
  data['Gx_max'] = data[gyro_x_cols].max(axis=1)
  data['Gx_min'] = data[gyro_x_cols].min(axis=1)
  data['Gx_iqr'] = data[gyro_x_cols].apply(calculate_iqr, axis=1)
  data['Gx_entropy'] = data[gyro_x_cols].apply(calculate_entropy, axis=1)
  # data['Gx_ar_coeff'] = data[gyro_x_cols].apply(calculate_ar_coeff, axis=1)


  data['Gy_mean'] = data[gyro_y_cols].mean(axis=1)
  data['Gy_std'] = data[gyro_y_cols].std(axis=1)
  # data['Ay_mad'] = data[gyro_y_cols].mad(axis=1)
  data['Gy_max'] = data[gyro_y_cols].max(axis=1)
  data['Gy_min'] = data[gyro_y_cols].min(axis=1)
  data['Gy_iqr'] = data[gyro_y_cols].apply(calculate_iqr, axis=1)
  data['Gy_entropy'] = data[gyro_y_cols].apply(calculate_entropy, axis=1)
  # data['Gy_ar_coeff'] = data[gyro_y_cols].apply(calculate_ar_coeff, axis=1)

  data['Gz_mean'] = data[gyro_z_cols].mean(axis=1)
  data['Gz_std'] = data[gyro_z_cols].std(axis=1)
  # data['Az_mad'] = data[gyro_z_cols].mad(axis=1)
  data['Gz_max'] = data[gyro_z_cols].max(axis=1)
  data['Gz_min'] = data[gyro_z_cols].min(axis=1)
  data['Gz_iqr'] = data[gyro_z_cols].apply(calculate_iqr, axis=1)
  data['Gz_entropy'] = data[gyro_z_cols].apply(calculate_entropy, axis=1)
  # data['Gz_ar_coeff'] = data[gyro_z_cols].apply(calculate_ar_coeff, axis=1)


  # Calculate Correlation between Gyroscope axes (using mean values across window)
  # data['Gyro_XY_corr'] = data[['Gx_mean', 'Gy_mean']].corr(method='pearson').iloc[0, 1] if data[['Gx_mean', 'Gy_mean']].nunique().min() > 1 else 0
  # data['Gyro_XZ_corr'] = data[['Gx_mean', 'Gz_mean']].corr(method='pearson').iloc[0, 1] if data[['Gx_mean', 'Gz_mean']].nunique().min() > 1 else 0
  # data['Gyro_YZ_corr'] = data[['Gy_mean', 'Gz_mean']].corr(method='pearson').iloc[0, 1] if data[['Gy_mean', 'Gz_mean']].nunique().min() > 1 else 0


  # Save the updated dataframe
  data.to_csv(csv.replace('.csv', '_enhanced.csv'), index=False)
  print(f"Features added to {csv.replace('.csv', '_enhanced.csv')}")
  return csv.replace('.csv', '_enhanced.csv')
```

