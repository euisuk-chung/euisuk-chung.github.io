---
type: "Model Review"
title: "[Model Review] Gemini Live Duplex 1 — “네”에는 계속 말하고 “잠깐만요”에는 멈추는 법"
description: "Gemini Live Duplex 1이 말하는 동안에도 소리와 화면을 받아들이는 방식과 맞장구, 끼어들기, 화면 이해를 나눠 보는 이유를 살펴봅니다."
date: "2026-12-17"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-17T06:03:16+09:00"
sources:
  - id: "google:gemini-live-duplex-1"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf"
    title: "Gemini Live Duplex 1 Model Card"
    author: "Google DeepMind"
  - id: "google:gemini-live-duplex-1:card"
    resource: "https://deepmind.google/models/model-cards/gemini-live-duplex-1/"
    title: "Gemini Live Duplex 1"
    author: "Google DeepMind"
  - id: "google:gemini-live-duplex-1:eval"
    resource: "https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/"
    title: "Gemini Live Duplex 1 Model evaluation"
    author: "Google DeepMind"
  - id: "google:gemini-live-duplex-1:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
    title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
    author: "Slav Petrov, Tara Sainath"
status: "stable"
year: "2026"
analyzed_at: "2026-12-17T06:03:16+09:00"
source_id: "google:gemini-live-duplex-1"
source_revision: "sha256:5f77f60cdd0a969df4c20e822e14d1f53eda280765241913680bc7e143076561"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf"
visual_sources:
  - path: "/img/reviews/2026/gemini-live-duplex-1-model-review/dialogue.svg"
    kind: "reviewer-diagram"
    source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/"
    caption: "같은 설명 도중 들어오는 맞장구와 수정 요청을 구분한 예시"
---

## 카드 개요와 전체 구조

상대가 길을 설명하는 중에 “네”라고 맞장구를 쳤는데, 그때마다 설명이 뚝 끊긴다고 생각해 보세요. 이번에는 길을 잘못 들었길래 “잠깐만요, 저 이미 다리를 건넜는데요”라고 말했습니다. 그때도 끝까지 자기 말만 한다면 꽤 답답할 겁니다.

두 경우 모두 상대가 말하는 도중에 내 목소리가 들어갑니다. 차이는 **내가 대화 차례를 가져오려 했는가**에 있습니다.

Google이 2026년 12월 16일 발표한 Gemini Live Duplex 1은 말하는 동안에도 소리와 화면을 계속 받습니다. 같은 날 공개된 모델 카드의 일곱 절을 따라 입력과 출력, 데이터, 구현, 제공 방식, 평가, 사용 한계, 안전성을 살펴봤습니다. 특히 평가 문서에서 ‘끼어들기’와 ‘맞장구’를 어떻게 나눴는지 읽어 보겠습니다. (출처: [모델 카드](https://deepmind.google/models/model-cards/gemini-live-duplex-1/) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

## 핵심 기여와 혁신성

통신에서 양쪽이 동시에 보내고 받을 수 있는 방식을 전이중 방식, 즉 full-duplex라고 합니다. 대화에 적용하면 모델이 한 문장을 마치기 전에도 사용자가 새 단서를 줄 수 있습니다. 말이 겹친 순간에 일단 출력을 끊는 규칙만으로는 앞의 두 상황을 구별하기 어렵습니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=2))

![같은 설명 도중 네라는 맞장구가 들릴 때와 잠깐만요라는 수정 요청이 들어올 때의 대화 흐름]({{ '/img/reviews/2026/gemini-live-duplex-1-model-review/dialogue.svg' | relative_url }})

말이 겹쳤을 때 기대하는 두 가지 반응을 그렸습니다. (출처: [Google의 대화 시연을 바탕으로 구성한 가상 예시](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))
{: .caption}

## 기술적 세부사항

공식 시연에서는 사람이 그림을 그리는 동안 모델이 정답을 추측합니다. 나무 옆에 사람이 그려지고 사과가 등장하면 뉴턴을 떠올리는 식입니다. 이미지를 한 장씩 보내고 매번 답변을 기다리면, 처음 추측을 말하는 도중에 어떤 단서가 추가됐는지는 시험하기 어렵습니다.

Google은 사용자 영상, 사용자 음성, 모델이 내는 음성을 하나의 연속된 흐름으로 처리한다고 설명합니다. 이 구조라면 모델이 앞선 추측을 말하는 중에 나타난 사과도 입력에 들어옵니다. 그 단서에 맞춰 얼마나 빨리 말을 고쳤는지는 따로 측정할 문제입니다. (출처: [공식 시연과 처리 방식](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

**Description과 Model dependencies.** 카드가 예로 든 동작에는 짧은 경청 신호를 보내는 것, 발화가 겹쳐도 흐름을 이어 가는 것, 상대가 말을 끊고 들어오면 차례를 넘기는 것이 있습니다. Gemini 3 Pro를 주된 기반으로 삼고 Gemini 4 Hydrogen의 기능을 일부 확장해 사용합니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=2))

