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

