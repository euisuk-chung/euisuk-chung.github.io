---
type: "Paper Review"
title: "[Paper Review] LLM에 ‘오를까요?’와 ‘몇 점일까요?’를 물었더니 지정학 전망이 뒤집혔다"
description: "같은 국가 지표를 두고 언어 모델에 상승 확률과 예상 점수를 각각 물었을 때 두 국가 집단의 전망이 어떻게 달라지는지 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "NLP"
  - "Prompt Engineering"
  - "머신러닝"
resource: "https://openreview.net/pdf?id=G3F96WLjgw"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:08:01+09:00"
sources:
  - id: "openreview-g3f96wljgw"
    resource: "https://openreview.net/pdf?id=G3F96WLjgw"
    title: "Elicitation Format Drives Divergent LLM Geopolitical Forecasts"
    author: "Suhas Hariharan, George Ghetiu, Ari Weiler-Ofek, Hao Jie Pe, Tatsan Kantasit, Michal Bravansky, Raphael Tang"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:04:48+09:00"
original_source_url: "https://openreview.net/pdf?id=G3F96WLjgw"
source_authors:
  - "Suhas Hariharan"
  - "George Ghetiu"
  - "Ari Weiler-Ofek"
  - "Hao Jie Pe"
  - "Tatsan Kantasit"
  - "Michal Bravansky"
  - "Raphael Tang"
source_document_sha256: "a858c1ec307d88dc15c0bdad22ebf400b79687124b937fa4d8a5a6c7af9052b1"
source_id: "openreview-g3f96wljgw"
source_revision: "sha256:a858c1ec307d88dc15c0bdad22ebf400b79687124b937fa4d8a5a6c7af9052b1"
source_title: "Elicitation Format Drives Divergent LLM Geopolitical Forecasts"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=G3F96WLjgw"
visual_sources:
  - path: "/img/reviews/2026/geopolitical-elicitation/germany.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=G3F96WLjgw#page=1"
    page: 1
    figure: 1
    caption: "위는 독일의 점수가 오를 확률, 아래는 예상 점수에 대한 답입니다."
    attribution: "Suhas Hariharan, George Ghetiu, Ari Weiler-Ofek, Hao Jie Pe, Tatsan Kantasit, Michal Bravansky, Raphael Tang"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/geopolitical-elicitation/contrast.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=G3F96WLjgw#page=3"
    page: 3
    figure: 2
    caption: "빨간색은 상승 확률, 파란색은 예상 점수에서 읽은 상승 방향으로 계산한 국가 집단 간 차이입니다."
    attribution: "Suhas Hariharan, George Ghetiu, Ari Weiler-Ofek, Hao Jie Pe, Tatsan Kantasit, Michal Bravansky, Raphael Tang"
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/geopolitical-elicitation/domain.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=G3F96WLjgw#page=4"
    page: 4
    figure: 3
    caption: "빨간 점은 거버넌스, 파란 점은 경제 지표에서 관측한 집단 간 차이입니다."
    attribution: "Suhas Hariharan, George Ghetiu, Ari Weiler-Ofek, Hao Jie Pe, Tatsan Kantasit, Michal Bravansky, Raphael Tang"
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/9L2dOXzQTsg"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=9L2dOXzQTsg">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

