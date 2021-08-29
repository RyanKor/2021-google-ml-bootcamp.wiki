# 1. Neural Networks and Deep Learning

## 1-1) Week 1 : Introduction to Deep Learning

### 1-1-1)딥러닝 소개

## 1-2) Week 2 : Neural Networks Basics

### 1-2-1) Numpy 라이브러리 소개

### 1-2-2)이진 분류 모델 소개

### 1-2-3) 로지스틱 회귀 함수 소개 (사이킷런 없이 구현 진행, 비용 함수 등 구현)

- 회귀에 대한 명확한 개념 정의를 하고 이후 강의 내용을 정리할 필요가 있다. `회귀`라는 것은 **어떤 연속형 데이터 Y와 이 Y의 원인이 되는 X간의 관계를 추정하기 위해 `Y = f(X)` 같은 관계식이 성립하는 것을 의미**한다.

- 그런데 우리가 현실에서 다루는 데이터는 측정상의 문제나 기타 여러 원인으로 인해 데이터에 노이즈(noise)가 발생하거나 데이터가 유실되는 경우가 발생한다. 예를 들면 온도를 측정하는데 있어서 측정하는 과정에서 모든 변수를 통제할 수 있는 것이 아니고 오차가 있을 것이다. 그래서 이러한 오차 등을 감안해 수식에 반영하게 되고, 이 때 관계식을 `Y = f(X) + b` 형태로 표현하게 되고, 로지스틱 함수에서 볼 수 있듯 `Y = W.T * X + b` 를 정의할 수 있게 된다.

- 그런데 무엇으로 회귀하는가? (회귀라는 단어가 한 바퀴를 돌아 제자리로 돌아간다는 의미를 갖고 있다) 이는 데이터의 실제 측정 값과 예측 값 사이의 차이, 즉 회귀식에서 오차항에 대한 관측치가 평균으로 회귀한다는 의미이며, 이 차이를 최소화하는 직선형 회귀선을 최적화하는 방식을 찾는 것이다.

- 따라서 `로지스틱 회귀란` 회귀를 사용하여 데이터가 어떤 범주에 속할 확률을 0에서 1 사이의 값으로 예측하고 그 확률에 따라 가능성이 더 높은 범주에 속하는 것으로 분류해주는 지도 학습 알고리즘이다.

### 1-2-4) 실습

## 1-3) Week 3 : Shallow Neural Networks

### 1-3-1) 인공신경망 소개

### 1-3-2) 활성함수 소개

### 1-3-3) 경사하강법

### 1-3-4) 인공신경망 구현에서 순전파(Forward Propagation), 역전파(Backward Propagation) 소개

## 1-4) Week 4 : Deep Neural Networks

### 1-4-1) L Layer 신경망 소개

### 1-4-2) 다계층 신경망에서 순전파 & 역전파

### 1-4-3) Parameters vs Hyperparameters

# 2. Improving Deep Neural Network : Hyperparameter Tuning, Regularization and Optimization

## 2-1) Week 1 : Practical Aspects of Deep Learning

### 2-1-1) 편향 분산 트레이드 오프(Bias & Variance Trade-Off)

### 2-1-2) 정규화(Regularization)

### 2-1-3) 최적화 문제 (Optimization Problem)
    
## 2-2) Week 2 : Optimization Algorithms

### 2-2-1) Batch vs Mini-Batch

### 2-2-2) Mini-Batch Gradient Descent

### 2-2-3) Exponentially Weighted Averages

### 2-2-4) Bias Correction in Exponentially Weighted

### 2-2-5) Gradient Descent with Momentum

### 2-2-6) Adam Optimization

### 2-2-7) Learning Rate Decay

### 2-2-8) Local Optima

## 2-3) Week 3 : Hyperparameter Tuning, Batch Normalization and Programming Frameworks

### 2-3-1) Hyperparameter Tuning

### 2-3-2) Batch Normalization

### 2-3-3) Multi-class Classification

# 3. Structuring Machine Learning Projects

## 3-1) Week 1 : ML Strategy (1)

### 3-1-1) Intro to ML Strategy

### 3-1-2) Set up Your Goal

### 3-1-3) Comparing to Human-Level Performance

- [국문 번역글](https://junstar92.tistory.com/85)

## 3-2) Week 2 : ML Strategy (2)

### 3-2-1) Error Analysis

- [국문 번역글](https://junstar92.tistory.com/86?category=888505)

### 3-2-2) Mismatching Training & Dev/Test Set

### 3-2-3) Learning from Multi-Tasks

### 3-2-4) End-to-End Deep Learning

- [국문 번역글](https://junstar92.tistory.com/87?category=888505)

# 4. Convolutional Neural Network

## 4-1) Week 1 : Foundations of Convolutional Neural Networks

### 4-1-1) Computer Vision

### 4-1-2) Edge Detection

### 4-1-3) Padding

### 4-1-4) Strided Convolution

### 4-1-5) Pooling Layers

## 4-2) Week 2 : Deep Convolutional Models : Case Studies

### 4-2-1) ResNet

### 4-2-2) Inception Network

### 4-2-3) MobileNet

### 4-2-4) EfficentNet

## 4-3) Week 3 : Object Detection

### 4-3-1) Object Localization

### 4-3-2) Convolutional Implementation of Sliding Windows

### 4-3-3) Bounding Box Predictions

### 4-3-4) Intersection Over Union(IOU)

### 4-3-5) Non-Max Suppression

### 4-3-6) Anchor Boxes

### 4-3-7) YOLO Algorithms

### 4-3-8) Semantic Segmentation with U-Net

### 4-3-9) Transpose Convolutions

### 4-3-10) U-Net Architecture

## 4-4) Week 4 : Special Application : Face Recognition & Neural Style Transfer

### 4-4-1) One Shot Learning

### 4-4-2) Siamese Network

### 4-4-3) Triplet Loss

### 4-4-4) Face Vertification and Binary Classification

### 4-4-5) What is Neural Style Transfer?

### 4-4-6) What are deep ConvNets learning?

### 4-4-7) Cost Function

### 4-4-8) Content Cost Function

### 4-4-9) Style Cost Function

### 4-4-10) 1D and 3D Generalization

# 5. Sequence Model

## 5-1) Week 1 : Recurrent Neural Network

### 5-1-1) Why Sequence Models?

### 5-1-2) Recurrent Neural Network Model

### 5-1-3) Backpropagation Through Time

### 5-1-4) Vanishing Gradients with RNNs

### 5-1-5) Gated Recurrent Unit (GRU)

### 5-1-6) Long Short Term Memory (LSTM)

### 5-1-7) Bidirectional RNN

## 5-2) Week 2 : Natural Language Process & Work Embedding

### 5-2-1) Introduction to Word Embedding

### 5-2-2) Learning Word Embedding : Word2vec & GloVe

## 5-3) Week 3 : Sequence Model & Attention Mechanism

### 5-3-1) Various Sequence to Sequence Architecture

### 5-3-2) Speech Recognition - Audio Data

## 5-4) Week 4 : Transformer Network

### 5-4-1) Transformers

