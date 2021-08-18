# 1. Neural Networks and Deep Learning

## 1-1) Week 1 : Introduction to Deep Learning

### 딥러닝 소개

## 1-2) Week 2 : Neural Networks Basics

### Numpy 라이브러리 소개

### 이진 분류 모델 소개

### 로지스틱 회귀 함수 소개 (사이킷런 없이 구현 진행, 비용 함수 등 구현)

- 회귀에 대한 명확한 개념 정의를 하고 이후 강의 내용을 정리할 필요가 있다. `회귀`라는 것은 **어떤 연속형 데이터 Y와 이 Y의 원인이 되는 X간의 관계를 추정하기 위해 `Y = f(X)` 같은 관계식이 성립하는 것을 의미**한다.

- 그런데 우리가 현실에서 다루는 데이터는 측정상의 문제나 기타 여러 원인으로 인해 데이터에 노이즈(noise)가 발생하거나 데이터가 유실되는 경우가 발생한다. 예를 들면 온도를 측정하는데 있어서 측정하는 과정에서 모든 변수를 통제할 수 있는 것이 아니고 오차가 있을 것이다. 그래서 이러한 오차 등을 감안해 수식에 반영하게 되고, 이 때 관계식을 `Y = f(X) + b` 형태로 표현하게 되고, 로지스틱 함수에서 볼 수 있듯 `Y = W.T * X + b` 를 정의할 수 있게 된다.

- 그런데 무엇으로 회귀하는가? (회귀라는 단어가 한 바퀴를 돌아 제자리로 돌아간다는 의미를 갖고 있다) 이는 데이터의 실제 측정 값과 예측 값 사이의 차이, 즉 회귀식에서 오차항에 대한 관측치가 평균으로 회귀한다는 의미이며, 이 차이를 최소화하는 직선형 회귀선을 최적화하는 방식을 찾는 것이다.

- 따라서 `로지스틱 회귀란` 회귀를 사용하여 데이터가 어떤 범주에 속할 확률을 0에서 1 사이의 값으로 예측하고 그 확률에 따라 가능성이 더 높은 범주에 속하는 것으로 분류해주는 지도 학습 알고리즘이다.

### 실습

## 1-3) Week 3 : Shallow Neural Networks

### 인공신경망 소개

### 활성함수 소개

### 경사하강법

### 인공신경망 구현에서 순전파(Forward Propagation), 역전파(Backward Propagation) 소개

### 실습

## 1-4) Week 4 : Deep Neural Networks

### L Layer 신경망 소개

### 다계층 신경망에서 순전파 & 역전파

### Parameters vs Hyperparameters

# 2. Improving Deep Neural Network : Hyperparameter Tuning, Regularization and Optimization

## 2-1) Week 1 : Practical Aspects of Deep Learning

### 편향 분산 트레이드 오프(Bias & Variance Trade-Off)

### 정규화(Regularization)

### 최적화 문제 (Optimization Problem)
    
## 2-2) Week 2 : Optimization Algorithms

### Batch vs Mini-Batch

### Mini-Batch Gradient Descent

### Exponentially Weighted Averages

### Bias Correction in Exponentially Weighted

### Gradient Descent with Momentum

### Adam Optimization

### Learning Rate Decay

### Local Optima

## 2-3) Week 3 : Hyperparameter Tuning, Batch Normalization and Programming Frameworks

### Hyperparameter Tuning

### Batch Normalization

### Multi-class Classification

# 3. Structuring Machine Learning Projects

## 3-1) Week 1 : ML Strategy (1)

## 3-2) Week 2 : ML Strategy (2)