## 폴트와 이상감지

- 폴트(Fault)는 시스템 오류이며, 트립(Trip)은 폴트 방지를 위해 이상 탐지로 보호된 상태
- [이상 감지(Anomaly detection)](https://aws.amazon.com/what-is/anomaly-detection/)는 시계열 데이터가 정상적이지 않은 범위의 값을 가지는 경우를 샘플링하여 분류된 상태
- [이상치를 탐지](https://docs.aws.amazon.com/ko_kr/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection.html)하는 방법에는 [통계학적 방법](https://meetup.nhncloud.com/posts/366)에서 머신러닝(기계학습), 딥러닝 기반으로 발전하였음
- 스마트 팩토리, IoT 디바이스에서 발생하는 시계열 데이터는 정상적인 데이터와 비정상적인 데이터를 분류하기 위한 샘플링이 어려운 특징이 있음

## 통계학적 이상탐지
  - [3-sigma Rule](https://codefinity.com/courses/v2/165dbadd-b48e-4a7f-8b0d-1b8477c22a1d/047e166d-bc62-4bd1-8114-f0771ef62d83/a087d692-2177-4251-ac77-9466243454e4) : [통계학적 근거(경험적 규칙)](https://ko.wikipedia.org/wiki/68-95-99.7_%EA%B7%9C%EC%B9%99)에 의해 데이터 <u>분포의 99.7%는 3 표준 편차 사이(μ±3σ)에 있음을 추정</u>
  - [Z-score](https://loyalty.dev/posts/anomaly-detection-with-z-score) : 3시그마 규칙에 의해 Z스코어가 3보다 크면 이상치로 판단
  - [ARIMA(AutoRegressive Integrated Moving Average)](https://medium.com/aimonks/anomaly-detection-for-time-series-analysis-eeecd6282f53) : 시계열 예측 오차를 활용한 통계적 이상 탐지 방법

## 머신러닝 기반 이상탐지

**Decision Tree based Anomaly Detection**
  - [Isolation Forest](https://medium.com/@corymaklin/isolation-forest-799fceacdda4)

**Kernel based Anomaly Detection**
  - [One-Class SVM(Support Vector Machine)](https://scikit-learn.org/stable/modules/generated/sklearn.svm.OneClassSVM.html)
  - Deep SVDD(Support Vector Data Description)

**Clustering based Anomaly Detection**
  - K-means
  - DBSCAN

**Distance based Anomaly Detection**
  - KNN(K-Nearest-Neighbors)
  - [LOF(Local Outlier Factor)](https://medium.com/@ilyurek/anomaly-detection-with-local-outlier-factor-lof-b1b82227c15e) : k 거리와의 밀도(density)를 계산하여 이상치를 판별
  - Mahalanobis Distance
  

**Reconstruction error based Anomaly Detection**

복원(재구성) 시 발생하는 오차가 큰 경우 이상치 데이터로 판별

- GAN(Generative Adversarial Network)
- LSTM AE(AutoEncoder)
- PCA(Principal Component Analysis)

#### Refs
- https://redis.io/learn/howtos/frauddetection
- https://hakibenita.com/sql-anomaly-detection
- https://github.com/openvinotoolkit/anomalib
- https://github.com/yzhao062/anomaly-detection-resources
- https://meetup.nhncloud.com/posts/362