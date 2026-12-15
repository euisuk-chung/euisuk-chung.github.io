---
type: "Model Review"
title: "[Model Review] Lyria 4 — 후렴 가사 한 줄만 바꾸면, 멜로디는 그대로 남을까?"
description: "Lyria 4가 후렴 한 줄과 악기 한 파트를 고치는 방식을 살펴보고, 전작과의 청취 비교로 알 수 있는 범위와 제품별 입력 제약을 짚습니다."
date: "2026-12-16"
tags:
  - "Model Review"
  - "Google"
  - "딥러닝"
resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-16T06:02:09+09:00"
sources:
  - id: "google:lyria-4"
    resource: "https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf"
    title: "Lyria 4 Model Card"
    author: "Google DeepMind"
  - id: "google:lyria-4:card"
    resource: "https://deepmind.google/models/model-cards/lyria-4/"
    title: "Lyria 4"
    author: "Google DeepMind"
  - id: "google:lyria-4:launch"
    resource: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/"
    title: "Lyria 4: Evolving music generation into co-production"
    author: "The Lyria Team"
  - id: "google:lyria-4:flow"
    resource: "https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/"
    title: "Introducing Lyria 4 in Google Flow Music"
    author: "Myriam Hamed Torres, Seth Forsgren"
status: "stable"
year: "2026"
analyzed_at: "2026-12-16T06:02:09+09:00"
source_id: "google:lyria-4"
source_revision: "sha256:f95af713c5c90d0eb6de470e3bb53c5f92b119c8a223897d4cde94e80a36b5e8"
source_type: "model"
source_url: "https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf"
visual_sources:
  - path: "/img/reviews/2026/lyria-4-model-review/edit.svg"
    kind: "reviewer-diagram"
    source_url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/"
    caption: "후렴 구간과 드럼 스템을 선택하는 범위 비교"
---

## 카드 개요와 전체 구조

휴대폰에 흥얼거려 둔 멜로디를 노래로 만들었습니다. 후렴은 마음에 드는데, 두 번째 소절에서 가사 한 줄이 영 어색합니다. “이 한 줄만 바꿔 줘”라고 부탁했을 때 가장 아쉬운 결과는 뭘까요? 가사는 좋아졌는데 아까 그 후렴이 사라지는 겁니다.

