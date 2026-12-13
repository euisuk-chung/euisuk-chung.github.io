---
type: "Paper Review"
title: "[Paper Review] 문맥이 찰 때, AI는 어떤 기록을 남길까?"
description: "NVIDIA의 NOOA 실험을 따라 모델이 직접 작업 이력을 압축하고 되찾을 때 과제 점수, 누적 입력 토큰, 추론 서버의 프리필 계산량이 어떻게 달라지는지 살펴봅니다."
date: "2026-12-13"
tags:
  - "Paper Review"
  - "AI Agent"
  - "머신러닝"
  - "NVIDIA"
resource: "https://arxiv.org/abs/2611.34147v1"
generated:
  by: "process:blog-review"
  at: "2026-12-13T06:04:09+09:00"
sources:
  - id: "arxiv:2611.34147v1"
    resource: "https://arxiv.org/abs/2611.34147v1"
    title: "Letting Models Manage Their Own Context: Where We Stand"
    author: "Alessio Devoto, Avinash Vem, Tara Safavi, Sanjay Kariyappa, Yu-Hsuan Tseng, Paul Furgale, Ricardo Silveira Cabral"
status: "stable"
year: "2026"
analyzed_at: "2026-12-13T06:04:09+09:00"
source_authors:
  - "Alessio Devoto"
  - "Avinash Vem"
  - "Tara Safavi"
  - "Sanjay Kariyappa"
  - "Yu-Hsuan Tseng"
  - "Paul Furgale"
  - "Ricardo Silveira Cabral"
source_id: "2611.34147"
source_revision: "2611.34147v1"
source_title: "Letting Models Manage Their Own Context: Where We Stand"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.34147v1"
visual_sources:
  - path: "/img/reviews/2026/model-driven-context-management-review/figure-1-context-compaction.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.34147v1#S2.F1"
    caption: "위는 하네스가 초기 지시와 최근 이벤트 10개를 보존하는 방식이며, 아래는 모델이 요약할 구간을 선택해 원본을 태그로 보관하는 방식입니다. 그림 1, PDF 2쪽, 그림 영역 재단, CC BY 4.0."
    page: 2
    figure: 1
  - path: "/img/reviews/2026/model-driven-context-management-review/figure-3-officeqa-scores.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.34147v1#S4.F3"
    caption: "OfficeQA Pro v2에서 문맥 예산별로 비교한 네 모델의 점수입니다. 회색 점선은 하네스 주도, 녹색 실선은 모델 주도 조건입니다. 그림 3, PDF 4쪽, 그림 영역 재단, CC BY 4.0."
    page: 4
    figure: 3
  - path: "/img/reviews/2026/model-driven-context-management-review/figure-9-kimi-token-usage.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.34147v1#S6.F9"
    caption: "OfficeQA Pro v2에서 Kimi K3의 누적 입력 토큰과 점수를 그린 그래프입니다. 각 점 옆에는 요청당 문맥 예산이 표시됩니다. 그림 9, PDF 9쪽, 그림 영역 재단, CC BY 4.0."
    page: 9
    figure: 9
  - path: "/img/reviews/2026/model-driven-context-management-review/figure-13-suffix-kv-reuse.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.34147v1#S7.F13"
    caption: "왼쪽은 접미부 KV 재사용으로 감소한 요청당 프리필 토큰 비율, 오른쪽은 각 과제 지표의 변화입니다. 그림 13, PDF 12쪽, 그림 영역 재단, CC BY 4.0."
    page: 12
    figure: 13
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/y8fQNZj5dVY"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=y8fQNZj5dVY">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

