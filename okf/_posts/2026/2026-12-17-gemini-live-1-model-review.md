---
type: "Model Review"
title: "[Model Review] Gemini Live 1 — 전화로 예약을 바꿀 때, 목소리보다 먼저 확인할 숫자"
description: "Gemini Live 1의 음성 에이전트가 여러 단계의 요청을 어떻게 처리하는지 살펴보고 대화 선호도와 과제 완료율을 비교합니다."
date: "2026-12-17"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-17T06:02:03+09:00"
sources:
  - id: "google:gemini-live-1"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf"
    title: "Gemini Live 1 Model Card"
    author: "Google DeepMind"
  - id: "google:gemini-live-1:card"
    resource: "https://deepmind.google/models/model-cards/gemini-live-1/"
    title: "Gemini Live 1"
    author: "Google DeepMind"
  - id: "google:gemini-live-1:eval"
    resource: "https://deepmind.google/models/evals-methodology/gemini-live-1/"
    title: "Gemini Live 1 Model evaluation"
    author: "Google DeepMind"
  - id: "google:gemini-live-1:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
    title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
    author: "Slav Petrov, Tara Sainath"
status: "stable"
year: "2026"
analyzed_at: "2026-12-17T06:02:03+09:00"
source_id: "google:gemini-live-1"
source_revision: "sha256:b3572d6fe4bbb0207913cb7312cbe8264d8f1fdb945dc93541616bba7a509da7"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf"
visual_sources:
  - path: "/img/reviews/2026/gemini-live-1-model-review/dialogue.svg"
    kind: "reviewer-diagram"
    source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
    caption: "변경 요청을 받고 가능한 시간과 실제 처리 결과를 구분하는 예시"
---

## 카드 개요와 전체 구조

“금요일 세 시 예약을 네 시로 옮겨 주세요.”

수화기 너머에서 “네, 네 시에 자리 있습니다”라는 답이 돌아옵니다. 이쯤에서 전화를 끊어도 될까요? 저라면 한 번 더 물어볼 것 같습니다. “그래서 제 예약이 네 시로 바뀐 거죠?”

음성 AI를 평가할 때도 비슷한 문제가 생깁니다. 대화를 듣고 어느 쪽이 더 마음에 드는지 고를 수는 있습니다. 그런데 **예약이 제대로 바뀌었는지는 예약 장부를 열어 봐야** 알 수 있습니다.

Google은 2026년 12월 16일 Gemini Live 1과 Gemini Live Duplex 1을 함께 발표했습니다. 같은 날 공개된 Live 1 카드의 일곱 절을 따라 모델의 입출력, 학습 자료와 구현, 제공 경로, 평가, 사용 범위, 안전성 순으로 읽었습니다. 구체적인 점수는 카드가 연결한 12월 평가 자료에서 확인했습니다. (출처: [모델 카드](https://deepmind.google/models/model-cards/gemini-live-1/) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) · [평가 자료](https://deepmind.google/models/evals-methodology/gemini-live-1/))

## 핵심 기여와 혁신성

Live 1에서 눈에 띈 변화는 외부 서비스를 여러 번 호출하는 동안에도 대화를 이어 가는 방식입니다. 기존 예약을 찾고, 빈 시간을 조회하고, 변경을 요청하는 사이에 매번 “확인해 보겠습니다”를 되풀이하면 듣는 사람은 어디까지 진행됐는지 알기 어렵습니다. Google은 도구를 사용하는 동안 진행 상황을 더 자연스럽게 설명하는 능력과 여러 언어에서의 업무 수행을 함께 강조했습니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

## 기술적 세부사항

예약 시스템에 연결한 상황을 가정해 보겠습니다. 아래는 기능을 설명하기 위해 구성한 예시입니다. 실제 서비스에서 통화한 기록은 없습니다.

![기존 예약과 빈자리 조회를 거쳐 변경 성공 응답을 받은 뒤 새 시각을 안내하는 흐름]({{ '/img/reviews/2026/gemini-live-1-model-review/dialogue.svg' | relative_url }})

빈자리 확인과 예약 변경 완료를 구분한 예시입니다. (출처: [Google의 다단계 도구 호출 설명을 바탕으로 재구성](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))
{: .caption}

두 번째 단계에서 “네 시로 바꿔 드렸습니다”라고 말하면 아직 받지 못한 결과까지 약속하게 됩니다. 다른 사람이 마지막 자리를 먼저 가져갈 수도 있으니까요. 이런 사례를 채점하려면 녹음과 함께 외부 도구가 마지막으로 돌려준 값도 필요합니다.

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

**Description과 Model dependencies.** Live 1은 음성으로 대화하면서 화면의 내용을 참조할 수 있는 모델입니다. 출시 글은 이전 실시간 대화 제품인 Gemini 4 Live에서 무엇을 개선했는지 설명합니다. 카드가 밝힌 기반 모델은 Gemini 3 Pro이고, Gemini 4 Hydrogen의 기능을 일부 확장해 적용했습니다. 제품의 전작과 기술적 기반을 구분해 읽으면 두 문서가 말하는 계보를 이해하기 쉽습니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=2) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

**Inputs, Outputs, Architecture.** 음성·이미지·영상·텍스트를 입력받으며 문맥 창은 최대 128K 토큰입니다. 출력은 음성과 텍스트로 64K 토큰까지입니다. 통화 중 예약 확인서를 카메라로 보여 주면 말과 문서가 모두 단서가 됩니다. 카드에는 입력 종류별로 몇 분을 담을 수 있는지 환산표가 없습니다. 모델 구조의 세부 사항은 두 기반 모델의 카드로 연결합니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=2))