Google이 2026년 12월 15일 공개한 **Lyria 4**를 보면서 궁금했던 건 이 부분이었습니다. 곡에서 고칠 곳을 어떻게 지정하고, 마음에 들었던 부분이 그대로 남았는지는 어떻게 확인할까요? 출시 글에는 편집할 위치를 정하는 방법이 나오고, 모델 카드에는 사람들이 실제로 어떤 차이를 들었는지 나옵니다. 두 자료를 같이 읽어 봤습니다. (출처: [Google DeepMind 출시 글](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) · [12월 모델 카드](https://deepmind.google/models/model-cards/lyria-4/))

[공식 PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf)는 표지를 포함해 여섯 쪽입니다. 발행 시점은 2026년 12월로 적혀 있습니다. 아래에서는 등장 순서대로 일곱 절에 번호를 붙였습니다.

| 원문 위치 | 읽을 내용 |
| --- | --- |
| 2~3쪽, 1~3절 | 입출력과 생성 방식, 학습 자료와 연산 환경 |
| 3~4쪽, 4~5절 | 제공 경로와 Lyria 3.5 비교 평가 |
| 4~6쪽, 6~7절 | 곡 길이와 입력 제약, 안전성 검토 |

## 핵심 기여와 혁신성

곡을 고치려면 먼저 “어디를”이라는 말부터 분명히 해야 합니다. “두 번째 후렴을 바꿔 줘”는 시간을 지정합니다. “드럼을 바꿔 줘”는 곡 전체에서 특정 소리를 지정합니다. 따로 다룰 수 있도록 묶은 보컬이나 악기 소리를 **스템(stem)**이라고 합니다.

![위쪽은 후렴에 해당하는 세로 구간을, 아래쪽은 드럼에 해당하는 가로 한 줄을 선택한 그림]({{ '/img/reviews/2026/lyria-4-model-review/edit.svg' | relative_url }})

구간 편집과 스템 편집에서 선택하는 범위를 그렸습니다. (출처: [Google의 편집 기능 설명](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)을 바탕으로 재구성)
{: .caption}

위 그림은 편집 요청을 설명하기 위한 예시입니다. 구간을 지정해도 그 안의 모든 소리를 바꿀 필요는 없습니다. 후렴을 선택하고 멜로디에 맞춰 가사 한 줄만 다시 쓰는 요청도 가능합니다. (출처: [Flow Music 출시 글](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/))

## 기술적 세부사항

Lyria 4는 곡을 만들기 전에 구간마다 시작 시점, 분당 박자 수(BPM), 악기, 전환 방식, 가사 등을 정리합니다. 녹음된 곡을 분석할 때도 시간을 기준으로 구간을 나눕니다. 사람이 말하는 ‘두 번째 후렴’을 오디오의 어느 시점과 연결할지 이해하는 데 유용한 단서입니다. (출처: [곡을 미리 설계하는 과정](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/))

소리를 만드는 과정에서 모델은 시간에 따른 오디오의 특징을 압축한 **잠재 표현**을 다룹니다. 이 표현에 섞인 잡음을 단계적으로 걷어 내는 방식이 잠재 확산입니다. 구간별 계획이 생성기에 어떤 형태로 들어가고, 편집하지 않은 구간을 어떻게 보존하는지에 대한 세부 구현은 카드에 나오지 않습니다. (출처: [모델 카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model Information**

**Description · Inputs · Outputs**에서 눈에 띄는 건 입력과 출력에 모두 소리가 있다는 점입니다. 글로 장르나 분위기를 설명해도 되고, 직접 연주한 기타 한 소절을 건네도 됩니다. 출력에는 음악과 함께 가사 텍스트가 명시돼 있습니다. (출처: [모델 카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=2))

녹음이 맡는 역할은 요청에 따라 달라집니다. 드럼 루프를 보내고 그 위에 베이스와 보컬을 얹어 달라고 하면 녹음이 편곡의 바탕이 됩니다. 반면 흥얼거린 멜로디를 관악기로 연주해 달라고 하면 남기려는 것은 음의 흐름이고 바꾸려는 것은 음색입니다. Google은 스타일을 참고할 때 쓰는 짧은 클립의 길이로 5~20초를 제시합니다. 이 숫자는 완성된 곡의 길이와 다릅니다. (출처: [오디오 참조 예시](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/))

**Architecture** 항목은 시간 축을 가진 오디오 잠재 표현에 확산을 적용한다고 짧게 설명합니다. 이 문장으로 확인할 수 있는 것은 모델이 어떤 표현 위에서 소리를 만드는가까지입니다. 앞에서 그린 세 줄은 사용자가 편집하고 싶은 소리의 예시이고, 내부 표현이 실제로 악기마다 한 줄씩 나뉜다는 뜻은 아닙니다. (출처: [모델 카드 2쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=2))

### 📖 **Chapter 2: Model Data**

**Training Dataset**에는 오디오에 서로 다른 수준의 설명을 붙였다고 나옵니다. 예를 들어 같은 음악을 듣고도 “잔잔한 팝”이라고 쓸 수 있고, “첫 소절에는 피아노만 들리다가 후렴에서 드럼이 들어온다”고 쓸 수도 있습니다. 설명의 상세도가 어떤 차이를 만드는지 보여 주려고 제가 만든 두 문장입니다. 두 번째 문장에는 악기가 등장하는 시점까지 들어 있습니다.

**Training Data Processing**에서는 중복 자료를 제거하고 안전성과 품질을 기준으로 데이터를 걸러 냅니다. 위 예시처럼 세밀한 설명이 전체 자료에서 차지하는 비율이나 장르별 녹음 시간은 공개하지 않았습니다. 특정 장르나 언어에서 얼마나 잘 작동할지는 뒤의 평가 범위와 함께 읽어야 합니다. (출처: [모델 카드 2~3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=3))

### 📖 **Chapter 3: Implementation and Sustainability**

**Hardware**에서는 학습에 사용한 Google TPU와 여러 장치에 작업을 분산하는 TPU Pod를 설명합니다. 한 장치가 한 번에 다룰 수 있는 데이터와 여러 장치가 함께 처리하는 학습량을 구분해 읽으면 됩니다. **Software**에 적힌 학습 도구는 JAX와 ML Pathways입니다.

이 절 제목에 지속 가능성이 들어가지만, 본문은 계산 효율을 높이는 하드웨어의 특징을 다룹니다. 학습에 든 총전력량이나 곡 한 편을 생성하는 데 필요한 에너지 수치는 제시하지 않습니다. (출처: [모델 카드 3쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=3))

### 📖 **Chapter 4: Distribution**

카드에는 Google Flow Music, Gemini 앱, Google AI Studio, Gemini API, 기업용 Gemini의 비공개 프리뷰가 나옵니다. 녹음한 목소리를 넣어 보려는 사람에게는 어느 제품에서 시작하느냐가 중요합니다. 12월 15일 Google이 발표한 범위를 정리했습니다. (출처: [모델 카드 3~4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=3) · [제품별 출시 안내와 각주](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/))

| 제품 | 출시 당시 안내 |
| --- | --- |
| Flow Music | 녹음 참조, 구간·스템 편집, 음악 제작 프로그램으로 내보내기 |
| Gemini API · AI Studio | 생성과 편집 지원. API에는 악기 녹음만 업로드 가능 |
| Gemini 앱 | 대상 Google AI Ultra 가입자부터 오디오 업로드 지원. 편집은 추후 제공 예정 |
| 기업용 Gemini | API를 통한 비공개 프리뷰 |

가령 휴대폰으로 녹음한 허밍을 악기 소리로 바꿔 보고 싶다면 먼저 보컬 업로드가 가능한 제품과 지역인지 확인해야 합니다. 완성된 곡에서 사람 목소리를 빼고 싶어도, 입력으로 건네는 허밍 자체가 목소리이기 때문입니다.

### 📖 **Chapter 5: Evaluation**

**Approach**에서 연구팀은 음악 전문가들과 함께 장르, 분위기, 악기라는 개념을 얼마나 잘 표현하는지 평가할 요청들을 골랐습니다. 학습 데이터의 분포에 가까운 경우와 그 범위를 벗어나는 경우를 포함했습니다. 여러 음악 생성 모델이 만든 결과를 대상으로 사람의 청취 평가와 자동 평가를 진행했습니다. (출처: [모델 카드 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=4))

평가 항목을 처음 예시로 돌아가서 생각해 봅시다. 후렴에 들어갈 때 소리가 뭉개지면 음질이 걸립니다. 소리는 깨끗한데 앞 소절과 후렴이 서로 다른 곡처럼 들리면 곡의 일관성이 걸립니다. 둘 다 좋아도 바꾸라고 한 가사가 그대로라면 지시를 따르는 데 실패한 셈입니다. 이 세 질문은 같은 곡을 듣고도 서로 다른 답을 낼 수 있습니다.

**Results**에서 비교 대상으로 이름이 나온 모델은 Lyria 3.5입니다. 원문이 평가했다고 적은 항목과 개선을 보고한 항목을 나눠 봤습니다. (출처: [평가 방법과 결과, 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=4))

| 항목 | 카드에 실린 결과 |
| --- | --- |
| 전반적인 선호도, 음질 충실도, 곡의 일관성 | Lyria 3.5 대비 개선 |
| 보컬에서 의도치 않게 들리는 소리, 발음 문제 | 사람의 평가에서 감소 |
| 음악적 완성도와 미감, 지시 준수 등 | 평가 항목으로 명시. 각각의 비교 점수는 미제시 |

### 📖 **Chapter 6: Intended Usage and Limitations**

**Benefit and Intended Usage**의 범위는 다양한 장르와 스타일의 음악 생성 및 편집입니다. **Known Limitations**에 따르면 트랙 길이는 45초부터 약 5분까지이고, 기본 출력은 최대 3분입니다. 출시 글에서 본 ‘5분’은 지원하는 길이의 상한입니다. 기본 설정에서 매번 5분짜리 노래가 나오는 것은 아닙니다.

입력은 텍스트와 오디오로 한정됩니다. 영상을 보고 장면에 맞춰 음악을 만들어 달라는 요청이라면 원하는 장면 전환이나 분위기를 글로 풀어 주는 방법을 생각할 수 있습니다. 사람 목소리가 담긴 녹음은 지역과 안전 정책에 따라 제한되며 미성년자 음성에는 별도의 제약이 있을 수 있습니다. (출처: [모델 카드 4~5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=5))

**Acceptable Usage**는 Google의 생성형 AI 사용 정책을 적용합니다. 음악 편집과 특히 가까운 항목은 다른 사람의 지식재산권과 사생활 보호입니다. Google은 기존 콘텐츠와 결과물을 대조하는 필터를 적용하고, API에서 일부 아티스트나 곡을 지칭하는 요청을 차단한다고 밝혔습니다. (출처: [모델 카드 5쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=5) · [출시 글 각주 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/))

### 📖 **Chapter 7: Ethics and Content Safety**

**Evaluation Approach**를 보면 학습 중과 학습 후에 자동 평가와 사람의 평가를 계속했습니다. 개발팀과 분리된 전문가들이 취약한 부분을 살폈고, 출시 전에 윤리·안전 검토를 진행했습니다. 실제 제품에 탑재할 때에는 해당 서비스 환경에서도 다시 평가합니다. **Safety Policies**에서는 아동 착취, 위험하거나 성적으로 노골적인 콘텐츠, 혐오와 괴롭힘, 의학적 합의에 반하는 정보 등을 다룹니다. (출처: [모델 카드 5~6쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=5))

**Frontier Safety Assessment**는 근거가 된 모델 이름을 눈여겨볼 만합니다. Google은 Lyria 4를 Gemini 3 계열로 분류하고, Gemini 3.1 Pro와 3.7 Flash의 평가를 참고했습니다. 두 모델은 회사가 추적하는 위험 역량의 기준에 도달하지 않았습니다. Lyria 4에서 그 판단을 바꿀 만한 새 역량이나 큰 성능 증가가 관찰되지 않아, 이 모델도 기준에 도달할 가능성이 낮다고 평가했습니다. 앞 절의 음악 청취 비교와는 평가 목적과 비교 대상이 모두 다릅니다.

**Risks and Mitigations**에는 데이터 필터링, 조건부 사전학습, 지도 미세조정, 사람과 평가 모델의 피드백을 이용한 강화학습이 나옵니다. 제품에서는 안전 필터를 적용하고 생성하거나 편집한 곡에 들리지 않는 SynthID 워터마크를 넣습니다. (출처: [모델 카드 6쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=6) · [SynthID 적용 범위](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/))

## 평가 결과 심층 분석

처음의 질문으로 돌아가 보겠습니다. 듣는 사람이 수정한 곡을 더 좋아했는데, 알고 보니 후렴 멜로디까지 바뀌었다면 편집에 성공한 걸까요?

모델 카드는 전반적인 선호도와 음질, 일관성이 좋아졌다고 보고합니다. 다만 청취자 수, 곡 수, 선호 비율, 신뢰구간과 유의성 검정 결과는 싣지 않았습니다. 특히 **수정하지 말아 달라고 한 구간이 얼마나 보존됐는지**를 별도 점수로 제시하지 않습니다. 이 결과만으로 원래 멜로디를 지킨 비율까지 알 수는 없습니다. (출처: [평가 결과, 4쪽](https://storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf#page=4))

출시 글도 악기가 많이 겹친 곳에서 아주 짧은 순간만 손보는 작업, 미세한 믹싱 조절, 복잡한 박자 전환, 일부 언어의 발음은 개선 중이라고 설명합니다. 전체 청취 평가에서 발음 문제가 줄었다는 결과와 특정 언어의 한 음절이 어색할 수 있다는 설명은 함께 성립합니다. (출처: [Google DeepMind가 밝힌 제약](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/))

## 기술적 함의와 응용

제가 처음 예시의 곡을 다시 듣는다면 가사를 바꾼 한 줄과 그 앞뒤 한 마디를 이어서 들어 보겠습니다. 새 가사가 박자에 맞는지, 원래 가수가 숨을 쉬던 자리와 다음 마디 첫 음이 자연스럽게 이어지는지 확인하기 위해서입니다. 그다음에는 고치지 않은 첫 번째 후렴과 비교해 보겠습니다.

“두 번째 후렴의 첫 줄만 고쳐 줘”라는 짧은 부탁에는 두 가지 요구가 들어 있습니다. 가사를 바꾸는 일과, 그 곡을 좋아하게 만든 멜로디를 남기는 일입니다. Lyria 4가 구간과 악기를 나눠 지정할 수 있게 되면서, 결과를 듣는 사람도 어디가 달라졌고 어디가 그대로인지 구체적으로 물을 수 있게 됐습니다.
