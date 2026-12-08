# Figures and Presentation

[한국어](README.ko.md) | **English**

- All figures are the original PNGs (600 dpi) saved to the results ZIPs by the notebooks in `code/`
- Colors: AI (GPT-2) = pink, human = blue
- File names and in-figure labels are in Korean; the tables below describe each figure in English

## figures/paper/ — Figures used in the paper (`02_gpt2_TextMining`, cells 9–10)

| File | Contents |
|---|---|
| `논문_그림1_감성정합성.png` | (a) Mean sentiment by star rating, (b) sentiment flow by sentence position in 1–2 star reviews |
| `논문_그림2_통념비교.png` | 11 common human beliefs vs. actual effect sizes |
| `논문_그림_감성구성.png` | Sentiment composition by star rating (negative / neutral / positive) |

## figures/eda/ — Exploratory data analysis (`01_gpt2_EDA`)

| File | Contents |
|---|---|
| `fig01_데이터카드.png` | Data overview: groups, ratings, product categories |
| `fig02_전처리흐름.png` | Number of reviews at each preprocessing step |
| `fig03_정제전후_형식흔적.png` | Share of formatting artifacts before and after cleaning |
| `fig04_누수점검_전처리비교.png` | Leakage check using formatting artifacts and TF-IDF classifier performance |
| `fig05_길이구조.png` | Word count, sentence count, words per sentence |
| `fig06_어휘문체.png` | Distributions of lexical diversity, mean word length, repeated trigrams, contractions |
| `fig07_표현_logodds.png` | Words used distinctively by each group |
| `fig08_정합성.png` | Rating–sentiment correlation, mean sentiment by rating, sentiment composition by rating |
| `fig08c_별점별_감성구성.png` | Sentiment composition by rating (right panel of fig08 on its own) |
| `fig09_바이럴_구체성.png` | Share of promotional wording and specificity cues |
| `fig10_통념점검.png` | Human beliefs vs. actual data |
| `fig11_상품군별.png` | Effect sizes and rating–sentiment correlation by product category |
| `fig12_피처상관.png` | Feature correlation matrix |
| `fig13_EDA순위표.png` | Features ranked by effect size |

## figures/textmining/ — Text mining (`02_gpt2_TextMining`)

| File | Contents |
|---|---|
| `figT1_단어빈도_산점도.png` | Word frequency comparison between the two groups |
| `figT2_표현_상투구.png` | Distinctive bigrams/trigrams and stock-phrase ratio |
| `figT3_토픽수선택.png` | Choosing the number of LDA topics (UMass coherence) |
| `figT4_토픽비중차이.png` | Difference in topic shares |
| `figT5_주제다양성.png` | Topic diversity, compared by text-length bin |
| `figT6_감성흐름.png` | Sentiment flow by sentence position |
| `figT7_NRC감정.png` | Comparison of 8 NRC emotions |
| `figT8_네트워크.png` | Word co-occurrence network |
| `figT9_중심단어.png` | Comparison of central words in the network |

## figures/model/ — Classifier comparison, preliminary analysis (`04_gpt2_ModelComparison`)

| File | Contents |
|---|---|
| `figM1_AUC비교.png` | AUC with 95% confidence intervals for 11 models |
| `figM2_ROC.png` | ROC curves of representative models |
| `figM3_혼동행렬.png` | Confusion matrices: best baseline vs. interpretable model |

## presentation/

| File | Contents |
|---|---|
| `2026_추계학술대회_발표자료.pdf` | Slides for the 2026 Fall Conference of the Korea Society of Digital Industry (10-minute talk + 5-minute Q&A) |
