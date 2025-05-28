
Columns: [Ax_mean, Ax_std, Ax_max, Ax_min, Ax_iqr, Ax_entropy, Ax_ar_coeff, Ay_mean, Ay_std, Ay_max, Ay_min, Ay_iqr, Ay_entropy, Ay_ar_coeff, Az_mean, Az_std, Az_max, Az_min, Az_iqr, Az_entropy, Az_ar_coeff, SMA, Gx_mean, Gx_std, Gx_max, Gx_min, Gx_iqr, Gx_entropy, Gy_mean, Gy_std, Gy_max, Gy_min, Gy_iqr, Gy_entropy, Gz_mean, Gz_std, Gz_max, Gz_min, Gz_iqr, Gz_entropy]

![image](https://github.com/user-attachments/assets/c7b4510f-8f99-4f9a-9057-a13cc062f3e5)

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

![image](https://github.com/user-attachments/assets/72645901-b1e2-4439-8da7-f99415d35310)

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
dtype: float64

Created classifier:  ./RF_wd_24.joblib