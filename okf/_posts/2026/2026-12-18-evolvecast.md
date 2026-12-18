---
type: "Paper Review"
title: "[Paper Review] EvolveCast — 새 소식을 들은 AI는 왜 전망을 조금만 바꿀까?"
description: "질문과 뉴스 1,613쌍을 활용한 EvolveCast 실험에서 언어 모델과 사람이 전망을 고치는 방향과 폭, 질문 형식에 따라 달라지는 일치율을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "NLP"
  - "딥러닝"
  - "머신러닝"
  - "Prompt Engineering"
resource: "https://openreview.net/pdf?id=8YeXiIc44s"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:04:42+09:00"
sources:
  - id: "openreview-8yexiic44s"
    resource: "https://openreview.net/pdf?id=8YeXiIc44s"
    title: "Do Language Models Update their Forecasts with New Information?"
    author: "Moy Yuan, Zifeng Ding, Andreas Vlachos"
    last_modified: "2026-06-12"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:04:42+09:00"
original_source_url: "https://openreview.net/pdf?id=8YeXiIc44s"
source_authors:
  - "Moy Yuan"
  - "Zifeng Ding"
  - "Andreas Vlachos"
source_document_sha256: "261743391a008b0a7b05df46987d9c68935f1c390997a805bcf9e78271701a46"
source_id: "openreview-8yexiic44s"
source_revision: "sha256:261743391a008b0a7b05df46987d9c68935f1c390997a805bcf9e78271701a46"
source_title: "Do Language Models Update their Forecasts with New Information?"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=8YeXiIc44s"
visual_sources:
  - path: "/img/reviews/2026/evolvecast/update.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=8YeXiIc44s#page=2"
    page: 2
    figure: 1
    caption: "같은 방향으로 움직여도 수정 폭은 다릅니다."
    attribution: "Yuan et al."
    license: "CC BY 4.0"
  - path: "/img/reviews/2026/evolvecast/confusion.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=8YeXiIc44s#page=10"
    page: 10
    figure: 4
    caption: "최신 기사와 누적 기사에서 세 모델의 방향 예측 비교"
    attribution: "Yuan et al."
    license: "CC BY 4.0"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/rfC8fX_d6bs"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=rfC8fX_d6bs">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