**Inputs, Outputs, Architecture.** 입력 항목에는 연속 음성·영상과 최대 64K 토큰의 문맥 창이 적혀 있습니다. 출력은 연속 음성과 텍스트이며 한도는 64K 토큰입니다. 두 숫자가 같아도 64K만큼 영상을 보고 64K만큼 말하는 데 걸리는 시간이 같다는 뜻은 아닙니다. 카드의 구조 설명은 두 기반 모델 문서로 이어지고, 프레임을 묶는 간격이나 말차례를 예측하는 내부 모듈 구성은 밝히지 않습니다. (출처: [카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=2))

### 📖 **Chapter 2: Model Data**

**Training Dataset과 Training Data Processing.** 훈련 자료와 전처리 과정은 기반 모델 카드를 참조합니다. 상대가 말하는 도중에 짧게 “음”이라고 하는 대화가 얼마나 포함됐는지, 이런 소리를 어떤 기준으로 분류했는지는 공개하지 않았습니다. 뒤에서 살펴볼 맞장구 점수는 평가 중 관찰된 행동을 보여 줍니다. 그 행동을 가르친 방식까지 알아낼 수는 없습니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=3))

### 📖 **Chapter 3: Implementation and Sustainability**

**Hardware와 Software.** 두 항목 모두 기반 모델의 하드웨어, 지속 가능성 관련 설명과 소프트웨어 자료를 안내합니다. 영상까지 켠 통화 한 건의 연산량이나 소비 전력은 따로 나오지 않습니다. 응답을 빨리 시작하는 모델이 같은 시간에 전력도 적게 쓴다고 판단하기에는 근거가 부족합니다. (출처: [카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=3))

### 📖 **Chapter 4: Distribution**

