---
type: "Paper Review"
title: "[Paper Review] Language Model Harnesses can be Compositional Generalizers — 긴 문제를 익숙한 호출로 나누는 법"
description: "재귀 언어 모델 하네스가 긴 문맥을 나누어 읽는 방식과, 합성 환경에서 배운 분해 전략이 긴 실제 과제의 점수와 토큰 사용량을 어떻게 바꾸는지 살펴봅니다."
date: "2026-12-12"
tags:
  - "Paper Review"
  - "AI Agent"
  - "머신러닝"
  - "강화학습"
resource: "https://arxiv.org/abs/2611.28298v1"
generated:
  by: "process:blog-review"
  at: "2026-12-12T06:07:57+09:00"
sources:
  - id: "arxiv:2611.28298v1"
    resource: "https://arxiv.org/abs/2611.28298v1"
    title: "Language Model Harnesses can be Compositional Generalizers"
    author: "Alex L. Zhang, Souradip Chakraborty, Omar Khattab"
status: "stable"
year: "2026"
analyzed_at: "2026-12-12T06:07:57+09:00"
source_authors:
  - "Alex L. Zhang"
  - "Souradip Chakraborty"
  - "Omar Khattab"
source_id: "2611.28298"
source_revision: "2611.28298v1"
source_title: "Language Model Harnesses can be Compositional Generalizers"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.28298v1"
visual_sources:
  - path: "/img/reviews/2026/compositional-harnesses-review/figure-2-harness-abstractions.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28298v1#S2.F2"
    caption: "외부 문맥에서 일부만 읽기, 코드로 도구 호출하기, 별도 문맥에서 하위 모델 호출하기. Alex L. Zhang 외, 그림 2, PDF 3쪽, 그림 영역 재단, CC BY 4.0."
    page: 3
    figure: 2
  - path: "/img/reviews/2026/compositional-harnesses-review/figure-3-length-generalization.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28298v1#S3.F3"
    caption: "가는 선은 짧은 학습 입력, 굵은 선은 긴 평가 입력의 평균 보상입니다. 회색 점선은 RLM을 쓴 GPT-6 Astra 기준선입니다. Alex L. Zhang 외, 그림 3, PDF 5쪽, 그림 영역 재단, CC BY 4.0."
    page: 5
    figure: 3
  - path: "/img/reviews/2026/compositional-harnesses-review/figure-6-surrogate-and-recursion.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28298v1#S4.F6"
    caption: "왼쪽은 합성 환경의 분해 전략을 실제 환경으로 옮기는 과정, 오른쪽은 학습한 하네스를 다시 호출하는 과정. Alex L. Zhang 외, 그림 6, PDF 9쪽, 그림 영역 재단, CC BY 4.0."
    page: 9
    figure: 6
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/txSgjG_HPX0"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=txSgjG_HPX0">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

