# AI가 쓴 리뷰는 무엇이 다른가: GPT-2 생성 리뷰의 감성–별점 정합성과 언어적 특성 분석

**한국어** | [English](README.md)

덕성여자대학교 데이터사이언스학과 **2026-2 빅데이터 시각화(Data Visualization for Big Data)** 수업 프로젝트 저장소입니다.

"온라인 리뷰를 AI가 대신 쓰면 무엇이 달라질까?"라는 관심에서 출발해, 공개 데이터를 분석하고, 그 결과를 논문으로 정리해 **2026 한국디지털산업학회 추계학술대회**에서 발표했습니다. 이 저장소에는 그 과정에서 사용한 데이터, 전체 분석 코드, 시각화 결과와 발표 자료가 들어 있습니다.

> 김유림, 김도현, 문지훈. "텍스트마이닝을 활용한 GPT-2 생성 리뷰의 감성–별점 정합성과 언어적 특성 분석." *2026 한국디지털산업학회 추계학술대회*, 2026.

---

## 연구 흐름

| 단계 | 내용 | 이 저장소에서 |
|---|---|---|
| 1. 문제의식 | AI로 만든 가짜 리뷰가 늘고 있지만, 사람들은 AI 리뷰를 잘 구별하지 못함 | 아래 [연구 배경](#연구-배경) |
| 2. 데이터 분석 | GPT-2 생성 리뷰와 사람 리뷰 40,214건을 EDA·텍스트마이닝으로 비교 | `code/` |
| 3. 시각화 | 감성–별점 정합성, 표현·주제 차이, 사람의 통념과 실제 차이를 그림으로 정리 | `visualization/figures/` |
| 4. 논문·발표 | 2쪽 논문으로 정리하고 학회에서 10분 발표 | `visualization/presentation/` |

---

## 연구 배경

- 온라인 리뷰는 소비자가 구매를 결정할 때 가장 많이 참고하는 정보
- 생성형 언어모델로 사람이 쓴 것 같은 리뷰를 적은 비용으로 대량 생성할 수 있게 됨
- 미국 연방거래위원회(FTC)는 2024년 AI로 생성한 가짜 리뷰를 금지하는 규칙을 만듦
- 선행 연구의 빈칸
  - Salminen 등(2022): 분류기는 GPT-2 생성 리뷰를 높은 정확도로 탐지하지만 사람의 판별은 부정확
  - Jakesch 등(2023): 사람은 1인칭·가족 이야기 같은 단서로 "사람이 쓴 글"을 판단하지만, 이 휴리스틱에는 결함이 있음
  - 두 흐름 모두 실제 텍스트의 차이와 사람의 통념을 **같은 데이터에서 대조**하지는 않음

### 연구 질문

| | 질문 |
|---|---|
| **RQ1** | GPT-2 리뷰는 별점과 본문 감성이 얼마나 일치하는가? |
| **RQ2** | 표현과 주제에서 두 집단은 어떻게 다른가? |
| **RQ3** | 그 차이는 사람들이 믿는 판별 통념과 일치하는가? |

---

## 저장소 구성

```
Data-Visualization-for-Big-Data/
├── README.md                           # 영어 README
├── README.ko.md                        # 한국어 README
├── data/
│   ├── fake_reviews_dataset.csv        # 원본 데이터 (40,432건)
│   └── README.md / README.ko.md        # 데이터 출처와 변수 설명
├── code/
│   ├── 01_gpt2_EDA.ipynb               # 데이터 진단·정제, 피처 31개, 감성–별점 정합성, 통념 점검
│   ├── 02_gpt2_TextMining.ipynb        # 어휘·상투구, LDA 토픽, 감성 흐름, NRC 감정, 단어 네트워크, 논문용 그림
│   ├── 03_gpt2_FeatureTable.ipynb      # 모델 입력 피처표, 학습/시험 분할
│   └── 04_gpt2_ModelComparison.ipynb   # 분류 모델 11개 비교 (예비 분석)
└── visualization/
    ├── README.md / README.ko.md        # 그림 목록과 설명
    ├── figures/
    │   ├── eda/                        # EDA 그림 (fig01~fig13)
    │   ├── textmining/                 # 텍스트마이닝 그림 (figT1~figT9)
    │   ├── paper/                      # 논문에 실은 그림
    │   └── model/                      # 모델 비교 그림 (figM1~figM3)
    └── presentation/
        └── 2026_한국디지털산업학회_발표자료_최종.pdf
```

---

## 데이터

- **Fake Reviews Dataset** (Salminen et al., 2022)
  - 출처: [Kaggle – Fake Reviews Dataset](https://www.kaggle.com/datasets/mexwell/fake-reviews-dataset)
  - 아마존 10개 상품군의 영어 리뷰 40,432건: GPT-2가 생성한 리뷰(CG)와 사람이 쓴 리뷰(OR)가 반씩
  - 변수: `category`(상품군), `rating`(별점 1~5), `label`(CG/OR), `text_`(리뷰 본문)
- **정제 후 분석 대상**: 40,214건 (GPT-2 20,052 · 사람 20,162)
- 자세한 내용은 [`data/README.ko.md`](data/README.ko.md) 참고

---

## 분석 방법

| 층 | 연구 질문 | 방법 |
|---|---|---|
| 전처리 | – | HTML·URL 제거, 끝의 미완성 문장 제거, 비영어·3단어 미만·중복 리뷰 제외 → 형식 흔적만 쓴 분류기 AUC 0.846 → 0.599로 누수 제거 확인 |
| 감성 분석 | RQ1 | VADER·TextBlob 감성 점수와 별점의 Spearman 상관, 별점별 감성 구성, 1~2점 리뷰의 문장 위치별 감성 흐름 |
| 텍스트마이닝 | RQ2 | 어휘 다양성(MATTR), 평균 단어 길이, 상투구 비율, 2·3단어 표현 log-odds, LDA 토픽(K = 6), NRC 감정, 단어 동시출현 네트워크 |
| 통념 비교 | RQ3 | 판별 통념 11개를 측정 지표로 바꿔 효과크기 r(순위 이연 상관)로 비교, \|r\| ≥ 0.1을 "차이 있음"으로 판정 |

- 표본이 4만 건이라 p값은 거의 항상 유의하게 나오므로, 차이의 **크기(효과크기 r)** 를 기준으로 판단
- 모든 그림은 AI(GPT-2) = 분홍, 사람 = 파랑으로 통일

---

## 주요 결과

### RQ1. GPT-2 리뷰는 별점과 무관하게 긍정적이다

![별점별 평균 감성과 저평점 리뷰의 감성 흐름](visualization/figures/paper/논문_그림1_감성정합성.png)

| 지표 | GPT-2 | 사람 |
|---|---|---|
| 별점–감성 Spearman 상관 (VADER) | **0.046** | 0.306 |
| 1~2점인데 본문은 긍정인 비율 | **70.2%** | 45.4% |
| 1~2점 리뷰의 감성 흐름 (첫 문장 → 끝 문장) | 0.18 → 0.33 | 0.01 → 0.04 |

- 사람 리뷰는 별점이 오를수록 감성도 뚜렷하게 오르지만, GPT-2 리뷰는 1점부터 이미 긍정적
- 1~2점 GPT-2 리뷰는 끝으로 갈수록 오히려 더 긍정적으로 마무리됨

### RQ2. GPT-2 리뷰는 상투적 표현이 많고 사용 경험 주제가 적다

![특징적인 2·3단어 표현과 상투구 비율](visualization/figures/textmining/figT2_표현_상투구.png)

| 지표 | GPT-2 | 사람 | 효과크기 r |
|---|---|---|---|
| 상투구 비율 (중앙값) | 28.3% | 6.1% | **+0.70** |
| 평균 단어 길이 | 3.94 | 4.21 | −0.40 |
| 어휘 다양성 (MATTR) | 0.850 | 0.906 | −0.37 |
| 주제 다양성 (중앙값) | 0.402 | 0.499 | −0.29 |
| 사용 경험 토픽 비중 | 8.0% | 23.2% | – |

- GPT-2가 자주 쓴 표현: *would recommend, the story is, to anyone, well developed*
- 주요 문체 지표의 차이 방향은 10개 상품군 모두에서 같음

### RQ3. 사람의 판별 통념 11개 중 4개만 실제 차이와 일치했다

![사람의 통념과 실제 효과크기 비교](visualization/figures/paper/논문_그림2_통념비교.png)

- 일치 4개: 숫자·가격 언급(사람), 단점 언급(사람), 과장·최상급(AI), 같은 말 반복(AI)
- 차이 거의 없음 6개: 가족 언급, 사용 기간, 축약형, 느낌표, 추천·권유, 과잉 긍정
- 반대 1개: "1인칭이 많으면 사람이 쓴 글" → 오히려 GPT-2가 1인칭을 더 많이 씀 (r = +0.13)

### 시사점

- AI 리뷰를 판별할 때는 1인칭 같은 표면적 단서보다 **별점–감성 정합성, 표현의 상투성, 주제 구성**을 함께 보아야 함

### 예비 분석: 분류 모델 비교 (논문 미수록)

- 시험 데이터 8,043건 기준 AUC: TF-IDF + 선형 SVM **0.978**, 해석 가능한 피처 27개를 쓴 모델 중 최고 XGBoost **0.925**
- 피처 모델은 사람 리뷰를 AI로 잘못 판정하는 비율이 더 높음 (XGBoost 18.1% vs SVM 7.9%)
- 향후 SHAP으로 모델의 판단 기준을 확인해 사람의 통념과 비교할 계획

---

## 노트북 설명

모든 노트북은 텍스트 셀에 단계별 설명(목적·내용·출력)이, 코드 셀에 주석이 들어 있습니다.

### 1. `01_gpt2_EDA.ipynb`

- **목적**: 원문 데이터를 진단·정제하고 두 집단의 차이를 피처 31개로 정리
- **주요 내용**: 데이터 카드, 형식 흔적 진단과 정제, 누수 점검, 길이·문체·감성·바이럴 표현 비교, 감성–별점 정합성(RQ1), 사람의 통념 점검(RQ3), 상품군별 강건성
- **입력 → 출력**: `fake_reviews_dataset.csv` → `EDA_v2_결과.zip` (그림 fig01~fig13, 표, `eda_features.csv` 등)
- **소요 시간**: 약 10분

### 2. `02_gpt2_TextMining.ipynb`

- **목적**: 어휘·주제·감성·관계 네 측면에서 두 집단을 비교(RQ2)하고 논문용 그림 제작
- **주요 내용**: 단어 빈도 산점도, 2·3단어 표현과 상투구 비율, LDA 토픽 모델링, 문장 위치별 감성 흐름, NRC 8감정, 단어 동시출현 네트워크
- **입력 → 출력**: `EDA_v2_결과.zip` → `텍스트마이닝_결과.zip` (그림 figT1~figT9, 논문용 그림 3개)
- **소요 시간**: 약 10~15분

### 3. `03_gpt2_FeatureTable.ipynb`

- **목적**: 모델에 넣을 피처 27개를 고르고 학습 80% / 시험 20%로 층화 분할
- **입력 → 출력**: `EDA_v2_결과.zip` → `피처표_결과.zip` (`feature_table.csv`, `text_split.csv`, `feature_info.csv`)

### 4. `04_gpt2_ModelComparison.ipynb`

- **목적**: 베이스라인 2개(TF-IDF)와 피처 모델 9개를 같은 조건에서 비교 (예비 분석)
- **입력 → 출력**: `피처표_결과.zip` → `모델비교_결과.zip` (성능표, 예측 확률, 그림 figM1~figM3)
- **소요 시간**: 약 5~8분

---

## 실행 방법

모든 노트북은 **Google Colab**에서 실행하도록 만들었습니다. 필요한 라이브러리와 한글 글꼴은 첫 셀에서 자동으로 설치됩니다.

1. 저장소를 내려받기
   ```bash
   git clone https://github.com/nunreem/Data-Visualization-for-Big-Data.git
   ```
2. 노트북을 아래 순서로 Colab에서 열고, 각 노트북의 첫 셀부터 차례대로 실행
3. 실행 중 업로드 창이 뜨면 앞 단계의 결과 파일을 선택
4. 마지막 셀이 끝나면 결과 ZIP이 자동으로 다운로드됨

| 순서 | 노트북 | 업로드할 파일 | 결과 파일 |
|---|---|---|---|
| 1 | `01_gpt2_EDA.ipynb` | `data/fake_reviews_dataset.csv` | `EDA_v2_결과.zip` |
| 2 | `02_gpt2_TextMining.ipynb` | `EDA_v2_결과.zip` | `텍스트마이닝_결과.zip` |
| 3 | `03_gpt2_FeatureTable.ipynb` | `EDA_v2_결과.zip` | `피처표_결과.zip` |
| 4 | `04_gpt2_ModelComparison.ipynb` | `피처표_결과.zip` | `모델비교_결과.zip` |

- 주요 라이브러리: pandas, numpy, scipy, scikit-learn, matplotlib, vaderSentiment, textblob, nrclex, networkx, lightgbm, xgboost, catboost, interpret
- 무작위성이 있는 단계는 `random_state=42`로 고정
- 라이브러리 버전에 따라 소수점 아래 결과가 조금 다를 수 있음

---

## 시각화 결과와 발표 자료

- `visualization/figures/`: 노트북이 저장한 그림 원본 (PNG, 논문 그림 600dpi · 나머지 300dpi)
- `visualization/presentation/`: 학회 발표 자료 PDF (10분 발표 + 5분 질의응답)
- 그림별 설명은 [`visualization/README.ko.md`](visualization/README.ko.md) 참고

---

## 한계와 향후 연구

- GPT-2 한 모델이 생성한 리뷰만 사용
- 감성 점수는 사전 기반 도구(VADER, TextBlob)로 계산
- 사람을 대상으로 한 판별 실험은 하지 않음
- 향후: SHAP으로 분류 모델의 판단 기준 분석, 최신 LLM이 생성한 리뷰로 확장

---

## 참고문헌

1. Salminen, J., Kandpal, C., Kamel, A. M., Jung, S.-G., & Jansen, B. J. (2022). Creating and detecting fake reviews of online products. *Journal of Retailing and Consumer Services*, 64, 102771. https://doi.org/10.1016/j.jretconser.2021.102771
2. Jakesch, M., Hancock, J. T., & Naaman, M. (2023). Human heuristics for AI-generated language are flawed. *Proceedings of the National Academy of Sciences*, 120(11), e2208839120. https://doi.org/10.1073/pnas.2208839120
3. Hutto, C. J., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for sentiment analysis of social media text. *Proceedings of the International AAAI Conference on Web and Social Media*, 8(1), 216–225.

---

## 연구진

덕성여자대학교 데이터사이언스학과

- 김유림 (kimlim07049@duksung.ac.kr)
- 김도현
- 문지훈

이 저장소에 대한 질문이나 제안은 GitHub Issues에 남겨 주세요.