### 📖 **Chapter 2: Model Data**

**Training Dataset과 Training Data Processing.** 학습 자료의 구성과 전처리는 모두 기반 모델 문서를 참조합니다. 출시 글의 70개 이상 언어와 2,000개 이상 목소리는 사용자가 접하는 기능의 범위입니다. 이 숫자에서 한국어 통화가 훈련 자료에 얼마나 들어갔는지, 한국어 예약 변경 성공률이 얼마인지는 알 수 없습니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=3) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

### 📖 **Chapter 3: Implementation and Sustainability**

**Hardware와 Software.** 하드웨어와 지속 가능성, 소프트웨어 역시 기반 모델 설명을 따릅니다. 한 통화에 들어가는 전력량은 이번 카드에서 공개하지 않았습니다.

대신 비용을 따져 볼 때 쓸 수 있는 단서는 출시 글에 있습니다. 두 신모델 모두 앞서 처리한 입력을 재사용하는 암묵적 캐싱을 지원합니다. 캐시에 적중한 입력 토큰에 95% 할인이 적용됩니다. 예를 들어 같은 단가의 입력 토큰 중 절반만 적중하면 전체 입력 비용의 절감분은 47.5%입니다. 출력 비용은 이 계산에서 빠집니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=3) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

### 📖 **Chapter 4: Distribution**

