---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.09.17) 클로드 답변이 왜 갑자기 이상해졌을까?"
description: "2025년 8월 클로드의 답변 품질을 떨어뜨린 세 가지 인프라 오류를 서버 라우팅부터 TPU의 토큰 선택 과정까지 살펴본다."
date: "2025-09-17"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/a-postmortem-of-three-recent-issues"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T08:17:38+09:00"
sources:
  - id: "article-37c75b1c-06ad-4007-9697-9ac98786883c"
    resource: "https://www.anthropic.com/research/a-postmortem-of-three-recent-issues"
    title: "A postmortem of three recent issues"
    last_modified: "2026-10-18T21:27:52Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-postmortem/cover.jpg"
---

영어로 물어봤는데 답변 중간에 갑자기 태국어가 나온다. 같은 질문을 다시 해 보면 이번에는 멀쩡하다. 이런 제보를 받으면 어디서부터 확인해야 할까?

2025년 8월 앤트로픽에 들어온 제보 중에는 답변에 엉뚱한 문자가 섞이거나 코드에 뻔한 문법 오류가 생긴다는 얘기가 있었다. 한편 같은 모델을 쓰면서도 별다른 차이를 느끼지 못한 사용자도 있었다. 앤트로픽이 9월에 공개한 장애 회고를 보면, 이때 답변 품질에 영향을 준 **인프라 오류가 세 가지**였다. 그중 하나는 요청이 어느 서버로 갔는지에 따라 같은 사용자가 연달아 겪을 수 있는 문제였다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues) · [오류별 증상과 대응](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

## 한 번 잘못 연결된 사용자가 계속 불편했던 이유

클로드는 AWS Trainium, NVIDIA GPU, Google TPU에서 돌아간다. 하드웨어마다 연산을 최적화하는 방법이 다르다. 여기에 한 번에 처리할 수 있는 문맥 길이에 따라서도 요청을 보낼 서버가 달라진다. (출처: [클로드의 서빙 환경](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#how-we-serve-claude-at-scale) · [문맥 길이에 따른 라우팅](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

8월 5일부터 짧은 문맥을 처리할 Sonnet 4 요청 일부가 100만 토큰 컨텍스트 윈도우용 서버로 넘어갔다. 처음에는 Sonnet 4 요청 중 약 0.8%가 영향을 받았다. 8월 29일에 서버 간 부하를 분산하는 방식을 바꾸면서 잘못 연결되는 요청이 늘었다. 원문 도표는 변경일인 29일에 16%를 함께 표시한다. 본문을 보면 실제로 **16%까지 올라간 시점은 8월 31일 중 가장 심했던 한 시간**이다. (출처: [사건 일지](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#timeline-of-events) · [라우팅 오류의 시간대별 수치](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

![Sonnet 4 요청 중 잘못된 서버에 연결된 비율이 초기 0.8%에서 8월 31일 가장 심했던 한 시간에 16%까지 올랐다]({{site.baseurl}}/img/reviews/2025/anthropic-research-postmortem/exposure.png)

각 시점의 Sonnet 4 요청을 기준으로 그렸다. (출처: [라우팅 오류 본문](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))
{: .caption}

그런데 후속 질문은 어디로 갈까? 직전에 응답한 서버로 다음 요청도 보내는 경향이 있었다. 이를 **sticky routing**이라고 한다. 첫 요청부터 잘못 연결됐다면 몇 번을 다시 물어도 같은 문제가 이어질 수 있다. 이 기간에 요청을 보낸 Claude Code 사용자 중 약 30%가 적어도 한 번 잘못된 서버로 연결됐다. 앞의 16%는 한 시간 동안의 요청을, 30%는 해당 기간에 요청을 보낸 사용자를 센 값이다. (출처: [Claude Code 사용자별 영향](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

## 답변 중간에 다른 언어가 끼어든 이유

8월 말에는 라우팅 문제와 별개로 다음 토큰을 고르는 과정에서도 두 가지 오류가 발생했다. 세 문제가 겹친 시기를 먼저 정리해 봤다. (출처: [Claude API 타임라인](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#timeline-of-events))

![라우팅 오류가 이어지던 8월 말에 출력 손상과 top-k 오류가 겹쳤고 9월에 각각 대응했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-postmortem/timeline.png)

원문 도표를 사건 순서에 맞춰 다시 그렸다. top-k 변경 시점은 요약에 8월 25일, 도표와 상세 설명에 26일로 나온다. (출처: [원문 타임라인](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#timeline-of-events) · [세 가지 오류](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues) · [샘플링 코드 변경](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))
{: .caption}

태국어가 섞인 답변은 8월 25일 Claude API의 TPU 서버에 배포한 설정과 관련이 있었다. 실행 속도를 높이려던 최적화 과정에서 문맥상 거의 나올 일이 없는 토큰에 간혹 높은 확률을 부여했다. 앤트로픽은 9월 2일에 변경 사항을 되돌리고 배포 테스트에 예상하지 못한 문자가 나오는지 확인하는 절차를 추가했다. (출처: [출력 손상 원인과 수정](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

| 모델 | 출력 손상이 영향을 준 기간 |
| --- | --- |
| Opus 4, Opus 4.1 | 8월 25~28일 |
| Sonnet 4 | 8월 25일~9월 2일 |

외부 플랫폼은 이 출력 손상의 영향을 받지 않았다. 앞서 살펴본 라우팅 오류는 Amazon Bedrock과 Google Cloud의 Vertex AI에서도 일부 발생했다. 같은 시기에 접수된 제보라도 어느 플랫폼에서 어떤 모델을 썼는지에 따라 살펴볼 대상이 달라진다. (출처: [오류별 플랫폼과 모델 범위](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

## 가장 확률이 높은 토큰이 후보에서 빠졌다

세 번째 오류를 이해하려면 클로드가 다음 토큰을 고르는 과정을 조금 더 들여다봐야 한다. 예를 들어 다음에 올 수 있는 토큰이 네 개이고 확률이 각각 55%, 30%, 10%, 5%라고 해 보자.

![가상의 토큰 A와 B의 확률을 합치면 85%로 top-p 기준 80%를 넘는다]({{site.baseurl}}/img/reviews/2025/anthropic-research-postmortem/candidates.png)

설명을 위해 만든 확률 분포다. (출처: [토큰 샘플링과 분산 정렬](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))
{: .caption}

`top-p`를 0.8로 두면 확률이 높은 순서대로 더하다가 80%에 도달하거나 그 값을 넘는 지점까지 후보로 남긴다. A만으로는 55%라서 B도 필요하다. 둘을 더하면 85%다. 반면 `top-k`는 후보를 몇 개 남길지 정한다. 이 예시에서는 k를 2로 두면 똑같이 A와 B가 남는다. 실제 클로드의 연산은 여러 칩에 나뉘어 있어서 높은 확률의 후보를 찾으려면 칩마다 계산한 값을 모아 비교해야 한다. (출처: [top-p와 여러 칩에서의 정렬, 각주 2](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

앤트로픽은 속도를 높이기 위해 `approximate top-k`를 썼다. 순위가 낮고 확률이 비슷한 후보들 사이에서는 약간의 오차를 허용했다. 그런데 특정 배치 크기와 모델 구성에서 1위인 A까지 빠질 수 있었다. (출처: [근사 연산과 각주 3](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

### 8개월 전의 임시 조치가 가리고 있던 문제

2024년 12월에도 앤트로픽은 TPU에서 `temperature`가 0일 때 간혹 확률이 가장 높은 토큰이 사라지는 현상을 발견했다. 당시에는 최상위 후보를 따로 남겨 두는 코드를 추가했다. 나중에 원인을 살펴보니 모델이 확률을 계산할 때 쓰는 `bf16`과 XLA 컴파일러가 일부 연산에 적용하는 `fp32`의 정밀도 차이 때문에 어떤 토큰이 최댓값인지에 대한 판정이 엇갈릴 수 있었다. (출처: [2024년 12월 패치와 혼합 정밀도 사례](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

이듬해 8월에 정밀도 문제를 고치면서 최상위 후보를 보존하던 코드도 걷어냈다. 그러자 그동안 이 코드 덕분에 드러나지 않았던 근사 연산의 버그가 나타났다. 디버깅 도구를 켜거나 연산 순서가 바뀌는 것만으로도 결과가 달라질 수 있었다. (출처: [샘플링 코드 변경과 XLA 컴파일러 문제](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

### 원소 12,000개 중 1을 찾는 테스트

원문에서 가장 눈에 띈 자료는 XLA 팀과 공유한 짧은 테스트 코드였다. 긴 대화를 재현하지 않고도 어떤 연산이 잘못됐는지 확인할 수 있다. 아래는 원문 코드 이미지의 흐름을 정리한 의사 코드다. (출처: [XLA 팀에 공유한 재현 코드](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

```text
for i in 0..11999:
    values = zeros(12000)
    values[i] = 1
    approx = approximate_top_k(values, 256)
    exact = exact_top_k(values, 256)
    if approx.values[0] != exact.values[0]:
        record(i)
```

배열 전체에서 1은 딱 하나다. 나머지 0 중 어떤 255개를 골라도 첫 번째 값은 1이어야 한다. 그런데 원문에 공개된 TPU 환경에서는 1을 놓치는 경우가 있었다. CPU에서는 정상적으로 동작했다. 앤트로픽은 정확한 연산인 `exact top-k`의 성능 비용을 다시 확인한 뒤 이 방식으로 전환했고, 추가로 일부 연산을 `fp32`로 통일했다. (출처: [재현 결과와 연산 변경](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#a-closer-look-at-the-xla-compiler-bug))

이 버그의 영향을 확인한 모델은 Haiku 3.5다. Opus 3에서는 증상에 들어맞는 제보가 있었고, Sonnet 4에서는 재현하지 못했다. 앤트로픽은 두 모델에서도 해당 변경을 되돌렸다. (출처: [모델별 조사 결과와 롤백](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#three-overlapping-issues))

## 벤치마크가 놓친 것

클로드는 중간에 실수를 해도 답변을 이어가면서 스스로 고치곤 한다. 최종 결과가 맞았는지만 보면 사용자가 중간에 겪은 불편을 놓치기 쉽다. 앤트로픽은 소규모 사용자에게 먼저 배포하고 평가도 진행했지만, 8월 29일에 늘어난 제보와 그날의 부하 분산 변경을 바로 연결하지 못했다. (출처: [발견이 늦어진 이유](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#why-detection-was-difficult))

같은 질문을 다시 했을 때 답이 멀쩡하다면 이번에는 어느 서버가 처리했는지, 앞선 요청과 같은 경로를 탔는지도 궁금해진다. 앤트로픽은 정상 구현과 문제가 있는 구현을 더 잘 구별하는 평가를 만들었고, 실제 서비스 환경에서 품질을 계속 평가하겠다고 밝혔다. 사용자가 직접 보낸 사례를 개인정보를 보호하면서 더 빨리 분석할 수 있도록 도구도 개선하겠다고 했다. (출처: [향후 평가와 디버깅 계획](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues#what-were-changing))