문서 속 질문 787개를 주제별로 분류해 개수를 셀 줄 아는 모델이 같은 종류의 질문 6,374개도 셀 수 있을까요? 논문에 실린 한 실행에서는 같은 분류·집계 절차를 그대로 쓰고 하위 모델 호출을 41회에서 321회로 늘려 두 경우 모두 만점을 받았습니다. 루트 모델이 낸 프로그램에는 문서마다 달라질 내용 대신, 문서를 나누고 분류 결과를 세는 작업이 담겼습니다. 저자들은 이렇게 익숙한 작업을 조합해 새로운 문제를 푸는 능력을 **조합적 일반화**라고 부릅니다. (출처: [부록 D.4의 OOLONG 사례](https://arxiv.org/html/2611.28298v1#A4.SS4))

Alex L. Zhang, Souradip Chakraborty, Omar Khattab은 언어 모델의 호출 순서, 도구, 문맥을 관리하는 실행 구조인 **하네스**에서 이 현상을 연구했습니다. 재귀 언어 모델(Recursive Language Model, RLM) 하네스는 원문을 외부에 두고 필요할 때 코드로 읽거나 하위 모델에 일부를 전달합니다. 전체 과제가 낯설어도 개별 호출이 모델이 익숙하게 처리할 수 있는 작은 과제를 보게 하는 성질을 **국소적 분포 내(locally in-distribution, LID)**라고 합니다. 논문은 짧은 문제에서 배운 절차의 전이, 합성 환경에서의 전략 학습, 배운 절차들을 재귀적으로 이어 붙이는 실험 순서로 진행됩니다. (출처: [arXiv v1 서지](https://arxiv.org/abs/2611.28298v1), [원문 1절](https://arxiv.org/html/2611.28298v1#S1))

| 원문 | 다루는 질문 |
| --- | --- |
| 1 Introduction · 2 Harnesses reduce generalization burden on language models | 하네스가 호출별 입력을 어떻게 바꿀 수 있나요? |
| 3 Composing with existing LM capabilities to generalize | 3.1 입력 길이, 3.2 과제 분야, 3.3 루트 궤적과 하위 호출 평가 |
| 4 Compositional generalization enables localized training | 4.1 짧은 과제의 RL 전이, 4.2 대리 환경 학습, 4.3 재귀 호출을 이용한 전략 조합 |
| 5 Related Work · 6 Conclusion · 7 Acknowledgments | 5.1 프로그램으로 부르는 하위 에이전트, 5.2 모델·하네스 일반화, 결론, 감사의 말 |
| 부록 A–D | 학습 설정과 프롬프트, 합성 환경과 연쇄 과제, 벤치마크별 호출 통계, LID 분석과 실행 사례 |

## 핵심 기여와 혁신성

대화 이력을 매 턴 프롬프트에 붙이는 방식에서는 문서가 길어지거나 도구 출력이 늘수록 루트 모델이 이전 실행과 다른 형태의 입력을 받습니다. 데이터 처리에서는 문서 수가 늘어도 문서 한 건을 분류하는 일은 비슷합니다. 저자들은 이 차이를 실험에 이용합니다. 하네스가 프로그램으로 반복 횟수를 조절하고 하위 모델에 문서 일부만 넘기면, 루트는 분해와 집계를 맡고 하위 모델은 익숙한 분류를 반복할 수 있습니다. (출처: [원문 2절](https://arxiv.org/html/2611.28298v1#S2), [원문 3.1절](https://arxiv.org/html/2611.28298v1#S3.SS1))

이 구조는 학습 데이터 설계에도 적용됩니다. 저자들이 제안한 **대리 하네스 학습(surrogate harness training)**은 긴 실제 자료와 다른 합성 자료를 사용하면서 루트가 배워야 할 검색·분류·집계 순서를 보존합니다. 일부 환경에서는 하위 모델 대신 미리 계산한 응답을 반환해 루트의 실행 궤적, 즉 한 문제를 처음부터 제출까지 풀면서 거친 행동과 응답의 기록을 수집합니다. 이렇게 얻은 합성 궤적으로 Qwen3.8-27B를 지도 미세조정한 RLM-27B는 같은 RLM 하네스에서 8개 평가군 평균을 46.1에서 58.5로 높였습니다. (출처: [원문 4.2절](https://arxiv.org/html/2611.28298v1#S4.SS2), [표 4](https://arxiv.org/html/2611.28298v1#S4.T4))

## 기술적 세부사항

### 문맥 관리와 호출 구조

| 비교군 | 문맥을 보관하고 사용하는 방식 | 하위 모델 |
| --- | --- | --- |
| 기본 Transformer | 문서와 질문을 모델 입력에 넣습니다. 필요한 긴 평가에는 YaRN으로 입력 창을 확장했습니다. | 사용하지 않습니다. |
| Pi | 전체 문서를 파일에 두고 루트가 도구 결과와 대화 이력을 보며 다음 행동을 고릅니다. | 도구로 호출할 수 있습니다. |
| LM + REPL(CodeAct) | 전체 문서를 상태를 유지하는 코드 실행 환경(REPL)에 두고 코드로 읽고 계산합니다. | 실험 구현에서 비활성화했습니다. |
| RLM | REPL에서 검색, 집계, 하위 호출을 하나의 프로그램으로 꾸릴 수 있습니다. | 배치 호출이 가능하며, 3절 실험은 깊이 1입니다. |

Pi는 루트와 하위 에이전트 모두를 학습 대상으로 삼았습니다. 3절 RLM 실험은 루트의 궤적에만 손실을 적용하며 루트와 하위 호출은 같은 서빙 정책을 공유합니다. 하위 호출의 토큰이 직접 손실 대상에서 빠지는 것과, 학습 후 하위 호출에서 별도의 동결 모델을 쓴다는 것은 서로 다른 설정입니다. (출처: [원문 2절](https://arxiv.org/html/2611.28298v1#S2), [원문 3절](https://arxiv.org/html/2611.28298v1#S3), [부록 A.1](https://arxiv.org/html/2611.28298v1#A1.SS1))

### 실행 예시와 평가 지표

다음은 OOLONG에서 문서 전체의 주제 빈도를 비교한 실행을 짧게 풀어 쓴 의사코드입니다. 입력은 여러 질문이 담긴 문서와 비교할 두 주제입니다. 루트가 분류할 질문들을 묶어 넘기고, 하위 모델이 반환한 주제 라벨의 개수를 센 뒤 비교 결과를 반환합니다. (출처: [부록 D.4의 예시 2](https://arxiv.org/html/2611.28298v1#A4.SS4))

```text
질문들 ← 문맥에서 질문 줄 분리
라벨들 ← 질문을 20개씩 묶어 하위 모델로 분류
빈도 ← 두 주제의 라벨 등장 횟수 집계
반환 빈도를 비교한 답
```

실험은 서로 다른 수준을 평가합니다. 최종 답의 과제별 점수는 루트가 끝까지 올바른 답을 내는지 알려줍니다. 토큰 빈도로 계산한 **가중 자카드 유사도**는 루트의 학습·평가 실행이 얼마나 비슷한지, 하위 호출의 라벨 정확도나 순위 점수는 각 작은 작업이 얼마나 잘됐는지 보여 줍니다. OOLONG의 한 줄 분류 정확도와 OBLIQ의 문서 관련성 순위 지표는 각각 대응하는 하위 문제를 평가하므로 단위를 공유하지 않습니다. (출처: [원문 3.3절](https://arxiv.org/html/2611.28298v1#S3.SS3), [부록 D.3](https://arxiv.org/html/2611.28298v1#A4.SS3), [표 19](https://arxiv.org/html/2611.28298v1#A4.SS5.tab1))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

긴 문서를 한 번에 읽거나 실행 이력을 계속 이어 붙이면, 모델은 길어지는 입력에서도 어떤 행동을 다음에 취할지 판단해야 합니다. 저자들은 큰 문제에서 작은 문제를 떼어 독립적으로 처리할 수 있는 경우에 주목합니다. 예를 들어 문서 한 조각에 대한 판단은 별도 문맥에 맡기고, 루트에서 필요한 중간 결과만 추려 결합하는 방식입니다. 여기서 LID는 각 호출의 입력이 모델에게 익숙하고 풀 만하다는 뜻으로 사용됩니다. 동일 프롬프트가 훈련 말뭉치에 있었는지를 추적하는 정의와 구별됩니다. (출처: [원문 1절과 그림 1](https://arxiv.org/html/2611.28298v1#S1))

서론은 이 구조를 세 가지 문제로 좁힙니다. 첫째, 짧은 입력에서 익힌 절차가 더 긴 입력에서 반복될 수 있는지 봅니다. 둘째, 문서의 주제는 달라져도 풀어가는 구조가 같을 때 전략이 전이되는지 살핍니다. 셋째, 실제 과제와 다른 합성 과제로부터 배운 분해 전략을 가져와 사용할 수 있는지 실험합니다. 이후 하네스를 다시 하위 하네스로 호출해 배운 전략 자체를 조합합니다. (출처: [원문 1절](https://arxiv.org/html/2611.28298v1#S1))

### 📖 **Chapter 2: Harnesses reduce generalization burden on language models**

저자들은 세 가지 설계 수단을 구분합니다. **문맥 오프로딩**은 전체 입력을 모델 바깥에 두고 필요한 부분만 읽습니다. **프로그래밍 방식의 도구 호출**은 코드 안에서 도구를 함수처럼 실행해 중간값을 REPL에 남깁니다. **하위 에이전트 호출**은 작은 문제를 별도의 문맥에서 처리하게 합니다. 예를 들어 여러 문서의 금액 필드를 추출할 때, 루트는 문서 전체와 추출 결과를 모두 프롬프트에 쌓을 필요 없이 REPL에 결과를 모아 정렬할 수 있습니다. (출처: [원문 2절](https://arxiv.org/html/2611.28298v1#S2), [부록 B.5의 공시 문서 사례](https://arxiv.org/html/2611.28298v1#A2.SS5))

![분리한 문맥을 일부만 읽기, 코드를 통해 도구를 호출하기, 새 문맥으로 하위 모델을 호출하기를 나란히 보여 주는 원문 도식]({{ '/img/reviews/2026/compositional-harnesses-review/figure-2-harness-abstractions.png' | relative_url }})

(a) 문맥 오프로딩, (b) 프로그래밍 방식의 도구 호출, (c) 하위 에이전트 호출. Alex L. Zhang 외, 그림 2, PDF 3쪽, 그림 영역 재단, CC BY 4.0. (출처: [원문 그림 2](https://arxiv.org/html/2611.28298v1#S2.F2))
{: .caption}

비교는 같은 과제에 네 실행 방식을 놓는 데서 출발합니다. 기본 모델은 전체 입력을 읽는 기준선입니다. Pi는 파일과 하위 에이전트를 도구로 쓰며, LM + REPL은 코드로 파일을 처리하지만 하위 모델을 부르지 않습니다. RLM은 이 두 수단을 같이 써서 어느 질문을 몇 묶음으로 나누고 결과를 어떻게 합칠지 코드를 작성합니다. 따라서 3절에서 코드로 바로 풀리는 과제와 언어 판단이 반복해서 필요한 과제가 하네스별로 어떻게 달라지는지 볼 수 있습니다. (출처: [원문 2절](https://arxiv.org/html/2611.28298v1#S2))

### 📖 **Chapter 3: Composing with existing LM capabilities to generalize**

#### 3.1 Length Generalization in harnesses through sub-task composition

저자들은 Qwen3-30B-A3B-Instruct-2507을 짧은 입력에서만 GRPO로 후학습했습니다. GRPO는 같은 문제에서 얻은 여러 답변의 보상을 비교해 정책을 조정하는 강화학습 방식입니다. 아래 배수는 환경별 학습·평가 조건의 문맥 길이 차이입니다. MRCRv2에서는 길이와 함께 찾아야 할 항목 수도 증가합니다. (출처: [원문 3.1절](https://arxiv.org/html/2611.28298v1#S3.SS1), [표 1](https://arxiv.org/html/2611.28298v1#S3.T1))

| 환경 | 학습 입력 | 평가 입력 | 길이 배수 |
| --- | --- | --- | ---: |
| MRCRv2 | 32K–64K 토큰, 찾을 항목 2개 | 2M–4M 토큰, 찾을 항목 8개 | 64배 |
| GraphWalks | 최대 128K | 256K–1M, 50개 사례 | 2–8배 |
| LongBench-Pro | 영어 32K | 영어 256K | 8배 |
| OOLONG | TREC-coarse 32K | TREC-coarse 256K | 8배 |
| OOLONG-Pairs | 8K | 32K | 4배 |
| Ada-LEval | 8K | 128K | 16배 |

![여섯 가지 환경에서 학습 스텝에 따른 RLM, LM과 REPL, Pi, 기본 Transformer의 평균 보상이 어떻게 달라지는지 비교한 그래프]({{ '/img/reviews/2026/compositional-harnesses-review/figure-3-length-generalization.png' | relative_url }})

가는 선은 짧은 학습 입력, 굵은 선은 긴 평가 입력의 평균 보상입니다. 회색 점선은 RLM을 쓴 GPT-6 Astra 기준선입니다. Alex L. Zhang 외, 그림 3, PDF 5쪽, 그림 영역 재단, CC BY 4.0. (출처: [원문 그림 3](https://arxiv.org/html/2611.28298v1#S3.F3))
{: .caption}

원문은 학습 보상과 평가 보상에 각각 3스텝과 11스텝 이동평균을 씁니다. 기본 Transformer는 짧은 입력의 학습 보상이 올라가도 긴 입력의 점수가 거의 움직이지 않는 환경이 있습니다. GraphWalks에서 특정 깊이의 노드를 찾는 일은 코드로 반복할 수 있어 LM + REPL도 강합니다. OOLONG과 OOLONG-Pairs에서는 질문을 읽고 의미 범주를 판단해야 하므로 하위 모델 호출을 코드로 반복할 수 있는 RLM의 역할이 커집니다. (출처: [원문 3.1절](https://arxiv.org/html/2611.28298v1#S3.SS1), [그림 3](https://arxiv.org/html/2611.28298v1#S3.F3))

#### 3.2 Strategy Generalization in harnesses through sub-task composition

이번에는 문서의 내용과 어휘를 바꾸고 풀이 구조를 유지했습니다. OOLONG은 TREC 질문 유형 분류에서 스팸 분류로 옮겼으며 길이도 약 32K에서 132K로 늘었습니다. OBLIQ는 글쓰기 문제와 비슷한 풀이 전략을 가진 자료를 찾는 조건에서 수학 자료를 찾는 조건으로, 트위터 문서 순위 매기기에서 WildChat 대화의 오류 관련성을 매기는 조건으로 옮겼습니다. 해당 순위 과제에서는 루트가 각 문서의 도메인별 판단을 하위 호출에 넘기고 점수를 모아 정렬할 수 있습니다. 세 비교에서 RLM의 평가 곡선이 학습 보상 변화에 가장 잘 따라갔습니다. (출처: [원문 3.2절](https://arxiv.org/html/2611.28298v1#S3.SS2), [표 2](https://arxiv.org/html/2611.28298v1#S3.T2), [그림 4](https://arxiv.org/html/2611.28298v1#S3.F4))

#### 3.3 Characterizing Locally In-distribution Trajectories

저자들은 루트가 다시 같은 절차를 쓰는지와 하위 호출이 실제로 맞히는지를 나눠 살폈습니다. 평가 궤적마다 가중 자카드로 가까운 학습 궤적 세 개를 고르고, 그 학습 보상 평균과 평가 보상을 비교했습니다. 문서를 외부에 둔 하네스의 루트는 새 입력에서도 비슷한 실행 기록을 남기는 경우가 많았습니다. 그러나 Pi가 짧은 문서에서 학습한 고정 분량만 읽거나 중간 목록을 직접 옮겨 적는 방식은 긴 비정형 문서로 옮기면 평가 보상이 낮아졌습니다. (출처: [원문 3.3절](https://arxiv.org/html/2611.28298v1#S3.SS3), [그림 5](https://arxiv.org/html/2611.28298v1#S3.F5))

하위 단계에 정답 라벨이 있는 곳에서는 루트의 출력과 별도로 맞힌 비율을 집계했습니다. 예를 들어 OOLONG 학습 입력에서는 최고 체크포인트의 하위 분류 정확도가 85.6%, 긴 평가 입력에서는 83.7%였습니다. 반면 OBLIQ 글쓰기에서 수학으로 옮긴 실험의 평가 하위 판단 AUC는 70.0에서 67.3으로 내려갔습니다. 루트가 비슷하게 행동하더라도 어떤 하위 과제가 제대로 풀렸는지를 따로 봐야 하는 이유입니다. (출처: [표 19](https://arxiv.org/html/2611.28298v1#A4.SS5.tab1))

### 📖 **Chapter 4: Compositional generalization enables localized training**

#### 4.1 RL post-training can yield non-generalizing harness behavior

3절의 짧은 입력 여섯 종류를 섞어 RLM을 강화학습하고 구조가 더 다양한 긴 벤치마크 여덟 개에 적용했습니다. Qwen3-30B-A3B-Instruct-2507의 RLM 평균은 15.3에서 22.3으로, Qwen3.8-27B의 RLM 평균은 46.1에서 48.5로 올랐습니다. 첫 모델의 평균 하위 호출은 697.0회에서 416.5회로 줄었지만 두 번째 모델에서는 87.3회에서 214.1회로 늘었습니다. 같은 학습 과제를 써도 출발 정책이 달라지면 루트가 코드로 처리하는 양과 하위 호출에 맡기는 양이 다른 방향으로 달라졌습니다. (출처: [원문 4.1절](https://arxiv.org/html/2611.28298v1#S4.SS1), [표 4](https://arxiv.org/html/2611.28298v1#S4.T4), [표 5](https://arxiv.org/html/2611.28298v1#S4.T5))

#### 4.2 Targeting Individual LM Calls in a Harness with Surrogate Environments

저자들은 평가와 분리된 예제와 기존 RLM 궤적을 Opus 5.5에 주고 실제 과제에서 통할 후보 프로그램을 찾게 했습니다. 그 프로그램이 작동하는 합성 환경도 생성했습니다. 예컨대 여러 공시에서 최신 수정값을 뽑아 연속 증가 기간을 계산하는 절차는 새로 만든 통계 발표 자료에서도 연습할 수 있습니다. BrowseComp-Plus, ExpertLongBench, OBLIQ의 일부 합성 환경에서는 입력 문서에 대응하는 정보를 프로그램이 돌려주는 모의 응답기를 두었습니다. 실평가에서는 실제 하위 모델이 같은 역할을 합니다. (출처: [원문 4.2절](https://arxiv.org/html/2611.28298v1#S4.SS2), [부록 B.1–B.2](https://arxiv.org/html/2611.28298v1#A2.SS1), [부록 B.4](https://arxiv.org/html/2611.28298v1#A2.SS4), [부록 B.7](https://arxiv.org/html/2611.28298v1#A2.SS7))

![합성 환경에서 학습한 루트의 과제 분해를 실제 환경으로 옮기는 왼쪽 절차와 신선한 문맥에서 하위 하네스를 재귀 호출하는 오른쪽 절차]({{ '/img/reviews/2026/compositional-harnesses-review/figure-6-surrogate-and-recursion.png' | relative_url }})

왼쪽은 합성 환경에서 배운 루트 전략의 전이, 오른쪽은 하위 하네스를 다시 호출해 배운 전략들을 잇는 과정입니다. Alex L. Zhang 외, 그림 6, PDF 9쪽, 그림 영역 재단, CC BY 4.0. (출처: [원문 그림 6](https://arxiv.org/html/2611.28298v1#S4.F6))
{: .caption}

합성 실행을 수집할 때 후보 프로그램을 힌트로 건네고, 환경 보상과 GPT-5-mini 판정으로 기록을 선별했습니다. 지도 미세조정에 쓴 자료는 루트 궤적 8,015개와 LongReason의 하위 추론 궤적 1,465개입니다. 힌트 없이 같은 합성 환경에서 보상을 받고 학습한 강화학습은 Qwen3.8-27B RLM 평균을 52.9로 올렸지만, 지도 미세조정한 RLM-27B는 58.5를 기록하고 루트 평균 턴도 18.4회에서 6.5회로 줄였습니다. 같은 환경이라도 좋은 실행 기록을 따라 배우는 경우와 보상으로 스스로 탐색하는 경우에 학습된 호출 방식이 달랐습니다. (출처: [원문 4.2절](https://arxiv.org/html/2611.28298v1#S4.SS2), [표 4](https://arxiv.org/html/2611.28298v1#S4.T4), [표 5](https://arxiv.org/html/2611.28298v1#S4.T5))

#### 4.3 Compositional generalization over learned decompositions via recursion

저자들은 개별 과제 87개에서 서로 다른 네 개를 골라 순서가 있는 연쇄 과제 2,000개를 만들었습니다. 첫 문제만 보여 주고, 정답을 제출해 통과하면 다음 문제와 새 문맥이 열립니다. 각 단계에는 두 번의 시도가 주어졌습니다. 기본 방식은 하나의 루트 실행에서 차례로 네 문제를 풉니다. 재귀 방식은 현재 단계를 푼 뒤 다음 문제를 새 RLM 호출에 넘겨 이전 문제의 실행 이력을 물려주지 않습니다. 네 문제를 이 방식으로 끝까지 풀면 최초 호출 아래 세 번 중첩됩니다. (출처: [원문 4.3절](https://arxiv.org/html/2611.28298v1#S4.SS3), [부록 B.11](https://arxiv.org/html/2611.28298v1#A2.SS11))

| 모델 및 조건 | 개별 단계 해결률 | 네 단계 전체 해결률 |
| --- | ---: | ---: |
| Qwen3.8-27B · 기본 RLM | 38.4 ± 1.7% | 19.3 ± 1.7% |
| Qwen3.8-27B · 재귀 힌트 | 32.5 ± 1.5% | 12.4 ± 1.4% |
| Qwen3.8-27B · 재귀 SFT | 32.1 ± 1.4% | 9.9 ± 1.3% |
| RLM-27B · 기본 RLM | 74.5 ± 1.4% | 55.2 ± 2.2% |
| RLM-27B · 재귀 힌트 | 63.3 ± 1.7% | 47.2 ± 2.2% |
| RLM-27B · 재귀 SFT | 84.4 ± 1.4% | 77.5 ± 1.8% |

표에서 개별 단계 해결률의 분모는 연쇄 과제 전체에 배정된 단계 수, 전체 해결률의 분모는 연쇄 과제 수입니다. ± 값은 연쇄 과제를 독립 단위로 계산한 95% 정규 근사 신뢰구간의 반폭입니다. RLM-27B에 재귀를 설명하는 것만으로는 55.2%가 47.2%로 떨어졌습니다. 순서를 넘기는 합성 기록으로 미세조정까지 한 경우 77.5%였고, Qwen3.8-27B는 같은 재귀 학습 조건에서 개선되지 않았습니다. 전체 연쇄가 나아지려면 순서를 넘기는 절차와 각 문제를 풀 수 있는 능력이 모두 필요하다는 해석을 뒷받침합니다. (출처: [표 6](https://arxiv.org/html/2611.28298v1#S4.T6), [부록 B.11](https://arxiv.org/html/2611.28298v1#A2.SS11))

### 📖 **Chapter 5: Related Work**

#### 5.1 Programmatic sub-agent calling systems

기존 도구 호출은 모델이 출력한 형식을 해석해 지정된 API를 부르는 경우가 많았습니다. CodeAct와 RLM은 코드 실행 환경을 중심 도구로 삼아 그 안에서 다른 도구나 하위 모델을 함수처럼 부릅니다. Recursive Agent Optimization은 하위 에이전트 궤적에 부분 보상을 배분하는 학습 방법을 다룹니다. 이 논문은 루트가 생성하는 절차와 하위 작업의 실행을 나눠, 각각이 새 과제에 얼마나 전이되는지 실험합니다. (출처: [원문 5.1절](https://arxiv.org/html/2611.28298v1#S5.SS1))

#### 5.2 Generalization in language models and harnesses

데이터 분포와 모델 구조에서 일반화를 연구해 온 흐름과 함께, Least-to-Most Prompting과 Decomposed Prompting처럼 작은 문제들을 따로 풀어 큰 문제에 접근하는 선행 연구를 소개합니다. Recursion of Thought와 Re-Tuning은 분해를 더 깊게 이어가는 선행 사례입니다. 저자들은 문맥 자체를 편집하는 Context Language Models도 비슷한 작동을 배울 수 있는 접근으로 언급하며, 본 논문의 실험 범위에는 포함하지 않았습니다. (출처: [원문 5.2절](https://arxiv.org/html/2611.28298v1#S5.SS2))

### 📖 **Chapter 6: Conclusion**

결론은 개별 모델 호출의 입력을 조절하는 하네스가 전체 문제에 대한 일반화 부담을 낮출 수 있다고 정리합니다. 이 주장을 뒷받침하는 근거는 입력 길이와 도메인을 바꾼 실험, 합성 궤적을 사용한 목표 지향 학습, 새 문맥을 여는 재귀 호출 실험입니다. 저자들은 이후 연구 방향으로 더 길고 비용이 큰 과제를 풀기 위한 하네스 추상화와 효율적인 학습을 제시합니다. (출처: [원문 6절](https://arxiv.org/html/2611.28298v1#S6))

### 📖 **Chapter 7: Acknowledgments**

저자들은 미 국립과학재단 대학원 연구 펠로십, Laude Institute, Prime Intellect, Thinking Machines Lab의 연구 지원과 논문 구성에 피드백을 준 동료들을 기록합니다. 이어지는 참고문헌은 사용한 벤치마크와 하네스·일반화 선행 연구의 서지입니다. (출처: [원문 7절](https://arxiv.org/html/2611.28298v1#S7), [참고문헌](https://arxiv.org/html/2611.28298v1#bib))

### 📖 **Chapter A: Training Details**

부록 A의 기본 RL 설정은 8개 H100 중 4개를 학습, 4개를 추론에 쓰고 시드 0에서 예제당 4개 실행을 뽑습니다. Qwen3-30B-A3B에는 저랭크 가중치만 학습하는 LoRA를, Qwen3.8-27B에는 전체 가중치 미세조정을 적용했습니다. 기본 설정은 루트의 응답 토큰만 손실에 넣지만, Pi의 하위 호출까지 학습하는 설정은 별도로 명시되어 있습니다. RLM-27B의 SFT는 Qwen3.8-27B의 전체 가중치를 대상으로 길이 32,768의 묶음에서 한 에포크 동안 학습했습니다. (출처: [부록 A와 표 7](https://arxiv.org/html/2611.28298v1#A1))

#### A.1 Prompts used for harnesses and baselines

RLM은 REPL 변수에 전체 문맥과 중간 상태를 유지하고, 루트에는 코드 블록당 최대 20,000자의 출력을 돌려줍니다. LM + REPL은 하위 호출과 REPL 출력 자르기를 뺀 비교 구현입니다. 기본 Transformer는 질문과 전체 문맥을 입력받습니다. Pi는 파일 읽기량·하위 에이전트의 턴을 제한했습니다. 오프로딩 문맥을 탐색하고 명시적으로 계획을 세우라고 지시하는 RLM 힌트를 뺀 재실험도 대체로 비슷한 경향을 보였습니다. MRCRv2에서는 힌트 없이 배운 풀이가 평가에서 문맥 창 한계에 부딪혔습니다. (출처: [부록 A.1](https://arxiv.org/html/2611.28298v1#A1.SS1), [그림 7](https://arxiv.org/html/2611.28298v1#A1.F7))

#### A.2 Length generalization environment details

실험은 기본적으로 최대 150스텝을 학습하고 매 10스텝마다 평가했습니다. 부록은 MRCRv2의 항목 수와 Pi의 시간·읽기·턴 상한, GraphWalks의 BFS 및 부모 탐색 분할, LongBench-Pro 영어 23개 하위 과제, OOLONG의 같은 질문군 길이 변화, OOLONG-Pairs의 쌍 질문, Ada-LEval의 별도 학습·평가 질문 ID 순서로 조건을 설명합니다. LongBench-Pro에서는 읽기 방법과 남은 턴을 알려 주기 전 Pi 평가의 54%가 턴 상한에 걸려 0점을 받았습니다. 기본 상한을 그대로 적용한 조건과 일부 하네스에 과제별 안내를 넣은 조건이 표에 함께 놓여 있으므로, 곡선을 읽을 때 이런 구현 조건을 함께 확인해야 합니다. (출처: [부록 A.2](https://arxiv.org/html/2611.28298v1#A1.SS2))

#### A.3 Strategy generalization environment details

도메인 전이 실험은 기본적으로 최대 500스텝 학습입니다. TREC-coarse와 스팸은 각각 50개이며 길이도 다릅니다. OBLIQ 글쓰기→수학은 학습 질의 512개와 평가 질의 50개, Twitter→WildChat은 281개와 35개를 사용했습니다. 두 OBLIQ 비교 모두 질의당 후보 300개를 쓰고 학습과 평가에 같은 추가 안내를 넣었습니다. (출처: [부록 A.3](https://arxiv.org/html/2611.28298v1#A1.SS3))

#### A.4 Environment mixture training details

A.4.1은 여섯 짧은 과제를 섞은 학습과 각 과제만 본 체크포인트를 비교합니다. GraphWalks만 학습한 RLM은 해당 긴 환경에서 0.96이지만, 다른 짧은 과제만 본 체크포인트의 GraphWalks 점수는 0.50 또는 0.67이었습니다. 각 과제에서 배운 절차의 재사용 가능성이 다르다는 관측입니다. A.4.2는 4절의 짧은 실제 과제와 합성 과제 RL에 균등한 환경 샘플링을 적용하고, 평가 세트와 겹치지 않는 검증 분할로 체크포인트를 선택한 과정을 기록합니다. (출처: [부록 A.4.1](https://arxiv.org/html/2611.28298v1#A1.SS4.SSS1), [표 8](https://arxiv.org/html/2611.28298v1#A1.T8), [부록 A.4.2](https://arxiv.org/html/2611.28298v1#A1.SS4.SSS2))

A.4.3은 Qwen3-30B-A3B에 과제 혼합 범위를 더 넓혔습니다. 넓은 혼합에 포함된 BrowseComp-Plus와 OBLIQ를 뺀 여섯 평가의 평균은 기본 19.3, 짧은 과제 혼합 27.1, 합성 과제 혼합 31.0, 넓은 실제 과제 혼합 31.6이었습니다. 이 비교에서는 섞는 과제를 늘려도 어떤 데이터에서 루트가 필요한 절차를 배울지가 중요하게 남습니다. (출처: [부록 A.4.3](https://arxiv.org/html/2611.28298v1#A1.SS4.SSS3), [표 10](https://arxiv.org/html/2611.28298v1#A1.T10))

### 📖 **Chapter B: Details on synthetic environments to target LM harness behavior**

B.1–B.8은 각 실제 과제와 합성판이 어떤 내용에서는 다르고 어떤 풀이를 공유하는지 보여 줍니다. 예를 들어 CorpusQA의 실제 문제에서는 주택 통계에서 달마다 최신 정정 수치를 골라 최장 연속 상승 기간을 구합니다. 합성판에서는 새로 만든 통계 보고서에서 같은 규칙을 적용해 답을 계산합니다. 양쪽 모두 하위 호출은 필요한 값을 읽고, 루트는 수정본과 단위를 맞춰 결과를 계산합니다. (출처: [부록 B.2의 실제·합성 예시](https://arxiv.org/html/2611.28298v1#A2.SS2))

| 부록과 실제 과제 | 합성 환경과 보존한 풀이 |
| --- | --- |
| B.1 BrowseComp-Plus | 가상 인물·저작물의 관계로 백과사전을 생성합니다. 단서를 합쳐 찾아가며 후보 문서에서 근거를 확인합니다. |
| B.2 CorpusQA | 월별 수치와 수정치가 있는 통계 자료를 만듭니다. 최신 자료 선택과 단위 변환 뒤 값을 집계합니다. |
| B.3 CTC-Bench | 외부 자료의 새 조합으로 질의-문서 매칭, 누락, 모순, 이상치, 그룹화를 구성합니다. 그룹화에서는 하위 모델이 주제를 추출하고 루트가 먼저 묶습니다. |
| B.4 ExpertLongBench | 가상 사건 기록과 교육·진료 사례, 레시피를 만듭니다. 근거가 있는 항목을 찾아 서식에 채웁니다. |
| B.5 LooGLE-v2 | 절차적으로 생성한 공시·코드·이벤트 기록·버전 기록을 사용합니다. 자료 형식에 따라 추출·계산 절차를 고릅니다. |
| B.6 LongReason | 외부 추론 문제를 가상 상황으로 길게 풀고 주변에 무관한 문단을 넣습니다. 루트가 시나리오를 찾아낸 뒤 하위 모델이 문제를 풉니다. |
| B.7 OBLIQ | 같은 추론 기법을 쓰는 가상 문제와 주제만 닮은 방해 후보를 만듭니다. 겉주제보다 풀이 기법을 중심으로 순위를 매깁니다. |
| B.8 OOLONG-Real | 가짜 테이블톱 게임 속 대사와 기록을 생성합니다. 하위 호출이 사건을 골라내고 루트가 횟수나 순서를 계산합니다. |

BrowseComp-Plus, ExpertLongBench, OBLIQ의 모의 응답기는 정보를 즉시 반환하면서도 누락·오독·형식 흔들림 등을 일부 주입합니다. 예컨대 OBLIQ에서는 한 번에 맡긴 문서가 많아지면 설명의 정확도가 떨어지게 했습니다. CTC-Bench 일부에서는 원래 질문 문구를 유지하면서 평가에 쓰지 않은 새 자료를 구성했습니다. 논문은 합성 환경과 실평가 자료가 풀이 구조를 공유해야 한다는 점을 명시합니다. (출처: [부록 B.1](https://arxiv.org/html/2611.28298v1#A2.SS1), [부록 B.3](https://arxiv.org/html/2611.28298v1#A2.SS3), [부록 B.4](https://arxiv.org/html/2611.28298v1#A2.SS4), [부록 B.5–B.8](https://arxiv.org/html/2611.28298v1#A2.SS5))

**B.9 Measured differences in task descriptions.** 실제 질문별로 합성 질문과의 3단어 묶음 자카드 유사도 중 최고값을 찾고 평균한 $`J_3`$, 실제 질문 중 합성 질문과 연속 13단어를 한 번 이상 공유한 개수 $`H_{13}`$를 비교합니다. CTC-Bench 일부처럼 질문 틀을 그대로 쓴 경우 겹치는 문구가 많습니다. 저자들은 이 수치로 문구 유사성을 측정하며, 자료 오염 여부의 판정에는 그대로 쓰지 않습니다. (출처: [부록 B.9](https://arxiv.org/html/2611.28298v1#A2.SS9), [표 12](https://arxiv.org/html/2611.28298v1#A2.T12))

**B.10 Runtime comparison of synthetic environments.** 학습용 샘플링 설정에서 실제 환경과 합성 환경의 실행 시간을 비교했습니다. RLM-27B의 BrowseComp-Plus 중앙값은 195초에서 79초, ExpertLongBench는 45초에서 12초로 감소했습니다. CTC-Bench는 중앙값이 219초에서 145초로 줄었지만 느린 쪽 99번째 백분위가 1,021초에서 1,639초로 늘었습니다. 합성 환경은 평균이나 중앙값을 줄일 수 있고, 느린 일부 실행에는 별도의 비용이 남습니다. (출처: [부록 B.10](https://arxiv.org/html/2611.28298v1#A2.SS10), [표 13](https://arxiv.org/html/2611.28298v1#A2.T13), [표 14](https://arxiv.org/html/2611.28298v1#A2.T14))

**B.11 Concatenated task chain environment - details.** 실제 연쇄의 과제 풀은 LooGLE-v2 54개, LongReason 29개, CorpusQA 4개입니다. 각 단계에서 정답이면 `unlock`이 다음 문제를 반환하고, 재귀 조건에서 `handoff`는 새 하네스로 그 문제를 넘깁니다. 합성 학습에는 문제를 푼 뒤 결과를 넘기는 성공 궤적, 두 번 실패한 뒤 올바르게 멈추는 궤적, 중간 동작에서 끊은 접두 기록을 합쳐 7,705개 샘플을 썼습니다. 실제 연쇄에서는 재귀 미세조정한 RLM-27B가 네 단계 중 평균 3.38단계를 통과했습니다. 통과한 단계의 6.8%에서는 두 번째 시도가 필요했습니다. (출처: [부록 B.11](https://arxiv.org/html/2611.28298v1#A2.SS11), [표 15](https://arxiv.org/html/2611.28298v1#A2.T15))

### 📖 **Chapter C: Benchmark-level trajectory statistics**

부록 C는 표 5의 평균을 과제별로 펼쳐 루트 턴, 하위 호출 수, 입력·출력 토큰을 보여 줍니다. 예를 들어 Qwen3.8-27B RLM에서 RLM-27B로 바꾸면 BrowseComp-Plus의 평균 루트 입력은 495K에서 203K로 줄어든 반면, 하위 호출은 6.6회에서 15.3회로 늘었습니다. OOLONG-Real은 루트 입력이 545K에서 20K로 줄고 하위 호출이 6.8회에서 50.7회로 늘었습니다. 루트에 보이는 입력이 짧아졌어도 전체 모델 호출 수와 출력 토큰은 과제별로 다른 방향으로 움직일 수 있습니다. (출처: [부록 C](https://arxiv.org/html/2611.28298v1#A3), [표 17](https://arxiv.org/html/2611.28298v1#A3.T17), [표 18](https://arxiv.org/html/2611.28298v1#A3.T18))

### 📖 **Chapter D: Characterizing locally in-distribution trajectories**

#### D.1 Generalization Gap under Neural Network Parametrization

먼저 학습 분포 $`p`$에서 보상을 최대화하는 모델 정책 $`\pi_{\theta_p^*}`$를 배웠다고 둡니다. 평가 분포 $`q`$에서 이 정책을 썼을 때의 기대 보상 $`J_q(\pi_{\theta_p^*})`$를, 같은 모델 정책 집합에서 평가 분포에 맞춰 최적화했을 때 얻을 최고 보상 $`J_q^*`$와 비교합니다. 두 값의 차이가 식 (3)의 일반화 격차입니다. (출처: [부록 D.1, 식 (1)–(4)](https://arxiv.org/html/2611.28298v1#A4.SS1))

```math
\Delta_{\mathrm{gen}}(p,q) = J_q^* - J_q(\pi_{\theta_p^*})
```

보상이 0에서 $`R_{\max}`$ 사이라면 이 차이의 상한은 평가 입력에서 두 정책의 출력 분포가 달라지는 정도에 비례합니다. 원문의 $`D_{\mathrm{TV}}`$는 두 확률분포의 차이를 재는 총변동 거리입니다. 평가 입력에 맞는 정책을 학습 시점에 알 수 없으므로 이 상한을 실제 과제 일반화의 수치 예측으로 보기는 어렵습니다. (출처: [부록 D.1, 식 (4)](https://arxiv.org/html/2611.28298v1#A4.SS1))

#### D.2 Generalization through RLM decomposition

**기대 보상.** 루트 정책 $`\pi_H`$는 문제 $`x`$를 보고 프로그램과 같은 행동 $`z`$를 선택합니다. 실행 정책 $`\pi_L`$은 그 행동과 외부 문맥 $`c`$를 받아 실행 결과 $`y`$를 만듭니다. $`R(x,y)`$는 결과의 보상, $`Q_x(z,c)`$는 주어진 행동을 실행했을 때 기대 보상입니다. 식 (5)는 과제, 루트 행동, 실행 결과에 대해 차례로 평균을 냅니다. (출처: [부록 D.2, 식 (5)](https://arxiv.org/html/2611.28298v1#A4.SS2.SSS0.Px1))

```math
\begin{aligned}
Q_x(z,c) &= \mathbb{E}_{y\sim\pi_L(\cdot\mid z,c)}[R(x,y)],\\
J_p &= \mathbb{E}_{(x,c)\sim p}\mathbb{E}_{z\sim\pi_H(\cdot\mid x)}[Q_x(z,c)].
\end{aligned}
```

**격차 분해.** 학습 쪽 과제 $`(x,c)`$와 평가 쪽 과제 $`(x',c')`$를 하나씩 대응시켜 기대 보상 $`J_1,J_2`$를 비교합니다. 원문 식 (7)은 먼저 같은 학습 실행 조건에서 루트 정책만 평가 쪽 정책으로 바꾸고, 다음에 그 정책을 고정한 채 실행 문맥을 평가 쪽으로 바꿉니다. 그 결과 식 (8)의 두 항을 얻습니다. (출처: [부록 D.2, 식 (6)–(10)](https://arxiv.org/html/2611.28298v1#A4.SS2.SSS0.Px2))

```math
\begin{aligned}
|J_1-J_2| \le {}&
R_{\max}D_{\mathrm{TV}}\big(\pi_H(\cdot\mid x),\pi_H(\cdot\mid x')\big)\\
&+\mathbb{E}_{z\sim\pi_H(\cdot\mid x')}
\left|Q_x(z,c)-Q_{x'}(z,c')\right|.
\end{aligned}
```

첫 항은 새 과제에서 루트가 다른 분해 방법을 선택하는 정도를, 둘째 항은 고른 행동을 새 문맥에서 실행했을 때 보상이 바뀌는 정도를 담습니다. 루트가 비슷한 프로그램을 내어도 새 문맥의 문서를 하위 모델이 제대로 분류하지 못하면 둘째 항이 커질 수 있습니다. 원문은 짝지은 학습·평가 과제에 대해 이 격차를 평균할 수 있다고 설명합니다. (출처: [부록 D.2, 식 (8)–(10)](https://arxiv.org/html/2611.28298v1#A4.SS2.SSS0.Px2))

**평가 보상 하한과 적용 범위.** 루트 변화와 실행 변화의 상한을 각각 $`\epsilon_H`$, $`\epsilon_L`$로 두고, 학습 보상이 최고 보상에 못 미치는 양을 $`\epsilon_{\mathrm{train}}`$으로 두면 식 (13)을 얻습니다. 이 유도는 한 번의 루트 행동과 REPL 실행을 기준으로 합니다. 여러 턴이 이어지면 앞선 상호작용에 의존하는 변화와 실행 오차가 누적된다는 점을 저자들은 덧붙입니다. (출처: [부록 D.2, 식 (11)–(13)](https://arxiv.org/html/2611.28298v1#A4.SS2.SSS0.Px3), [부록 D.2 요지](https://arxiv.org/html/2611.28298v1#A4.SS2.SSS0.Px4))

```math
J_q\ge R_{\max}-\epsilon_{\mathrm{train}}-R_{\max}\epsilon_H-\epsilon_L
```

#### D.3 Token-level trajectory similarity of harnesses

$`c_a(t)`$와 $`c_b(t)`$를 학습 궤적 $`a`$, 평가 궤적 $`b`$ 안의 토큰 $`t`$ 빈도라고 두면 가중 자카드는 아래와 같습니다. 분자는 두 궤적이 공유하는 빈도, 분모는 각 토큰별로 더 많이 등장한 빈도의 합입니다. 이 분석의 토크나이저는 소문자로 정규화한 단어·코드 기준이며 모델의 BPE 토큰과 다릅니다. (출처: [부록 D.3](https://arxiv.org/html/2611.28298v1#A4.SS3))

```math
s_{\mathrm{WJ}}(a,b)=
\frac{\sum_t \min\big(c_a(t),c_b(t)\big)}
{\sum_t \max\big(c_a(t),c_b(t)\big)}
```

가중 자카드는 반복 횟수를 반영하고 토큰 순서는 무시합니다. 부록은 순서를 반영하는 편집 유사도, 평가 궤적의 3연속 토큰이 학습 궤적에 얼마나 포함되는지, 양쪽의 3연속 토큰에 대한 대칭 자카드, 길이 비율 기준도 비교합니다. 그림 11에서는 RLM이 같은 과제의 짧은 버전에서 긴 버전으로 옮길 때 다른 과제에서 가져온 실행 기록과 비교할 때보다 유사도가 높았습니다. (출처: [그림 10](https://arxiv.org/html/2611.28298v1#A4.F10), [그림 11](https://arxiv.org/html/2611.28298v1#A4.F11))

#### D.4 Trajectory comparisons and examples

부록은 대표 실행 여섯 쌍을 골라 제시합니다. GraphWalks의 RLM은 양쪽 모두 하위 호출 없이 3턴에 정답을 계산했습니다. OOLONG에서는 자료를 20질문씩 나누는 같은 절차를 써서 41회에서 321회로 호출 횟수가 늘어났습니다. Pi의 GraphWalks도 코드로 반복 가능한 탐색을 양쪽에서 해냈습니다. 이어지는 Pi의 OOLONG-Pairs 예시는 분류 일부만 받아 계산하느라 학습과 평가 모두 낮았고, Pi의 OOLONG 예시는 자카드 유사도가 0.92여도 동일한 분량만 읽어 평가 점수가 1.00에서 0.00으로 내려갔습니다. 마지막 RLM 예시는 트윗에서 WildChat 대화로 바뀌어도 자료당 점수를 모아 정렬하는 절차를 유지했습니다. 이 사례들은 저자들이 선별한 여섯 쌍입니다. (출처: [부록 D.4](https://arxiv.org/html/2611.28298v1#A4.SS4))

#### D.5 Verifying local sub-task execution

하위 정답이 있는 환경에서는 분류, 후보 관련성, 그래프 간선 파싱, 문서 순위의 중간 품질을 직접 잽니다. 예를 들어 Ada-LEval의 후보 관련성은 관련 후보를 맞힌 비율과 무관한 후보를 맞힌 비율을 같은 비중으로 평균하는 균형 정확도로 측정했습니다. LongBench-Pro는 호출별 정답 레이블을 얻을 수 없고, MRCRv2는 하위 호출 자체가 드물어 두 사례 모두 이 표의 하위 호출 채점에서 빠졌습니다. 앞선 루트 실행 분석과 함께 읽으면, 실행 기록이 닮은 경우 가운데 실제로 작은 작업의 품질까지 유지한 조건을 구분할 수 있습니다. (출처: [부록 D.5](https://arxiv.org/html/2611.28298v1#A4.SS5), [표 19](https://arxiv.org/html/2611.28298v1#A4.SS5.tab1))

## 실험 결과 심층 분석

### 평가군별 점수와 평균의 분모

다음 표는 동일한 RLM 하네스에서 Qwen3.8-27B의 기본·강화학습 모델과 합성 궤적으로 지도 미세조정한 RLM-27B를 비교합니다. CTC-Bench는 매칭·이상치·누락·그룹화·모순 평가를 분할별로 평균합니다. BrowseComp-Plus의 456M 토큰은 전체 공유 문서 모음의 대략적인 크기입니다. 평균은 예제 수를 모두 합쳐 산출한 정답률이 아니라 과제군 점수 여덟 개의 평균입니다. (출처: [표 3](https://arxiv.org/html/2611.28298v1#S4.T3), [표 4](https://arxiv.org/html/2611.28298v1#S4.T4))

| 평가군 | 평가 예제 | 기본 RLM | 짧은 과제 RL | 합성 과제 RL | 합성 궤적 SFT |
| --- | ---: | ---: | ---: | ---: | ---: |
| LongReason | 794 | 85.3 | 87.7 | 90.7 | 90.1 |
| LooGLE-v2 | 206 | 51.4 | 52.4 | 60.1 | 82.0 |
| CTC-Bench | 535 | 19.1 | 18.7 | 20.8 | 39.8 |
| BrowseComp-Plus | 830 | 64.8 | 64.6 | 67.5 | 64.9 |
| OOLONG-Real | 577 | 33.3 | 46.6 | 49.5 | 43.2 |
| CorpusQA | 81 | 48.4 | 45.5 | 58.1 | 61.6 |
| OBLIQ-Bench | 151 | 13.5 | 18.7 | 20.0 | 15.2 |
| ExpertLongBench | 350 | 53.1 | 53.8 | 56.4 | 71.2 |
| **평균** | — | **46.1** | **48.5** | **52.9** | **58.5** |

평균 46.1에서 58.5로의 차이는 **12.4점**이며, 논문 초록의 **26.9%**는 기준 평균 46.1에 대한 상대 증가율입니다. LooGLE-v2와 CTC-Bench에서 점수 차이가 컸습니다. BrowseComp-Plus는 64.8과 64.9로 비슷했고, OBLIQ와 OOLONG-Real의 최고 점수는 이 비교에서 합성 과제 RL에 있었습니다. 표 4에는 시드별 분산, 신뢰구간, 유의성 검정이 보고되지 않았습니다. 별도 재귀 실험의 표 6은 연쇄 단위 신뢰구간을 제시합니다. (출처: [arXiv v1 초록](https://arxiv.org/abs/2611.28298v1), [표 4](https://arxiv.org/html/2611.28298v1#S4.T4), [표 6](https://arxiv.org/html/2611.28298v1#S4.T6))

### 호출 비용이 어디에서 줄었나요?

같은 비교에서 평균 루트 턴은 18.4회에서 6.5회로, 평균 루트 입력 토큰은 263K에서 44K로 줄었습니다. 루트·하위 호출의 입력·출력 토큰을 표의 반올림된 값으로 합치면 약 721K에서 385K가 됩니다. 따라서 논문의 추론 토큰 약 2배 감소는 평균 합계로 보면 약 1.87배 차이입니다. 위임이 한 번 이상 있었던 실행 비율은 43.2%에서 97.4%로 올랐고, 하위 출력 토큰은 10K에서 62K로 늘었습니다. 루트에 같은 정보를 반복해 넘기는 양이 줄면서 하위 모델이 반환하는 정보량은 늘어난 비교입니다. (출처: [표 5](https://arxiv.org/html/2611.28298v1#S4.T5), [표 18](https://arxiv.org/html/2611.28298v1#A3.T18))

논문은 기본 학습 설정·벤치마크별 변경점·체크포인트 선택 방법과 함께 코드 위치 및 지도 미세조정 기록을 공개 링크로 제공합니다. 3절의 RL 기본 시드는 0이며, 일반화 곡선에는 평균을 내는 구간을 함께 적었습니다. 이 리뷰에서는 보고된 설정과 결과를 원문으로 대조했습니다. (출처: [버전 고정 논문 PDF](https://arxiv.org/pdf/2611.28298v1), [원문 4.2절](https://arxiv.org/html/2611.28298v1#S4.SS2), [부록 A](https://arxiv.org/html/2611.28298v1#A1))

## 기술적 함의와 응용

긴 계약 문서에서 항목을 추출하거나 월별 통계를 맞추는 일을 생각해 보면, 문서마다 판단해야 할 부분과 전체에서 반복 가능한 부분이 보입니다. 논문의 설계에서는 첫 번째를 짧은 하위 호출에 맡기고, 두 번째를 루트가 작성한 프로그램에서 처리합니다. 이 둘을 구분하면 길이 일반화는 루트의 풀이가 재사용되는지, 오류는 각 하위 호출에서 생기는지 또는 결과를 합치는 과정에서 생기는지 나누어 살필 수 있습니다. 이는 부록 D의 루트 정책 변화와 실행 보상 변화가 운영에서 가리키는 바에 대한 해석입니다. (출처: [부록 B.2](https://arxiv.org/html/2611.28298v1#A2.SS2), [부록 B.4](https://arxiv.org/html/2611.28298v1#A2.SS4), [부록 D.2](https://arxiv.org/html/2611.28298v1#A4.SS2))

같은 루트 절차가 길거나 낯선 자료에서도 쓰이려면 자료를 나눌 수 있어야 하고, 각 조각에서 필요한 판단도 유지되어야 합니다. 논문에서 고정 범위만 읽은 Pi의 실패, 하위 호출을 반복한 RLM의 OOLONG 사례, 재귀 힌트만 줬을 때의 하락은 어느 부분에서 전이가 되거나 끊기는지 보여 줍니다. 합성 학습은 이 가운데 루트가 배워야 할 절차를 연습시키는 방법이며, 별도 하위 호출이 제공하는 근거와 결과의 정확도가 최종 답을 결정합니다. (출처: [원문 3.3절](https://arxiv.org/html/2611.28298v1#S3.SS3), [원문 4.2–4.3절](https://arxiv.org/html/2611.28298v1#S4.SS2), [부록 D.4](https://arxiv.org/html/2611.28298v1#A4.SS4))
