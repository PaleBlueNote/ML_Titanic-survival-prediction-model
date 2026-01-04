# 🚢 Titanic Survival Prediction (타이타닉 생존자 예측 프로젝트)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Model-orange?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat-square&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 📖 Project Overview
타이타닉 승객 데이터를 활용하여 생존 여부를 예측하는 머신러닝 분류(Classification) 프로젝트입니다.
데이터 전처리(EDA), 특성 공학(Feature Engineering), 모델링, 하이퍼파라미터 튜닝의 전체 파이프라인을 구축하였으며, **Random Forest 모델을 통해 최종 정확도 84.62%를 달성**했습니다.

> **💡 Key Objective:** 데이터의 결측치와 파생 변수를 논리적으로 처리하여 모델의 일반화 성능을 극대화하는 것.

<br/>

## 📂 Repository Structure
본 프로젝트는 데이터 분석 프로세스와 산출물을 명확히 구분하기 위해 아래와 같이 구성되었습니다.

```bash
titanic-survival-prediction/
│
├── 📂 data/                  # 원본 데이터셋 (Titanic-Dataset.csv)
├── 📂 docs/                  # 프로젝트 상세 보고서 (PDF)
├── 📂 images/                # 시각화 결과 및 모델 성능 차트
├── 📂 notebooks/             # 데이터 분석 및 모델링 코드 (.ipynb)
├── 📂 results/               # 최종 예측 결과 파일 (.csv)
│
├── .gitignore             # Git 추적 제외 설정
├── README.md              # 프로젝트 메인 문서
└── requirements.txt       # 의존성 라이브러리 목록
```

## 📑 Project Report & Results
더 상세한 분석 과정(시각화, 전처리 논리 등)은 아래 PDF 보고서와 결과 파일에서 확인하실 수 있습니다.

* 📄 **Detailed Report:** [👉 프로젝트 결과 보고서 (PDF) 다운로드](./docs/Titanic_Project_Report.pdf)
* 💾 **Prediction Output:** [👉 최종 예측 결과 (CSV) 확인](./results/submission_rf_acc84.csv)

<br/>

## 🛠️ Methodology

### 1. Data Preprocessing (전처리)
EDA를 통해 데이터의 분포를 확인하고 다음과 같은 전략으로 전처리를 수행했습니다.

* **결측치 처리 (Missing Values)**
    * `Cabin`: 결측 비율이 과반수(약 77%) 이상이므로 과적합 방지를 위해 **제거(Drop)**했습니다.
    * `Age`: 단순 평균 대치 대신, 데이터 분포를 고려하여 처리하거나 범주화(Binning)를 수행했습니다.
    * `Embarked`: 최빈값(Mode)으로 결측치를 대체했습니다.
* **Feature Engineering**
    * **Categorical Encoding:** `Sex`, `Embarked` 변수에 대해 One-Hot Encoding을 적용했습니다.
    * **Grouping:** 연령(`Age`) 등 연속형 변수를 구간화하여 모델이 패턴을 더 잘 학습하도록 유도했습니다.

### 2. Model Optimization (모델링 및 튜닝)
`GridSearchCV`를 활용하여 5-Fold 교차 검증(Cross Validation)을 수행하고 최적의 하이퍼파라미터를 탐색했습니다.

| Model | Best Hyperparameters | CV Score | Test Accuracy |
|:---:|:---|:---:|:---:|
| **Decision Tree** | `max_depth`: 10, `criterion`: entropy | 0.7712 | **81.54%** |
| **Random Forest** | `n_estimators`: 200, `max_depth`: 10 | 0.8019 | **84.62%** 🏆 |
| **SVM** | `kernel`: rbf, `C`: 10, `gamma`: 0.1 | 0.7731 | **83.85%** |

<br/>

## 📈 Key Findings
1.  **모델 성능 비교:** 단일 결정 트리(Decision Tree)보다 앙상블 모델인 **Random Forest**가 약 3%p 더 높은 정확도를 보였습니다.
2.  **하이퍼파라미터의 중요성:** `max_depth`와 `min_samples_leaf` 제약을 통해 과적합(Overfitting)을 방지했을 때, 테스트 셋에서의 일반화 성능이 유의미하게 향상되었습니다.
3.  **SVM 커널:** 비선형 데이터 분포를 고려하여 `RBF` 커널을 사용했을 때 선형 커널보다 우수한 성능을 보였습니다.

<br/>

## 🚀 Getting Started

### Prerequisites
이 프로젝트를 실행하기 위해서는 아래 라이브러리들이 필요합니다.
```bash
pip install -r requirements.txt
```

### Run Analysis
주피터 노트북을 실행하여 전체 분석 과정을 확인할 수 있습니다.

```Bash
jupyter notebook notebooks/titanic_analysis_modeling.ipynb

```

### 👤 Author
Github: @PaleBlueNote

Email: yoonseokchan0731@gmail.com