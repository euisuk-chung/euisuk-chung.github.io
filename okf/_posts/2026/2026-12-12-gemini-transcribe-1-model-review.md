---
type: "Model Review"
title: "[Model Review] Gemini Transcribe 1과 Live 1 — 긴 녹음과 실시간 통화를 따로 평가하는 이유"
description: "Gemini Transcribe 1과 Live 1의 입력·출력 제약을 대조하고, 공식 평가 자료에서 단어 오류율과 이름·숫자 인식이 어떻게 달라지는지 읽습니다."
date: "2026-12-12"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
  - "NLP"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-12T14:03:00+09:00"
sources:
  - id: "google:gemini-transcribe-1-and-gemini-transcribe-live-1"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf"
    title: "Gemini Transcribe 1 & Gemini Transcribe Live 1 Model card"
    author: "Google DeepMind"
  - id: "google:gemini-transcribe-1-and-gemini-transcribe-live-1:evaluation"
    resource: "https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf"
    title: "Gemini Transcribe 1 & Gemini Transcribe Live 1 Model evaluation"
    author: "Google DeepMind"
  - id: "google:gemini-transcribe-1-and-gemini-transcribe-live-1:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
    title: "Accurate, robust transcription for real-world audio"
    author: "Google"
status: "stable"
year: "2026"
source_id: "google:gemini-transcribe-1-and-gemini-transcribe-live-1"
source_revision: "sha256:182ae7885177fe1b28048d16bc39d4ff77f9d1e866d3504fcb8e361460b2a8f3"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/h1Voi-uaH-4"
    title="모델 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=h1Voi-uaH-4">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 모델 카드 개요와 전체 구조

