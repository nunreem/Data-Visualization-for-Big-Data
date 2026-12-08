# 데이터

**한국어** | [English](README.md)

## Fake Reviews Dataset

| 항목 | 내용 |
|---|---|
| 파일 | `fake_reviews_dataset.csv` (Kaggle 원본 이름: `fake reviews dataset.csv`) |
| 출처 | [Kaggle – Fake Reviews Dataset](https://www.kaggle.com/datasets/mexwell/fake-reviews-dataset) |
| 원 논문 | Salminen, J., Kandpal, C., Kamel, A. M., Jung, S.-G., & Jansen, B. J. (2022). Creating and detecting fake reviews of online products. *Journal of Retailing and Consumer Services*, 64, 102771. https://doi.org/10.1016/j.jretconser.2021.102771 |
| 규모 | 40,432건, GPT-2 생성 리뷰와 사람 리뷰가 반씩 |
| 언어 | 영어 |
| 상품군 | 아마존 10개 상품군: 도서, 의류·신발, 전자제품, 가정·주방, 전자책, 영화·TV, 반려동물, 스포츠, 공구, 장난감 |

### 변수

| 변수 | 설명 | 이 연구에서의 역할 |
|---|---|---|
| `category` | 상품군 (예: `Books_5`) | 통제 변수 |
| `rating` | 별점 1~5 | 통제 변수, 감성–별점 정합성 분석 |
| `label` | `CG` = GPT-2가 생성한 리뷰, `OR` = 사람이 쓴 원래 리뷰 | 정답 (집단 구분) |
| `text_` | 리뷰 본문 | 분석 대상 |

### 정제 후 분석 대상

- 40,432건 → **40,214건** (GPT-2 20,052 · 사람 20,162)
- 제외: 비영어 리뷰, 3단어 미만, 같은 집단 안 중복, AI·사람 양쪽에 있는 같은 문장, 근사 중복
- 문장 정제: HTML 태그·URL 제거, 공백 정리, 끝의 미완성 문장 제거
- 정제 과정은 `code/01_gpt2_EDA.ipynb`의 2~4단계에 있음

### 이용 시 유의 사항

- 데이터의 저작권은 원 저자에게 있으며, 이 저장소에서는 연구·교육 목적으로만 사용함
- 재배포 조건은 Kaggle 페이지에서 확인할 것
- 이 데이터를 사용할 때는 위의 원 논문(Salminen et al., 2022)을 인용할 것
