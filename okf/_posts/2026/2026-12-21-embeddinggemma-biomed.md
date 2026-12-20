---
type: "Model Review"
title: "[Model Review] EmbeddingGemma for Biomedicine — 진료 기록 검색에서 98.49와 95.00은 무엇을 셌을까?"
description: "의료 영상과 문헌을 한 공간에서 검색하는 모델의 크기와 차원 축소 효과를 살펴보고, 같은 환자의 기록을 찾는 점수와 답변 정확도를 구분합니다."
date: "2026-12-21"
tags:
  - "Model Review"
  - "Google"
  - "RAG"
  - "머신러닝"
resource: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card"
generated:
  by: "process:blog-review"
  at: "2026-12-21T06:04:53+09:00"
sources:
  - id: "google:embeddinggemma-for-biomedicine"
    resource: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card"
    title: "EmbeddingGemma for Biomedicine model card"
    author: "Google DeepMind"
  - id: "google:embeddinggemma-for-biomedicine:launch"
    resource: "https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/"
    title: "Introducing EmbeddingGemma for Biomedicine"
    author: "Google"
status: "stable"
year: "2026"
analyzed_at: "2026-12-21T06:04:53+09:00"
source_id: "google:embeddinggemma-for-biomedicine"
source_revision: "1.0.0 (2026-12-17 UTC)"
source_type: "model"
source_url: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card"
visual_sources:
  - path: "/img/reviews/2026/embeddinggemma-biomed/retrieval.svg"
    kind: "reviewer-diagram"
    source_url: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#key_performance_metrics"
    caption: "같은 기록 묶음에서 근거를 찾는 단계와 답을 쓰는 단계"
---

## 카드 개요와 전체 구조

“지난번 검사 결과가 적힌 기록을 찾아주세요.”와 “지난번 검사 결과가 어땠나요?”를 나란히 놓고 보겠습니다. 첫 번째 부탁은 문서를 건네면 끝납니다. 두 번째는 그 문서가 맞는지 확인하고 그 안에서 답까지 읽어야 합니다.