카드는 Gemini API, Gemini 앱, Google AI Studio를 열거합니다. 발표일 기준으로 개발자는 AI Studio에서 시험하거나 Live Interactions API에서 `gemini-live-1`을 지정해 쓸 수 있습니다. 모바일 Gemini 앱에도 순차적으로 적용됩니다. 앱에서 통화를 마친 뒤에도 작업을 이어 가는 기능은 Google이 소개한 앱의 동작입니다. API로 예약 서비스를 만든다면 통화 종료 후 처리 결과를 누구에게 어떻게 전할지도 서비스가 정해야 합니다. (출처: [카드 3–4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=3) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

### 📖 **Chapter 5: Evaluation**

**Approach.** 카드에서 연결한 평가 문서는 서비스용 체크포인트와 기본 샘플링 설정을 사용했습니다. 한 문제를 여러 번 풀어 가장 좋은 답을 고르는 기회 없이 한 번만 시도합니다. Artificial Analysis와 Sierra에서는 Live 1의 추론 강도를 High로 설정했습니다. 아래 표에서 Duplex 1은 Medium입니다. (출처: [Live 1 평가 2쪽](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=2) · [Duplex 1 평가 2쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=2))

| 평가 항목 | Live 1 | Duplex 1 |
| --- | ---: | ---: |
| Artificial Analysis 음성 종합 지수 | 89.6 | 90.9 |
| Big Bench Audio 추론 | 96.9% | 98.3% |
| Tau 2.0 영어 과제 완료율 | 86.9% | 84.7% |
| Arena 청취자 선호도 Elo | 1,028 | 1,112 |
| Arena 과제 성공률 | 95.8% | 94.7% |

같은 Arena에서도 어느 쪽 목소리와 대화가 더 좋은지 묻는 순위와 주어진 과제를 끝냈는지 세는 순위가 갈립니다. Elo는 대결 결과를 반영한 상대 평점입니다. 두 평점의 차이 84를 성공률 차이로 바꿔 읽을 수는 없습니다. (출처: [평가 3쪽, Speech Index](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=3))

**Sierra와 Hume.** Sierra Tau Voice 3.0은 배경 소음과 끼어들기가 있는 음성 대화에서 업무를 마쳤는지 봅니다. Live 1의 첫 시도 성공률은 88.0%입니다. Hume은 자연스러움과 감정 이해 등을 다섯 항목으로 나눠 사람이 평가합니다. Live 1은 5점 척도에서 평균 4.01점, Duplex 1은 4.09점이었습니다. 이 두 평가는 전화가 끝난 뒤 서로 다른 질문에 답합니다. (출처: [평가 4쪽](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=4))

**LiveAV-Bench.** 영상을 함께 보면서 말하는 평가에서는 Gemini 모델들의 추론 강도를 Medium으로 맞췄습니다. Live 1은 종합 66.6점으로 말차례 60.2점, 시각 질의응답과 선제 대응 63.7점, 응답 속도 88.7점을 기록했습니다. 마지막 숫자는 점수이므로 대기 시간을 밀리초로 읽으면 안 됩니다. (출처: [평가 5쪽](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=5))

### 📖 **Chapter 6: Intended Usage and Limitations**

**Benefit and Intended Usage.** 소리와 영상, 텍스트가 계속 들어오는 상황에서 실시간으로 말로 답하는 용도입니다. **Known Limitations**에는 사실과 다른 답변, 지연과 시간 초과, 확장 기능 사용 시 토큰 소비 증가가 적혀 있습니다. 지식 기준일은 2025년 1월입니다. 빈자리처럼 수시로 바뀌는 정보는 통화 시점에 조회해야 합니다. **Acceptable Usage**는 기반 모델 카드의 사용 기준으로 연결합니다. (출처: [카드 4–5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=4))

### 📖 **Chapter 7: Ethics and Content Safety**

**Evaluation Approach와 Safety Policies.** 훈련 중과 이후의 자동·사람 평가, 정책별 전문가 검토, 아동 안전 평가를 진행했습니다. 세부 정책은 기반 모델 카드를 참조합니다. (출처: [카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=5))

**Frontier Safety Assessment와 Risks and Mitigations.** 여기서 비교 대상은 Gemini 3.7 Flash와 Gemini 4 Hydrogen입니다. Google은 두 모델이 추적·중대 역량 기준에 도달하지 않았고 해당 영역에서 Live 1의 역량 증가가 크지 않아 같은 기준에 도달할 가능성이 낮다고 판단했습니다. 생성 음성에는 SynthID 워터마크를 넣습니다. 이 표식으로 합성 여부를 확인하더라도 예약 내용의 진위는 별도로 대조해야 합니다. (출처: [카드 5–6쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-1-Model-Card.pdf#page=5) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

## 평가 결과 심층 분석

전작과 비교하면 변화가 더 분명합니다. Sierra Tau Voice 3.0에서 Gemini 4 Live의 79.2%가 Live 1에서 88.0%로 **8.8%포인트** 올랐습니다. 반면 두 모델을 High로 비교한 Big Bench Audio의 추론 점수는 97.9%에서 96.9%로 1.0%포인트 낮아졌습니다. 음성 과제 완료율이 오른 이유를 추론 능력 하나로 설명하기 어려운 대목입니다. 표에는 이 차이에 대한 신뢰구간이 제시되지 않았습니다. (출처: [평가 3쪽](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=3) · [평가 4쪽](https://deepmind.google/models/evals-methodology/gemini-live-1/#page=4))

## 기술적 함의와 응용

처음의 전화로 돌아가 보겠습니다. 제가 테스트에 꼭 넣고 싶은 경우는 네 시에 빈자리가 있었지만 마지막 변경 요청은 거절된 통화입니다. AI가 거절 사유를 알아듣기 좋게 설명하고 원래 세 시 예약이 유효하다고 정확하게 안내했다면, 통화는 도움이 됐어도 네 시로 옮기려던 목표는 이루지 못했습니다. **사용자가 들은 안내, 실제로 남은 예약, 처음 부탁한 결과**를 나란히 보면 어디서 문제가 생겼는지 짚을 수 있습니다.
