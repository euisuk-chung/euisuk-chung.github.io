---
type: "Paper Review"
title: "[Paper Review] 같은 질문에 28%와 83%, BLF는 어떤 근거로 예측을 바꿨을까?"
description: "BLF가 검색할 때마다 근거와 확률을 갱신하는 과정을 따라가며, 다섯 시행의 집계와 출처별 보정이 예측 점수에 미친 영향을 살펴봅니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "AI Agent"
  - "머신러닝"
  - "NLP"
  - "수학"
resource: "https://openreview.net/pdf?id=Iw4jKx6hIx"
generated:
  by: "process:blog-review"
  at: "2026-12-18T12:07:23+09:00"
sources:
  - id: "openreview-iw4jkx6hix"
    resource: "https://openreview.net/pdf?id=Iw4jKx6hIx"
    title: "Agentic Forecasting using Sequential Bayesian Updating of Linguistic Beliefs"
    author: "Kevin Murphy"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T12:07:23+09:00"
original_source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx"
source_authors:
  - "Kevin Murphy"
source_document_sha256: "131f522a96dc738495e4cdacb48e691137b848c8291fb26914c6191aafa31e6a"
source_id: "openreview-iw4jkx6hix"
source_revision: "sha256:131f522a96dc738495e4cdacb48e691137b848c8291fb26914c6191aafa31e6a"
source_title: "Agentic Forecasting using Sequential Bayesian Updating of Linguistic Beliefs"
source_type: "paper"
source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx"
visual_sources:
  - path: "/img/reviews/2026/bayesian-linguistic-forecaster/compare.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx#page=3"
    page: 3
    figure: "Figure 1"
    caption: "전체·시장·데이터 문항의 브라이어 지수. Kevin Murphy, 그림 1, PDF 3쪽. CC BY 4.0, 원문 발췌, 번역 없음."
  - path: "/img/reviews/2026/bayesian-linguistic-forecaster/ablation.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx#page=3"
    page: 3
    figure: "Figure 2"
    caption: "시장 전망 유무에 따른 구성 요소별 효과. Kevin Murphy, 그림 2, PDF 3쪽. CC BY 4.0, 원문 발췌, 번역 없음."
  - path: "/img/reviews/2026/bayesian-linguistic-forecaster/atlas.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx#page=4"
    page: 4
    figure: "Figure 3"
    caption: "WorldAtlas 질문의 다섯 가지 확률 경로. Kevin Murphy, 그림 3, PDF 4쪽. CC BY 4.0, 원문 발췌, 번역 없음."
  - path: "/img/reviews/2026/bayesian-linguistic-forecaster/tools.png"
    kind: "paper-figure"
    source_url: "https://openreview.net/pdf?id=Iw4jKx6hIx#page=4"
    page: 4
    figure: "Figure 4"
    caption: "첫 시행에서의 출처별 평균 도구 호출 횟수. Kevin Murphy, 그림 4, PDF 4쪽. CC BY 4.0, 원문 발췌, 번역 없음."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/dBig-Oi-Xdk"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=dBig-Oi-Xdk">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

