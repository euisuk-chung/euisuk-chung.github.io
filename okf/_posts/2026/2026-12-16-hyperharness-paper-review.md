---
type: "Paper Review"
title: "[Paper Review] HyperHarness — AI가 내 취향을 언제 꺼내 써야 할까?"
description: "HyperHarness가 사용자마다 다른 검색 규칙과 답변 지침을 만드는 과정을 두 추천 사례로 따라가고, 개인화 점수와 토큰 비용을 나눠 살펴봅니다."
date: "2026-12-16"
tags:
  - "Paper Review"
  - "AI Agent"
  - "RAG"
  - "Prompt Engineering"
resource: "https://arxiv.org/abs/2611.29062v1"
generated:
  by: "process:blog-review"
  at: "2026-12-16T05:59:45+09:00"
sources:
  - id: "arxiv:2611.29062v1"
    resource: "https://arxiv.org/abs/2611.29062v1"
    title: "HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories"
    author: "Zhaoxuan Tan, Jiachen Zhao, Jingbo Yang, Zheyuan Liu, Chuhan Wang, Pei Zhou, Mengting Wan, Meng Jiang"
status: "stable"
year: "2026"
analyzed_at: "2026-12-16T05:59:26+09:00"
doi: "10.48550/arXiv.2611.29062"
source_authors:
  - "Zhaoxuan Tan"
  - "Jiachen Zhao"
  - "Jingbo Yang"
  - "Zheyuan Liu"
  - "Chuhan Wang"
  - "Pei Zhou"
  - "Mengting Wan"
  - "Meng Jiang"
source_id: "2611.29062"
source_revision: "2611.29062v1"
source_sha256: "97d9b1b0c8edbc170963aa944e8153a88b11bce17cc8026d192eec0224aca586"
source_title: "HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.29062v1"
visual_sources:
  - path: "/img/reviews/2026/hyperharness-paper-review/routes.svg"
    kind: "reviewer-diagram"
    source_url: "https://arxiv.org/html/2611.29062v1#S5.F7"
    caption: "사용자 52와 93의 첫 추천 검색 경로와 전체 추천 평균. 그림 7과 부록 E.2를 바탕으로 그린 도식."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/FEaj6A4o52k"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=FEaj6A4o52k">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

“이번 주말에 볼 만한 영상 좀 골라 줘.”

평소에 스페인어 가족 코미디와 춤 영상을 즐겨 보는 사람이라면, 이 두 가지를 검색어에 넣고 시작해도 괜찮을 것 같습니다. 그런데 음악을 듣다가 암하라어를 공부하고 가끔 집수리 영상까지 찾아보는 사람이라면 어떨까요? 이번에 고를 영상 목록에 어떤 후보가 있는지 먼저 훑어보는 편이 나을 수도 있습니다.

