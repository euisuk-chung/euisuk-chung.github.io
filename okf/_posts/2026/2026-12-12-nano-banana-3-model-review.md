---
type: "Model Review"
title: "[Model Review] Nano Banana 3 — 생성한 이미지에 글자·색·레이어를 얼마나 정확히 지정할 수 있을까요?"
description: "Nano Banana 3 모델 카드의 이미지 생성·편집 점수를 평가 방식별로 나누고, 전작과 비교해 좋아진 항목과 남은 제약을 살펴봅니다."
date: "2026-12-12"
tags:
  - "Model Review"
  - "Gemini"
  - "Google"
  - "Computer Vision"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-12T14:03:00+09:00"
sources:
  - id: "google:nano-banana-3"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf"
    title: "Nano Banana 3 Model Card"
    author: "Google DeepMind"
  - id: "google:nano-banana-3:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
    title: "Nano Banana 3 brings precise creative control to your images"
    author: "Google"
status: "stable"
year: "2026"
source_id: "google:nano-banana-3"
source_revision: "sha256:9e368bac80092037b4bb07557f7d38cbf7877c2198a331b6a9f883b6fd293c8f"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/LeEYddI4rpE"
    title="모델 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=LeEYddI4rpE">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 모델 카드 개요와 전체 구조

포스터를 만드는 모델에 같은 브랜드 색과 글꼴을 지정하거나, 이미 만든 그림에서 한 부분만 바꾸려 하면 전체 이미지의 인상만으로 결과를 평가하기 어렵습니다. Google DeepMind는 Nano Banana 3의 이미지 생성과 편집을 글자, 색, 개체 일관성, 투명 배경 같은 항목으로 나눠 측정했습니다. 공식 목록에는 12월 8일 업데이트로 표시됩니다. (출처: [Google DeepMind 모델 카드 목록](https://deepmind.google/models/model-cards/#gemini))

8쪽 카드의 순서는 모델 정보 → 학습 데이터 → 구현과 배포 → 평가 → 권장 용도와 한계 → 윤리와 콘텐츠 안전입니다. 구조와 학습 데이터의 세부 사항은 기반 모델 카드로 연결되며, 이 카드에서 직접 읽을 수 있는 핵심은 평가표와 알려진 실패 사례입니다. (출처: [모델 카드 PDF 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=2))

## 이 카드가 보여 주는 변화

Nano Banana 3의 장점은 편집 도중 유지해야 할 요소를 과제별로 확인할 수 있다는 데 있습니다. 캐릭터와 제품의 일관성, 레이어 분해, 작은 영역의 정밀 편집은 각각 다른 평가입니다. 한 항목의 개선이 전체 작업의 개선으로 이어지는지는 실제 작업에서 어떤 제약이 중요한지에 달려 있습니다. (출처: [모델 카드 PDF 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=5))

## 기술적 세부사항

Google은 텍스트로 처음 이미지를 만드는 평가와 입력 이미지에 요청한 변경을 가하는 평가를 구분합니다. 두 이미지를 나란히 놓고 사람이 더 선호하는 쪽을 고르면 **Elo**로 집계합니다. 기준에 얼마나 잘 맞는지를 출력 하나씩 평가하는 항목에는 자동 평가기인 **AutoRater**를 씁니다. 두 척도는 단위도 평가 질문도 다르므로 같은 표 안에서도 따로 읽어야 합니다. (출처: [모델 카드 PDF 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=4))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

Nano Banana 3는 Gemini 3.6 Flash에서 파생됐습니다. 텍스트와 이미지를 입력받아 이미지와 텍스트를 출력하며, 일부 확장 기능에는 Gemini 4 Hydrogen 같은 다른 모델이 관여한다고 명시합니다. 카드가 제시하는 텍스트 입력 한도는 64K 토큰, 전체 문맥 창은 최대 1M 토큰입니다. 출력에는 이미지 4K 토큰과 텍스트 64K 토큰이 따로 적혀 있습니다. 이미지 출력의 4K 토큰은 이 표에서 픽셀 해상도를 뜻하는 단위가 아닙니다. (출처: [모델 카드 PDF 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=2))

### 📖 **Chapter 2: Model Data**

카드는 새로운 학습 데이터셋과 처리 절차를 따로 열거하지 않고 Gemini 3.6 Flash 카드로 안내합니다. 그래서 아래의 평가 변화는 확인할 수 있지만, 특정 데이터나 학습 기법이 개별 점수의 상승을 일으켰는지는 카드에서 분리해 설명하지 않습니다. (출처: [모델 카드 PDF 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=3))

### 📖 **Chapter 3: Implementation and Sustainability**

하드웨어와 소프트웨어의 세부는 기반 모델 문서에 위임합니다. 배포 항목은 Gemini 앱, Google AI Studio, Gemini API, 검색, Flow, Workspace 등을 열거합니다. 기업용 에이전트에는 순차 배포라고 구분하며, API 이용 조건도 소비자용과 기업용으로 나눕니다. (출처: [모델 카드 PDF 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=3))

12월 8일 출시 글은 같은 포스터에서 제목만 바꾸거나 제품의 색을 지정한 값으로 조정하는 편집을 예로 듭니다. Flow 출시 글의 8K는 1K·2K로 생성한 이미지의 업스케일 상한입니다. 모델 카드의 이미지 출력 토큰 수나 기본 생성 해상도와는 서로 다른 정보입니다. Google은 배포 제품마다 구체적인 기능이 달라질 수 있다고 적었습니다. (출처: [Google 공식 출시 글](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) · [Google Flow 출시 글](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/))

### 📖 **Chapter 4: Evaluation**

평가 세트는 새 기능을 보는 과제와 기존 모델의 인기 용례가 퇴보하는지 확인하는 과제로 나뉩니다. 생성은 다국어 글자 렌더링, 세계 지식, 색과 글꼴, 투명도 등을, 편집은 스타일, 캐릭터, 낙서 표시, 제품 맥락, 국소 수정을 봅니다. 정적·동적 대화를 포함한 여러 턴 평가도 방법에 등장하지만 아래 공개 수치표는 생성과 편집 항목을 제시합니다. (출처: [모델 카드 PDF 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=4))

| 생성 평가 | Nano Banana 3 Thinking | Nano Banana 2.1 Thinking | GPT-Image-2.5 Sunburst |
| --- | ---: | ---: | ---: |
| 시각 디자인 Elo | 1015 ± 19.5 | 993 ± 13.0 | 1012 ± 13.0 |
| 색 제어 Elo | 1033 ± 20.5 | 879 ± 14.5 | 1146 ± 17.0 |
| 글꼴 제어 Elo | 1034 ± 19.5 | 926 ± 15.0 | 1045 ± 14.0 |
| 레이어 SVG Elo | 1093 ± 14 | — | 994 ± 18 |
| 세계 지식 점수 | 0.776 | 0.600 | 0.738 |
| 글자 렌더링 점수 | 0.716 | 0.592 | 0.652 |
| 투명도 점수 | 0.930 | 0.429 | 0.922 |
| 에이전트형 추론 점수 | 0.601 | 0.201 | 0.450 |

| 편집 평가 | Nano Banana 3 Thinking | Nano Banana 2.1 Thinking | GPT-Image-2.5 Sunburst |
| --- | ---: | ---: | ---: |
| 캐릭터 일관성 Elo | 1053 ± 14 | 960 ± 20 | 1016 ± 9 |
| 마스크·낙서 편집 Elo | 1072 ± 16 | 972 ± 14 | 1065 ± 16 |
| 레이어 분해 Elo | 1109 ± 24 | — | 997 ± 17 |
| 제품 일관성 Elo | 1053 ± 15 | 979 ± 12 | 1003 ± 11 |
| 스타일 변환 Elo | 1040 ± 17.5 | 1098 ± 13.0 | 970 ± 11.5 |
| 정밀 편집 점수 | 0.824 | 0.701 | 0.794 |

위 두 표는 카드의 원표를 항목별로 다시 썼습니다. 대시는 카드에 비교값이 없다는 뜻입니다. 단일 점수를 이미지 전체의 성공 확률로 바꿔 읽을 근거는 카드가 제공하지 않습니다. (출처: [모델 카드 PDF 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=5))

### 📖 **Chapter 5: Intended Usage and Limitations**

카드는 포스터, 인포그래픽, 여러 언어의 문구를 포함한 시각물과 반복 편집에 적합하다고 설명합니다. 동시에 1K 출력에서 작은 글자가 흐려질 수 있고, 긴 문단과 페이지 단위 텍스트는 어려우며, 여러 이미지의 캐릭터 외관이 항상 일치하지 않는다고 명시합니다. (출처: [모델 카드 PDF 6쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=6))

편집에서는 표시한 부분의 지시를 일부만 따르거나 낙서가 남고, 입력의 자세가 드물게 유지되는 사례를 보고합니다. 좌우 위치가 혼동될 수 있고 3D 추론과 세계 지식에도 제약이 있습니다. 허용 용도는 적용 서비스 약관과 Google의 생성형 AI 이용 정책을 따릅니다. (출처: [모델 카드 PDF 7쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=7))

### 📖 **Chapter 6: Ethics and Content Safety**

모델 개발팀과 별도의 전문팀이 수동으로 문제를 찾아보는 레드팀 평가를 진행했습니다. Google은 아동 안전을 비롯한 콘텐츠 정책 시험에서 Gemini 3 Flash와 유사하거나 개선된 성능을 관찰했다고 설명합니다. 프론티어 위험 판정은 Gemini 3.1 Pro와 3.7 Flash의 평가에 근거한 추정이며, 다른 모델이 제공하는 확장 기능은 해당 모델 카드로 구분합니다. (출처: [모델 카드 PDF 7쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=7))

합성 캡션은 사전학습에서 개념 표현을 보강하고, 프로덕션 필터는 의도하지 않은 출력을 줄이는 데 쓰입니다. 생성물 표시에는 SynthID 워터마크와 C2PA 출처 정보가 언급됩니다. 전자는 AI 생성 여부의 표지이고, 후자는 출처와 편집 이력을 살펴볼 수 있게 하는 정보입니다. (출처: [모델 카드 PDF 8쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=8))

## 평가 결과 심층 분석

전작과 비교하면 글자 렌더링 점수는 0.592에서 0.716, 정밀 편집은 0.701에서 0.824로 올랐습니다. 스타일 변환 Elo는 반대로 전작 1098에서 1040으로 낮아졌습니다. 색 제어에서도 전작보다 높지만 비교 대상 GPT-Image-2.5의 1146보다 낮습니다. 시각 디자인 Elo는 두 비교 모델 사이의 점수 차이가 작습니다. 카드 표에 붙은 ± 값의 산출 방식과 표본 수가 함께 제시되지 않아 그 차이만으로 우위를 확정하기 어렵습니다. (출처: [모델 카드 PDF 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Nano-Banana-3-Model-Card.pdf#page=5))

## 기술적 함의와 응용

같은 제품 사진을 여러 배경에 배치하는 작업이라면 제품 일관성과 국소 편집 점수가 전체 디자인 순위보다 직접적인 근거가 됩니다. 반면 한 장에 긴 설명과 작은 글씨까지 넣는 작업은 카드가 명시한 취약점과 겹칩니다. 생성·편집 모델을 비교할 때 한 개의 종합 순위 대신, 변경할 부분과 보존할 부분을 먼저 나누면 공개 평가표를 실제 용도와 연결하기 쉽습니다.