카드에 명시된 두 경로는 Google AI Studio와 Gemini API입니다. 출시 글은 개발자가 Live Interactions API에서 `gemini-live-duplex-1`을 지정하고 WebRTC 또는 WebSocket으로 연결할 수 있다고 안내합니다. 같은 발표에서 모바일 Gemini 앱에 적용한다고 밝힌 모델은 **Gemini Live 1**입니다. 앱에서 나눈 음성 대화를 Duplex 1의 체험 결과로 간주하기 전에 모델 이름부터 확인해야 합니다. (출처: [카드 3–4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=3) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

### 📖 **Chapter 5: Evaluation**

**Approach.** 평가에는 서비스용 체크포인트와 기본 샘플링 설정, Medium 추론 강도를 사용했습니다. 한 과제에 한 번씩 답했습니다. 소리만 있는 대화와 화면도 계속 바뀌는 대화를 나눠 평가한 점이 중요합니다. (출처: [평가 방법 2쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=2))

먼저 Artificial Analysis의 음성 종합 지수는 90.9점입니다. 사람이 모델 이름을 가린 채 대화를 비교한 Arena의 선호도는 Elo 1,112점으로 ±28이 함께 표기돼 있습니다. 같은 Arena에서 실제로 마친 과제는 340개 중 322개로 94.7%였습니다. 음성 추론을 보는 Big Bench Audio에서는 1,000문제 중 983개를 맞혔고, 도구를 쓰는 Tau-Voice 2.0에서는 대화 450건에서 84.7%를 기록했습니다. (출처: [평가 결과 4쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=4))

대화 타이밍을 더 잘 드러내는 표는 따로 있습니다. Artificial Analysis의 Full-Duplex-Bench 결과입니다.

| 대화에서 벌어진 일 | 평가 항목 | 점수 |
| --- | --- | ---: |
| 말하다 잠시 쉼 | Pause | 95.6% |
| 차례를 주고받음 | Turn | 100% |
| 상대가 끼어듦 | Interruption | 82.5% |
| 짧게 호응함 | Backchannel | 92.9% |

네 항목의 평균은 92.7%입니다. 말차례를 주고받는 점수와 끼어들기 점수는 17.5%포인트 차이 납니다. 첫 소리가 나오기까지 걸린 시간은 평균 0.58초, 중앙값 0.67초, 90번째 백분위수 0.90초입니다. 이 수치는 “잠깐만요”라고 했을 때 모델이 말을 멈추기까지의 시간이 아닙니다. (출처: [평가 결과 4쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=4))

출시 글에서 강조한 **Full-Duplex-Bench v1.5의 88.4%**는 끼어들기와 맞장구에 배경의 말소리, 다른 사람에게 건넨 말을 더해 계산합니다. 이름이 비슷한 위 평가와 과제 구성이 다릅니다. 두 숫자를 빼서 모델이 이전보다 얼마나 나빠졌는지 계산할 수 없습니다. (출처: [평가 방법 2쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=2) · [v1.5 결과 6쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=6))

Sierra Tau Voice 3.0의 업무 완료율은 82.0%, 사람이 다섯 항목을 평가한 Hume Real-World VoiceEQ 평균은 5점 척도에서 4.09점입니다. 두 시험은 음성으로 진행됩니다. 카메라에 새 단서가 들어왔을 때의 대응을 보려면 영상이 흐르는 상태에서 측정한 LiveAV-Bench까지 읽어야 합니다. (출처: [평가 결과 4쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=4))

### 📖 **Chapter 6: Intended Usage and Limitations**

**Benefit and Intended Usage.** 영상과 소리를 계속 받으며 실시간 음성으로 답하는 상황을 상정합니다. **Known Limitations**에서 가장 먼저 눈여겨볼 조건은 영어에 맞춰 최적화했다는 점입니다. 다른 언어에서는 성능과 일관성, 목소리 품질이 달라질 수 있습니다. 앞의 한국어 대화는 개념을 설명하는 예입니다. 한국어 맞장구를 92.9% 구분했다고 해석할 근거는 없습니다.

지식 기준일은 2025년 1월이며 사실과 다른 답변, 간헐적인 지연과 시간 초과, 확장 기능의 토큰 소비 증가도 명시했습니다. **Acceptable Usage**는 두 기반 모델의 기준을 따릅니다. (출처: [카드 4–5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=4))

### 📖 **Chapter 7: Ethics and Content Safety**

**Evaluation Approach와 Safety Policies.** 훈련 중과 이후의 자동·사람 평가, 전문가의 정책별 평가와 아동 안전 평가를 진행했습니다. 출시 글에는 짧은 맞장구가 유해한 발언에 동의한다는 뜻으로 들릴 위험도 적혀 있습니다. 듣고 있다는 신호를 보낼 시점과 어떤 말로 반응할지는 별개의 판단입니다. (출처: [카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=5) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

**Frontier Safety Assessment와 Risks and Mitigations.** Google은 Gemini 3.7 Flash와 Gemini 4 Hydrogen의 평가 결과를 참조했습니다. 두 모델이 추적·중대 역량 기준에 도달하지 않았고 그 영역에서 Duplex 1의 역량이 크게 늘지 않아 도달 가능성이 낮다고 평가했습니다. 세부 위험과 완화책은 기반 모델 카드를 안내합니다. 출시 글에 따르면 생성 음성에는 SynthID 워터마크를 넣습니다. (출처: [카드 6쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Live-Duplex-1-Model-Card.pdf#page=6) · [공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/))

## 평가 결과 심층 분석

영상을 켠 채 대화하면 어디서 점수가 갈릴까요? 아래는 Gemini 두 모델 모두 추론 강도를 Medium으로 설정한 LiveAV-Bench입니다. (출처: [평가 7쪽](https://deepmind.google/models/evals-methodology/gemini-live-duplex-1/#page=7))

| 항목 | Duplex 1 | Live 1 |
| --- | ---: | ---: |
| 종합 | 72.8 | 66.6 |
| Natural · 말차례 | 75.2 | 60.2 |
| Smart · 시각 질문과 선제 대응 | 62.3 | 63.7 |
| Fast · 응답 속도 | 93.2 | 88.7 |

가장 큰 차이는 말차례에서 난 15.0점입니다. 반대로 화면에 관한 질문과 선제 대응에서는 Live 1이 1.4점 높습니다. 표에 두 차이의 신뢰구간은 없습니다. 이번 결과에서 Duplex 1의 강점이 가장 잘 드러난 곳은 화면을 보며 언제 말을 주고받을지 정하는 항목입니다.

## 기술적 함의와 응용

이런 모델을 직접 비교한다면 같은 길 안내를 세 번 부탁해 보고 싶습니다. 첫 통화에서는 “네”라고 호응하고, 다음에는 “잠깐만요”라고 끼어듭니다. 마지막에는 옆 사람에게 “잠깐만요”라고 말합니다. 녹음에서 단어는 같아도 누구에게 건넨 말인지에 따라 기대하는 반응이 달라집니다. 대화의 자연스러움은 **말을 이어 가야 할 때와 멈춰야 할 때를 얼마나 잘 가려냈는지**에서 드러납니다.