Google이 12월 17일 공개한 **EmbeddingGemma for Biomedicine**이 맡는 일은 첫 번째에 가깝습니다. 문장이나 사진을 숫자 목록으로 바꾸고, 검색 시스템은 그 숫자를 비교해 가까운 자료를 찾습니다. 이 숫자 목록을 임베딩이라고 합니다. 모델 카드에서 같은 전자의무기록 문제에 숫자가 두 개 나오는 이유도 여기 있습니다. (출처: [공식 출시 글](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/), [모델 설명](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#description))

이 글은 2026년 12월 17일 UTC에 갱신된 모델 카드 버전 1.0.0을 읽었습니다. 모델 정보와 평가, 데이터, 구현 환경, 사용 범위와 한계 순으로 이어집니다. 번호가 없는 네 장에 읽는 순서대로 번호를 붙였습니다.

## 핵심 기여와 혁신성

흉부 엑스레이에 붙은 설명을 찾을 때 이미지 파일과 판독문에는 서로 비교할 단어가 없습니다. 이 모델은 둘을 같은 크기의 벡터로 표현합니다. 그래서 사진으로 글을 찾을 수도, 글로 사진을 찾을 수도 있습니다. 여러 방향에서 찍은 영상과 설명을 묶어 벡터 한 개로 만들 수도 있고요. (출처: [입력과 출력](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#inputs_and_outputs))

범용 EmbeddingGemma 2에서 출발해 영상, 의학 문헌, 진료 기록 등을 함께 학습했습니다. 제게 가장 흥미로운 대목은 이 과정에서 **어떤 모듈을 메모리에 올릴지**와 **검색 색인에 숫자를 몇 개씩 남길지**를 따로 정할 수 있다는 점입니다.

## 기술적 세부사항

자료가 100만 건이라면 각 자료를 한 번씩 벡터로 만들어 색인에 넣습니다. 질문이 들어올 때마다 질문만 벡터로 바꾸고 방향이 비슷한 자료를 찾습니다. 벡터의 길이를 1로 맞추면 두 벡터의 같은 자리끼리 곱해서 더한 값이 코사인 유사도입니다. 이 값이 큰 순서대로 다섯 건을 꺼내는 것이 아래 예입니다.

![질문과 기록을 각각 벡터로 바꾸고 가까운 기록 다섯 개를 검색한 뒤 별도 생성 모델이 답을 만드는 과정]({{ '/img/reviews/2026/embeddinggemma-biomed/retrieval.svg' | relative_url }})

검색기는 근거를 고르고 생성기는 그 근거로 답합니다. (출처: [모델 카드의 EHRQA 평가](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#key_performance_metrics)를 바탕으로 재구성)
{: .caption}

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Model information**

**Description · How to use.** 모델 이름 옆에는 740M이라고 쓰여 있는데 정작 영상 평가표에서는 440M으로 비교합니다. M은 백만 개입니다. 배포 파일에 들어 있는 가중치를 전부 세면 7억 4천만 개입니다. 그중 3억 개는 기존 도구와의 호환을 위해 남겨 둔 오디오 인코더입니다. 이번 버전에서 의료 음성에 맞춰 학습하거나 검증한 부분은 아닙니다. (출처: [구성별 크기](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#description))

| 사용 범위 | 활성 파라미터 | bfloat16 기준 대략적인 크기 |
| --- | ---: | ---: |
| 텍스트 | 270M | 550 MB |
| 텍스트와 영상 | 440M | 880 MB |
| 오디오까지 포함 | 740M | 1.5 GB |

카드는 Sentence Transformers, vLLM, SGLang에서 모델을 불러오는 예를 차례로 보여줍니다. 출시 당시 Hugging Face와 Kaggle 등에서 가중치를 제공했고, 기기에서 실행할 수 있는 LiteRT 버전도 공개했습니다. (출처: [사용법](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#how_to_use), [공식 출시 글](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/))

**Best practices.** 검색창에 적은 문구와 검색 대상인 문헌은 역할이 다릅니다. 예컨대 ‘흉부 영상 판독문 검색’이라는 같은 주제라도 질문 쪽에는 검색할 문구가, 문헌 쪽에는 제목과 내용이 들어갑니다. 아래는 카드의 형식에 가상의 문구를 넣은 예입니다. (출처: [작업별 접두어](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#task_instruction_prefixes))

```text
task: search result | query: 흉부 영상 판독문 검색
title: 흉부 영상 자료집 | text: 촬영 방향별 판독문 예시 모음
```

텍스트만 다루면 영상과 오디오 모듈을 빼도 기본 출력은 그대로 768차원입니다. 이와 별개로 색인에 저장할 벡터는 앞 512개나 256개만 남길 수 있습니다. 앞부분만 써도 의미를 보존하도록 여러 길이에서 함께 학습한 방식이 Matryoshka Representation Learning(MRL)입니다. 잘라 낸 벡터는 길이가 달라지므로 float32로 다시 길이를 1로 맞춥니다. 질의와 색인의 차원도 같아야 합니다. 카드는 모델 계산에 float16을 쓰면 표현 범위를 넘어 결과가 망가질 수 있어 bfloat16 또는 float32를 지정합니다. (출처: [동적 로딩](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#dynamic-modality-loading), [차원과 정밀도](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#matryoshka_dimension_truncation_and_numerical_precision))

여러 장의 영상은 한 입력 안에 순서대로 넣습니다. 단일세포 데이터도 별도 입력 형식으로 평가했습니다. 텍스트와 영상은 8,192토큰을 나눠 씁니다. 기본 설정에서 사진 한 장에 280토큰을 쓰므로 네 장이면 텍스트 등에 쓸 수 있는 몫은 최대 7,072토큰입니다. 입력 한도와 실제 검증 범위는 구분해야 합니다. 의료 영상 여러 장을 함께 쓰는 평가는 검사 한 건당 네 장까지였습니다. (출처: [입력 예산](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#context_budget_by_modality))

**Examples · Model architecture overview.** 카드의 예제는 문헌과 영상 검색에서 시작해 분류와 미세조정까지 이어집니다. 내부에서는 24층의 양방향 트랜스포머가 앞뒤 문맥을 함께 읽습니다. 각 위치의 표현을 평균으로 모으고 512차원에서 768차원으로 투영한 뒤 길이를 맞춥니다. (출처: [예제](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#examples), [구조](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#model_architecture_overview))

**Technical specifications · Inputs and outputs.** 여기서 512라는 숫자가 두 번 나옵니다. 트랜스포머 안에서 한 위치를 표현하는 폭이 512이고, 최종 768차원 벡터를 줄일 때 선택할 수 있는 길이 중 하나도 512입니다. 색인에 들어가는 것은 최종 벡터입니다. (출처: [사양](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#technical_specifications), [입출력](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#inputs_and_outputs))

**Performance and validation · Key performance metrics.** 기본 평가는 768차원입니다. 카드가 요약한 ‘33개 중 32개 우세’는 영상·과학 그림·텍스트 과제 27개에서 MedSigLIP과 비교한 26승에 사람 단일세포 분류 6개에서 scFoundation과 비교한 6승을 더한 값입니다. 과제마다 상대와 채점법이 달라 하나의 정확도로 환산할 수 없습니다.

| 과제와 지표 | 의생명 특화 모델 | EmbeddingGemma 2 | MedSigLIP |
| --- | ---: | ---: | ---: |
| MIMIC-CXR 영상 → 글, Recall@5 | 49.96 | 0.55 | 13.66 |
| MIMIC-CXR 글 → 영상, Recall@5 | 44.27 | 0.44 | 11.29 |
| VinDr-Mammo 밀도 분류, 선형 분류기 정확도 | 86.00 | 85.30 | 87.10 |
| 같은 환자의 FHIR 기록 검색, Recall@5 | 98.49 | 87.55 | 62.19 |

밀도 분류에서는 오히려 MedSigLIP이 1.10%p 앞섭니다. 한편 유방 촬영 영상 네 장을 한꺼번에 읽히는 실험에서 BI-RADS 분류의 매크로 AUROC는 75.29로, 네 벡터를 따로 구해 평균한 경우보다 3.40점 높았습니다. AUROC는 양성 사례에 음성보다 높은 순위를 매기는 능력을 재고, 매크로 평균은 항목별 결과에 같은 무게를 줍니다. 위 표의 밀도 분류 정확도와는 과제도 척도도 다릅니다. (출처: [영상·텍스트 평가 및 다중 시점 비교](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#clinical_imaging_scientific_figures_and_biomedical_text_768d))

단일세포 평가에서는 모델을 고정한 채 출력 위에 단순한 선형 분류기를 학습해 정보가 얼마나 구분되는지 봤습니다. 사람 대상 여섯 과제와 학습 분포 밖의 생쥐 대상 세 과제를 따로 보고합니다. 후자는 앞의 33개에 들어가지 않습니다. (출처: [선형 분류 평가](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#single-cell_transcriptomics_linear_probing_768d))

이어지는 검색 증강 생성(RAG) 실험은 검색 결과를 생성 모델에 건네고 최종 답을 채점합니다. 생성 모델 두 종류에 벤치마크 열 개씩을 적용했습니다. 카드가 보고한 20번의 개선은 각각 근거를 주지 않은 조건과 비교한 결과입니다. 검색기끼리의 비교는 아래에서 다시 보겠습니다. (출처: [생성까지 포함한 평가](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#end-to-end_clinical_and_multimodal_rag_768d))

범용 다국어 평가 MTEB v2의 131개 과제 평균은 기존 모델 61.36, 특화 모델 59.31입니다. 색인의 벡터를 줄인 실험에서는 아래처럼 256차원까지와 그 아래에서 양상이 달라집니다. (출처: [다국어 평가](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#general-domain_multilingual_preservation_768d), [차원 축소 실험](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#evaluation_results_with_vector_truncation_mrl))

| 차원 | 임상 텍스트 4개 평균 Recall@1 | 의생명 33개 과제 평균 |
| ---: | ---: | ---: |
| 768 | 47.31 | 65.46 |
| 512 | 47.39 | 65.33 |
| 256 | 46.04 | 64.78 |
| 128 | 39.96 | 61.20 |

128차원은 학습 때 손실을 계산한 길이에 포함되지 않았습니다. 이 표는 검색을 모두 1순위로 채점하고, 환자 구분 없이 기록을 모은 후보군과 MIMIC-CXR 검증 자료 672건을 씁니다. 앞서 같은 환자의 기록 다섯 건 안에서 찾은 98.49와 직접 비교하기 어려운 이유입니다.

### 📖 **Chapter 2: Data card**

**Dataset overview.** 공개 자료와 비식별 처리한 라이선스 자료 등 29개 말뭉치로 이어서 학습했습니다. 짝이 맞는 영상과 설명은 가까이 두고, 관련 없는 자료는 멀리 보내는 대조 학습입니다. 실제로는 관련된 자료를 잘못 밀어내는 문제를 줄이는 장치도 넣었습니다. 범용 검색 능력을 유지하기 위해 기존 모델의 일반 자료를 약 5% 섞었습니다. (출처: [학습 데이터](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#training))

**Evaluation · Source · Data processing and de-identification.** 같은 사람의 다른 촬영본이 학습과 평가에 나뉘어 들어가면 새 환자를 만났을 때보다 문제가 쉬워질 수 있습니다. 카드에 따르면 자료에 맞춰 환자, 검사 또는 슬라이드 단위로 나눴고 CheXpert 등은 미세조정에서 제외했습니다. 영상·문헌과 더불어 Synthea로 만든 합성 기록도 사용했습니다. 여러 패널이 붙은 논문 그림은 패널별로 잘라 각 설명과 연결했습니다. (출처: [평가와 자료 출처](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#evaluation), [데이터 처리](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#data_processing_and_de-identification))

### 📖 **Chapter 3: Implementation information**

**Software.** 학습에는 Google Cloud TPU와 JAX를 사용했습니다. 앞서 나온 vLLM과 SGLang은 완성된 모델을 서비스에 올리는 예시입니다. (출처: [구현 환경](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#software))

### 📖 **Chapter 4: Ethics, usage, and limitations**

**Ethics and safety · Intended use · Benefits.** 이 모델에는 문장을 생성하는 디코더가 없습니다. 원본을 외부 API로 보내지 않고 기관 안에서 검색할 수 있고, 개발자는 검색 결과와 원문을 전문가에게 함께 보여줄 수 있습니다. 카드가 정한 사용 범위는 개발과 연구입니다. (출처: [용도와 이점](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#intended_use))

**Limitations · Ethical considerations and risks · Risks identified and mitigations.** 병원이 바뀌면 촬영 기기와 기록 관행부터 달라집니다. 카드는 기관별·집단별 검증을 요구하고, 원본 3차원 영상 전체나 연속 파형은 이번 버전의 대상에서 제외합니다. 유사도만 보고 임상 판단을 내리는 일을 경계하며, 원문 출처 표시와 전문가 검토, 벡터에 대한 접근 통제도 강조합니다. (출처: [한계](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#limitations), [위험과 대응](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#risks_identified_and_mitigations))

## 평가 결과 심층 분석

이제 첫 질문으로 돌아가 보겠습니다. FHIR는 전자의무기록을 주고받는 표준입니다. 여러 시점에 걸쳐 쌓인 한 환자의 기록에서 질문과 관련된 자료를 상위 다섯 건 안에 얼마나 잘 담는지 본 값이 **Recall@5 98.49**입니다. 그 자료를 받은 MedGemma 2가 답을 맞힌 비율은 **95.00%**입니다. 두 지표의 차이 3.49를 생성기가 틀린 비율이라고 해석할 수는 없습니다. 모델 카드는 질문별로 검색 성공과 답변 정오를 교차 집계한 표를 제공하지 않습니다.

| MedGemma 2의 답변 정확도(%) | 근거 없이 | 범용 검색기 | 특화 검색기 |
| --- | ---: | ---: | ---: |
| FHIR EHRQA · 기록 5건 | 10.76 | 88.14 | 95.00 |
| PubMedQA · 초록 1건 | 54.80 | 72.00 | 71.60 |

생성기는 다시 학습하지 않았습니다. 환자 기록을 아예 주지 않은 조건과 비교하면 84.24%p가 오릅니다. 같은 수의 기록을 주고 검색기만 바꾸면 차이는 **6.86%p**입니다. PubMedQA에선 오히려 0.40%p 낮아집니다. 이 차이에 대한 신뢰구간이나 유의성 검정은 해당 표에 없습니다. (출처: [모델 카드 RAG 결과](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card#end-to-end_clinical_and_multimodal_rag_768d))

## 기술적 함의와 응용

제가 검색 화면에 숫자 하나를 더 붙일 수 있다면, 답변 점수 옆에 ‘근거 문서가 몇 번째에 있었나’를 붙이겠습니다. 필요한 기록이 다섯 번째에 있었는데 화면에서 세 개만 보여줬다면, 문서가 다섯 개 다 넘어갔는데도 답을 틀렸을 때와 손볼 곳이 다르니까요. 이 모델 카드에서 기억해 둘 건 98.49와 95.00 사이에 **검색 결과를 넘겨주는 단계**가 있다는 점입니다.