실제로 **HyperHarness**가 두 사용자에게 만들어 준 프로그램은 이렇게 달랐습니다. 흥미롭게도 논문에서 보여 준 첫 추천은 둘 다 실패했습니다. 그런데 여러 번의 추천을 합산하면 두 사람 모두 점수가 올랐습니다. 어떤 기록을 찾아왔고, 그 기록을 답변에 어떻게 쓰라고 했는지 따로 살펴봐야 하는 이유입니다. (출처: [그림 7과 5.5절](https://arxiv.org/html/2611.29062v1#S5.SS5) · [부록 E.2](https://arxiv.org/html/2611.29062v1#A5.SS2))

| 원문 순서 | 읽을 때 붙잡을 질문 |
| --- | --- |
| 1–2장 | 사용자마다 다른 검색 절차를 누가 만들고 어떻게 고칠까요? |
| 3–4장 | 어떤 개인화 과제를 풀었고 비교 대상은 무엇일까요? |
| 5장 | 모델, 사용자 집단, 기록의 양과 질이 바뀌어도 통할까요? |
| 6–7장과 한계 | 기존 개인화 연구와 어디에서 만날까요? |
| 부록 A–E | 비용 산정과 세부 점수, 실제 생성 코드가 어떻게 이어질까요? |

## 핵심 기여와 혁신성

내가 좋아하는 것을 저장해 두면 개인화의 첫 단계는 끝납니다. 다음 문제는 **지금 이 질문에 그 취향을 꺼내 써도 되는가**입니다. 한 번 클릭한 흔적과 여러 번 명시적으로 좋다고 말한 기록의 무게를 똑같이 둘 수는 없습니다.

누구에게나 검색 결과 열 건을 건네는 방식은 곧바로 쓸 수 있습니다. 반대로 사용자 한 명을 위해 검색 프로그램을 여러 개 만들어 겨뤄 보려면 무엇이 좋은 답인지 채점할 자료가 필요합니다. 새로 온 사용자의 기록에는 대개 그 채점표가 없습니다.

연구진은 여러 사용자의 과제 점수를 보며 **개인별 프로그램을 만드는 공통 절차**를 고쳤습니다. 새 사용자가 오면 그 절차를 한 번 적용해 전용 코드를 만들고, 이후의 질문에는 그 코드를 재사용합니다. (출처: [1장과 그림 1](https://arxiv.org/html/2611.29062v1#S1))

## 기술적 세부사항

여기서 하네스는 모델 주변에서 검색과 답변 준비를 맡는 실행 코드입니다. 이 코드가 답변 모델에 넘기는 두 가지를 구분하면 식 3이 읽힙니다.

```math
\begin{aligned}
c &= h_u^{\mathrm{recall}}(q,z) \\
a &= h_u^{\mathrm{apply}}(q,c) \\
\widetilde y &\sim f_\theta(\cdot\mid q,c,a)
\end{aligned}
```

사용자별 하네스 $`h_u`$의 `recall`이 질문 $`q`$와 허용된 기록 저장소 $`z`$에서 근거 $`c`$를 고릅니다. `apply`는 질문과 근거를 받아 답변 지침 $`a`$를 만듭니다. 예를 들어 “지난 평점의 중앙값은 4점”이 근거라면, “평점이 넓게 퍼져 있으니 4점은 약한 단서로만 쓰라”가 지침입니다. 마지막 줄에서 고정된 모델 $`f_\theta`$가 이 세 입력을 읽고 답을 생성합니다. 검색만 쓰는 설정에선 지침이 비어 있습니다. (출처: [식 3](https://arxiv.org/html/2611.29062v1#S2.E3) · [평점 사례](https://arxiv.org/html/2611.29062v1#A5.SS2))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

기록에 남은 행동은 여러 의미를 가집니다. 취향이 오래 유지되는 사람은 짧은 요약만으로도 충분할 수 있습니다. 관심사가 자주 바뀌는 사람에게는 과거에 어떤 일이 있었는지와 지금도 유효한지를 구별하는 과정이 필요합니다.

저자들은 다른 신경망의 가중치를 만들어 주는 하이퍼네트워크에서 발상을 가져왔습니다. 여러 사용자에게서 공통의 생성 방법을 익히되, 한 사람의 기록을 받았을 때 내놓는 결과물은 검색어를 만들고 근거를 해석하는 프로그램입니다. 여기서 두 질문이 생깁니다. 코드는 어디까지 바꿔도 될까요? 정답 코드가 없는데 개선 여부는 어떻게 알까요? (출처: [1장](https://arxiv.org/html/2611.29062v1#S1))

### 📖 **Chapter 2: Methodology**

#### 2.1 Problem Formulation

식 1과 2에서 과거 기록이 두 번 등장합니다. 처음에는 어떤 코드를 만들지 정하기 위해, 그다음에는 개별 질문에 답할 근거를 찾기 위해서입니다. 처음 허용된 기록을 읽은 생성기는 실행 규칙과 예산 안에서 개인용 하네스를 만듭니다. 이때 테스트 질문이나 정답, 점수는 볼 수 없습니다.

이후에도 사용자별 코드는 고정됩니다. 다만 시간 순서에 따라 새 관찰을 허용하는 평가에서는 검색 가능한 저장소가 달라집니다. 같은 검색 함수가 어제와 오늘 다른 결과를 줄 수 있는 이유입니다. (출처: [식 1](https://arxiv.org/html/2611.29062v1#S2.E1) · [식 2](https://arxiv.org/html/2611.29062v1#S2.E2))

#### 2.2 Harness Generation and Execution

생성기는 행동 기록을 정리해 코드 작성 모델에 넘깁니다. 모델이 코드를 돌려주면 실행 환경에서 가상 요청과 허용된 기록으로 문법과 실행 가능성을 확인합니다. 실행 오류를 고칠 기회는 있지만, 이 과정에서 “추천이 틀렸으니 검색어를 바꾸라”는 피드백은 받지 않습니다. (출처: [그림 2](https://arxiv.org/html/2611.29062v1#S2.F2))

**Editing Boundaries and Runtime Interface**에서 정한 수정 권한은 세 층입니다.

| 구분 | 책임과 수정 범위 |
| --- | --- |
| 호스트 | 접근 가능한 데이터, 연산 한도, 채점, 코드 검사 규칙을 고정합니다. |
| 공유 생성기 | 여러 사람의 점수를 보며 기록 요약법, 작성 프롬프트, 공통 실행 코드를 고칩니다. |
| 개인용 코드 | 정해진 자리에 사용자 상태와 검색·필터·지침 함수를 채웁니다. |

예를 들어 `user_route`가 검색 여부와 검색어, 깊이를 정하면 `user_keep`이 결과를 거르고 `user_guidance`가 답변 지침을 씁니다. 선택적으로 다른 처리 경로를 써도 공통 진입점을 덮어쓸 수 없습니다. 호스트는 파이썬 구문 트리를 검사해 모듈 가져오기, 입출력, 중간 모델 호출 같은 동작을 제한합니다. (출처: [2.2절](https://arxiv.org/html/2611.29062v1#S2.SS2))

#### 2.3 Training and Inference

**Cross-User Generator Optimization**의 목표는 훈련 사용자별 기대 점수의 평균을 최대화하는 생성기 사양을 찾는 것입니다. 사양에는 코드와 프롬프트가 들어갑니다. 식 4의 기대값을 매번 정확히 계산할 수 없으므로, 실제 탐색에서는 식 5처럼 같은 라운드의 사용자들로 후보를 비교합니다.

```math
\widehat J_r(S)=\frac{1}{|\mathcal P_r|}
\sum_{u\in\mathcal P_r}m_u(h_{u,S})
```

$`S`$는 비교할 사양, $`\mathcal P_r`$은 이번 라운드에 참여하는 사용자 집합입니다. 각 사람에게 만든 프로그램 $`h_{u,S}`$의 과제 점수 $`m_u`$를 더하고 사람 수로 나눕니다. 질문 100개를 보낸 사람과 10개를 보낸 사람이 최종 평균에 똑같이 한 표씩 행사합니다.

최적화 모델은 기존 코드와 실행 기록에서 점수가 오른 사례와 떨어진 사례를 보고 수정안을 만듭니다. 원칙적으로 평균이 올라야 채택하고 동점이면 기존 사양을 유지합니다. 후보마다 개인용 코드를 새로 생성하므로 점수 차이에는 생성 과정의 변동도 섞입니다. (출처: [식 4](https://arxiv.org/html/2611.29062v1#S2.E4) · [식 5](https://arxiv.org/html/2611.29062v1#S2.E5))

**Zero-Search Inference at Deployment**에서 사라지는 것은 새 사용자에게 여러 후보를 시험하고 과제 점수로 승자를 고르는 과정입니다. 개인용 코드를 만드는 비용도, 질문에 맞춰 기록을 검색하는 과정도 남습니다. (출처: [2.3절](https://arxiv.org/html/2611.29062v1#S2.SS3))

### 📖 **Chapter 3: Experimental Settings**

#### 3.1 Models and Datasets

코드를 작성하고 공통 생성기를 고친 모델은 `gpt-6-sol`입니다. 최종 답변은 Qwen3.5-9B, Qwen3.8-27B, GPT-5.6-Luna가 각각 담당했습니다. 세 모델의 가중치는 그대로 두고 아래의 세 과제를 조합해 총 아홉 가지 조건을 만들었습니다. 훈련과 테스트에는 서로 다른 사람이 참여합니다. (출처: [3.1절](https://arxiv.org/html/2611.29062v1#S3.SS1))

| 평가 | 과제 | 테스트 인원 |
| --- | --- | ---: |
| PersonaMemv3 | 추천, 바뀐 취향, 과잉 개인화 억제, 선제 행동 | 75명 |
| Mem-PAL | 사용자 선호에 맞는 해결책 선택 | 50명 |
| MemoryCD | 책·전자제품·미용 이력으로 가정용품 반응 예측 | 223명 |

#### 3.2 Baselines and Evaluation

**기록과 메모리 비교군**은 기록을 아예 주지 않는 경우부터 시작합니다. Long Context는 최근 기록을 통째로 채우고 BM25는 질문과 어휘상 관련 있는 기록 열 건을 찾습니다. Rolling Memory는 사건 20건마다 요약을 갱신하고, Mem0 with RAG는 모델이 만든 기억에서 MiniLM으로 열 건을 꺼냅니다.

**에이전트와 최적화 비교군**에는 도구를 쓰는 Codex CLI, 결과를 돌아보며 프롬프트를 고치는 GEPA, 실행 내역을 보며 프로그램을 고치는 Meta-Harness가 있습니다. **평가**에서는 먼저 개인별 점수를 내고 그 평균을 구했습니다. 과제에 따라 규칙과 모델 채점, 선호와 어긋난 선택에 대한 감점, 순위와 텍스트 유사도 등을 씁니다. 서로 다른 데이터셋의 1점은 의미가 다릅니다. (출처: [3.2절](https://arxiv.org/html/2611.29062v1#S3.SS2) · [부록 A](https://arxiv.org/html/2611.29062v1#A1))

### 📖 **Chapter 4: Results**

먼저 같은 검색법을 모든 사람에게 적용한 결과를 보겠습니다. PersonaMemv3에서 Qwen3.5-9B에 이력을 주지 않았을 때는 45.54점입니다. Rolling Memory의 요약을 주면 44.51점으로 오히려 낮아졌습니다. 반면 GPT-5.6-Luna에선 같은 두 조건이 53.90점과 57.79점입니다. 모델에 따라 요약을 만들어 활용한 결과가 달라집니다. (출처: [표 1](https://arxiv.org/html/2611.29062v1#S4.T1))

다음은 사용자별 최적화까지 포함한 비교입니다. 표 1에서 HyperHarness의 점수와 각 조건에서 가장 높은 비교군 점수를 순서대로 옮겼습니다. 굵은 숫자는 둘 중 높은 쪽입니다.

| 과제 | Qwen3.5-9B | Qwen3.8-27B | GPT-5.6-Luna |
| --- | ---: | ---: | ---: |
| PersonaMemv3 | **54.51** / 48.56 | 52.83 / **53.14** | **58.59** / 57.79 |
| Mem-PAL | **32.77** / 29.38 | 30.04 / **30.08** | **31.27** / 30.92 |
| MemoryCD | **35.23** / 34.94 | **34.51** / 33.64 | **38.56** / 38.31 |

아홉 조건 중 일곱 곳에서 1위였습니다. 나머지 두 곳에서 앞선 방법은 모두 GEPA입니다. Qwen3.5-9B의 PersonaMemv3에서 Long Context를 5.95점 앞섰고, Mem-PAL에선 Meta-Harness를 3.39점 앞섰습니다. (출처: [표 1, PDF 6쪽](https://arxiv.org/pdf/2611.29062v1#page=6))

끝으로 비용을 보면 Mem-PAL의 Qwen3.5-9B에서 BM25는 질문당 5.02천 토큰에 27.43점, HyperHarness는 11.82천 토큰에 32.77점입니다. 검색을 단순하게 유지하는 쪽이 더 저렴한 조건도 있습니다. 이때 HyperHarness의 토큰 수는 별도 반복 실험에서 측정했습니다. (출처: [4장](https://arxiv.org/html/2611.29062v1#S4) · [부록 A](https://arxiv.org/html/2611.29062v1#A1))

### 📖 **Chapter 5: Analysis**

#### 5.1 Model-Dependent Harnesses

같은 생성기의 초기 버전과 최적화한 버전을 비교하면, 아홉 조건 가운데 일곱 곳에서 모델에 들어가는 토큰이 줄면서 점수가 올랐습니다. PersonaMemv3의 Qwen3.5-9B는 입력 토큰을 17.4% 줄이고 7.96점을 더 얻었습니다. 앞서 본 5.95점과 비교 대상이 다릅니다. 이번 기준은 공통 생성기를 고치기 전의 점수입니다. (출처: [그림 3](https://arxiv.org/html/2611.29062v1#S5.F3) · [표 3](https://arxiv.org/html/2611.29062v1#A3.T3.fig1))

#### 5.2 Generalization to Unseen User Clusters

평소 관심사가 비슷한 사람들끼리 묶은 다음, 일부 집단을 통째로 훈련에서 뺐습니다. 두 Qwen 모델 모두 PersonaMemv3와 Mem-PAL에서는 최적화한 생성기가 초기 버전과 여섯 비교군을 앞섰습니다. 반면 MemoryCD의 9B 모델에서는 초기 34.08점이 최적화 후 32.10점으로 떨어졌습니다. Long Context는 33.23점이었습니다. 저자들은 이 조건에서 사람의 성향과 상품 분야가 동시에 바뀐다는 점에 주목합니다. (출처: [그림 4](https://arxiv.org/html/2611.29062v1#S5.F4) · [표 4](https://arxiv.org/html/2611.29062v1#A3.T4.fig1))

#### 5.3 Robustness to User History

이번에는 기록을 일부러 훼손했습니다. 최근 10%만 남겨도 PersonaMemv3에서는 최적화한 하네스가 전체 기록을 쓸 수 있는 Long Context와 BM25를 앞섰습니다. 더 눈에 띄는 대조는 **같은 기록을 지울 때와 엉뚱한 글로 채울 때**입니다. Mem-PAL에서는 원문 토큰 약 절반을 무관한 글로 바꾼 쪽이 해당 기록을 삭제한 쪽보다 9.16점 낮았습니다. 짧은 기록에서 그럴듯한 잡음이 어떤 영향을 주는지 보여 줍니다. (출처: [5.3절](https://arxiv.org/html/2611.29062v1#S5.SS3) · [그림 9](https://arxiv.org/html/2611.29062v1#A3.F9))

#### 5.4 Efficiency Analysis

MemoryCD에서 Qwen3.5-9B로 사용자 223명의 요청 2,676건을 맞춰 비교했습니다. **답변할 때** 평균 토큰 수는 Long Context의 32,512.22개에서 3,147.28개로 줄었습니다. 논문 제목 아래 초록에 등장하는 90.32%가 이 비교에서 나옵니다. 설정 비용은 뒤에서 따로 계산해 보겠습니다. (출처: [1장](https://arxiv.org/html/2611.29062v1#S1) · [5.4절](https://arxiv.org/html/2611.29062v1#S5.SS4))

여러 명에게 서비스를 제공하면 공유 생성기를 고치는 초기 비용을 나눠 부담할 수 있습니다. 사용자당 기록을 200건으로 제한한 그림 6에서 누적 최적화 토큰이 GEPA나 Meta-Harness보다 적어지는 시점은 조건별로 약 9~35명입니다. 그래프의 점선은 500명까지 추정한 구간입니다. 실제 서비스 요금의 손익분기점으로 옮겨 읽기는 어렵습니다. (출처: [그림 6, PDF 8쪽](https://arxiv.org/pdf/2611.29062v1#page=8))

#### 5.5 Case Study

첫 문단의 두 사람으로 돌아가 보겠습니다. 연구진은 PersonaMemv3에서 단기 선호 라벨 비중이 양 극단인 두 사용자를 골라 같은 생성기에 맡겼습니다. 52번은 추천 요청이라는 사실만 확인하면 검색어가 정해집니다. 93번은 추천할 후보 안에 어떤 단어가 들어 있느냐에 따라 검색 주제가 달라집니다.

![52번은 가족 코미디와 춤 기록 3건, 93번은 음악 태그에 맞는 기록 5건을 골랐지만 첫 추천 점수는 둘 다 0점입니다.]({{ '/img/reviews/2026/hyperharness-paper-review/routes.svg' | relative_url }})

두 사용자의 첫 검색 경로와 추천 평균 점수 변화를 재구성했습니다. (출처: [그림 7, PDF 9쪽](https://arxiv.org/pdf/2611.29062v1#page=9) · [부록 E.2](https://arxiv.org/html/2611.29062v1#A5.SS2))
{: .caption}

NDCG@5는 상위 다섯 자리에 정답에 해당하는 항목을 얼마나 앞쪽에 올렸는지 보는 지표입니다. 그림의 첫 요청에서는 둘 다 첫 검색으로 기록을 담을 공간을 다 썼고, 정답과 헷갈리기 쉬운 다른 후보들이 상위권에 남았습니다. 초기·최적화 버전 모두 이 요청에서 0점을 받았습니다.

여기서 전체 추천을 모은 평균과 사용자당 70개 과제를 모은 종합 점수도 구분해야 합니다. 그림 아래 숫자는 추천 평균입니다. 종합 점수는 52번이 50.29점에서 56.30점으로, 93번이 45.84점에서 52.03점으로 올랐습니다. 이 기록으로는 특정 검색어 하나가 점수를 얼마나 올렸는지 분리할 수 없습니다. (출처: [5.5절](https://arxiv.org/html/2611.29062v1#S5.SS5))

### 📖 **Chapter 6: Related Work**

**LLM personalization**에서는 기록을 프롬프트에 넣거나 요약하는 방법부터 개인용 가중치, 선호 기반 보상, 기억과 계획을 조정하는 에이전트까지 살펴봅니다. **Automated agent and harness design**에서는 프롬프트를 고치던 자동화가 실행 코드와 수정 절차 자체로 넓어지는 흐름을 짚습니다. 두 연구 흐름이 만나는 지점은 누군가의 취향을 읽고 그 사람에게 맞는 검색 프로그램을 만드는 공통 절차입니다. (출처: [6장](https://arxiv.org/html/2611.29062v1#S6))

### 📖 **Chapter 7: Conclusion**

저자들은 무엇을 선택하고 어떻게 해석할지 정하는 코드에서도 개인화 효과가 나타났다고 정리합니다. 낯선 사용자 집단으로 옮길 때의 성능과 기록 품질에 대한 민감도는 적용 조건으로 남습니다. (출처: [7장](https://arxiv.org/html/2611.29062v1#S7))

#### Limitations

실험 범위는 세 벤치마크의 제한된 검색·지침 인터페이스입니다. 방법별 평가 대상과 과제 범위가 조금씩 달랐고, 강건성 실험은 데이터셋당 12명과 난수 시드 하나를 썼습니다. 최적화와 코드 생성 모두 확률적입니다. 저자들은 실제 배포 시 생성 코드의 검증과 이력 접근 통제, 개인정보 보호가 필요하다고 명시합니다. (출처: [Limitations](https://arxiv.org/html/2611.29062v1#Sx1))

### 📖 **Chapter A: Implementation Details**

초기 생성기 평가 뒤 최대 열 라운드를 탐색합니다. MemoryCD의 GPT-5.6-Luna에서는 다섯 훈련 집단 중 세 곳 이상에서 개선하고 초기 버전 대비 과제별 퇴보도 검사해야 후보가 통과합니다. 입력 상한은 32,768토큰입니다. Mem-PAL과 MemoryCD 하네스는 요청별 최종 답변을 한 번 호출하지만 Codex CLI는 최대 12회, 600초까지 허용합니다.

PersonaMemv3는 규칙과 gpt-5.5 채점을 병행합니다. Mem-PAL 영어 기계번역 부분집합은 긍정 적중 수에서 부정 적중 수를 빼고 50을 곱해 −100~100점으로 평가합니다. GPT-5.6-Luna의 Mem-PAL과 MemoryCD에서는 일부 과제만 평가에 포함했습니다. (출처: [부록 A](https://arxiv.org/html/2611.29062v1#A1))

### 📖 **Chapter B: Data Statistics**

훈련 사용자 수는 PersonaMemv3 25명, Mem-PAL 50명, MemoryCD 100명입니다. 테스트 과제 수는 각각 5,700건, 408건, 2,676건입니다. 사람당 평균 질문은 각각 76개, 8.16개, 12개입니다. 개인용 코드를 만드는 데 똑같은 토큰을 썼어도 질문당 나눠 부담하는 비용은 달라집니다. (출처: [표 2](https://arxiv.org/html/2611.29062v1#A2.T2))

### 📖 **Chapter C: Supplementary Analyses**

**C.1 Model-Dependent Harnesses.** MemoryCD의 일치하는 질문 2,436건에서 Qwen3.8-27B와 GPT-5.6-Luna가 받은 이력 텍스트는 같았습니다. 그런데 후자의 답변 지침은 글자 수가 43.3% 적었습니다. 같은 기록을 써도 모델에 건넬 해석 지침의 길이가 달라집니다. (출처: [부록 C.1](https://arxiv.org/html/2611.29062v1#A3.SS1))

**C.2 Generalization to Unseen User Clusters.** 집단을 분리한 실험에서 훈련 인원은 MemoryCD 56명, Mem-PAL 24명, PersonaMemv3 12명입니다. **C.3 Optimization Dynamics**의 별도 훈련 곡선에서는 GPT-5.6-Luna의 PersonaMemv3 훈련 점수가 2.71점 오르는 동안 짝을 맞춘 테스트 점수는 1.26점 올랐습니다. 채택한 생성기를 유지한 라운드는 그래프가 평평하게 이어집니다. (출처: [부록 C.2](https://arxiv.org/html/2611.29062v1#A3.SS2) · [그림 8과 부록 C.3](https://arxiv.org/html/2611.29062v1#A3.SS3))

**C.4 Robustness to User History.** 최근 기록과 무작위 기록을 남기는 실험은 건수, 삭제와 교체를 비교하는 실험은 토큰 수를 기준으로 삼았습니다. 교체한 글은 박물관·지질·천문대 목록에서 가져왔습니다. 조건마다 코드를 다시 만들었고 Mem-PAL 생성기도 표 1과 다릅니다. (출처: [부록 C.4](https://arxiv.org/html/2611.29062v1#A3.SS4))

**C.5 Connection to Hypernetworks.** 하이퍼네트워크는 보통 미분 가능한 가중치를 만들고 역전파로 학습합니다. HyperHarness는 사람이 열어볼 수 있는 코드를 만들고 과제 점수와 실행 기록을 보고 수정합니다. 답변 모델 내부에 접근할 수 없어도 적용할 수 있는 이유입니다. (출처: [표 6](https://arxiv.org/html/2611.29062v1#A3.T6))

### 📖 **Chapter D: Detailed Subcategory Results**

PersonaMemv3의 절제 항목은 불필요한 개인화를 피하는 여섯 과제를 묶었습니다. Mem-PAL의 일·학업, 건강, 가족·사회생활, 일상·여가는 저자들이 분석을 위해 별도로 나눈 분류입니다. MemoryCD에서는 상품 순위, 평점 예측, 리뷰 제목 요약, 리뷰 본문 생성에 같은 가중치를 줍니다. 평점 오차는 평균 절대 오차를 4로 나눠 1에서 빼고, 제목과 본문은 기준 문장과의 공통 부분 수열을 보는 ROUGE-L로 평가합니다. (출처: [부록 D](https://arxiv.org/html/2611.29062v1#A4))

### 📖 **Chapter E: Prompt Templates and Personalized Harness Examples**

**E.1 Prompt Templates.** 표 10은 공유 생성기를 고치는 지시문입니다. 표 11~13은 코드 작성 모델에 보내는 메시지 하나를 나눠 실었습니다. 표 14는 실행 규칙, 표 15는 실행 오류를 받은 뒤의 수정 요청, 표 16은 최종 답변 입력입니다. 이 사례에서 작성 호출과 검사 횟수의 상한은 각각 10회에서 7회로 줄었습니다. 한 사람의 하네스를 한 번 구성한다는 설명에는 이 수정 과정이 포함됩니다. (출처: [부록 E.1](https://arxiv.org/html/2611.29062v1#A5.SS1))

**E.2 Personalized Harness Examples.** 아래는 첫 두 사례에서 실제로 실행된 경로를 간추린 설명용 의사코드입니다.

```text
52번의 추천 요청 → 고정 검색어 두 개 제안
  첫 검색에서 기록 3건(10,999자)으로 공간을 채움 → 두 번째 검색 생략

93번의 추천 요청 → 후보 안에서 주제 단서 탐색
  #latinmusic 발견 → 음악 취향 관련 기록을 최대 20건 검색 → 5건 전달
```

세 번째 사례에서는 업무 계획을 묻는다고 바로 조언을 붙이지 않습니다. 검색된 글까지 조건을 만족할 때만 지침을 보냅니다. 네 번째 사례의 지침 함수는 과거 평점 738개의 중앙값과 분포를 사용합니다. 함수 자체는 이번에 검색한 글을 읽지 않지만, 답변 모델에는 검색된 근거 10,999자가 전달됐습니다. **지침 함수가 읽은 것과 답변 모델이 본 것이 다릅니다.** (출처: [부록 E.2의 네 사례](https://arxiv.org/html/2611.29062v1#A5.SS2))

## 실험 결과 심층 분석

처음 질문으로 돌아가면 가장 흥미로운 지표는 과도한 개인화를 피한 점수입니다. 아래는 PersonaMemv3의 Qwen3.5-9B 결과입니다. (출처: [표 7](https://arxiv.org/html/2611.29062v1#A4.T7))

| 방법 | 개인화 | 추천 | 절제 |
| --- | ---: | ---: | ---: |
| 기록 없음 | 42.89 | 26.89 | 69.48 |
| Long Context | 46.34 | 36.65 | 63.03 |
| BM25 | 47.25 | 32.46 | 66.88 |
| HyperHarness | 51.40 | 39.27 | 77.74 |

기록을 길게 넣으면 추천 점수는 9.76점 오르지만 절제 점수는 6.45점 떨어집니다. HyperHarness에서는 두 지표가 함께 올랐습니다. 다른 과제에서는 손익이 갈립니다. MemoryCD의 Qwen3.8-27B에서 Long Context 대비 상품 순위는 24.39점에서 28.39점으로 올랐고 리뷰 제목 요약은 13.58점에서 12.34점으로 내려갔습니다. 주요 비교의 신뢰구간과 유의성 검정은 논문에 보고되지 않았습니다. (출처: [표 9](https://arxiv.org/html/2611.29062v1#A4.T9) · [평가 범위](https://arxiv.org/html/2611.29062v1#Sx1))

비용에도 두 숫자가 있습니다. 표 1은 사용자마다 설정과 실행에 쓴 토큰을 더해 예정된 질문 수로 나눈 다음 사용자별로 동일하게 가중합니다. 채점과 공통 생성기 훈련은 제외합니다. MemoryCD의 9B 모델에서 이 기준으로 보면 질문당 약 32,510개에서 4,960개로 **약 84.7% 감소**합니다. 표의 반올림 값으로 직접 계산한 비율입니다. 답변 단계만 비교한 90.32%와 차이가 나는 만큼, 어느 작업까지 포함했는지 먼저 확인해야 합니다. (출처: [표 1](https://arxiv.org/html/2611.29062v1#S4.T1) · [비용 정의](https://arxiv.org/html/2611.29062v1#A1) · [5.4절](https://arxiv.org/html/2611.29062v1#S5.SS4))

## 기술적 함의와 응용

제게 가장 인상적인 대목은 93번 사용자의 검색어를 바꾼 단서가 이번 추천 후보에 적힌 해시태그였다는 점입니다. 음악도 집수리도 좋아하는 사람을 한 문장으로 정확하게 요약했더라도, 지금 어느 쪽 기억을 불러와야 할지는 여전히 결정해야 합니다.

개인화 기능을 검토할 때도 이 구분을 써 볼 수 있습니다. 엉뚱한 추천이 나왔다면 관련 기록이 저장돼 있었는지, 검색 결과에 들어왔는지, 답변 지침이 그 기록을 얼마나 강하게 반영했는지를 순서대로 짚는 겁니다. HyperHarness의 사례에서는 검색어를 두 개 만들어 놓고도 첫 검색이 공간을 모두 써 버려 두 번째 검색은 시작조차 못 했습니다. 답변 한 줄만 봤다면 놓쳤을 장면입니다.