에이전트에게 정부 예산 문서를 읽고 숫자의 근거를 찾으라고 했다고 생각해 보겠습니다. 처음 찾은 표에는 답의 분모가 있고, 뒤이어 읽은 문서 열 편에는 검색 키워드와 비슷한 표현만 있습니다. 검색 결과가 쌓여 모델에 한 번에 보낼 수 있는 분량을 거의 다 쓰면, 실행 도구는 오래된 기록을 요약할 수 있습니다. 처음 찾은 표의 정확한 숫자가 요약에서 빠지면 다음 요청의 분량은 줄어도 답을 검증하기는 더 어려워집니다. 모델이 요약할 기록을 직접 고를 수 있다면 표는 남겨 두고 검색 기록부터 접을 수 있습니다. (출처: [원문 1–2절](https://arxiv.org/html/2611.34147v1#S1))

Alessio Devoto 외 6인의 NVIDIA 기술 보고서는 이 결정을 모델에 넘긴 전후를 비교합니다. 언어 모델에 도구·기록·실행 규칙을 연결하는 **하네스**로 NVIDIA의 NOOA를 사용하고, 문서 조사와 머신러닝 엔지니어링 과제에서 모델 네 개를 평가했습니다. 같은 32K 토큰 예산에서 GPT-6.1 Sol의 문서 조사 점수는 21%에서 56%로 올랐습니다. 다른 모델에서는 효과가 작거나 구간에 따라 역전됐습니다. 보고서 후반에는 문맥을 편집할 때 추론 서버가 이미 계산한 상태를 어떻게 재사용할 수 있는지도 별도 실험으로 살펴봅니다. 리뷰는 2026년 11월 25일에 제출된 arXiv v1을 기준으로 합니다. (출처: [arXiv v1 서지](https://arxiv.org/abs/2611.34147v1), [원문 4절](https://arxiv.org/html/2611.34147v1#S4), [원문 7절](https://arxiv.org/html/2611.34147v1#S7))

| 원문 순서 | 다루는 내용 |
| --- | --- |
| 1 Introduction | 에이전트에 문맥 편집을 맡기는 동기와 연구 질문 |
| 2 From Harness-Driven to Model-Driven Context Management | 고정 임계치 요약과 범위 선택·복구 API |
| 3 Experimental Setup | 두 벤치마크, 모델 네 개, 문맥 예산 및 실패 처리 |
| 4 The Promise of Model-Driven Context Management | 예산별 과제 성능과 모델 간 차이 |
| 5 Some Models Get It More Than Others | 호출 빈도, 압축 강도, 재조회, 경고 후 행동 |
| 6 Context Anxiety | 이른 압축을 줄이는 지시와 누적 토큰에 미치는 영향 |
| 7 From Fewer Tokens to Cheaper Inference | 누적 토큰과 프리필 계산의 차이, 접미부 KV 재사용 |
| 8 Limitations | 벤치마크 규모와 실험 범위 |
| 9 Related Work | 문맥을 다루는 모델과 편집된 문맥을 처리하는 서버 |
| 10 Discussion and Conclusion | 모델 학습과 추론 엔진 설계에 대한 저자 제안 |

## 핵심 기여와 혁신성

자동 요약은 문맥 한도를 넘기 전에 작업을 계속할 수 있게 해 줍니다. 다만 작업이 길어지면 기록의 위치만으로 그 기록을 얼마나 오래 써야 할지 판단하기 어렵습니다. NOOA에서 모델에게 준 권한은 세 가지로 나뉩니다. 작업 이력을 읽고, 연속한 이벤트 구간을 요약하고, 압축한 기록 중 필요한 항목을 원래 태그로 복구합니다. 기존 하네스에서도 모델이 요약문을 생성할 수 있습니다. 이 실험에서 새로 넘긴 결정은 **언제**, **어느 범위**를 요약할지입니다. (출처: [원문 2절](https://arxiv.org/html/2611.34147v1#S2))

같은 API를 주고도 사용 행동은 모델에 따라 달랐습니다. 저자들은 호출 여부에 더해 한 번에 요청이 얼마나 줄었는지, 요약한 정보를 얼마나 되찾았는지, 경고를 본 뒤 어떻게 대응했는지를 관찰했습니다. 그다음에는 프롬프트 중간을 편집할 때 추론 엔진의 접두부 캐시가 어디에서 끊기는지 추적했습니다. 한 논문 안에서 **모델의 편집 판단**과 **서버의 재계산량**을 각각 읽을 수 있는 구성입니다. (출처: [원문 5절](https://arxiv.org/html/2611.34147v1#S5), [원문 7절](https://arxiv.org/html/2611.34147v1#S7))

## 기술적 세부사항

### 압축과 복구를 요청 한도 안에서 다루기

**문맥 예산**은 개별 모델 요청이 담을 수 있는 토큰 수의 상한입니다. 에이전트가 도구를 여러 번 부르면 검색 결과나 코드 실행 기록을 여러 요청에 반복해 넣을 수 있습니다. 각 요청이 32K 이하여도 실행 전체에서 전송한 입력은 32K를 훨씬 넘을 수 있습니다. 하네스 주도 조건에서는 예산의 80%에 도달하면 초기 지시와 최근 이벤트 10개를 그대로 두고 앞쪽 이력을 요약합니다. 모델 주도 조건에는 현재 사용량, 예산이 찰 때의 경고, 85%에 도달했을 때부터 압축을 고려하라는 지시가 제공됩니다. 이 지시를 둬도 요약 구간과 호출 시점은 모델이 정합니다. (출처: [원문 3절](https://arxiv.org/html/2611.34147v1#S3), [원문 6절](https://arxiv.org/html/2611.34147v1#S6))

NOOA의 API 사용례에서 `self.events.collapse("3", "17", summary_text=요약문)`은 태그 3부터 17까지의 이벤트를 요약으로 바꾸고 요약 태그를 돌려줍니다. 원본 이벤트는 보관소에 남으므로 `self.events["9"]`로 해당 이벤트를 조회할 수 있습니다. 예를 들어 여러 파일을 열어 본 기록은 한두 문장에 담고, 이후 테스트 위치의 정확한 경로가 필요하면 그 내용을 포함한 원래 응답을 찾을 수 있습니다. 이 예시는 원문의 호출을 짧게 풀어 쓴 것입니다. (출처: [PDF 3쪽 Listing 2](https://arxiv.org/pdf/2611.34147v1#page=3))

### 압축 배율과 프리필 토큰 감소율

원문 그림 6은 압축 배율을 압축을 결정한 요청과 실행 결과가 들어간 다음 요청의 크기 비로 정의합니다. 아래 식은 두 가지 그림의 지표 정의를 기호로 정리한 것입니다. 첫째 식에서 $`T_{\mathrm{before}}`$는 압축을 결정한 요청의 입력 토큰 수이고, $`T_{\mathrm{after}}`$는 압축을 실행한 다음 요청의 입력 토큰 수입니다. 배율이 2이면 요청이 절반 크기가 됐고, 1보다 작으면 다음 요청이 더 커졌습니다. 실행한 코드의 반환값도 다음 요청에 포함되므로 이 배율에는 요약문 길이 외의 변화도 들어갑니다. (출처: [원문 그림 6](https://arxiv.org/html/2611.34147v1#S5.F6))

```math
\begin{gathered}
R_{\mathrm{comp}}=\frac{T_{\mathrm{before}}}{T_{\mathrm{after}}},\\[4pt]
S_{\mathrm{prefill}}=100\left(1-\frac{P_{\mathrm{suffix}}}{P_{\mathrm{prefix}}}\right)\%.
\end{gathered}
```

두 번째 식의 $`P_{\mathrm{prefix}}`$는 표준 접두부 캐싱으로 요청당 새로 처리한 프리필 토큰 수, $`P_{\mathrm{suffix}}`$는 바뀌지 않은 접미부의 KV 상태까지 재사용할 때의 대응값입니다. **프리필(prefill)**은 입력 토큰을 처리해 응답을 생성할 준비를 하는 단계입니다. **KV 캐시**는 이 과정의 어텐션에서 계산한 키·값 상태를 저장해 두었다가 이후 요청에서 재사용하는 장치입니다. 토큰 절감률은 입력 가운데 다시 계산한 양을 설명하므로 점수, 전체 응답 시간, 청구 비용은 각각 별도로 읽어야 합니다. (출처: [원문 7절](https://arxiv.org/html/2611.34147v1#S7), [원문 그림 13](https://arxiv.org/html/2611.34147v1#S7.F13))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

NOOA는 에이전트의 기록을 작업 도중 모델이 읽고 조작할 수 있게 설계한 하네스입니다. 저자들은 처음부터 어떤 기록을 남길지 다 정하기 어려우므로, 모델이 작업을 진행하면서 필요한 부분을 판단하게 하려 했습니다. 서론은 SideQuest와 Context Language Models를 관련 연구로 들고, 기록과 메모를 보존하면서 새 문맥을 여는 Codex의 실험 기능도 당시 사례로 소개합니다. 제품 기능 자체의 성능보다, 같은 API를 받은 모델이 다른 행동을 하는지가 이 보고서의 측정 대상입니다. (출처: [원문 1절](https://arxiv.org/html/2611.34147v1#S1))

저자들이 던지는 질문은 세 가지입니다. 현재 모델이 자기 문맥을 다룰 수 있는지, 그 권한이 과제 점수를 바꾸는지, 바뀐 프롬프트를 추론 서버가 더 적은 계산량으로 처리할 수 있는지입니다. 첫 질문은 API 사용 로그로, 두 번째는 예산별 점수로, 세 번째는 기준 캐싱과 비교한 프리필 토큰으로 확인합니다. 다음 절부터는 이 세 질문에 공통으로 쓰이는 두 정책을 정의합니다. (출처: [원문 1절](https://arxiv.org/html/2611.34147v1#S1))

### 📖 **Chapter 2: From Harness-Driven to Model-Driven Context Management**

긴 에이전트 실행에서는 대화, 도구 호출, 도구 응답이 이벤트로 쌓입니다. 이력이 길수록 필요한 신호를 찾기 어려워지는 현상을 저자들은 문맥 부패(context rot)라고 부릅니다. 자동 압축은 이력을 요약해 토큰 수를 줄이되, 요약문에 들어가는 정보는 그때 선택한 범위와 쓰인 요약에 의존합니다. 그림 1의 위쪽에서는 이벤트가 12개 쌓였을 때 최근 10개를 보존하므로 e1–e2가 요약 대상이 됩니다. (출처: [원문 2절](https://arxiv.org/html/2611.34147v1#S2), [원문 그림 1](https://arxiv.org/html/2611.34147v1#S2.F1))

![하네스 주도 압축은 이벤트 e1과 e2를 요약하고 최근 10개를 남기며, 모델 주도 압축은 e3부터 e9까지를 골라 요약한 뒤 원본 태그를 보관합니다.]({{ '/img/reviews/2026/model-driven-context-management-review/figure-1-context-compaction.png' | relative_url }})

위는 하네스가 최근 이벤트 10개를 남기는 경우, 아래는 모델이 e3–e9를 골라 압축하는 경우입니다. Devoto 외, 그림 1, PDF 2쪽. 그림 영역 재단. (출처: [원문 그림 1](https://arxiv.org/html/2611.34147v1#S2.F1), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

그림 아래쪽의 모델은 e3–e9를 요약합니다. 오래된 e1–e2를 계속 입력에 놓을 수 있고, e3–e9의 원본도 태그로 되찾을 수 있습니다. PDF Listing 2처럼 이벤트 구간을 고르고 요약문을 쓰면 해당 범위가 요약 태그 하나로 대표됩니다. 이 구성을 쓰면 잘못 선택한 범위도 이후 원본 조회로 일부 보완할 수 있습니다. 다만 어떤 기록을 다시 봐야 하는지 모델이 알아차려야 복구가 일어납니다. 다음 절은 요약 전략을 과제 수행과 연결할 수 있도록 두 정책을 같은 벤치마크에서 비교합니다. (출처: [원문 2절](https://arxiv.org/html/2611.34147v1#S2), [PDF 3쪽 Listing 2](https://arxiv.org/pdf/2611.34147v1#page=3))

### 📖 **Chapter 3: Experimental Setup**

OfficeQA Pro v2의 90개 질의는 미국 연방정부의 세입 및 지출 기록을 기반으로 합니다. 에이전트는 미리 파싱된 방대한 문서에서 답을 뒷받침할 자료를 찾습니다. MLE-bench Lite는 Kaggle 대회 22개를 사용합니다. 모델은 데이터셋을 읽고 코드를 작성하며 실험 피드백을 보고 예측을 개선합니다. 두 벤치마크가 오래 붙들어야 할 정보의 종류도 다릅니다. 전자는 출처 문서의 증거, 후자는 실험 선택과 결과입니다. (출처: [원문 3절](https://arxiv.org/html/2611.34147v1#S3))

연구진은 GPT-6.1 Sol, Kimi K3, DeepSeek V4 Pro, Claude Opus 5.5에 8K부터 512K까지의 예산을 적용했습니다. 예산은 요청 크기의 강제 상한입니다. 제한을 넘기면 오래된 이벤트부터 덜어 내고 요청을 다시 보내며 세 차례 실패하면 해당 과제를 오답으로 처리합니다. 모델 주도 조건은 API와 사용량·경고를 하나의 묶음으로 받으므로, 이 비교가 측정하는 것은 접근 권한과 안내를 포함한 **정책 전체의 효과**입니다. 85% 안내 문구의 역할은 6절에서 별도로 비교합니다. (출처: [원문 3절](https://arxiv.org/html/2611.34147v1#S3), [원문 6절](https://arxiv.org/html/2611.34147v1#S6))

OfficeQA Pro v2의 분모는 오류를 포함한 질의 90개입니다. 각 반복의 통과 비율을 구한 뒤 같은 가중치로 평균합니다. MLE-bench Lite에서는 대회 22개의 리더보드 백분위를 평균하며, 점수가 없는 대회는 0으로 계산합니다. 같은 그래프 형식을 써도 전자는 과제 통과율이고 후자는 대회 내 상대 순위입니다. 다음 절에서는 벤치마크별로 예산이 바뀔 때 두 정책의 차이가 어떻게 변하는지를 이 지표로 읽습니다. (출처: [원문 그림 3](https://arxiv.org/html/2611.34147v1#S4.F3), [원문 그림 4](https://arxiv.org/html/2611.34147v1#S4.F4))

### 📖 **Chapter 4: The Promise of Model-Driven Context Management**

가장 큰 격차는 OfficeQA Pro v2의 32K 예산에서 GPT-6.1 Sol에 나타났습니다. 하네스 주도에서 21%였던 점수가 모델 주도에서 56%가 됐습니다. 약 2.67배이고 차이는 35%p입니다. Kimi K3도 빠듯한 예산 구간에서 하네스 기준선을 앞섰습니다. DeepSeek V4 Pro의 효과는 작았으며, Claude Opus 5.5의 모델 주도 곡선은 여러 작은 예산에서 기준선 아래였습니다. 예산이 커지면 두 방식의 점수가 대체로 가까워집니다. (출처: [원문 1절](https://arxiv.org/html/2611.34147v1#S1), [원문 그림 3](https://arxiv.org/html/2611.34147v1#S4.F3))

![OfficeQA Pro v2의 모델별 네 패널에서 회색 점선은 하네스 주도, 녹색 실선은 모델 주도이며, GPT-6.1 Sol 그래프의 32K 지점에서 점수 차이가 가장 크게 드러납니다.]({{ '/img/reviews/2026/model-driven-context-management-review/figure-3-officeqa-scores.png' | relative_url }})

OfficeQA Pro v2의 예산별 성능입니다. 점은 반복 실행 평균이고 막대는 반복 실행 최솟값에서 최댓값까지입니다. Devoto 외, 그림 3, PDF 4쪽. 그림 영역 재단. (출처: [원문 그림 3](https://arxiv.org/html/2611.34147v1#S4.F3), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

MLE-bench Lite의 차이는 상대적으로 작고 문맥 예산이 특히 작은 구간에 주로 나타났습니다. 저자들은 이 벤치마크의 문맥 요구량이 상대적으로 적다는 점을 가능한 설명으로 제시합니다. 같은 모델이라도 긴 문서를 반복해서 읽는 작업과 예측 파일을 만드는 작업에서 압축 정책의 효과가 다를 수 있습니다. 5절은 점수 차이가 요약을 고르는 능력에서 오는지, 애초에 API를 호출하는 빈도부터 다른지를 나눠 봅니다. (출처: [원문 4절](https://arxiv.org/html/2611.34147v1#S4), [원문 그림 4](https://arxiv.org/html/2611.34147v1#S4.F4))

### 📖 **Chapter 5: Some Models Get It More Than Others**

첫 번째 비교는 하나의 과제에서 한 번이라도 압축을 호출한 비율입니다. 그림 5는 모델 주도 실행의 모든 예산 구간을 합칩니다. DeepSeek V4 Pro에서 53%, Kimi K3에서 45%, GPT-6.1 Sol에서 42%, Claude Opus 5.5에서 4%였습니다. 호출 과제 비율만 보면 DeepSeek가 가장 높습니다. GPT의 큰 점수 상승을 설명하려면 한 번의 호출에서 무슨 일이 있었는지도 봐야 합니다. (출처: [원문 그림 5](https://arxiv.org/html/2611.34147v1#S5.F5))

| 모델 | 압축한 과제 비율 | 압축 배율 중앙값 | 이후 원본을 재조회한 압축 호출 비율 |
| --- | ---: | ---: | ---: |
| GPT-6.1 Sol | 42% | 3.7배 | 18.6% |
| Kimi K3 | 45% | 2.1배 | 6.9% |
| DeepSeek V4 Pro | 53% | 1.8배 | 3.5% |
| Claude Opus 5.5 | 4% | 1.5배 | 14.1% |

첫 열의 분모는 과제, 마지막 열의 분모는 압축 호출입니다. GPT는 압축할 때 요청을 상대적으로 크게 줄였고, 압축한 원본을 다시 열기도 했습니다. 재조회 비율은 `self.events[…]`나 `.get`으로 다시 읽은 기록에서 확인한 하한입니다. Opus 재조회는 압축 표본이 적어 변동을 감안해야 합니다. (출처: [원문 5절](https://arxiv.org/html/2611.34147v1#S5), [원문 그림 6](https://arxiv.org/html/2611.34147v1#S5.F6))

64K 조건에서 첫 문맥 경고 이후를 따로 보면 GPT의 69%는 API 설명을 확인한 뒤 압축했습니다. DeepSeek는 46%에서 이벤트 이력을 먼저 읽었고, Kimi는 49%에서 곧바로 압축했습니다. Opus에서는 바로 답을 제출한 비중이 가장 높았습니다. 저자들은 모델마다 수동 문맥 관리에 익숙한 정도가 다를 수 있다고 해석하고, GPT의 학습이 결과에 영향을 미쳤을 가능성을 제기합니다. 실험에서 학습 이력은 확인되지 않았습니다. 다음 절은 같은 모델에 제시하는 압축 시점 지시만 바꾸면 행동이 얼마나 이동하는지를 확인합니다. (출처: [원문 그림 7](https://arxiv.org/html/2611.34147v1#S5.F7), [원문 8절](https://arxiv.org/html/2611.34147v1#S8))

### 📖 **Chapter 6: Context Anxiety**

사용 가능한 공간이 남아 있는데도 이력을 일찍 접는 행동을 저자들은 문맥 불안(context anxiety)으로 설명합니다. 첫 압축 호출 당시 사용한 토큰을 요청 예산으로 나눈 비율의 중앙값을 비교하니, 85% 지시를 제거했을 때 Kimi는 128K 조건에서 약 84%에서 29%로, DeepSeek는 256K 조건에서 약 83%에서 40%로 첫 압축 시점이 빨라졌습니다. Opus는 지시가 있을 때 거의 압축하지 않았지만, 지시를 빼면 128K에서 중앙값 16%에 압축하기 시작했습니다. GPT의 시점 변화는 더 작았습니다. 그림 8에서 관측점이 없는 예산은 해당 조건에서 압축 호출이 기록되지 않았음을 뜻합니다. (출처: [원문 6절](https://arxiv.org/html/2611.34147v1#S6), [원문 그림 8](https://arxiv.org/html/2611.34147v1#S6.F8))

그림 9는 Kimi의 두 정책을 요청당 한도가 같은 점끼리 비교합니다. OfficeQA Pro v2의 32K 지점에서 모델 주도 조건은 실행의 누적 입력을 약 6,200만에서 3,600만 토큰으로 줄였습니다. 논문은 이를 41% 감소로 보고하며 점수는 41%에서 43%로 소폭 올랐습니다. 가로축에는 여러 턴에서 반복해 포함한 프롬프트와 캐시로 처리한 토큰도 모두 들어갑니다. 한 번의 요청에서 얼마나 쓸 수 있는가와 실행 전체에서 얼마를 보냈는가가 여기서 갈립니다. (출처: [원문 그림 9](https://arxiv.org/html/2611.34147v1#S6.F9))

![32K의 두 점을 화살표로 연결한 Kimi K3 그래프. 모델 주도 조건은 왼쪽으로 이동해 누적 입력 토큰이 줄고 점수는 41%에서 43%가 됩니다.]({{ '/img/reviews/2026/model-driven-context-management-review/figure-9-kimi-token-usage.png' | relative_url }})

Kimi K3의 점수와 실행 전체 누적 입력 토큰입니다. 화살표는 32K 예산으로 고정한 두 정책의 비교입니다. Devoto 외, 그림 9, PDF 9쪽. 그림 영역 재단. (출처: [원문 그림 9](https://arxiv.org/html/2611.34147v1#S6.F9), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

이른 압축이 성능에 미치는 영향도 모델마다 달랐습니다. 128K 이상에서 시점 지시를 없앤 Kimi와 DeepSeek의 점수는 하네스 기준선보다 약 8점 낮았습니다. GPT와 Opus에서는 비슷한 규모의 점수 변화가 보고되지 않았습니다. 저자들은 Kimi의 긴 실행 궤적에 대한 학습 페널티가 이른 압축과 관련됐을 가능성을 들지만, 그 학습 요소를 변경해 원인을 검증한 실험은 제시하지 않았습니다. 누적 입력을 줄이는 행동이 서버의 계산량까지 줄이는지는 7절이 다룹니다. (출처: [원문 6절](https://arxiv.org/html/2611.34147v1#S6))

### 📖 **Chapter 7: From Fewer Tokens to Cheaper Inference**

OfficeQA Pro v2의 64K 조건에서 Kimi는 하네스 기준선보다 누적 입력 토큰을 약 11% 적게 쓰면서 점수를 52%에서 57%로 높였습니다. GPT에는 Kimi와 비슷한 토큰 절감 효과가 나타나지 않았습니다. 그림 10은 추적 로그가 95% 미만인 실행을 제외하고 **누적 입력**을 비교합니다. 그림 11의 MLE-bench Lite는 반복해 들어간 프롬프트를 포함한 **입력과 출력 토큰의 합**을 비교합니다. 두 그림의 가로축 정의를 서로 바꿔 읽으면 실행 비용에 대한 판단이 달라집니다. (출처: [원문 7절](https://arxiv.org/html/2611.34147v1#S7), [원문 그림 10](https://arxiv.org/html/2611.34147v1#S7.F10), [원문 그림 11](https://arxiv.org/html/2611.34147v1#S7.F11))

프롬프트가 `A → B → C`였고 B를 더 짧은 요약으로 바꿨다고 해 보겠습니다. 표준 접두부 캐싱은 첫 변경 전의 A만 재사용하므로 새 요약과 C를 모두 다시 계산합니다. C의 문자는 그대로지만 앞에 놓인 내용은 달라졌습니다. 저자들의 접미부 KV 재사용 방식은 이 C에서 저장해 둔 상태도 재사용합니다. 앞 문맥에 따라 키·값 상태가 달라질 수 있으므로 전체를 다시 계산했을 때와 같은 상태를 보장하는 방식은 아닙니다. 그래서 저자들은 계산량과 함께 실제 과제 점수의 변화를 측정합니다. (출처: [원문 그림 12](https://arxiv.org/html/2611.34147v1#S7.F12), [원문 7–8절](https://arxiv.org/html/2611.34147v1#S7))

접미부 재사용 실험에는 네 모델 평가와 별도로 Qwen3.6-27B, SGLang의 프로토타입, 32K 문맥을 사용했습니다. 모델 주도 조건의 요청당 프리필 토큰 감소율은 OfficeQA Pro에서 15.1%, MLE-bench Lite에서 5.6%, DeepSWE에서 4.3%였습니다. 하네스 주도 조건에도 같은 재사용을 적용하면 각각 12.6%, 5.3%, 1.0% 줄었습니다. 각 감소율은 해당 정책에서 표준 접두부 캐싱을 사용했을 때와 비교한 수치입니다. OfficeQA Pro에서는 편집 이후 남은 접미부가 평균 약 10K 토큰으로 프롬프트의 약 60%였고, 저자들은 이 큰 재사용 구간을 가장 큰 절감 폭의 이유로 설명합니다. (출처: [원문 7절](https://arxiv.org/html/2611.34147v1#S7), [원문 그림 13](https://arxiv.org/html/2611.34147v1#S7.F13))

![접미부 KV 캐시 재사용의 효과를 비교한 그래프. 왼쪽은 OfficeQA Pro, MLE-bench Lite, DeepSWE의 프리필 토큰 감소율이며, 오른쪽은 같은 세 과제의 보상 변화입니다.]({{ '/img/reviews/2026/model-driven-context-management-review/figure-13-suffix-kv-reuse.png' | relative_url }})

Qwen3.6-27B 32K 실험. 왼쪽은 표준 접두부 캐싱 대비 프리필 토큰 감소율, 오른쪽은 각 벤치마크 고유 지표의 차이입니다. Devoto 외, 그림 13, PDF 12쪽. 그림 영역 재단. (출처: [원문 그림 13](https://arxiv.org/html/2611.34147v1#S7.F13), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

저자들은 세 과제에서 측정 가능한 정확도 영향이 없었다고 요약합니다. 그림 13 오른쪽에서 모델 주도 조건의 변화는 OfficeQA Pro의 과제 점수 0.000 ± 0.02, MLE-bench Lite의 리더보드 백분위 −0.011 ± 0.03, DeepSWE의 실패 테스트 통과 전환율 +0.013 ± 0.02입니다. 하네스 주도 조건에서 MLE-bench Lite의 추정치는 +0.081 ± 0.05입니다. 저자의 요약은 이 수치들이 모두 같다는 뜻이 아니며, 원문에 표시된 오차만으로 통계적 동등성을 판단하기는 어렵습니다. 원문은 이 서빙 실험의 적용 범위를 다음 절에서 명시합니다. (출처: [원문 그림 13](https://arxiv.org/html/2611.34147v1#S7.F13), [원문 8절](https://arxiv.org/html/2611.34147v1#S8))

### 📖 **Chapter 8: Limitations**

저자들이 먼저 지적하는 제약은 벤치마크 규모입니다. OfficeQA Pro v2의 90개 질문과 MLE-bench Lite의 22개 대회에서는 작은 격차가 통계적으로 뚜렷하지 않을 수 있습니다. 긴 작업을 대신해 문맥 예산을 줄인 실험도 실제 장기 작업의 모든 특성을 재현하기는 어렵습니다. 예산을 넘겼을 때 오래된 이벤트를 덜어 내는 대응 자체가 점수에 영향을 줄 수 있다는 점도 명시합니다. (출처: [원문 8절](https://arxiv.org/html/2611.34147v1#S8))

네 모델의 학습 절차를 알 수 없으므로 GPT가 이 API를 더 효과적으로 다룬 이유는 저자의 가설로 남습니다. 캐시 실험의 범위는 공개 모델 한 개와 추론 엔진 한 개입니다. 저자들은 접미부 재사용이 전체 재계산을 근사하는 방식이고, 측정 대상은 프리필 계산량이라고 밝힙니다. 따라서 서버 선택을 논의할 때는 이 연구의 프리필 토큰 결과와 전체 지연시간·비용의 실측을 별도 항목으로 다룰 필요가 있습니다. (출처: [원문 8절](https://arxiv.org/html/2611.34147v1#S8))

### 📖 **Chapter 9: Related Work**

관련 연구의 첫 갈래는 모델이 다음 요청에 보일 정보를 직접 고르는 방법입니다. MemGPT에서는 계층형 메모리를 관리하고, Recursive Language Models는 긴 입력을 외부 프로그래밍 환경에 놓고 필요한 부분을 읽거나 작은 호출로 처리합니다. MEMENTO, AgentFold, Context-Folding은 앞서 계산한 내용을 보존하거나 줄이는 전략을 학습합니다. SelfCompact는 별도 미세조정 없이 프롬프트 기준을 주고 모델이 압축을 시작하게 합니다. Context Language Models는 현재 문맥을 편집할 수 있는 파일로 내놓고, SideQuest는 보조 추론으로 제거할 KV 캐시 구간을 고릅니다. NOOA 보고서는 이 줄기에서 이미 있는 네 모델을 같은 API로 비교해 각 모델의 사용 행동을 관찰하는 연구입니다. (출처: [원문 9절](https://arxiv.org/html/2611.34147v1#S9))

두 번째 갈래는 편집된 요청을 효율적으로 처리하는 추론 서버입니다. Context Language Models의 접미부 캐시 재사용은 접두부 일치 범위를 넘어서 보존된 토큰의 상태를 가져옵니다. SideQuest는 활성 캐시의 일부를 지우는 접근이고, Cache Engineering for Agents는 캐시 연산과 서버를 함께 설계해 보존 구간을 다시 프리필하는 일을 줄입니다. 이 보고서는 접미부 재사용을 구현한 서버에 모델 편집 API가 있는 하네스를 연결한 뒤, 프리필 계산량과 과제 지표를 함께 비교합니다. (출처: [원문 9절](https://arxiv.org/html/2611.34147v1#S9))

### 📖 **Chapter 10: Discussion and Conclusion**

저자들은 문맥 예산이 빠듯할수록 어떤 기록을 남길지에 관한 모델의 판단이 정확도와 누적 입력을 바꿀 수 있다고 결론짓습니다. 효과의 크기는 API에 접근하는 빈도, 한 번에 줄이는 범위, 시작 시점에 따라 달랐습니다. 훈련으로 문맥 도구를 더 안정적으로 사용하게 만들고, 하네스와 추론 서버를 연결해 편집 뒤에도 계산 상태를 보존하며 더 이상 필요 없는 캐시 항목은 해제하자는 두 방향을 제시합니다. 이는 보고서가 후속 연구로 제안한 방향입니다. (출처: [원문 10절](https://arxiv.org/html/2611.34147v1#S10))

## 실험 결과 심층 분석

| 확인한 비교 | 조건 | 결과를 읽는 기준 |
| --- | --- | --- |
| 문맥 예산이 같은 두 정책 | GPT-6.1 Sol, OfficeQA Pro v2, 32K | 21% → 56%. 요청당 한도를 고정한 상태에서 35%p 차이가 나타났습니다. |
| 누적 입력과 점수 | Kimi K3, OfficeQA Pro v2, 32K | 약 6,200만 → 3,600만 입력 토큰, 41% → 43%. 41% 토큰 절감과 2%p 점수 변화는 크기가 다릅니다. |
| 편집 후 서버 계산량 | Qwen3.6-27B, OfficeQA Pro, 32K, 모델 주도 | 표준 접두부 캐싱 대비 프리필 토큰 15.1% 감소. 원문 그림의 과제 점수 변화는 0.000 ± 0.02입니다. |

첫 두 행은 각 모델의 문맥 정책을 비교합니다. 세 번째 행은 다른 모델과 다른 실험 설정에서 추론 서버의 캐싱 방식을 비교합니다. OfficeQA Pro v2의 그림 3은 90개 질의를 포함한 반복 실행의 평균과 최솟값·최댓값을 표시합니다. 그림 13에는 오차가 함께 표시되어 있으나 원문은 유의성 검정과 신뢰구간 정의를 보고하지 않습니다. GPT의 35%p 차이는 이 조건에서 관찰된 차이로, Kimi의 2%p 변화는 작은 차이로 해석하는 편이 원문에 충실합니다. 특히 Kimi 실험의 토큰 차이는 비교적 크지만, 점수 변화와 비용 변화를 같은 단위로 읽을 수 없습니다. (출처: [원문 그림 3](https://arxiv.org/html/2611.34147v1#S4.F3), [원문 그림 9](https://arxiv.org/html/2611.34147v1#S6.F9), [원문 그림 13](https://arxiv.org/html/2611.34147v1#S7.F13), [원문 8절](https://arxiv.org/html/2611.34147v1#S8))

## 기술적 함의와 응용

문서 조사 에이전트를 평가할 때 최종 답과 함께 보존·압축·복구 이벤트를 기록하면, 점수가 움직인 이유를 더 좁혀 볼 수 있습니다. 예를 들어 첫 압축 이후 근거가 빠지는 경우와, 경고 뒤 압축하지 않고 답을 제출하는 경우는 같은 오답이라도 점검할 위치가 다릅니다. 이는 리뷰에서 도출한 해석입니다. 논문에서 모델별로 다른 경고 대응과 압축 행동을 확인한 결과에 근거합니다. (출처: [원문 5–6절](https://arxiv.org/html/2611.34147v1#S5))

서빙에서는 요청당 한도, 누적 입력, 재처리한 프리필 토큰을 함께 보면 어느 단계에서 절감이 생겼는지 구분할 수 있습니다. 모델이 작업 기록을 잘 고르면 작은 예산으로 더 많은 근거를 유지할 수 있고, 엔진이 그대로 남은 구간의 계산을 재사용하면 그 편집을 더 적은 프리필로 처리할 수 있습니다. 이 보고서의 결과는 두 효과가 모델, 과제의 정보량, 편집 뒤 남은 기록의 길이에 따라 다르다는 점까지 보여 줍니다. (출처: [원문 4절](https://arxiv.org/html/2611.34147v1#S4), [원문 7절](https://arxiv.org/html/2611.34147v1#S7), [원문 10절](https://arxiv.org/html/2611.34147v1#S10))