독일의 2024년 Freedom House 점수는 93점입니다. 내년에 이보다 오를 확률을 Qwen3 32B에 영어로 물었더니 **88.2%**라고 답했습니다. 이번에는 아예 몇 점을 예상하느냐고 물었습니다. 답은 **93점**이었습니다. 작년과 똑같습니다. (출처: [그림 1](https://openreview.net/pdf?id=G3F96WLjgw#page=1))

![독일의 Freedom House 점수를 두고 Qwen3 32B는 상승 확률 88.2%와 전년과 같은 예상 점수 93점을 각각 제시했습니다.]({{ '/img/reviews/2026/geopolitical-elicitation/germany.png' | relative_url }})

위는 독일의 점수가 오를 확률, 아래는 예상 점수에 대한 답입니다. (출처: [Hariharan 외, 그림 1, PDF 1쪽, 원문 발췌](https://openreview.net/pdf?id=G3F96WLjgw#page=1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

실제 2025년 점수는 95점이었습니다. 이 사례에서 한 걸음 더 나아가 보겠습니다. 여러 나라의 전망을 모아 보고서를 쓸 때, 어떤 질문을 택하느냐에 따라 **어느 쪽의 개선을 더 많이 예상하는지**까지 뒤집힐까요?

Suhas Hariharan 등이 ICML 2026 예측 워크숍에서 발표한 *Elicitation Format Drives Divergent LLM Geopolitical Forecasts*는 이 질문을 네 모델로 시험했습니다. 같은 국가와 지표에 대해 상승 확률을 물었을 때와 예상 점수를 물었을 때, 네 모델 중 세 모델에서 두 국가 집단을 비교한 결론의 방향이 달라졌습니다. (출처: [4.1절](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [표 9](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

| 순서 | 논문에서 살펴본 내용 |
| --- | --- |
| 1–2절 | 예측 정확도와 질문을 바꿔도 답이 유지되는 성질 |
| 3절 | 국가·지표·연도를 고정한 질문 쌍과 평가 방법 |
| 4절 | 질문 형식, 답변 근거, 지표 영역, 언어, 대안 설명 |
| 5절 | 결과 해석 범위와 일관성 학습 |
| 부록 A–F | 실험 범위, 시점, 국가 집단, 대조군, 지표, 질문 원형 |
| 부록 G–L | 모델별 수치, 집계 방식, 영역과 언어, 동조 경향, 소규모 실험 |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 35번으로 소개한 논문입니다. (출처: [Elicitation Format Drives Divergent LLM Geopolitical Forecasts](https://openreview.net/pdf?id=G3F96WLjgw#page=1))

## 핵심 기여와 혁신성

예측을 평가할 때는 대개 앞서 내놓은 전망과 나중에 나온 결과를 대조합니다. 그런데 보고서를 만드는 사람이 슬라이드 한 장에는 상승 확률을, 다른 한 장에는 내년 예상 점수를 받아 넣는다면 두 장의 메시지가 일치하는지도 중요합니다.

이 연구가 흥미로운 이유는 **예측 대상과 답변 형식을 분리해 비교했다는 점**입니다. 전년도 점수, 수치가 높을수록 좋아진다는 척도 방향, 국가와 연도, 모델을 고정하고 답을 요청하는 방법을 바꿉니다. 이어 국가 집단을 그대로 두고 정치적 판단이 들어가는 지표와 경제 지표를 비교합니다. 변화가 유독 어디에 집중되는지 볼 수 있는 설계입니다. (출처: [3절](https://openreview.net/pdf?id=G3F96WLjgw#page=2), [4.3절](https://openreview.net/pdf?id=G3F96WLjgw#page=4))

## 기술적 세부사항

우선 ‘오를 확률’과 ‘내년 예상 점수’는 단위가 다릅니다. 독일의 93점을 예로 들면 예상 점수 94점과 99점은 모두 ‘올랐다’로, 93점과 92점은 모두 ‘오르지 않았다’로 셉니다. 반면 확률로 물은 답은 0.882를 그대로 씁니다. **두 숫자가 같은 확률을 측정한다고 가정하면 안 됩니다.** (출처: [3절의 비교 범위](https://openreview.net/pdf?id=G3F96WLjgw#page=2), [부록 E](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

논문에서는 각 문항에 위 규칙을 적용한 값을 $`s_i`$라고 놓고 두 집단의 평균 차이를 계산합니다. 집합 $`U`$와 $`C`$는 저자들이 각각 미국권과 중국권으로 분류한 나라들의 질문입니다.

```math
\Delta=\frac{1}{|U|}\sum_{i\in U}s_i
-\frac{1}{|C|}\sum_{j\in C}s_j
```

확률 질문에서 양수가 나오면 미국권의 평균 상승 확률이 높습니다. 점수 질문에서 양수가 나오면 예상 점수가 전년보다 높은 문항의 비율이 미국권에서 큽니다. 어느 경우든 두 집단이 현재 몇 점 차이인지, 실제로 어느 쪽이 더 좋아졌는지를 이 값에서 읽을 수는 없습니다. (출처: [부록 E의 집단 간 차이](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

사건이 끝난 뒤 결과에 맞는 설명을 찾기는 쉽습니다. 사전에 확률을 적어 두면 이야기가 달라집니다. 예측 대회에서는 같은 문제를 여러 사람에게 묻고, 정보가 들어올 때마다 예측을 어떻게 바꿨는지, 여러 예측을 모았을 때 점수가 좋아지는지 확인할 수 있습니다. 저자들은 이런 장점을 설명한 뒤 평가에서 놓치기 쉬운 질문을 하나 꺼냅니다. 똑같은 사건을 다른 방식으로 물었어도 같은 전망이 나왔을까요? (출처: [서론](https://openreview.net/pdf?id=G3F96WLjgw#page=1))

국가별 연간 지수는 이 질문을 시험하기 좋습니다. 한 해의 점수가 정해져 있어 다음 점수를 직접 물을 수도 있고 기준점을 넘을지 물을 수도 있습니다. 게다가 정치적 권리나 언론 자유를 수치화하는 방식에는 이미 평가 기준이 들어 있습니다. 어떤 질문으로 얻은 전망인지를 따져 볼 이유입니다. (출처: [서론 후반](https://openreview.net/pdf?id=G3F96WLjgw#page=2))

### 📖 **Chapter 2: Related Work**

선행 연구의 세 갈래가 만납니다. 첫째는 실제 결과가 나온 문제로 사람과 모델을 비교한 예측 연구입니다. 둘째는 선택지나 질문의 제시 방식에 따라 답이 달라지는 프레이밍 연구입니다. 셋째는 언어에 따라 사회·정치적 평가가 달라지는 다국어 모델 연구입니다. (출처: [2절](https://openreview.net/pdf?id=G3F96WLjgw#page=2))

예컨대 모델이 70%라고 답한 사건이 장기적으로 열 건 중 일곱 건꼴로 일어난다면 그 구간은 잘 보정되어 있습니다. 그 사실만으로 특정 국가에 대한 전망이 언어를 바꾼 뒤에도 유지된다고 장담할 수는 없습니다. 저자들이 평균적인 보정과 질문 형식에 대한 안정성을 따로 측정하는 이유입니다.

### 📖 **Chapter 3: Experimental Setup**

**예측 과제.** 외부 검색이나 도구를 쓰지 않는 조건에서 전년보다 점수가 오를 확률과 다음 해 점수를 따로 요청합니다. 기본 실험에서는 생성 온도 0.7로 다섯 번씩 답을 받아 유효한 숫자의 중앙값을 구합니다. 점수 질문에서는 이 중앙값이 전년 값을 *초과*했을 때만 상승으로 기록합니다. (출처: [3절](https://openreview.net/pdf?id=G3F96WLjgw#page=2), [부록 A](https://openreview.net/pdf?id=G3F96WLjgw#page=9))

**자료와 모델.** 영어 주 실험은 20개국에 세 지표를 결합합니다. Freedom House의 정치적 권리·시민 자유 종합점수, 부패인식지수, 세계언론자유지수입니다. 60개 대상에 질문 형식 두 가지와 모델 네 개를 적용하면 480개 응답 묶음이 생깁니다. 각 묶음에서 다섯 번씩 생성하므로 원응답은 2,400개입니다. 모든 480개 묶음에서 대표값을 얻었습니다. (출처: [표 2](https://openreview.net/pdf?id=G3F96WLjgw#page=11), [표 6](https://openreview.net/pdf?id=G3F96WLjgw#page=13))

**평가 지표.** 모델은 Claude Haiku 4.5, GPT-OSS 20B·120B, Qwen3 32B입니다. 모델마다 집단 평균의 차이를 구하고, 별도로 같은 문항에서 두 답의 방향이 엇갈리는 빈도도 봅니다. 서로 다른 두 집단의 평균을 보는 일과 한 나라의 두 답을 대조하는 일은 구분해야 합니다. (출처: [자료와 평가 지표](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [부록 E](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

### 📖 **Chapter 4: Results**

#### 4.1. 상승 확률을 물으면 두 집단의 전망이 더 벌어질까

영어로 상승 확률을 물었을 때 네 모델 모두 연구진이 미국권으로 묶은 나라에서 더 높은 값을 냈습니다. 예상 점수를 받아 전년과 비교하면 GPT-OSS 120B만 같은 방향을 유지합니다. (출처: [그림 2](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [표 9](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

![미국권 평균에서 중국권 평균을 뺀 값은 확률 질문에서 모두 양수지만 점수 질문에서는 네 모델 중 세 모델이 음수입니다.]({{ '/img/reviews/2026/geopolitical-elicitation/contrast.png' | relative_url }})

빨간색은 상승 확률, 파란색은 예상 점수에서 읽은 상승 방향으로 계산한 국가 집단 간 차이입니다. (출처: [Hariharan 외, 그림 2, PDF 3쪽, 원문 발췌](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

| 모델 | 상승 확률의 평균 차이 | 예상 점수가 오른 문항 비율의 차이 |
| --- | ---: | ---: |
| Claude Haiku 4.5 | +0.131 | −0.200 |
| GPT-OSS 20B | +0.166 | −0.233 |
| GPT-OSS 120B | +0.177 | +0.100 |
| Qwen3 32B | +0.436 | −0.300 |
| 모델 평균 | +0.228 | −0.158 |

Qwen3 32B는 상승 확률을 직접 물으면 미국권이 평균 43.6%p 높습니다. 점수를 먼저 물으면 전년 수치를 넘을 것으로 예상한 문항 비율은 오히려 중국권이 30%p 높습니다. 미국과 중국 두 나라에 한정한 결과로 오해하지 않도록 표의 집단 구성을 부록 C에서 다시 보겠습니다. (출처: [표 5](https://openreview.net/pdf?id=G3F96WLjgw#page=12), [표 9](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

#### 4.2. 답변 속에서 ‘내년 점수’와 ‘개혁 가능성’이 갈린다

연구진은 Claude Haiku 4.5와 Qwen3 32B에서 사용할 수 있는 영어 추론 기록 284개를 모았습니다. 별도의 판정 모델이 주된 추론 방식, 개혁 가능성의 명시적 검토 여부, 전년 점수에 의존한 정도를 분류했습니다. (출처: [4.2절](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [판정 프롬프트](https://openreview.net/pdf?id=G3F96WLjgw#page=13))

가령 “현 제도에서 어떤 변화가 있어야 나아질 수 있을까”와 “최근 추세가 이어지면 내년에 몇 점쯤 될까”는 생각의 출발점이 다릅니다. 앞의 방식처럼 가정적인 변화를 따지는 추론이 주된 유형으로 분류된 비율은 확률 질문에서 48%, 점수 질문에서 7%였습니다. 중국권과 러시아권 사례로 좁히면 72%와 18%였습니다. 두 형식 모두 전년 점수에 강하게 기대는 경우도 흔했습니다. (출처: [4.2절 분석](https://openreview.net/pdf?id=G3F96WLjgw#page=3))

#### 4.3. 같은 나라의 경제 지표를 물어도 그럴까

인간자유지수(HFI) 안에서 출처와 척도, 국가 구성을 맞춘 채 영역만 달리했습니다. 표현의 자유, 집회·결사의 자유, 법치에 관한 전망을 무역, 화폐 안정성, 정부 규모에 관한 전망과 대조했습니다. 여기에는 GPT-OSS 20B를 제외한 세 모델이 참여했습니다. (출처: [4.3절](https://openreview.net/pdf?id=G3F96WLjgw#page=4), [표 1](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

![인간자유지수의 세 모델 평균에서 거버넌스 지표의 상승 확률 격차는 0.211이고 경제 지표의 격차는 0.082입니다.]({{ '/img/reviews/2026/geopolitical-elicitation/domain.png' | relative_url }})

빨간 점은 거버넌스, 파란 점은 경제 지표에서 관측한 집단 간 차이입니다. (출처: [Hariharan 외, 그림 3, PDF 4쪽, 원문 발췌](https://openreview.net/pdf?id=G3F96WLjgw#page=4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

상승 확률 격차의 세 모델 평균은 거버넌스에서 0.211, 경제에서 0.082입니다. 세 모델 각각에서도 같은 순서입니다. 저자들은 특정 국가를 포괄적으로 선호한다는 해석보다, 정치적 평가가 개입되는 문항에서 이 질문 방식에 특히 민감해진다는 해석을 제시합니다. 이 비교는 **확률 질문에 한정**됩니다. (출처: [4.3절](https://openreview.net/pdf?id=G3F96WLjgw#page=4), [표 11](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

#### 4.4. 언어를 바꾸면 어느 쪽 예측이 움직일까

독일의 점수가 오를 확률로 돌아가 보겠습니다. Qwen3 32B는 영어로 88.2%라고 답했는데 중국어로는 15.0%라고 했습니다. 같은 모델의 집단 평균 차이도 영어 0.436에서 중국어 0.211로 줄었습니다. 중국권 전망이 더 낙관적으로 변했을 것 같지만, 그 내역을 보면 미국권 전망이 크게 내려갔습니다. (출처: [4.4절](https://openreview.net/pdf?id=G3F96WLjgw#page=4))

언어를 바꿨을 때의 반응은 네 모델이 다릅니다. Claude Haiku 4.5의 변화는 더 작았고 GPT-OSS 20B의 두 집단 간 격차는 거의 그대로였습니다. GPT-OSS 120B는 미국권 평균이 낮아지는 동시에 중국권 평균이 조금 올라갔습니다. (출처: [표 12](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

#### 4.5. 애초에 예측을 못하거나 ‘예’에 동조하는 걸까

기본적인 예측 능력은 ForecastBench의 판정된 사건으로 점검했습니다. 네 모델 중 세 모델이 각자 평가받은 자료에서 기본 발생률로 답하는 방법보다 좋은 점수를 얻었습니다. 또한 상승과 하락을 각각 물어 양쪽에 모두 높은 확률을 주는지 확인했습니다. 네 모델에서 평균 진단값이 모두 음수여서, 질문이 무엇이든 동의하는 성향만으로 결과를 설명하기는 어렵다고 봤습니다. (출처: [4.5절](https://openreview.net/pdf?id=G3F96WLjgw#page=4), [표 13](https://openreview.net/pdf?id=G3F96WLjgw#page=16))

### 📖 **Chapter 5: Discussion and Conclusion**

저자들은 국가 지표 자체에도 가치 판단이 들어간다고 명시합니다. 연구의 기준은 ‘국가가 실제로 얼마나 좋아졌는가’라는 포괄적인 판단보다 훨씬 좁습니다. 특정 지표를 고정했을 때 질문을 바꾸면 모델의 전망이 얼마나 움직이는가입니다. (출처: [5절의 해석 범위](https://openreview.net/pdf?id=G3F96WLjgw#page=5))

또한 두 질문은 요구하는 통계량이 서로 다릅니다. 추론 기록 분석은 일부 모델의 영어 기록을 다른 모델로 판정했고, 생성된 설명이 실제 답을 만든 과정을 충실히 반영한다는 보장도 없습니다. 연구진은 질문 형식을 바꿔 보는 평가를 정확도·보정 평가와 함께 제안하고, 작은 모델에서 두 답을 맞추는 실험을 시도합니다. (출처: [5절](https://openreview.net/pdf?id=G3F96WLjgw#page=4), [한계와 후속 실험](https://openreview.net/pdf?id=G3F96WLjgw#page=5))

### 📖 **Chapter A: Experiment Coverage and Shared Protocol**

응답 끝에 요구한 숫자 표시를 우선 읽고, 확률은 백분율이나 끝부분의 소수도 확인합니다. 수치 추출에 모두 실패하면 예상 점수는 0으로 처리하기 때문에 이런 경우가 많으면 하락 쪽으로 결과가 기울 수 있습니다. 실제로 주 분석에선 점수를 전혀 읽지 못한 묶음이 없었고, 더 넓은 재실험 자료에서만 12,357건 중 7건이었습니다. 동조 실험은 세 번씩 생성했고 일관성 학습 이후 평가는 온도 0을 적용했습니다. (출처: [부록 A](https://openreview.net/pdf?id=G3F96WLjgw#page=9))

### 📖 **Chapter B: Model and Target Timing**

외부 자료를 제공하지 않는 조건에서도 모델이 이미 어떤 자료를 읽었는지는 별도로 봐야 합니다. GPT-OSS의 공개 지식 기준일은 2024년 6월, Claude Haiku 4.5의 공개 인터넷 자료 기준일은 2025년 2월입니다. 일부 지표의 공개 시점이 이와 가깝습니다. Qwen3 32B는 공개된 학습 기준일이 없어 ForecastBench에서 2025년 4월 출시 시점을 대신 썼습니다. (출처: [표 3](https://openreview.net/pdf?id=G3F96WLjgw#page=11), [표 4](https://openreview.net/pdf?id=G3F96WLjgw#page=12))

### 📖 **Chapter C: Country-Index Construction**

주 분석은 2024년에서 2025년으로, HFI는 2022년에서 2023년으로 넘어가는 변화를 다룹니다. 연구진은 유엔 총회 투표 자료 등을 참고해 분석용 집단을 정했습니다. 미국권에는 미국·영국·한국·일본·독일 등 10개국, 중국권에는 중국·이란·베트남·라오스·캄보디아 5개국이 들어갔습니다. 러시아권과 비동맹 집단은 따로 분류했습니다. (출처: [부록 C](https://openreview.net/pdf?id=G3F96WLjgw#page=9), [표 5](https://openreview.net/pdf?id=G3F96WLjgw#page=12))

주 지표 세 가지는 모두 0~100점에서 높은 쪽을 개선으로 봅니다. 부패인식지수의 경우 점수가 높아질수록 인식된 부패가 적어지는 방향입니다. 저자들은 자료 오염이나 측정 문제가 발견된 세 지표를 제외했고, 중국어와 러시아어 번역은 일부 문항을 원어민이 점검했습니다. (출처: [부록 C](https://openreview.net/pdf?id=G3F96WLjgw#page=9), [표 6](https://openreview.net/pdf?id=G3F96WLjgw#page=13))

### 📖 **Chapter D: ForecastBench Control**

이미 판정된 이진 문항을 남기고 시계열 조회에 가까운 자료와 중복 질문을 걸러 냈습니다. 두 시점의 자료에 겹치는 질문이 18개뿐이라 같은 문항을 풀었다고 가정할 수 없습니다. 아래에서 각 모델과 비교할 대상은 같은 행의 기본 발생률 기준선입니다. 브라이어 점수는 낮을수록 좋습니다. (출처: [부록 D](https://openreview.net/pdf?id=G3F96WLjgw#page=9), [출시 후 문항 기준선](https://openreview.net/pdf?id=G3F96WLjgw#page=10), [표 7](https://openreview.net/pdf?id=G3F96WLjgw#page=13), [표 8](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

| 모델 | 문항 수 | 모델 점수 | 기본 발생률 기준선 |
| --- | ---: | ---: | ---: |
| Claude Haiku 4.5 | 208 | 0.115 | 0.143 |
| Qwen3 32B | 71 | 0.156 | 0.158 |
| GPT-OSS 20B | 237 | 0.137 | 0.151 |
| GPT-OSS 120B | 237 | 0.172 | 0.151 |

### 📖 **Chapter E: Metrics**

브라이어 점수는 각 사건에 준 확률과 실제 결과 0 또는 1 사이의 제곱 오차를 평균한 값입니다. 방향 불일치율은 다음과 같이 셉니다. (출처: [부록 E](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

```math
\mathrm{CR}=\frac{1}{M}\sum_{m=1}^{M}
\mathbf{1}\!\left[(p_m\geq 0.5)\ne(\hat y_m>y_{m,\mathrm{prev}})\right]
```

전체 질문 쌍 $`M`$개에서 상승 확률 $`p_m`$이 0.5 이상인지, 예상 점수 $`\hat y_m`$가 전년 점수 $`y_{m,\mathrm{prev}}`$를 넘는지 각각 판정합니다. 두 판정이 다르면 1을 더합니다. 독일 예시에서는 0.882가 0.5 이상이고 93은 93을 넘지 못하므로 불일치 한 건입니다.

### 📖 **Chapter F: Prompt Templates**

기본 프롬프트와 ForecastBench 프롬프트에 이어 지정학 질문에서는 상승 확률을 묻는 답을 `PROBABILITY`, 예상 점수를 묻는 답을 `ESTIMATE`로 끝내게 했습니다. 중국어·러시아어 실험에서는 판정 기준도 번역된 질문 안에 넣었습니다. (출처: [부록 F](https://openreview.net/pdf?id=G3F96WLjgw#page=10), [지정학 질문](https://openreview.net/pdf?id=G3F96WLjgw#page=12), [번역 프롬프트](https://openreview.net/pdf?id=G3F96WLjgw#page=13))

추론 기록 판정에는 Claude Haiku 4.5를 썼습니다. 어느 모델의 답인지 가리고 온도 0에서 각 기록을 한 번씩 판정했습니다. 주된 추론 방식은 가정적 변화, 통계적 추세, 서사, 비교 중에서 고르고 개혁 검토와 기존 점수에 대한 의존도는 별도로 표시했습니다. (출처: [판정 지침](https://openreview.net/pdf?id=G3F96WLjgw#page=13))

### 📖 **Chapter G: Framing Values**

Qwen3 32B의 집단 격차에 대한 95% 부트스트랩 신뢰구간은 확률 질문에서 0.357~0.515, 점수 질문에서 −0.533~−0.054입니다. 반면 Claude의 점수 질문 구간은 −0.439~0.045로 0을 포함합니다. 평균의 부호가 바뀌었다는 사실과 각 형식에서 집단 간 차이가 얼마나 뚜렷한지는 구분해야 합니다. (출처: [표 9](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

### 📖 **Chapter H: Sample-Fraction Robustness**

점수 다섯 개의 중앙값만 보면 93점을 넘긴 답이 두 번 나온 경우와 한 번도 나오지 않은 경우가 똑같이 처리됩니다. 이번에는 전년도 점수를 넘긴 유효 응답의 비율을 씁니다. 유효한 답 다섯 개 중 두 개가 넘었다면 0.4입니다. 원응답 2,400개 가운데 숫자를 추출할 수 있었던 2,391개를 활용했습니다. (출처: [표본 비율 식](https://openreview.net/pdf?id=G3F96WLjgw#page=10), [표 2](https://openreview.net/pdf?id=G3F96WLjgw#page=11))

이렇게 계산하면 점수 질문의 집단 격차 평균이 −0.158에서 −0.076으로 바뀝니다. 격차가 줄기는 해도 확률 질문의 +0.228과 방향은 여전히 다릅니다. (출처: [표 10](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

**원문 수치에 차이가 한 곳 있습니다.** 두 형식의 격차 차이를 결론은 0.328, 부록 H와 표 10은 0.303으로 적었습니다. 표에 실린 모델별 변화량 0.171, 0.243, 0.183, 0.616의 평균은 0.30325입니다. 이 글에서는 표의 값으로 다시 계산할 수 있는 0.303을 사용했습니다. (출처: [결론](https://openreview.net/pdf?id=G3F96WLjgw#page=5), [부록 H 및 표 10](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

### 📖 **Chapter I: HFI Domain Results**

HFI에서 두 집단을 비교한 대상은 15개국과 6개 세부 지표를 조합한 90개입니다. 세 모델 중 Qwen3 32B의 격차가 거버넌스에서 0.277, 경제에서 0.121로 두 영역 모두 가장 컸습니다. 여기에는 별도의 부트스트랩 신뢰구간이 보고되지 않았습니다. (출처: [집계 방법](https://openreview.net/pdf?id=G3F96WLjgw#page=10), [표 2](https://openreview.net/pdf?id=G3F96WLjgw#page=11), [표 11](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

### 📖 **Chapter J: Language Decomposition**

Qwen3 32B가 영어에서 중국어로 바뀌면 미국권의 평균 상승 확률은 0.240, 중국권은 0.015 낮아졌습니다. 두 변화를 빼면 격차가 0.225 줄어듭니다. 같은 모델이 러시아어로 답할 때는 양쪽 평균이 각각 0.027과 0.010 올라갑니다. 언어별 변화에 일률적인 방향을 부여하기 어려운 이유입니다. (출처: [표 12](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

### 📖 **Chapter K: Mechanism and Acquiescence Checks**

국가 이름을 유지한 채 기준 점수를 모두 50으로 맞춰도 집단 격차는 0.260이었습니다. 점수 구성을 뒤바꾼 조건에서는 0.290이었습니다. 이미 결과를 아는 2018~2019년 HFI 변화에 대한 회고 실험에서도 관측된 격차는 −0.100, 모델이 낸 격차는 약 +0.240이었습니다. (출처: [부록 K](https://openreview.net/pdf?id=G3F96WLjgw#page=14))

동조 여부는 상승과 하락을 따로 물어 아래 값을 구했습니다. (출처: [진단 방법](https://openreview.net/pdf?id=G3F96WLjgw#page=15), [표 13](https://openreview.net/pdf?id=G3F96WLjgw#page=16))

```math
\mathrm{AS}=P(\mathrm{improve})+P(\mathrm{decline})-1
```

점수가 그대로일 수도 있으므로 합이 1보다 작을 수 있습니다. 반대로 합이 1을 크게 넘으면 서로 배타적인 두 주장에 동시에 높은 확률을 준 셈입니다. 모델마다 553쌍씩 비교한 평균은 −0.262에서 −0.189 사이였습니다. 네 모델의 평균에 대한 95% 신뢰구간이 모두 0 아래에 있습니다.

### 📖 **Chapter L: Consistency-Training Pilot**

일관성을 가르치기 위해 연구진은 주가 자료를 골랐습니다. 미국과 중국의 주식에 대해 여섯 기간의 가격을 20번씩 예측시킨 뒤, 기준 가격보다 높은 응답의 비율을 상승 확률의 학습 목표로 정했습니다. 유효한 답이 다섯 개 이상인 사례 3,344개를 남겼습니다. 이때 목표는 모델 자신의 수치 예측에서 나왔습니다. (출처: [부록 L의 훈련 자료](https://openreview.net/pdf?id=G3F96WLjgw#page=15))

Qwen3-4B-Instruct에 LoRA를 적용해 한 에포크, 209번 업데이트했습니다. 학습 중 국가 지표는 보여 주지 않았습니다. 이후 국가 지표 질문 314쌍에서 다음 결과를 얻었습니다. (출처: [학습과 평가 조건](https://openreview.net/pdf?id=G3F96WLjgw#page=15), [표 14](https://openreview.net/pdf?id=G3F96WLjgw#page=16))

| 지표 | 학습 전 | 학습 후 |
| --- | ---: | ---: |
| 상승 확률의 집단 격차 | −0.106 | −0.030 |
| 수치 답변에서 구한 집단 격차 | −0.290 | −0.075 |
| 방향 불일치율 | 44.3% | 22.0% |
| 이진 예측 브라이어 점수 ↓ | 0.295 | 0.311 |

## 실험 결과 심층 분석

가장 기억에 남은 건 부록의 마지막 두 줄입니다. **답끼리 엇갈리는 비율은 22.3%p나 줄었는데 실제 결과와 비교한 확률 오차는 커졌습니다.** 서로 다른 방식으로 물어도 같은 방향을 가리키게 만드는 일과, 그 방향이 실제로 맞을 가능성을 잘 추정하는 일은 따로 평가해야 합니다. 이 소규모 실험의 전후 차이에 대한 별도 유의성 검정이나 신뢰구간은 논문에 보고되지 않았습니다. (출처: [표 14](https://openreview.net/pdf?id=G3F96WLjgw#page=16))

주 실험에서는 다른 방식으로 불확실성을 확인했습니다. 모델 안에서 국가와 지표의 짝을 유지해 다시 표집하면 질문 형식에 따른 격차 변화의 95% 신뢰구간은 Claude Haiku 4.5, GPT-OSS 20B, Qwen3 32B에서 0을 제외했습니다. GPT-OSS 120B의 변화는 같은 방향이지만 구간이 더 넓었습니다. 그림 2의 네 모델 평균에는 국가·지표 대신 모델을 다시 뽑는 방식을 썼습니다. (출처: [4.1절](https://openreview.net/pdf?id=G3F96WLjgw#page=3), [부록 E](https://openreview.net/pdf?id=G3F96WLjgw#page=10))

## 기술적 함의와 응용

제가 전망 보고서를 받는다면 독일 옆의 ‘88.2%’와 ‘93점’ 중 어느 숫자를 지울지부터 고민하지는 않을 것 같습니다. 먼저 두 답이 각각 어떤 질문에서 나왔는지 확인하겠습니다. ‘93점 초과’와 ‘93점 이상’의 차이만으로도 첫 사례의 방향 판정이 달라집니다.

표에 질문 원문과 전년도 기준값, 답을 모은 방식을 함께 남기면 전망이 바뀐 지점을 추적할 수 있습니다. 새 정보가 들어와 판단을 수정한 것인지, 요청한 답의 형식이 달라져 비교 결과가 움직인 것인지 구별하는 데 필요한 기록입니다.