녹음을 전부 받은 다음 자막을 만드는 일과 통화 도중 상대가 말한 이름을 알아듣는 일은 모두 전사에 해당합니다. 하지만 앞의 경우에는 파일 길이와 자막의 시간 정렬이 중요하고, 뒤의 경우에는 늦지 않게 인식하는 것과 이름·숫자를 틀리지 않는 것이 중요합니다. Google은 이 두 작업에 Gemini Transcribe 1과 Gemini Transcribe Live 1을 각각 배치했습니다. 공식 목록의 카드 업데이트 날짜는 12월 10일입니다. (출처: [Google DeepMind 모델 카드 목록](https://deepmind.google/models/model-cards/#gemini))

카드는 모델 정보 → 데이터 → 구현·배포 → 평가 → 용도·한계 → 안전 순서입니다. 성능 비교는 카드 5쪽이 링크한 별도 평가 PDF에 있습니다. 한 문서가 두 변형을 다루므로 두 자료의 표를 함께 읽었습니다. (출처: [모델 카드 PDF 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=5))

## 이 카드가 보여 주는 변화

최대 8시간 파일을 전사할 수 있다는 조건과 최대 8명의 발화 구간을 나눈다는 조건은 별개입니다. 후자는 15분 미만 배치 파일에 붙어 있습니다. Live는 8kHz 전화 음성과 짧고 소음이 있는 대답에 맞췄으며 카드가 명시한 출력은 전사 텍스트입니다. **화자 분리**는 누가 어느 구간에서 말했는지를 나누는 기능으로, 발화자의 실제 이름을 알아내는 일과는 구분합니다. (출처: [모델 카드 PDF 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=2))

## 기술적 세부사항

**WER**은 정답 전사에 맞추기 위해 바꿔야 하는 단어 수, 빠진 단어 수, 불필요하게 들어간 단어 수를 합해 정답 단어 수로 나눈 값입니다. 가령 정답이 100단어이고 교체 3개, 누락 2개, 삽입 1개면 WER은 6%입니다. 반면 개체 인식 정확도는 이름이나 고유 식별 표현을 얼마나 제대로 옮겼는지를 봅니다. 전체 전사가 잘 읽혀도 중요한 이름 하나를 잃을 수 있으므로 두 지표를 따로 봐야 합니다. (출처: [Google 평가 자료 PDF 2쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

| 카드의 조건 | Gemini Transcribe 1 | Gemini Transcribe Live 1 |
| --- | --- | --- |
| 처리 방식 | 파일을 받아 배치 전사 | 실시간 오디오 스트리밍 |
| 입력 문맥 | 오디오·텍스트, 최대 1M 토큰 | 오디오·텍스트, 최대 32K 토큰 |
| 최대 텍스트 출력 | 256K 토큰 | 8K 토큰 |
| 녹음 및 전화 | 최대 8시간 오디오 | 8kHz 전화 음성 용례 명시 |
| 추가 출력 | 단어 타임스탬프와 화자 분리 메타데이터 | 텍스트 전사 |
| 화자 조건 | 15분 미만 파일에서 최대 8명 | 카드에서 배치 화자 분리만 명시 |

두 모델 모두 Gemini 3 Pro에 기반합니다. Live는 음성을 텍스트로 바꾸는 역할이므로, 전사 텍스트를 이해하고 답변을 만든 뒤 음성으로 읽어 주는 응용에서는 뒤쪽 단계가 별도로 필요합니다. (출처: [모델 카드 PDF 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=2))

### 📖 **Chapter 2: Model Data**

두 변형 모두 음성→텍스트 용도로 미세조정됐다고 설명합니다. 카드의 학습 데이터 절과 처리 절은 Gemini 3 Pro 문서에 연결됩니다. 어떤 언어에 얼마나 많은 전사 데이터를 썼는지나 전화 음성을 어떻게 구성했는지는 이 카드에서 공개하지 않습니다. (출처: [모델 카드 PDF 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=3))

### 📖 **Chapter 3: Implementation and Sustainability**

하드웨어와 소프트웨어는 기반 모델 카드를 참조합니다. Google AI Studio·Gemini API·Gemini for business는 두 변형에 공통으로 나옵니다. YouTube는 배치 쪽, Gemini 앱·Antigravity·Chrome은 Live 쪽에 기재됩니다. 배포 채널에 이름이 올라 있다는 사실과 모든 채널에서 같은 입력 한도나 출력 메타데이터를 제공한다는 주장은 구분할 필요가 있습니다. (출처: [모델 카드 PDF 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=4))

Google은 12월 10일 공식 출시 글에서 두 모델을 AI Studio와 Gemini API에 제공한다고 밝혔습니다. 두 모델 모두 서비스에서 자주 쓰는 제품명이나 전문 용어를 최대 1,000개까지 지정할 수 있다고 설명합니다. 사용자 지정 단어 목록은 특정 현장의 인식 결과를 바꿀 수 있는 제품 기능이고, 아래 비교표의 수치는 공개된 평가 조건에서 나왔습니다. (출처: [Google 공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/))

### 📖 **Chapter 4: Evaluation**

평가 PDF는 Google의 Chirp-3 및 Gemini 3.5 전사 모델을 비교군에 넣고, 외부 모델은 기본 API로 호출했다고 설명합니다. FLEURS는 다국어, Artificial Analysis는 여러 데이터셋을 모은 AA-WER, Voice Arena는 실제 음성·억양·개체, SVQ는 짧은 발화의 소음 조건을 다룹니다. 동일한 모델이라도 비교 입력과 측정 단위가 서로 다릅니다. (출처: [Google 평가 자료 PDF 2쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=2))

| 평가 | Gemini Transcribe Live 1 | Gemini Transcribe 1 | 해석 조건 |
| --- | ---: | ---: | --- |
| Voice Arena 7개 억양 WER | 6.1% | 6.0% | 낮을수록 좋음 |
| Voice Arena 7개 억양 개체 정확도 | 72.7% | 72.7% | 높을수록 좋음 |
| Artificial Analysis 스트리밍 AA-WER | 2.6% | — | 스트리밍 비교 |
| Artificial Analysis 배치 AA-WER | — | 2.2% | 배치 비교 |

음성 평가 자료 4–6쪽의 그림을 수치가 필요한 부분만 표로 재작성했습니다. 스트리밍 2.6%와 배치 2.2%는 다른 모드의 비교 결과입니다. 이 차이를 같은 오디오에서 모드만 바꿨을 때의 개선량으로 볼 수 없습니다. (출처: [Google 평가 자료 PDF 4쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=4)) (출처: [Google 평가 자료 PDF 5쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=5)) (출처: [Google 평가 자료 PDF 6쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=6))

| SVQ 스트리밍 환경 | Gemini Transcribe Live 1 WER | Gemini 3.5 Transcribe Live WER |
| --- | ---: | ---: |
| 깨끗한 발화 | 10.34 | 10.82 |
| 배경 대화 | 11.88 | 14.39 |
| 미디어 소음 | 11.18 | 12.21 |
| 교통 소음 | 13.78 | 14.88 |

신형 Live는 표의 네 조건 모두에서 비교한 자사 이전 버전보다 오류율이 낮습니다. 같은 교통 소음 행에서 외부 Mai-2 Stream은 13.42로 더 낮습니다. 평가 PDF 마지막 쪽은 FLEURS 결과를 언어별로 펼쳐, 평균 하나로는 언어마다 성능 차이를 볼 수 없음을 보여 줍니다. (출처: [Google 평가 자료 PDF 7쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=7)) (출처: [Google 평가 자료 PDF 8쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=8))

### 📖 **Chapter 5: Intended Usage and Limitations**

지원 언어는 배치 93개, Live 88개입니다. Google은 자원이 적은 방언과 시끄러운 환경에서 인식 정확도가 달라질 수 있다고 밝힙니다. 배치에서 15분이 넘는 경우에는 화자 분리 결과 누락이나 과도한 화자 분할, 타임스탬프 드리프트가 생길 수 있습니다. Live에는 연결 시간 제한이 있습니다. 카드에는 두 모델의 지식 기준일이 2025년 1월로 표시됩니다. (출처: [모델 카드 PDF 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=5))

### 📖 **Chapter 6: Ethics and Content Safety**

Google은 개발 중 자동·사람 평가와 전문가 팀의 정책·아동 안전 평가를 구분합니다. 세부 정책과 완화책은 Gemini 3 Pro 카드로 연결합니다. 프론티어 위험에 대해서는 Gemini 3.1 Pro와 3.7 Flash에서 기준에 도달하지 않았던 평가와 새 전사 모델의 능력 범위를 근거로 판정합니다. 오류율 표가 이 안전 판정을 직접 검증하는 용도는 아닙니다. (출처: [모델 카드 PDF 7쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf#page=7))

## 평가 결과 심층 분석

Voice Arena의 두 모델 WER은 0.1%p 차이지만 개체 정확도는 소수점 한 자리까지 같습니다. 이 자료에는 해당 두 값의 통계적 불확실성이 제시되지 않습니다. 콜센터에서 주문 번호를 받거나 인터뷰에서 인명을 자막에 남기는 경우에는 일반 단어의 정확도와 별개로 해당 표현을 검사해야 한다는 해석이 가능합니다. SVQ에서 소음 종류별 오류율이 달라지는 점도 같은 이유에서 중요합니다. (출처: [Google 평가 자료 PDF 4쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=4)) (출처: [Google 평가 자료 PDF 7쪽](https://storage.googleapis.com/deepmind-media/gemini/gemini_transcribe_1_model_evaluation.pdf#page=7))

## 기술적 함의와 응용

긴 인터뷰에서 검색용 대본과 화자별 자막을 모두 원한다면 파일을 끝까지 처리하는 조건과 화자 라벨이 지원되는 길이부터 확인해야 합니다. 실시간 전화에서는 녹음 전체를 다시 처리하는 정확도보다, 짧은 구간에서 필요한 이름이나 숫자를 제때 전달하는지가 중요할 수 있습니다. 이 카드의 두 변형은 전사의 목표가 달라지면 같은 모델 계열 안에서도 평가 항목이 달라진다는 사례입니다.
