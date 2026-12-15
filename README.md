# Clothing-Recommendation-Prediction

## 1. 소개

고객 리뷰 데이터를 활용한 여성 의류 상품 추천 여부 예측

- 과목: 기계학습실습
- 학과: 인공지능데이터사이언스학과
- 학번: 25011360
- 이름: 윤선진

## 2. 프로젝트 목적

- 고객 리뷰 데이터를 활용한 상품 추천 여부 예측
- CatBoost와 Random Forest의 성능 비교
- Rating 변수 포함 여부에 따른 모델 성능 분석
- 하이퍼파라미터 조정을 통한 모델 성능 개선

## 3. 데이터셋

- 출처: Kaggle
- 데이터셋명: Women's E-Commerce Clothing Reviews
- 데이터 개수: 23,486개
- 변수 개수: 10개
- 타깃 변수: Recommended IND
  - 0: 비추천
  - 1: 추천

## 4. 실행 환경

- Google Colab
- Python
- pandas
- numpy
- matplotlib
- scikit-learn
- catboost

## 5. 실행 방법

GitHub 저장소에서 ipynb 파일과 CSV 데이터 파일을 다운로드한 후 아래 순서대로 실행합니다.

1. 초록색 Code 버튼을 클릭한 후 Download ZIP을 선택합니다.

2. 다운로드한 ZIP 파일의 압축을 해제합니다.

3. Google Colab(https://colab.research.google.com/)에 접속합니다.

4. 파일 → 노트북 업로드를 선택하고 기계학습실습_25011360_윤선진 (2).ipynb 파일을 업로드합니다.

5. 우측 상단의 연결 버튼을 클릭합니다.

6. 왼쪽의 파일(폴더 모양) 아이콘을 클릭합니다.

7. 파일 업로드 버튼을 클릭하여 Womens Clothing E-Commerce Reviews.csv 파일을 업로드합니다.

8. 데이터 파일이 /content 폴더에 업로드되었는지 확인합니다.

9. 런타임 → 모두 실행을 선택하여 전체 코드를 실행합니다.

10. 모델별 F1-score 및 성능 비교 그래프를 확인합니다.

## 6. 주요 실행 과정

- 데이터 불러오기 및 탐색
- 클래스 불균형 확인
- 결측치 및 범주형 변수 처리
- 학습 및 검증 데이터 분할
- CatBoost와 Random Forest 모델 학습
- 상관관계 분석
- Rating 변수 제거 및 포함 실험
- 하이퍼파라미터 조정
- Macro F1-score를 활용한 성능 비교 및 시각화

## 7. 최종 실험 결과

| 구분 | CatBoost | Random Forest |
|---|---:|---:|
| Rating 포함 | 0.8904 | 0.8940 |
| Rating 제거 | 0.6032 | 0.5358 |

Rating을 포함한 Random Forest 모델에서 가장 높은 검증 Macro F1-score인 0.8940을 달성하였습니다.

이번 실험을 통해 하이퍼파라미터 조정보다 Rating 변수의 포함 여부가 모델의 예측 성능에 더 큰 영향을 미쳤음을 확인하였습니다.