어제까지는 신제품이 올해 안에 나올 확률을 55%로 봤습니다. 오늘 회사 대표가 연내 대형 발표를 예고했습니다. 다시 물어보니 언어 모델은 60%로, 사람들은 70%로 전망을 올렸습니다. “출시될까요?”라고만 물으면 어제도 오늘도 양쪽 다 “예”입니다. **새 소식에 얼마나 마음이 바뀌었는지** 물어야 비로소 5%포인트와 15%포인트의 차이가 보입니다. 논문 그림 1에 나온 가상의 출시 사례입니다. (출처: [그림 1](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

ICML 2026 AI 예측 워크숍에서 Moy Yuan, Zifeng Ding, Andreas Vlachos가 발표한 EvolveCast는 사람들이 전망을 바꾸는 과정을 기준으로 삼습니다. 모델이 방향을 맞혔는지, 비슷한 폭으로 움직였는지, 새 정보를 읽은 뒤 사람들의 판단에 더 가까워졌는지를 따로 채점합니다. 이 세 질문은 같은 모델에 대해서도 답이 달라집니다. (출처: [워크숍 저자 목록](https://forecasting-workshop.github.io/papers.html), [익명 공개본 1~2절](https://openreview.net/pdf?id=8YeXiIc44s#page=1))

| 원문 | 읽으면서 확인할 질문 |
| --- | --- |
| 1. Introduction | 결과를 맞힌 모델이 중간에도 잘 판단했을까요? |
| 2. EvolveCast: Evaluation Formalization | 변화의 방향, 크기, 기준과의 거리를 어떻게 잴까요? |
| 3. EvolveCast Dataset Construction | 사람들의 전망과 어느 날짜의 뉴스를 짝지을까요? |
| 4. Experimental Setup | 모델이 말한 확률과 답변을 생성할 때의 확률은 어떻게 다를까요? |
| 5. Results | 방향만 물으면 어떨까요? 기사를 더 주면 어떨까요? |
| 6. Conclusion과 Impact Statement | 이 실험을 어디까지 해석할 수 있을까요? |
| 부록 A~G | 집필 과정, 재현성, 사례, 실험 설정, 오류 분포, 질문 형식, 추가 비교 |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 31번으로 소개한 논문입니다. (출처: [Do Language Models Update their Forecasts with New Information?](https://openreview.net/pdf?id=8YeXiIc44s#page=1))

## 핵심 기여와 혁신성

연말에 실제 제품이 나왔다고 해 보겠습니다. 연초부터 무조건 나온다고 한 사람은 결과를 맞혔습니다. 다만 당시 공개된 근거만으로 확신할 수 있었는지는 여전히 알기 어렵습니다. 저자들은 그 시점에 다른 예측자들이 얼마나 확신했는지로 이 빈칸을 채웁니다. (출처: [부록 D.3](https://openreview.net/pdf?id=8YeXiIc44s#page=9))

그 덕분에 예측기가 어느 단계에서 사람과 다른 답을 냈는지 살필 수 있습니다. 같은 기사를 두고 “출시 가능성이 올라갔다”는 말에는 동의하면서도, 막상 숫자를 요구하면 아주 조금만 올릴 수 있습니다. 방향을 바로 묻는 실험은 이 가능성을 따로 점검합니다. (출처: [5.1절과 표 3](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

## 기술적 세부사항

기사가 나오기 전과 후의 모델 점수를 각각 $`p_0`$, $`p_t`$로, 같은 두 시점의 사람 기준값을 $`h_0`$, $`h_t`$로 씁니다. 한 질문에서 두 쌍의 숫자를 얻으면 다음 세 가지를 계산할 수 있습니다. (출처: [2.1절](https://openreview.net/pdf?id=8YeXiIc44s#page=1), [2.2절](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

```math
\Delta p=p_t-p_0,\qquad \Delta h=h_t-h_0
```

| 보는 것 | 도입부 숫자를 그대로 쓴 계산 예시 | 해석 |
| --- | --- | --- |
| 방향 | +0.05와 +0.15 | 둘 다 상승 |
| 변화량의 제곱 오차 | (0.05 − 0.15)² = 0.01 | 모델이 기준보다 10%포인트 덜 올림 |
| 기준과의 제곱 거리 변화 | (0.60 − 0.70)² − (0.55 − 0.55)² = +0.01 | 처음에는 일치했지만 이후 멀어짐 |

마지막 두 값은 출발점이 같아서 우연히 같습니다. 모델이 처음부터 기준보다 높았다면 오히려 덜 올려야 두 값이 가까워질 수도 있습니다. 예시에서는 그림의 수치를 평가용 점수로 놓았습니다. 실제 실험에서는 커뮤니티 확률을 3.1절의 식으로 변환합니다.

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

기존 예측 연구에서도 모델에 뉴스를 읽히거나 날짜에 맞춰 추론하도록 훈련했습니다. 결과가 나온 다음 최종 답만 채점하면, 기사를 읽기 전부터 맞히던 답과 기사를 읽고 제대로 고친 답을 구분하기 어렵습니다. 저자들은 같은 질문을 두 번 묻고 그 사이에 정보를 하나 넣습니다. 이전에 사람들이 매긴 전망까지 보여 주는 조건도 별도로 둡니다. (출처: [1절](https://openreview.net/pdf?id=8YeXiIc44s#page=1))

![가상의 GPT-6 출시 질문에서 모델은 55%에서 60%로, 사람 기준은 55%에서 70%로 올렸습니다.]({{ '/img/reviews/2026/evolvecast/update.png' | relative_url }})

같은 방향으로 움직여도 수정 폭은 다릅니다. 점선은 이전 전망을 알려 주는 선택 조건입니다. (출처: [Yuan 외, 그림 1, PDF 2쪽 원문 발췌](https://openreview.net/pdf?id=8YeXiIc44s#page=2), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

### 📖 **Chapter 2: EvolveCast: Evaluation Formalization**

#### 2.1 같은 질문을 두 번 묻기

예·아니요로 답할 수 있는 질문 $`q`$에 새 정보 $`x_t`$가 들어오면 모델은 사건이 일어날 가능성 $`p_t=P(\mathrm{Yes}\mid q,x_t)`$를 다시 냅니다. 원래 값에서 이 값으로 얼마나 움직였는지가 평가 단위입니다. (출처: [2.1절](https://openreview.net/pdf?id=8YeXiIc44s#page=1))

#### 2.2 세 가지 채점 기준

방향 일치율(MDA)은 전체 $`N`$건 가운데 모델과 사람이 같은 방향을 선택한 비율입니다. 물결표는 미세한 변화를 걸러 낸 값입니다. 부호가 양수이면 상승, 음수이면 하락, 0이면 유지입니다. 대괄호 안의 조건이 맞을 때만 1점을 얻습니다. 각 방향을 얼마나 정확하게 잡아냈는지 보기 위해 정밀도와 재현율을 함께 반영하는 F1도 보고합니다. (출처: [2.2절 방향 일치도](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

```math
\mathrm{MDA}=\frac{1}{N}\sum_{i=1}^{N}
\mathbf{1}\left[\mathrm{sign}(\widetilde{\Delta p}_i)=
\mathrm{sign}(\widetilde{\Delta h}_i)\right]
```

다음은 각 질문에서 두 변화량의 차이를 제곱해 평균한 MSE입니다. 반대로 움직이면 차이가 더 커집니다. 상대적인 움직임을 비교할 때는 각자 변화량을 전후 두 값의 평균으로 나눠 $`\delta`$를 구하고 같은 계산을 합니다. 0.10에서 0.20으로 오른 경우와 0.80에서 0.90으로 오른 경우에 서로 다른 비중을 주는 방법입니다. (출처: [2.2절 변화량 오차](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

```math
\begin{aligned}
\mathrm{MSE} &= \frac1N\sum_i (\Delta p_i-\Delta h_i)^2,\\
\mathrm{SMSPE} &= \frac1N\sum_i (\delta_{p,i}-\delta_{h,i})^2.
\end{aligned}
```

마지막으로 기사 전후에 사람의 기준값에서 얼마나 멀리 떨어져 있었는지 비교합니다. 논문이 쓰는 브라이어 점수 변화량에서 **음수는 사람과 가까워졌다는 뜻**입니다. 식에 들어가는 비교 대상은 매 시점의 사람 기준값입니다. 실제 사건이 발생했는지를 나타내는 0이나 1은 여기 들어가지 않습니다. (출처: [2.2절 확신도 보정](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

```math
\Delta\mathrm{Brier}=\frac1N\sum_i
\left[(p_{t,i}-h_{t,i})^2-(p_{0,i}-h_{0,i})^2\right]
```

### 📖 **Chapter 3: EvolveCast Dataset Construction**

#### 3.1 사람들의 예측에서 기준값 얻기

Metaculus에서는 참가자들이 같은 질문에 대한 예측을 바꿀 수 있습니다. 연구진은 개별 예측이 최소 100건 모인 이진 질문을 고릅니다. 여기서 커뮤니티가 집계한 확률 $`P`$를 아래 식에 넣습니다. $`\sigma`$는 입력을 0과 1 사이로 옮기는 시그모이드 함수입니다. (출처: [3.1절](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

```math
h=\sigma\left(\frac{\ln P-\ln 0.5}{\ln 2}\right)
```

직접 넣어 보면 50%는 그대로 0.5가 됩니다. 25%와 100%는 괄호 안에서 각각 −1과 1이 되고, 변환 후 약 0.269와 0.731이 됩니다. 따라서 같은 방향으로 움직여도 원래 확률의 변화 폭과 점수의 변화 폭은 달라집니다. 저자들은 집계치에 플랫폼 특유의 편향이 섞일 수 있다고 보고, 여러 사람의 판단이 어떻게 움직였는지를 합리적인 수정의 대리 기준으로 삼습니다. (출처: [3.1절 정규화 식과 설명](https://openreview.net/pdf?id=8YeXiIc44s#page=2))

#### 3.2 댓글을 단서로 기사 찾기

연구진은 새 댓글이 달린 시점에서 거슬러 올라가 관련 기사를 찾습니다. 댓글과 기사 제목의 뜻이 가까울수록 높은 순위를 줍니다. 한 사건에도 여러 번 새 소식이 생기므로, 서로 다른 질문 203개에서 **질문과 기사 1,613쌍**이 나왔습니다. 같은 기사를 모든 참여자가 읽었는지를 조사한 설계와는 구분해서 읽을 필요가 있습니다. (출처: [3.2절](https://openreview.net/pdf?id=8YeXiIc44s#page=2), [부록 D.1](https://openreview.net/pdf?id=8YeXiIc44s#page=8))

### 📖 **Chapter 4: Experimental Setup**

#### 4.1 모델 선택

DeepSeek-R1의 추론 능력을 작은 모델에 옮긴 증류 모델 세 종류를 평가합니다. Qwen 계열은 1.5B와 7B, LLaMA 계열은 8B입니다. 각각에 대응하는 Qwen 2.5와 Llama 3.1 모델을 같은 규모에서 비교합니다. 이렇게 짝을 지어야 규모가 달라져 생기는 차이와 추론 훈련을 거친 뒤의 차이를 나눠 볼 수 있습니다. (출처: [4.1절](https://openreview.net/pdf?id=8YeXiIc44s#page=3))

#### 4.2 날짜 고정과 확신도 추출

2023년 10월 이후 올라온 질문을 대상으로 첫 질문일과 뉴스 발행일을 각각 ‘오늘’로 지정합니다. 첫 번째에는 질문만, 두 번째에는 기사도 보여 주고 지정일 이후의 일은 무시하라고 지시합니다. 저자들이 미래 정보의 영향을 줄이기 위해 사용한 절차입니다. (출처: [4.2절](https://openreview.net/pdf?id=8YeXiIc44s#page=3))

모델의 확신을 읽는 첫 방법은 가능성을 1~10점으로 말하게 하는 방식입니다. 다른 방법은 모델이 답을 생성하며 실제로 출력한 토큰에 매긴 확률의 평균을 구합니다. $`x`$는 입력이고 $`y_{\lt t}`$는 지금까지 나온 토큰, $`T`$는 생성한 토큰 수입니다. 이 평균은 모델이 스스로 뽑은 답을 얼마나 자연스럽게 이어 썼는지를 반영합니다. 사건이 일어날 확률과는 구분해야 하는 값입니다. (출처: [4.2절의 두 측정법](https://openreview.net/pdf?id=8YeXiIc44s#page=3), [부록 D.2](https://openreview.net/pdf?id=8YeXiIc44s#page=9))

```math
\hat p=\frac1T\sum_{t=1}^{T}P(y_t\mid y_{\lt t},x)
```

### 📖 **Chapter 5: Results**

추론 훈련을 거친 세 모델은 같은 규모의 비교 모델보다 방향을 더 자주 맞혔습니다. 두 측정법 중 어느 하나가 뚜렷하게 우월하다고 보기는 어렵다는 것이 저자들의 해석입니다. 직접 매긴 점수는 50% 부근에 몰리는 경향이 있고, 토큰 확률은 입력 길이와 생성 설정에 민감합니다. 모델이 사전학습에서 얻은 지식에 무게를 너무 많이 둔다는 설명도 제시합니다. 이 설명은 관찰된 보수성을 해석한 가설입니다. (출처: [표 1과 5절](https://openreview.net/pdf?id=8YeXiIc44s#page=3), [5절 계속](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

#### 5.1 숫자를 생략하고 방향만 물으면

최신 기사 한 건을 제시한 R1 LLaMA-8B에서 두 점수를 빼서 방향을 계산하면 사람과 33.60% 일치했습니다. 같은 모델에 상승·하락·유지 중 하나만 고르게 하면 49.23%였습니다. **15.63%포인트** 차이입니다. 뉴스에서 방향을 짐작할 단서를 읽어 내더라도, 그 판단을 두 번의 일관된 확률 추정으로 표현하기는 더 어렵다는 해석입니다. (출처: [표 2·3과 5.1절](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

#### 5.2 기사 한 건과 그동안의 모든 기사

첫 질문일부터 해당 시점까지 기사를 순서대로 모두 붙이면 어떨까요? 아래는 모델이 직접 점수를 매긴 조건과 방향만 답한 조건에서의 MDA입니다. (출처: [표 2·3](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

| R1 증류 모델 | 점수로 계산, 최신 | 점수로 계산, 누적 | 방향 질문, 최신 | 방향 질문, 누적 |
| --- | ---: | ---: | ---: | ---: |
| Qwen-1.5B | 25.29% | 25.54% | 35.21% | 36.20% |
| Qwen-7B | 35.34% | 32.36% | 46.75% | 43.14% |
| LLaMA-8B | 33.60% | 30.13% | 49.23% | 43.89% |

작은 모델은 두 경우 모두 소폭 올랐습니다. 큰 두 모델에서는 둘 다 내려갔습니다. 저자들은 오래된 정보와 최신 신호에 적절히 다른 무게를 주기 어렵고, 이력이 길어지면서 사람이 판단을 유지한 때에도 모델이 움직인다는 점을 짚습니다. (출처: [5.2절](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

### 📖 **Chapter 6: Conclusion**

저자들은 시험한 모델들이 사람이 움직인 방향을 일부 포착해도 확신도의 수정 폭은 충분하지 않다고 결론 내립니다. 이 대목은 기사에서 필요한 정보를 찾는 능력과 그 정보에 따라 전망을 수정하는 능력을 각각 평가해야 한다는 뜻으로 읽힙니다. (출처: [6절](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

### 📖 **Chapter 6 이후: Impact Statement**

공개된 질문과 기사 제목 등 짧은 발췌를 사용했습니다. 정치와 경제, 보건 분야의 의사결정에 영향을 줄 수 있으므로 저자들은 실험에서 얻은 전망의 용도를 모델 행동 진단으로 한정합니다. 이어 선행 연구의 참고문헌이 실립니다. (출처: [영향 진술과 참고문헌](https://openreview.net/pdf?id=8YeXiIc44s#page=5))

### 📖 **Chapter A: The Use of Large Language Models**

저자들은 문장과 구성을 다듬고 프롬프트 초안을 만드는 데 언어 모델을 사용했다고 밝힙니다. 연구자가 프롬프트를 검토하고 시험한 뒤 조정했습니다. (출처: [부록 A](https://openreview.net/pdf?id=8YeXiIc44s#page=7))

### 📖 **Chapter B: Reproducibility Statement**

검색 순위가 달라지면 나중에 같은 기사를 얻는다는 보장이 없습니다. 이 때문에 저자들은 이미 짝지어 놓은 자료와 코드를 보충 자료로 제공한다고 설명합니다. 이 리뷰에서는 공개 PDF의 실험 결과를 대조했고 코드 실행은 따로 하지 않았습니다. (출처: [부록 B](https://openreview.net/pdf?id=8YeXiIc44s#page=7))

### 📖 **Chapter C: Example Metaculus Questions**

미국 상원이 2029년 1월 3일 전에 필리버스터를 약화하거나 폐지할지를 묻는 예입니다. 그림 2는 시간에 따라 움직이는 집단 전망이고 그림 3은 마지막 시점에 개별 전망들이 얼마나 흩어져 있는지를 보여 줍니다. EvolveCast가 관심을 두는 쪽은 앞의 시계열에서 두 날짜 사이의 움직임입니다. (출처: [부록 C, 그림 2·3](https://openreview.net/pdf?id=8YeXiIc44s#page=7))

### 📖 **Chapter D: Experimental Details**

**D.1 구현 조건.** 샘플링 온도는 0.6, top-p는 0.95입니다. 직접 점수를 묻는 실험은 최대 1,024토큰, 토큰 확률을 읽는 실험은 최대 2,048토큰을 생성합니다. JSON 형식이 틀리면 최저점을 줍니다. 뉴스 검색에서는 봇과 20자 미만 댓글을 빼고, 댓글 직전 일주일 동안의 기사 최대 100건에서 의미가 가장 가까운 제목 한 건을 고릅니다. (출처: [부록 D.1 시작](https://openreview.net/pdf?id=8YeXiIc44s#page=7), [세부 설정](https://openreview.net/pdf?id=8YeXiIc44s#page=8))

**D.2 질문 형식.** 질문, 날짜와 뉴스, 출력 지시를 나눠 씁니다. 직접 점수를 요청할 때는 1점을 0.1로, 10점을 1.0으로 바꿉니다. 다만 5점의 문구는 D.1에서 ‘약간 가능성이 낮음’, D.2 예시에서는 ‘반반’으로 적혀 있습니다. (출처: [부록 D.1~D.2](https://openreview.net/pdf?id=8YeXiIc44s#page=8))

**D.3 채점 규칙.** 실제로 맞힐지와 당시 근거에 비춰 적절한 확신이었는지를 구분합니다. 같은 맥락에서 답이 고정된 추론 문제와도 차이가 납니다. 미세한 변화를 걸러 내는 문턱은 D.1에서 직접 점수 0, 토큰 확률 0.05로 적었지만 D.3에서는 모든 변화량에 0.05를 쓴다고 적었습니다. 두 설명이 달라 여기서는 표에 보고된 방향 일치율을 그대로 사용했습니다. (출처: [부록 D.1](https://openreview.net/pdf?id=8YeXiIc44s#page=8), [부록 D.3](https://openreview.net/pdf?id=8YeXiIc44s#page=9))

판정 기준이 바뀌거나 모호한 질문은 걸러 냈습니다. 무작위로 뽑은 20쌍 가운데 18쌍은 질문이 올라온 뒤 나온 관련 기사였습니다. 이 90%의 분모는 수작업으로 점검한 20건입니다. 연구진은 모델의 규모와 계열을 맞추고 질문별로 기준 날짜를 지정해 비교 조건을 통제했습니다. (출처: [부록 D.3의 검증과 모델 선정](https://openreview.net/pdf?id=8YeXiIc44s#page=10))

### 📖 **Chapter E: Additional Visualizations**

**E.1 오답이 몰리는 곳.** 아래 그림은 사람의 방향이 같았던 사례끼리 모아 모델이 어떤 답을 했는지 보여 줍니다. 각 열을 위에서 아래로 읽으면 반올림을 감안해 합이 100%입니다. (출처: [부록 E.1](https://openreview.net/pdf?id=8YeXiIc44s#page=10))

![위쪽은 최신 기사, 아래쪽은 누적 기사일 때 세 모델이 사람의 상승·하락·유지 판단에 어떻게 응답했는지 보여 주는 혼동행렬입니다.]({{ '/img/reviews/2026/evolvecast/confusion.png' | relative_url }})

왼쪽부터 Qwen-1.5B, Qwen-7B, LLaMA-8B의 응답 분포입니다. (출처: [Yuan 외, 그림 4, PDF 10쪽 원문 발췌](https://openreview.net/pdf?id=8YeXiIc44s#page=10), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**E.2 누적 조건에서 바뀐 비율.** 가운데 열의 (b)와 (e)에서 맨 오른쪽 ‘True Still’을 보겠습니다. 사람들이 판단을 유지했을 때 Qwen-7B도 유지한 비율은 36.0%에서 30.9%로 줄고, 올려야 한다고 답한 비율은 36.4%에서 44.4%로 늘었습니다. 그림 5는 이 차이만 따로 보여 줍니다. (출처: [그림 4](https://openreview.net/pdf?id=8YeXiIc44s#page=10), [그림 5](https://openreview.net/pdf?id=8YeXiIc44s#page=11))

**E.3 방향을 바로 묻는 경우.** 작은 모델은 상승을 과하게 고릅니다. 반면 큰 두 모델은 최신 기사만 봤을 때 유지에 쏠리고, 이력을 함께 줬을 때 상승을 더 자주 골랐다고 저자들은 설명합니다. (출처: [그림 6과 부록 E.3](https://openreview.net/pdf?id=8YeXiIc44s#page=11))

### 📖 **Chapter F: Direct Directional Prompting Template**

예측 대상과 기준일, 기사를 알려 준 뒤 사건 발생 가능성이 올라가는지, 내려가는지, 그대로인지 한 번 묻습니다. 결과의 `trend` 필드만 읽으면 됩니다. 이 형식에서는 ‘얼마나’에 해당하는 숫자가 아예 없으므로 표 3에는 변화량 오차도 없습니다. (출처: [부록 F](https://openreview.net/pdf?id=8YeXiIc44s#page=12))

### 📖 **Chapter G: Additional Ablations**

**G.1~G.2 여러 답을 뜻에 따라 묶기.** 같은 질문에 답을 여러 번 생성하고 문장 임베딩의 코사인 유사도로 묶습니다. 각 묶음 안에서 답변별 평균 토큰 확률을 합하고 전체 묶음의 합으로 나눕니다. 이진 질문은 대개 ‘예’와 ‘아니요’ 두 묶음으로 돌아옵니다. R1 Qwen-1.5B의 최신 기사 조건에서 표 4의 방향 일치율은 묶기 전 0.252, 묶은 뒤 0.247입니다. 누적 조건은 두 방식 모두 0.259입니다. (출처: [부록 G.1~G.2](https://openreview.net/pdf?id=8YeXiIc44s#page=12), [표 4와 그림 7](https://openreview.net/pdf?id=8YeXiIc44s#page=13))

**G.3 사람의 전망까지 알려 주기.** 해당 시점의 집단 전망을 입력에 추가하면 R1 LLaMA-8B의 최신 기사 조건에서 직접 점수로 계산한 방향 일치율은 30.7%, 방향만 물은 경우는 48.7%였습니다. 전망을 보여 주기 전 수치인 33.60%, 49.23%와 비교해도 개선이 보이지 않습니다. (출처: [부록 G.3](https://openreview.net/pdf?id=8YeXiIc44s#page=13), [표 5](https://openreview.net/pdf?id=8YeXiIc44s#page=14), [표 2·3](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

## 실험 결과 심층 분석

직접 점수를 매긴 표 1에서 같은 계열끼리 비교했습니다. MDA는 높을수록, 변화량 MSE와 브라이어 점수 변화량은 낮을수록 사람의 판단에 더 잘 맞습니다. (출처: [표 1 상단](https://openreview.net/pdf?id=8YeXiIc44s#page=3))

| 모델 | MDA | 변화량 MSE | 브라이어 점수 변화량 |
| --- | ---: | ---: | ---: |
| Qwen-2.5 1.5B | 0.2372 | 0.0262 | +0.0238 |
| R1 Qwen-1.5B | 0.2529 | 0.0258 | +0.0232 |
| Qwen-2.5 7B | 0.2603 | 0.0256 | +0.0231 |
| R1 Qwen-7B | 0.3534 | 0.0232 | +0.0210 |
| LLaMA-3.1 8B | 0.2199 | 0.0267 | +0.0244 |
| R1 LLaMA-8B | 0.3360 | 0.0237 | +0.0214 |

여기서 가장 눈에 띄는 값은 마지막 열의 부호입니다. R1 Qwen-7B는 여섯 모델 중 변화량 오차가 가장 작아도 뉴스를 읽은 뒤 사람 기준과의 제곱 거리가 평균 0.0210 커졌습니다. 토큰 확률 방식에서도 이 모델의 MDA는 0.3440, 브라이어 점수 변화량은 +0.0217입니다. 어느 방식이든 표 1의 모든 변화량이 마지막 열에서 양수입니다. 이 수치는 사건의 실제 발생 여부를 맞힐 능력이 나빠졌다는 뜻으로 해석할 수 없습니다. (출처: [표 1 전체](https://openreview.net/pdf?id=8YeXiIc44s#page=3))

표 1과 표 2에서 R1 LLaMA-8B의 직접 점수 조건에 적힌 오차 값은 일부 다릅니다. 위 표는 표 1을 따랐고 기사 수 비교에는 양쪽 표에서 일치하는 방향 일치율을 썼습니다. 논문은 방향만 물을 때의 향상을 강조하지만, 차이에 대한 유의성 검정 결과와 신뢰구간은 논문에 보고되지 않았습니다. (출처: [표 1](https://openreview.net/pdf?id=8YeXiIc44s#page=3), [표 2·3](https://openreview.net/pdf?id=8YeXiIc44s#page=4))

## 기술적 함의와 응용

예측 도구에서 제가 먼저 보고 싶은 것은 지난주와 같은 ‘출시 예상’ 표시 옆에 붙을 **수정 이력**입니다. 어떤 기사가 들어왔는지, 그 기사로 가능성이 높아졌는지, 그 결과 55%를 몇 퍼센트까지 올렸는지 순서대로 남기는 겁니다.

이렇게 기록하면 방향은 같은데 폭이 작은 경우와, 사람들은 그대로인데 모델만 움직인 경우를 나눠 볼 수 있습니다. 처음 사례에서 모델과 사람이 모두 ‘예’라고 대답했다는 사실만 남겼다면 사라졌을 차이입니다.