“2025년 7월 1일 전에 WorldAtlas.com 지도에 ‘Gulf of America’라는 이름이 표시될까?” 이 문제를 다섯 번 풀게 했더니 한 번은 28%, 또 한 번은 83%가 나왔습니다. 무엇을 찾아봤길래 같은 모델의 답이 이렇게 갈렸을까요? (출처: [그림 3](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

28%를 낸 쪽이 막판에 알아낸 사실이 재미있습니다. WorldAtlas는 구글 지도를 실시간으로 불러오는 대신 미리 만들어 둔 지도 이미지를 쓰고 있었습니다. 다른 지도에서 이름이 바뀌어도 이 사이트의 그림까지 바뀌려면 별도의 작업이 필요하겠죠. 어떤 자료를 찾았는지에 따라 **다음에 확인해야 할 질문**까지 달라집니다. 이런 변화를 예측 확률과 함께 기록하는 시스템이 Bayesian Linguistic Forecaster, 줄여서 BLF입니다. (출처: [3절 Belief evolution](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3))

이 글은 **ICML 2026 예측 워크숍에서 공개한 7쪽짜리 논문**을 기준으로 합니다. PDF에는 저자명이 익명으로 표시돼 있어 Kevin Murphy의 이름과 구두 발표 여부는 워크숍 명단에서 확인했습니다. (출처: [워크숍 구두 발표 목록](https://forecasting-workshop.github.io/papers.html), [공개본](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1))

| 원문 순서 | 살펴볼 질문 |
| --- | --- |
| 1. Introduction | 검색할 때마다 무엇을 남길까? |
| 2. Method | 근거를 갱신하고, 다섯 결과를 합치고, 출처별로 보정하는 방법은? |
| 3. Experiments and Results | 시장 참여자들의 전망을 이미 알고 있어도 나아질까? |
| 4. Related Work | 검색과 추론을 연결하는 방법이 어떻게 달라졌을까? |
| 5. Conclusion 및 Impact Statement | 이번 결과를 어디까지 적용할 수 있을까? |
| 부록 A·B | 집계식과 시간 누수 방지 절차, 비교 실험 설계는? |

[ICML 2026 예측 워크숍 84편 정리](https://euisuk-chung.github.io/2026/12/18/icml-forecasting-workshop/)에서 1번으로 소개한 BLF입니다. 앞 글에서 인용한 arXiv v1의 표 1에는 전체 Brier Index가 83.5로, 이번에 읽은 워크숍판 표 1에는 73.3으로 실려 있습니다. 판본별 보고값이므로 시간에 따른 성능 변화로 해석할 수는 없습니다. (출처: [워크숍판 표 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [arXiv v1 표 1](https://arxiv.org/pdf/2604.18576v1))

## 핵심 기여와 혁신성

검색어를 한꺼번에 여러 개 던지는 방식은 빠르지만 첫 검색에서 발견한 의문을 두 번째 검색에 반영하기 어렵습니다. 순서대로 검색해도 자료만 길게 쌓아 두면 어떤 근거 때문에 확률을 바꿨는지 확인하기가 쉽지 않습니다. BLF는 현재 확률, 지지 근거, 반대 근거, 아직 풀리지 않은 질문을 한데 묶어 다음 검색을 고릅니다. (출처: [1절](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1), [2절 Belief state](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

그렇게 해도 처음에 어떤 자료를 찾았는지에 따라 예측은 흔들립니다. 그래서 같은 문제를 독립적으로 다섯 번 풀고, 의견이 크게 갈리면 과거 발생 빈도 같은 출발점에 더 무게를 둡니다. 마지막에는 질문의 출처에 따라 확률을 조정합니다. 이 세 단계의 효과를 나눠 볼 수 있다는 점이 저는 특히 유용했습니다. (출처: [그림 2](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [부록 A](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

## 기술적 세부사항

실험에서 쓰는 점수부터 짚어보겠습니다. 결과가 ‘예’이면 1, ‘아니요’이면 0입니다. 예측 확률 $`p_i`$와 실제 결과 $`y_i`$의 차이를 제곱해 평균한 값이 브라이어 점수(BS)입니다. 논문은 이를 브라이어 지수(BI)로 바꿔 표시합니다. (출처: [3절 Setup](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

```math
\mathrm{BS}=\frac{1}{n}\sum_{i=1}^{n}(p_i-y_i)^2,\qquad
\mathrm{BI}=100\left(1-\sqrt{\mathrm{BS}}\right)
```

모든 문제에 50%라고 답하면 매번 제곱 오차가 0.25이므로 BI는 50입니다. 앞서 살펴본 지도 문제의 실제 결과는 ‘아니요’였습니다. 28%의 제곱 오차는 0.0784, 83%의 제곱 오차는 0.6889입니다. 확신을 크게 실은 오답이 그만큼 더 비쌉니다. **BI 73.3은 정답률 73.3%로 읽을 수 없습니다.** (출처: [표 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [그림 3](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

제목에 베이즈라는 말이 들어갑니다. 새 증거를 관찰할 때마다 기존 판단을 고쳐 쓴다는 발상에서 온 이름입니다. 여기서 주의할 점이 있습니다. 증거가 어느 가설에서 얼마나 자주 나올지 계산해 베이즈 정리에 대입하는 과정은 없습니다. **언어 모델이 이전 기록을 읽고 다음 확률과 설명을 씁니다.** 저자도 이 과정을 베이즈 *방식*의 갱신이라고 부르며, 확률이 수학적으로 일관되리라는 보장은 없다고 밝힙니다. (출처: [1절 Linguistic belief states](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1))

여기에 독립 시행 다섯 번을 합치는 집계와, 예측한 확률을 실제 발생 빈도에 맞추는 보정이 더해집니다. 특히 어떤 출처에서는 ‘예’라는 답이 원래 드물 수 있습니다. 이때 낮은 확률을 전부 과소평가로 여기고 50% 쪽으로 당기면 오히려 잘 맞던 전망을 망칠 수 있습니다. 출처별 보정을 따로 두는 이유입니다. (출처: [1절 Hierarchical calibration](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1))

마지막으로 저자는 과거 문제를 지금 다시 풀 때 생기는 두 가지 문제를 짚습니다. 검색하다가 정답을 미리 봤을 수 있고, 비교 대상이 우연히 더 쉬운 문제를 받았을 수도 있습니다. 각각 시간 제한을 둔 검색과 같은 문항끼리의 비교로 다룹니다. (출처: [1절 실험 기여](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1), [부록 A·B](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

### 📖 **Chapter 2: Method**

**지금까지의 판단을 저장하는 방법**

기본 조합은 Gemini-3.1-Pro와 Brave 검색입니다. 매 단계에서 모델은 지금까지의 대화 기록 $`m_{t-1}`$을 읽고 다음 행동 $`a_t`$와 갱신한 판단 기록 $`b_t`$를 한 번에 생성합니다. 원문은 이 기록을 *belief state*라고 부릅니다. (출처: [2절과 알고리즘 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

```math
(a_t,b_t)=\mathrm{LLM}(m_{t-1})
```

비교 대상인 NoBel도 순서대로 검색할 수 있습니다. 다만 매번 확률과 근거를 정해진 칸에 정리하지 않고 도구의 응답을 그대로 쌓습니다. 또 다른 비교군인 Batch는 병렬로 검색한 뒤 마지막에 한 번 추론합니다. 따라서 BLF와 NoBel을 비교할 때는 순차 검색을 허용한 상태에서 판단 기록이 주는 효과를 볼 수 있습니다. (출처: [2절 Belief state](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

**한 단계 안에서 먼저 일어나는 일**

에이전트는 검색, 페이지 내용 요약, 주소 조회, 출처 전용 데이터 조회, 확률 제출 중 다음 행동을 정합니다. 문항 유형에 따라 쓸 수 있는 도구가 달라집니다. 다음은 원문 알고리즘 1을 읽기 쉽게 옮긴 의사코드입니다. (출처: [알고리즘 1과 Agent loop and tools](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

```text
입력: 질문, 예측 기준일, 최대 단계 수 10
기록 ← 질문과 초기 확률 0.5
최대 10회 반복
    행동, 판단 ← 언어 모델이 지금까지의 기록을 읽고 생성
    행동이 제출이면 제출 확률을 0.05~0.95로 제한해 반환
    관측 ← 기준일을 적용해 도구 실행
    웹 검색이면 관측에서 기준일 이후 정보를 한 번 더 검사
    기록에 행동, 관측, 판단 추가
끝까지 제출하지 않으면 마지막 판단의 확률로 강제 제출
```

이 순서대로라면 방금 실행한 도구의 결과는 다음번 모델 호출에 들어갑니다. 9단계에서 새 자료를 발견한 에이전트가 10단계에 확률을 바꾸는 이유를 여기서 읽을 수 있습니다. 시장 문항에는 시장 참여자들의 전망을 반영한 가격을 프롬프트에 제공하고, 데이터 문항에는 출처별 과거 발생 빈도를 활용합니다. (출처: [알고리즘 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [그림 3](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

**다섯 확률을 합치고 출처에 맞춰 보정하기**

확률을 그대로 평균할 수도 있지만 BLF는 사건이 일어날 확률을 일어나지 않을 확률로 나눈 뒤 로그를 취합니다. 이 값을 로짓이라고 합니다. 로짓 0은 확률 50%이고, 양수이면 50%보다 높고, 음수이면 낮습니다. (출처: [2절 Multi-trial aggregation](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2))

로짓을 평균한 뒤에는 다섯 값이 얼마나 흩어졌는지 봅니다. 크게 흩어졌다면 평균 로짓의 영향력을 낮춥니다. 그다음 전체 문항에 공통된 보정과 출처마다 다른 보정을 적용합니다. 앞 단계는 **같은 질문을 다시 풀 때의 흔들림**을, 뒤 단계는 **여러 문제에서 반복되는 편향**을 다룹니다. (출처: [2절 Hierarchical calibration](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [부록 A](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

### 📖 **Chapter 3: Experiments and Results**

**실험 구성과 외부 시스템 비교**

ForecastBench의 두 출제 묶음은 2025년 10월 26일과 11월 9일에 해당합니다. 각 묶음에 시장 문항 100개와 데이터 문항 100개가 있습니다. 시장 문제는 한 번 판정되지만 데이터 문제는 여러 시점에 대해 답을 확인하므로, 서로 다른 질문 400개에서 이진 판정 791건이 나왔습니다. 저자는 지식 기준일과 이미 판정된 문항 수, 공개 시스템과 비교 가능한 문항 수를 고려해 두 날짜를 골랐습니다. (출처: [3절 Setup](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [부록 B Datasets](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

![전체·시장·데이터 문항을 나눠 BLF, 외부 시스템과 기준선의 브라이어 지수를 비교한 그래프입니다.]({{ '/img/reviews/2026/bayesian-linguistic-forecaster/compare.png' | relative_url }})

파랑은 전체, 주황은 시장, 초록은 데이터 문항입니다. 세로선은 95% 부트스트랩 신뢰구간입니다. (출처: [Kevin Murphy, 그림 1, PDF 3쪽 원문 발췌](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

| 방식 | 시장 BI | 데이터 BI | 전체 BI | 제출 범위 |
| --- | --- | --- | --- | --- |
| BLF (Pro) | 83.8 | 62.7 | 73.3 | A와 B |
| Cassi | 82.0 | 59.6 | 70.8 | A와 B |
| GPT-5 제로샷 | 80.4 | 60.1 | 70.2 | A와 B |
| Grok | 79.5 | 61.4 | 70.5 | A만 |
| Foresight | 81.0 | 57.6 | 69.3 | B만 |
| 시장 전망과 과거 빈도 | 81.5 | 58.3 | 69.9 | A와 B |

BLF가 세 열 모두에서 가장 높은 점수를 기록했습니다. 그런데 Grok은 A에만 참여했습니다. A에서 BLF는 71.9이므로 같은 묶음에서 비교한 두 시스템의 차이는 1.4점입니다. 두 묶음 전체의 73.3에서 Grok의 70.5를 빼면 서로 다른 문항이 섞입니다. 짝지어 비교한 결과는 $`p=0.51`$로 통계적으로 유의하지 않았습니다. Cassi, GPT-5, Foresight와의 전체 문항 비교에서는 유의한 차이를 보였습니다. (출처: [3절 Comparison to SOTA](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [표 1 상단](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3))

**어떤 요소가 얼마나 기여했을까**

![시장 전망을 주지 않은 왼쪽과 제공한 오른쪽에서 모델별로 보정, 판단 기록, 집계를 차례로 추가한 결과입니다.]({{ '/img/reviews/2026/bayesian-linguistic-forecaster/ablation.png' | relative_url }})

왼쪽은 시장 전망 없이, 오른쪽은 시장 전망을 제공한 조건입니다. 맨 아래 막대가 누적 효과입니다. (출처: [Kevin Murphy, 그림 2, PDF 3쪽 원문 발췌](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

Kimi K2.5의 결과는 어디서부터 차이를 재는지 살펴볼 만합니다. **이미 보정을 마친 NoBel**에서 전체 BLF로 옮겨 가면 시장 전망이 없을 때 64.4에서 70.2로, 있을 때 65.8에서 72.0으로 올랐습니다. 각각 5.8점과 6.2점입니다. 그림 2의 맨 아래 막대는 보정조차 하지 않은 NoBel부터 시작하므로 증가 폭이 더 큽니다. (출처: [3절과 그림 2](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3))

Pro와 Flash에서도 유의한 개선이 관찰됐습니다. 한편 Sonnet과 GPT-5에서는 전체 구성을 더했을 때의 개선이 통계적으로 유의하지 않았습니다. 같은 도구를 붙여도 시작점의 성능에 따라 남은 개선 여지가 달랐습니다. (출처: [3절 Component ablation](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [부록 B](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

**지도 문제에서 벌어진 일**

![주황색 시행은 9단계까지 약 65%를 유지하다가 마지막에 28%로 떨어지고, 빨간색 시행은 83%에서 끝납니다.]({{ '/img/reviews/2026/bayesian-linguistic-forecaster/atlas.png' | relative_url }})

다섯 경로는 모두 50%에서 출발했습니다. 가로 점선은 최종 확률의 산술평균인 약 57%입니다. (출처: [Kevin Murphy, 그림 3, PDF 4쪽 원문 발췌](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

도입부에서 본 문제는 초기 개발에 쓴 Metaculus AIBQ2 사례입니다. 1단계에서 다섯 시행이 모두 가능성을 낮췄지만 이후 방향이 달라집니다. 주황색 시행은 9단계에서 정적 지도에 관한 단서를 발견했고 마지막에 확률을 28%로 내렸습니다. 다섯 최종값은 62%, 28%, 41%, 83%, 73%입니다. 산술평균은 57.4%입니다. 이 값은 이후 수축과 보정까지 적용한 BLF의 최종 제출값과 구분해야 합니다. (출처: [3절 Belief evolution](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [그림 3](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

**어떤 도구를 불렀을까**

![Polymarket·Manifold 등에서는 웹 검색을 주로 사용했고 DBnomics의 기온 문제에서는 언어 모델을 거치지 않았습니다.]({{ '/img/reviews/2026/bayesian-linguistic-forecaster/tools.png' | relative_url }})

첫 번째 시행에서 측정한 문항당 도구 호출 횟수입니다. 파란색은 웹 검색입니다. (출처: [Kevin Murphy, 그림 4, PDF 4쪽 원문 발췌](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

웹 검색에 더해 시장 정보, 위키백과의 특정 절, 시계열을 가져오는 도구가 선택적으로 쓰입니다. 특히 DBnomics의 기온 비교 문제는 언어 모델이 잘 풀지 못해 과거 기온에서 비슷한 경우를 찾는 최근접 이웃(KNN) 모델에 넘겼습니다. 그림에서 DBnomics 막대가 비어 있는 이유입니다. Polymarket은 본문에 문항당 약 5.5회로 적혀 있고, 첫 시행을 그린 그림 4의 가로축은 5에서 끝납니다. 그림만으로 5.5회를 확인하기는 어렵습니다. (출처: [3절 Tool usage](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [그림 4와 이어지는 본문](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

### 📖 **Chapter 4: Related Work**

저자는 결과가 계속 새로 들어오는 ForecastBench, 시점 누수와 추론을 따로 평가하는 벤치마크, 서술형 답을 요구하는 문제를 차례로 소개합니다. 이미 일어난 일을 대상으로 예측을 시험할 때는 후일의 정보가 섞일 수 있다는 점이 여러 연구의 공통 관심사입니다. (출처: [4절 Benchmarks](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

AIA도 질문에 따라 검색을 이어 가며 확률을 보정합니다. BLF가 여기에 더한 장치는 갱신되는 판단 기록입니다. BayesAgent가 문항마다 변수의 의존 관계를 그래프로 구성하는 방식이라면, BLF는 그동안 쌓인 관측과 자연어 설명을 읽습니다. (출처: [4절 Agentic and tool-augmented systems](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

프롬프트를 정교하게 만드는 연구와 모델 자체를 강화학습하는 연구에 이어 저자는 여러 예측을 결합하는 앙상블도 살펴봅니다. 같은 구조의 모델을 여럿 묶었을 때 추가 효과를 얻지 못했다고 보고합니다. 이 대목과 앞의 다섯 시행은 실험 질문이 다릅니다. 다섯 시행은 같은 에이전트가 서로 다른 자료를 찾으러 갔을 때 생기는 변동을 줄이는 과정입니다. (출처: [4절 Zero-shot 및 Ensembles](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

### 📖 **Chapter 5: Conclusion**

저자가 밝힌 실험 범위는 ‘예’ 또는 ‘아니요’로 끝나는 질문과 과거 시점으로 돌아가 평가하는 백테스트입니다. 후속 방향으로 범주형·수치형 결과, 시계열 전용 도구, 강화학습을 통한 모델 학습, 도구 선택을 점진적으로 개선하는 방법, 실제 진행 중인 사건의 평가를 제시합니다. 이어지는 영향 평가문에서는 지정학과 군사 분야처럼 민감한 곳에 적용하기 전 사람의 감사를 권합니다. (출처: [5절과 Impact Statement](https://openreview.net/pdf?id=Iw4jKx6hIx#page=4))

### 📖 **Chapter A: Additional method details**

**판단 기록의 구조.** 확률과 별개로 확신 수준을 낮음·중간·높음으로 기록합니다. 찬성과 반대 근거에는 한 줄 요약과 출처를 남깁니다. 새로운 사실을 덧붙이고 중복을 합치며 답을 얻은 질문은 지웁니다. 어떤 사건의 발생 확률이 50%라는 말과, 판단을 뒷받침하는 자료가 부족하다는 말을 다른 칸에 적을 수 있습니다. (출처: [부록 A Belief-state schema](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

**로짓 평균을 얼마나 당길까.** 시행 $`k`$의 확률을 $`p_k`$, 시행 수를 $`K`$라고 하겠습니다. 부록의 집계식을 순서대로 쓰면 다음과 같습니다. (출처: [부록 A Shrinkage aggregator](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

```math
\begin{aligned}
\ell_k &= \log\frac{p_k}{1-p_k}, \qquad
\bar{\ell}=\frac{1}{K}\sum_{k=1}^{K}\ell_k,\\
s^2 &=\frac{1}{K}\sum_{k=1}^{K}(\ell_k-\bar{\ell})^2,\\
\alpha&=\max(f,1-cs),\\
\hat{\ell}&=\alpha\bar{\ell}+(1-\alpha)\mathrm{logit}(\pi).
\end{aligned}
```

$`s`$는 로짓의 표준편차입니다. 값이 클수록 평균에 주는 가중치 $`\alpha`$가 작아지되 하한 $`f`$보다 내려가지 않습니다. $`c`$는 얼마나 빨리 가중치를 줄일지 정합니다. 두 값은 한 번에 한 항목을 빼고 검증하는 교차검증으로 고릅니다. $`\pi`$에는 0.5나 출처별 경험적 확률을 넣습니다. 마지막 로짓을 시그모이드 함수 $`\sigma(z)=1/(1+e^{-z})`$에 통과시키면 다시 확률을 얻습니다.

2절에는 평균 로짓에 가중치만 곱한 짧은 식이 나옵니다. 사전 확률이 0.5면 로짓이 0이라서 부록의 마지막 항이 사라집니다. 경험적 확률을 쓴 경우에는 그 항이 어디로 당길지를 결정합니다. (출처: [2절](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [부록 A](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

**출처별 Platt 보정.** 원시 확률 $`p`$를 보정한 값 $`q`$는 다음과 같습니다. 여기서 아래첨자 $`s`$는 출처를 뜻합니다. (출처: [부록 A Hierarchical Platt scaling](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

```math
q=\sigma(a\,\mathrm{logit}(p)+b+\delta_s)
```

모든 출처가 기울기 $`a`$와 절편 $`b`$를 공유하고 각 출처가 절편에 $`\delta_s`$를 더합니다. 이진 교차 엔트로피를 최소화하되 기울기는 1, 나머지는 0에서 너무 멀어지지 않도록 벌점을 줍니다. 즉 자료가 충분히 뒷받침할 때만 원래 확률을 크게 고치도록 설계했습니다. 벌점의 강도도 하나씩 제외하는 교차검증으로 선택합니다.

**미래 정보가 섞이는 길목.** 검색 엔진의 날짜 필터를 설정하고, 언어 모델로 기준일 이후 사건을 언급한 결과를 다시 가려냅니다. 데이터 도구가 돌려주는 시계열도 기준일에서 자르고, 판정 결과가 바로 보이는 시장 페이지 같은 주소는 막습니다. 그래도 약 200문항을 사후 점검했을 때 1.5%에서 누수가 남았습니다. (출처: [부록 A Leakage defense](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

### 📖 **Chapter B: Additional experimental details**

초기 개발에는 AIBQ2의 이진 문항 113개가 쓰였습니다. 더 큰 ForecastBench 실험에는 Polymarket, Manifold, Metaculus, Rand Forecasting Initiative의 시장 문항과 yfinance, FRED, DBnomics, Wikipedia, ACLED의 데이터 문항이 들어갑니다. (출처: [부록 B Datasets](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

**문항을 짝짓는 이유.** 방법과 문항의 조합에서 나타난 BI 변동의 62%는 문항 난도로 설명됐습니다. 연구진은 문제마다 출발점이 다르다고 보는 혼합효과 모형을 쓰고, 같은 문항에 대한 두 방식의 결과를 함께 뽑아 5,000번 다시 비교했습니다. 한 질문에서 여러 판정이 나올 수 있으므로 다시 뽑는 단위도 질문입니다. (출처: [부록 B Mixed-effects analysis](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

**기반 모델별 차이.** Gemini-3.1-Pro와 Flash, Claude Sonnet-4.6, GPT-5, Kimi K2.5를 비교했습니다. 처음 보정이 잘 안 된 Kimi와 Flash에는 출처별 보정이 크게 기여했습니다. Pro와 Kimi는 그 위에 판단 기록을 추가해 더 나아졌습니다. 시장 전망을 주지 않았을 때는 다섯 모델이 모두 수축 집계의 혜택을 봤습니다. (출처: [부록 B Cross-LLM ablation](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

## 실험 결과 심층 분석

시장에서 이미 사람들이 내놓은 가격을 쓸 수 있다면, 에이전트를 추가할 이유가 있을까요? 표 1 하단에서 시장 문항은 사람들의 전망을 쓰고 데이터 문항은 과거 빈도를 쓰는 기준선과 BLF를 비교할 수 있습니다. (출처: [표 1 하단](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3))

| 문항 | BLF | 언어 모델 없는 기준선 | 같은 문항을 짝지은 BI 차이 | 통계적 판단 |
| --- | --- | --- | --- | --- |
| 시장 | 83.8 | 81.5 | +2.3 | 유의하지 않음 |
| 데이터 | 62.7 | 58.3 | +4.5 | p &lt; 0.001 |
| 전체 | 73.3 | 69.9 | +3.4 | p &lt; 0.01 |

표에 인쇄된 데이터 점수끼리 빼면 4.4입니다. 짝지어 추정한 차이 열에는 논문에서 보고한 4.5를 그대로 옮겼습니다. 전체 점수에서 기준선을 유의하게 앞선 언어 모델 기반 시스템은 이 표에서 BLF가 유일합니다. 시장 문항 200개만 놓고 보면 2.3점의 차이가 통계적으로 유의하지 않았습니다. (출처: [3절](https://openreview.net/pdf?id=Iw4jKx6hIx#page=2), [표 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3))

그런데 부록 B에서는 BLF 구성 요소의 효과가 시장 문제에서 가장 크다고 합니다. 두 비교의 출발점이 다릅니다. 하나는 **시장 가격을 이미 아는 상태에서 BLF를 쓸 이유가 있는가**를 묻습니다. 다른 하나는 **이미 검색하는 에이전트에 판단 기록과 보정을 더하면 얼마나 나아지는가**를 묻습니다. 전자의 기준은 시장 가격이고 후자의 기준은 NoBel입니다. (출처: [표 1과 그림 2](https://openreview.net/pdf?id=Iw4jKx6hIx#page=3), [부록 B](https://openreview.net/pdf?id=Iw4jKx6hIx#page=7))

서론에는 난도를 조정한 별도 지수인 ABI도 나옵니다. BLF가 71.0이고 인간 전문 예측가의 중앙값이 70.9입니다. 두 값은 다른 문항에서 계산됐다고 저자가 각주로 밝혔습니다. 이 차이만으로 사람보다 앞섰다고 결론짓기는 어렵습니다. (출처: [1절 각주 1](https://openreview.net/pdf?id=Iw4jKx6hIx#page=1))

## 기술적 함의와 응용

지도 문제에서 제가 가장 재미있게 본 부분은 다섯 답을 합쳐 얻은 숫자보다 **구글 지도의 명칭이 바뀌면 WorldAtlas도 따라서 바뀐다는 전제**였습니다. 지명을 다룬 기사를 아무리 더 읽어도 그 사이트가 지도를 어떻게 게시하는지는 놓칠 수 있습니다. 전제를 확인한 한 시행에서만 막판에 판단이 크게 바뀌었습니다.

제가 예측을 검토하는 입장이라면 최종 확률 옆에 ‘아직 답을 얻지 못한 질문’을 같이 두겠습니다. 그래야 다섯 번의 검색이 같은 소식을 다섯 번 확인한 셈인지, 서로 다른 가정을 확인해 본 것인지 들여다볼 수 있습니다.
