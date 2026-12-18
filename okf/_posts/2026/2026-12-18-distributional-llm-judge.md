---
type: "Paper Review"
title: "[Paper Review] Distributional LLM-as-a-Judge — 평균 3점 뒤에 숨은 평가자의 의견 차이"
description: "사람의 평점 분포를 언어 모델에 학습시키는 방법을 살펴보고, 최빈 응답 정확도가 같아도 평가자 간 의견 차이를 포착하는 능력이 어떻게 달라지는지 비교합니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "NLP"
  - "딥러닝"
  - "머신러닝"
resource: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-18T11:38:34+09:00"
sources:
  - id: "neurips-2025-2b1a5611403691061e6b279d13f3d0c6"
    resource: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf"
    title: "Distributional LLM-as-a-Judge"
    author: "Luyu Chen, Zeyu Zhang, Haoran Tan, Quanyu Dai, Hao Yang, Zhenhua Dong, Xu Chen"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T11:32:16+09:00"
doi: "10.52202/085713-1008"
source_authors:
  - "Luyu Chen"
  - "Zeyu Zhang"
  - "Haoran Tan"
  - "Quanyu Dai"
  - "Hao Yang"
  - "Zhenhua Dong"
  - "Xu Chen"
source_document_sha256: "82ee63d5ed1484be41237d14b54b0d903d2de77100d07fd63402d3e4657d0671"
source_id: "neurips-2025-2b1a5611403691061e6b279d13f3d0c6"
source_revision: "neurips-2025-proceedings-2b1a5611403691061e6b279d13f3d0c6"
source_title: "Distributional LLM-as-a-Judge"
source_type: "paper"
source_url: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf"
visual_sources:
  - path: "/img/reviews/2026/distributional-llm-judge/same-average.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3"
    page: 3
    caption: "평균과 최빈값이 같은 두 평점 분포. Chen 외, NeurIPS 2025, 3절 식 (1)–(3)을 설명하기 위해 리뷰어가 만든 가상 예시입니다."
  - path: "/img/reviews/2026/distributional-llm-judge/training.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=4"
    page: 4
    figure: "Figure 2"
    caption: "목표 분포를 교란하고 혼합 손실로 모델을 갱신하는 과정. Chen 외, NeurIPS 2025, 그림 2와 식 (7)을 바탕으로 리뷰어가 작성했습니다."
  - path: "/img/reviews/2026/distributional-llm-judge/alignment.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7"
    page: 7
    table: "Table 1"
    caption: "Qwen2.5-7B의 미세 조정 5회 평균 KL 발산. Chen 외, NeurIPS 2025, 표 1의 수치로 리뷰어가 작성했습니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/DsW0HvU4Uwg"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=DsW0HvU4Uwg">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

뉴스 요약문 두 편을 다섯 명에게 보여 주고 1점부터 5점까지 점수를 매겨 달라고 해 볼까요? 첫 요약에는 모두 3점을 줬습니다. 두 번째에는 세 명이 3점, 한 명이 1점, 나머지 한 명이 5점을 줬습니다. **평균도 가장 많이 나온 점수도 3점입니다.** 두 번째 요약을 두고 정반대의 평가가 나왔다는 사실은 어느 숫자에서도 드러나지 않습니다.

![점 하나가 한 명의 평가를 나타내며 왼쪽에는 3점 다섯 개가, 오른쪽에는 1점 한 개와 3점 세 개, 5점 한 개가 있습니다.]({{ '/img/reviews/2026/distributional-llm-judge/same-average.svg' | relative_url }})

왼쪽은 전원 일치, 오른쪽은 양 끝 점수도 나온 경우입니다. 리뷰어가 만든 가상 예시입니다. (출처: [Chen 외, NeurIPS 2025, 식 (1)–(3), PDF 3쪽](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))
{: .caption}

Luyu Chen 등이 NeurIPS 2025에 발표한 이 논문은 언어 모델에 평가자 역할을 맡기는 **LLM-as-a-Judge**를 다룹니다. 논문의 학습 목표는 각 점수를 선택한 사람의 비율에 모델의 출력 확률을 맞추는 것입니다. 예시에서 1점에 해당하는 20%는 다섯 명 중 한 명이 그 점수를 줬다는 뜻입니다. 미래에 어떤 사건이 발생할 확률과는 질문 자체가 다릅니다. (출처: [서론](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=1) · [3절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))

저자들은 문장 간 논리 관계, 요약 품질, 두 답변 사이의 선호를 평가합니다. 한 가지 결과가 특히 눈에 띕니다. LLaMA3.1-8B의 SNLI 정확도는 두 학습법 모두 92.4%였습니다. 그런데 사람과 모델의 판단 분포가 얼마나 어긋나는지 재는 KL 발산은 0.69에서 0.28로 줄었습니다. 정확도가 같을 때 무엇이 달라졌는지가 이 논문의 핵심입니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

| 원문 순서 | 다루는 내용 |
| --- | --- |
| 1. Introduction | 하나의 평가 결과에 담기 어려운 합의와 이견 |
| 2. Related Work | 2.1 언어 모델 평가자, 2.2 분포형 보상 모델, 2.3 적대적 학습 |
| 3. Preliminary | 사람의 투표 비율, 모델 예측, 최빈 라벨 정의 |
| 4. Methodology | 4.1 전체 흐름, 4.2 혼합 손실, 4.3 분포 교란, 4.4 제약 조건을 지키는 최적화 |
| 5. Experiments | 5.1 실험 조건, 5.2 주 결과, 5.3 구성 요소 제거, 5.4 학습 설정, 5.5 강건성 |
| 6. Conclusion 및 후속 항목 | 결론, 한계, 연구비 및 감사의 글, 참고문헌, 학회 체크리스트 |
| 부록 A–D | 평가 예산 배분, 추가 벤치마크, 새 데이터로의 전이, 계산 비용 |
| 부록 E–G | 반복 실험의 표준편차, 과제별 프롬프트, 윤리적 고려 |

## 핵심 기여와 혁신성

평가자의 판단이 갈렸을 때 최다 득표 항목 하나만 남기면 작은 차이로 이긴 답도 만장일치로 이긴 답도 똑같이 학습됩니다. 언어 모델은 본래 여러 토큰에 확률을 부여하지만, 그 확률이 사람들의 선택 비율과 일치하도록 학습했다는 보장은 없습니다. 저자들은 사람들이 각 항목에 준 표의 비율을 학습 목표에 직접 넣었습니다. (출처: [그림 1과 2.1절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=2))

그다음에는 **의견이 갈린 정도와 표본이 적어서 생기는 오차**를 함께 고려합니다. 평가자가 바뀌면 표가 달라질 수 있으므로, 관찰한 분포 근처에서 모델이 특히 잘 맞히지 못하는 분포를 찾아 학습에 씁니다. 원래 가장 많은 표를 받은 항목도 별도의 학습 신호로 남깁니다. 이 조합을 기존 언어 모델의 출력 구조를 유지하면서 구현한 점이 방법론적 기여입니다. (출처: [2.2절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3) · [4.2–4.3절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))

제가 주목한 활용 가능성은 자동 평가 결과를 사람이 다시 검토할 때 드러납니다. 평균 3점인 두 요약 중 어느 쪽에 서로 다른 판단이 공존할지 알고 싶다면, 점수별 비율을 확인하는 편이 유용합니다. 다만 분포만으로는 각 평가자가 왜 그렇게 판단했는지까지 알 수 없습니다.

## 기술적 세부사항

### 같은 판단을 두 가지 지표로 읽는 법

입력 $`x`$에 대해 사람이 항목 $`i`$를 선택한 비율을 $`p_i(x)`$, 언어 모델이 그 항목에 부여한 확률을 $`q_{\theta,i}(x)`$라고 쓰겠습니다. $`\theta`$는 모델의 파라미터입니다. 주 지표인 쿨백–라이블러 발산(KL divergence)은 두 분포가 일치할 때 0이며 작을수록 좋습니다. 원문 식 (10)의 각 성분에 첨자를 표시하면 다음과 같습니다. (출처: [3절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3) · [5.1절 식 (10)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

```math
D_{\mathrm{KL}}(p\parallel q_\theta)
=\sum_{i:p_i\gt 0}p_i\log\frac{p_i}{q_{\theta,i}}.
```

사람이 표를 준 항목에 모델이 아주 작은 확률을 배정하면 두 확률의 비가 커져 해당 항목이 KL 발산을 크게 높일 수 있습니다. 앞의 두 번째 요약에서 3점만 확신한 모델은 1점과 5점에 간 표를 제대로 반영하지 못합니다. 비교 방향도 중요합니다. 이 식은 각 항에 사람의 투표 비율을 가중치로 씁니다.

반면 보조 지표인 **최상위 선택 정확도**는 모델의 1순위와 사람들의 최빈 응답이 같은지만 봅니다. 아래에서 $`\mathcal D`$는 시험 문항 집합이고, $`\mathbb I`$는 괄호 안 조건을 만족하면 1, 아니면 0이 되는 함수입니다. 두 요약 모두 3점을 첫 순위에 놓은 모델은 이 지표상 두 문항을 모두 맞힙니다. (출처: [식 (11)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

```math
\mathrm{Acc}=\frac1{|\mathcal D|}\sum_{x\in\mathcal D}
\mathbb I\!\left[
\arg\max_i q_{\theta,i}(x)=\arg\max_j p_j(x)
\right].
```

### 하나의 점수를 요구해도 분포를 읽을 수 있는 이유

프롬프트는 평가 결과만 짧게 쓰도록 요구합니다. 연구진은 모델이 답을 고르는 위치에서 후보 토큰마다 부여한 점수인 **로짓**을 꺼냅니다. 소프트맥스로 점수를 합이 1인 확률로 바꾼 뒤, 같은 라벨을 가리키는 토큰들의 확률을 합칩니다. 가령 논문은 `contra`와 `contradict`를 `contradiction`에 묶습니다. 당시 비교한 API의 반환 범위에 맞춰 모든 모델에서 상위 다섯 개 로짓만 사용했습니다. (출처: [5.1절 예측 추출](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7) · [부록 F의 문장 추론 프롬프트](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=30))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

서론의 출발점은 언어 모델이 다양한 평가 지시를 읽고 대량의 사례를 빠르게 채점할 수 있다는 것입니다. 문제는 많은 평가에서 사람들조차 늘 같은 답을 주지는 않는다는 점입니다. 논문의 그림 1은 두 대화를 비교하고 A가 우세한지, B가 우세한지, 동점인지를 고르는 상황을 제시합니다. (출처: [1절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=1) · [그림 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=2))

기존 방식에서는 목표로 정한 답이 B라면 모델이 B라는 글자를 생성할 가능성을 높입니다. 분포를 사용하면 A나 동점을 선택한 사람이 얼마였는지도 학습 신호가 됩니다. 저자들은 일부 후보에 모델의 확률이 과도하게 몰릴 수 있다고 지적하며, 사람들의 실제 응답 비율을 활용하는 학습과 적은 표본에 대응하는 훈련을 함께 제안합니다. 다음 절에서는 이 두 선택을 관련 연구와 비교합니다. (출처: [1절의 기여 정리](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=2))

### 📖 **Chapter 2: Related Work**

#### 2.1 LLM-as-a-Judge

이전 연구들은 요약이 원문과 일치하는지 이진 판정을 받거나, 품질을 여러 단계로 나눈 리커트 척도에서 점수 하나를 고르게 했습니다. 사람의 판단 분포 전체를 학습하는 선례도 있습니다. 전제와 가설의 관계를 판정하는 자연어 추론(NLI)이 대표적입니다. 이 논문은 라벨 분포를 직접 바꾸면서 학습하는 방법을 추가하고, 평가 대상을 품질과 선호로 넓혔습니다. (출처: [2.1절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=2) · [자연어 추론 선행 연구와 비교](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))

#### 2.2 Distributional Reward Models

인간 피드백을 이용한 강화학습에서는 여러 사람이 느끼는 선호 차이를 보상값의 분포로 나타내기도 합니다. 평균과 분산을 추정하거나 분포를 일정 비율로 나누는 지점인 분위수를 예측하는 방법입니다. 여기서는 이미 수집한 항목별 득표 비율을 이용하므로 언어 모델의 기존 출력층에서 후보별 확률을 읽어 학습할 수 있습니다. (출처: [2.2절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))

#### 2.3 Adversarial Training

적대적 학습에서는 먼저 허용된 변화 중 현재 모델이 가장 큰 손실을 입는 경우를 찾고, 이어서 그 손실이 줄도록 모델을 갱신합니다. 한 번에 기울기 부호를 따라 이동하는 FGSM과 여러 차례 이동하면서 제약을 지키는 PGD가 소개됩니다. 저자들이 두 번째 방법으로 바꾸려는 대상은 평가자가 선택한 라벨들의 비율입니다. 그러려면 먼저 어떤 분포를 기준으로 삼을지 정해야 합니다. (출처: [2.3절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3) · [4.3–4.4절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))

### 📖 **Chapter 3: Preliminary**

문항 하나에 독립적으로 답한 사람이 $`N`$명이고 선택지가 $`C`$개라고 합시다. 각 사람의 응답 $`y_j`$를 보고 특정 항목을 고른 인원수를 세어 전체 인원으로 나누면 경험 분포를 얻습니다. 모델의 출력 역시 각 항목의 값이 음수가 아니고 합이 1인 확률 벡터입니다. (출처: [식 (1)–(2)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))

```math
p_i(x)=\frac1N\sum_{j=1}^{N}\mathbb I(y_j=i),
\qquad i=1,\ldots,C.
```

비교 대상인 단일 라벨 방식에서는 이 중 가장 많은 표를 받은 항목 하나에만 1을 주고 나머지는 모두 0으로 둡니다. 이런 형태의 벡터를 원핫 벡터라고 부릅니다. 원문 식 (3)은 이를 $`r(x)`$로 씁니다. (출처: [식 (3)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=3))

| 가상 사례 | 1점부터 5점까지의 경험 분포 | 최빈 라벨의 원핫 벡터 |
| --- | --- | --- |
| 전원이 3점 | (0, 0, 1, 0, 0) | (0, 0, 1, 0, 0) |
| 1점과 5점이 한 표씩 | (0.2, 0, 0.6, 0, 0.2) | (0, 0, 1, 0, 0) |

오른쪽 열만 비교하면 두 줄은 같습니다. 다음 절의 혼합 손실은 왼쪽 열을 주된 학습 목표로 삼고 오른쪽 열을 보조 목표로 사용합니다.

### 📖 **Chapter 4: Methodology**

#### 4.1 Overview

다섯 명 중 한 사람이 평점을 바꾸면 해당 점수의 비중이 20%포인트 달라집니다. 이처럼 제한된 인원에게서 얻은 비율은 더 큰 집단에서 얻을 분포의 추정치입니다. 연구진은 관측한 분포 주변에서 학습에 사용할 목표를 찾는 단계와 모델을 바꾸는 단계를 번갈아 진행합니다. (출처: [4.1절 그림 2](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=4))

![첫 단계에서 모델 출력을 고정해 KL 발산을 키우는 분포를 찾고 두 번째 단계에서 원래 최빈 라벨과 교란 분포를 이용해 모델을 갱신합니다.]({{ '/img/reviews/2026/distributional-llm-judge/training.svg' | relative_url }})

목표 분포를 바꾸는 단계와 모델을 갱신하는 단계를 리뷰어가 그렸습니다. (출처: [Chen 외, NeurIPS 2025, 그림 2, PDF 4쪽](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=4) · [식 (7), PDF 5쪽](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))
{: .caption}

#### 4.2 Human Distribution Alignment via Hybrid Loss

식 (4)는 사람과 모델 사이의 KL 발산을 학습 문항 전체에서 평균합니다. 식 (5)는 각 문항의 최빈 라벨에 모델이 부여한 확률의 음의 로그를 평균합니다. 이 두 번째 항이 교차 엔트로피(CE)입니다. 아래는 식 (4)–(6)을 묶어 쓴 것입니다. 이때 $`\mathcal D`$는 학습 문항 집합입니다. (출처: [식 (4)–(5)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=4) · [식 (6)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))

```math
\begin{aligned}
L_{\mathrm{KL}}&=\frac{1}{|\mathcal D|}\sum_x D_{\mathrm{KL}}(p(x)\parallel q_\theta(x)),\\
L_{\mathrm{CE}}&=-\frac{1}{|\mathcal D|}\sum_x\sum_i r_i(x)\log q_{\theta,i}(x),\\
L_{\mathrm{Hybrid}}&=\alpha L_{\mathrm{KL}}+(1-\alpha)L_{\mathrm{CE}}.
\end{aligned}
```

가중치 $`\alpha`$를 0으로 두면 최빈 라벨만 학습하고, 1로 두면 분포 차이만 줄입니다. 둘을 섞는 발상은 교사 모델이 부여한 확률과 정답 라벨을 함께 배우는 지식 증류와 비슷합니다. 여기서는 여러 평가자가 준 표가 교사 모델의 출력 역할을 합니다. (출처: [4.2절의 지식 증류 비교](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=4))

#### 4.3 Robust Alignment via Adversarial Training

한 문항에서 경험 분포를 조금 바꾼 후보를 $`p'`$, 변화를 허용한 범위를 $`\mathcal E`$라고 쓰겠습니다. 식 (7)의 안쪽 문제는 현재 모델의 손실을 키우는 후보를 찾고, 바깥쪽 문제는 그 손실을 줄이는 모델을 찾습니다. 문항 표기를 생략하면 다음과 같습니다. (출처: [4.3절 식 (7)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))

```math
\begin{aligned}
\theta^*&=\arg\min_\theta\max_{p'\in\mathcal E}L(\theta,p'),\\
L(\theta,p')&=\alpha D_{\mathrm{KL}}(p'\parallel q_\theta)\\
&\quad +(1-\alpha)\,\mathrm{CE}(q_\theta,r).
\end{aligned}
```

여기서 **교차 엔트로피가 참조하는 최빈 라벨은 원래 투표에서 정한 값으로 고정**됩니다. 따라서 모델을 고정한 안쪽 탐색에서 변하는 항은 KL 발산뿐입니다. 저자들은 입력 문장을 교란하는 방법과 비교하며, 이 방식이 목표 분포의 표본 오차에 대응하기 위한 설계라고 설명합니다. (출처: [4.3절의 두 단계](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5))

#### 4.4 Implementing Adversarial Training via Projected Gradient Descent

허용 범위는 두 조건의 교집합입니다. 첫째, 모든 성분이 0 이상이고 합이 1이어야 합니다. 둘째, 원래 비율과의 유클리드 거리가 정한 반경 이하여야 합니다. 원래 분포가 두 조건을 모두 만족하므로 이 영역은 비어 있지 않습니다. (출처: [4.4절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5) · [투영 문제 설명](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

```math
\begin{aligned}
y^{(t+1)}&=p^{(t)}+\eta\nabla_{p^{(t)}}D_{\mathrm{KL}}(p^{(t)}\parallel q_\theta),\\
p^{(t+1)}&=\arg\min_{p'\in\mathcal E}\|p'-y^{(t+1)}\|_2^2.
\end{aligned}
```

초깃값은 경험 분포입니다. $`t`$번째 단계에서 KL 발산이 커지는 쪽으로 이동한 임시 벡터가 $`y^{(t+1)}`$이고, $`\eta`$는 이동 폭을 조절합니다. 이어서 허용 영역 안에서 임시 벡터와 가장 가까운 점을 찾습니다. 이를 **투영**이라고 합니다. 절 제목은 PGD이지만 안쪽 문제는 최대화이므로 식 (8)의 기울기 앞에는 더하기 부호가 붙습니다. 아래는 식 (7)–(9)와 실험 설정을 결합한 의사코드입니다. (출처: [식 (7)–(9)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=5) · [5.1절의 학습 설정](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

```text
입력: 문항과 사람들의 응답, 현재 모델, 혼합 가중치, 허용 반경
각 문항에서 투표 비율 p와 최빈 라벨 r을 구한다
모델에서 후보별 확률 q를 읽고 탐색 중에는 이 값을 고정한다
후보 분포를 p로 초기화한다
5회 반복한다
    KL 발산이 커지는 방향으로 후보를 한 걸음 움직인다
    허용 영역을 벗어나면 영역 안에서 가장 가까운 점으로 옮긴다
최종 후보와 q의 KL 발산, 원래 r과 q의 교차 엔트로피를 섞는다
배치의 혼합 손실이 줄도록 모델을 갱신한다
반환: 갱신한 모델
```

저자들은 투영이 볼록한 이차 제약 최적화 문제이므로 CVXPY와 같은 도구로 풀 수 있다고 설명합니다. 이때 가장 가까운 점을 찾는 투영 문제와 여러 번 이동해 큰 손실을 찾는 과정은 구분해서 읽을 필요가 있습니다. (출처: [4.4절 말미](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

### 📖 **Chapter 5: Experiments**

#### 5.1 Experiment Setup

평가자가 내린 답을 서로 다른 단위로 기록한 네 데이터셋을 사용합니다. 모든 데이터셋은 학습용과 시험용을 8 대 2로 나눕니다. (출처: [5.1절 데이터셋](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

| 과제 | 데이터셋 | 한 문항에서 얻는 사람의 응답 |
| --- | --- | --- |
| 문장 관계 분류 | SNLI, MNLI | 전제에 비춰 가설이 성립하는지, 판단을 유보해야 하는지, 모순인지 5명이 선택 |
| 요약 품질 평가 | SummEval | 뉴스 요약의 유창성, 구성의 일관성, 원문과의 사실 일치성, 관련성에 각각 1–5점 부여 |
| 두 답변의 선호 비교 | MT-Bench | 대화 A 우세, B 우세, 동점 중 선택 |

SummEval에서는 원문과 요약이 같아도 평가 기준마다 독립된 사례로 봅니다. 글이 매끄러운지와 사실을 충실히 전달했는지는 서로 다르게 평가할 수 있기 때문입니다. 사람의 응답을 기록하는 선택지 수는 이 과제에서 다섯 개, 다른 두 종류의 과제에서 세 개입니다. (출처: [5.1절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

연구진은 추가 학습을 하지 않은 모델과 최빈 라벨 하나로 미세 조정한 모델을 기준으로 삼았습니다. GPT-4o와 GPT-4o-mini는 추가 학습 없이 평가했습니다. Qwen2.5-7B와 LLaMA3.1-8B에는 원래 가중치에 작은 저차원 행렬을 덧붙여 학습하는 LoRA를 적용했습니다. AdamW 최적화로 학습률 $`5\times10^{-5}`$에서 전체 학습 자료를 두 번 순회했고, NVIDIA A100 40GB 한 장을 사용했습니다. 분포를 탐색할 때는 한 번의 갱신마다 보폭 0.05로 다섯 차례 이동했습니다. (출처: [5.1절 학습 설정](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6))

주 지표는 앞서 본 KL 발산이고 정확도는 최빈 응답을 맞히는 능력을 확인하는 보조 지표입니다. 이렇게 나누면 소수 의견이 분포에 반영되면서 다수 의견을 맞히는 능력에는 어떤 변화가 있었는지도 확인할 수 있습니다. (출처: [5.1절 식 (10)–(11)](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

#### 5.2 Overall Performance

먼저 추가 학습을 하지 않은 모델을 보면 GPT-4o의 MT-Bench 정확도는 68.5%로, 분포 정렬을 적용한 Qwen2.5의 65.4%보다 높습니다. 반면 KL 발산은 GPT-4o가 2.48, Qwen2.5가 0.68입니다. 두 지표가 모델의 순서를 다르게 매길 수 있다는 실제 사례입니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

![Qwen2.5의 KL 발산이 단일 라벨에서 분포 정렬로 바뀔 때 SNLI는 0.60에서 0.23, MNLI는 0.64에서 0.23, SummEval은 0.73에서 0.53, MT-Bench는 0.82에서 0.68로 감소합니다.]({{ '/img/reviews/2026/distributional-llm-judge/alignment.svg' | relative_url }})

Qwen2.5-7B를 각 방식으로 미세 조정한 5회 평균을 리뷰어가 그렸습니다. (출처: [Chen 외, NeurIPS 2025, 표 1, PDF 7쪽](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))
{: .caption}

아래 표의 화살표는 같은 기반 모델에서 **단일 라벨 정렬 → 분포 정렬** 순서입니다. 원문 표 1에서 KL 발산의 개선은 여덟 조합 모두 유의하다고 표시됐습니다. 정확도에서는 유의성 표시가 붙은 세 조합만 굵게 표시했습니다. 기준은 $`p\lt 0.05`$입니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7))

| 모델 | 자료 | KL 발산 ↓ | 정확도 ↑ |
| --- | --- | ---: | ---: |
| Qwen2.5-7B | SNLI | 0.60 → 0.23 | **92.7% → 93.3%** |
| Qwen2.5-7B | MNLI | 0.64 → 0.23 | 89.7% → 89.8% |
| Qwen2.5-7B | SummEval | 0.73 → 0.53 | 45.6% → 45.9% |
| Qwen2.5-7B | MT-Bench | 0.82 → 0.68 | 64.0% → 65.4% |
| LLaMA3.1-8B | SNLI | 0.69 → 0.28 | 92.4% → 92.4% |
| LLaMA3.1-8B | MNLI | 0.67 → 0.24 | **89.6% → 90.0%** |
| LLaMA3.1-8B | SummEval | 0.67 → 0.51 | **45.7% → 47.3%** |
| LLaMA3.1-8B | MT-Bench | 0.81 → 0.74 | 62.1% → 62.8% |

저자들은 기반 모델의 능력과 사람의 평가 분포에 가까운 정도가 함께 높아지는 경향도 언급합니다. 표에서 GPT-4o는 GPT-4o-mini보다 네 과제 모두 KL 발산이 낮습니다. 다만 SNLI 정확도는 각각 85.5%와 87.0%여서 같은 방향으로 움직이지 않습니다. 학습법의 효과를 비교할 때는 같은 모델을 사용한 행끼리 짝을 짓는 것이 중요합니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7) · [5.2절의 해석](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=8))

#### 5.3 Ablation Study

구성 요소를 하나씩 빼고 시험하는 실험입니다. 아래 수치는 Qwen2.5에서 각 설정으로 학습했을 때의 KL 발산입니다. (출처: [표 2](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=8))

| 학습 설정 | MNLI | SummEval |
| --- | ---: | ---: |
| 전체 방법 | 0.23 | 0.53 |
| 적대적 학습 제외 | 0.25 | 0.64 |
| KL 손실 제외 | 0.78 | 0.75 |
| 교차 엔트로피 제외 | 0.23 | 0.54 |

두 과제에서 KL 손실을 뺐을 때 차이가 가장 큽니다. 적대적 학습을 뺐을 때의 변화는 MNLI에서 0.02, SummEval에서 0.11로 과제에 따라 다릅니다. 교차 엔트로피를 뺀 MNLI의 값은 표에 표시된 두 자리까지 전체 방법과 같습니다. 저자들이 강조하는 교차 엔트로피의 역할은 다음 절에서 혼합 비중을 바꿔 보면 더 잘 드러납니다. (출처: [5.3절과 표 2](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=8))

#### 5.4 Impact of Hyper-parameters

연구진은 Qwen2.5에서 KL 손실의 비중을 0부터 1까지 0.2씩, 교란 반경을 0부터 0.25까지 0.05씩 바꿉니다. 그림 3에서 가로축은 KL 손실의 비중, 세로축은 평가 때 얻은 KL 발산이고 선의 색은 교란 반경입니다. (출처: [5.1절 탐색 범위](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=6) · [그림 3](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=9))

저자들은 대체로 비중을 0.8 부근까지 늘리면 결과가 좋아지지만, 보조 손실을 완전히 뺐을 때 MT-Bench에서 특히 불안정했다고 설명합니다. 이 패널에는 가중치가 1일 때 KL이 2.64라는 주석이 있습니다. 과제의 주관성과 난도가 원인일 수 있다는 설명은 저자들의 가설입니다. 교란 반경을 늘리는 효과는 점차 작아졌고, 저자들은 MNLI에서 이 경향이 특히 두드러졌다고 봅니다. (출처: [5.4절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=8) · [그림 3과 해설](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=9))

#### 5.5 Robustness Analysis

이제 학습을 마친 뒤 시험 문항의 사람 응답 비율에 무작위 변화를 줍니다. 학습할 때의 탐색 반경 $`\epsilon`$과 시험 때 추가한 변화의 크기 $`\delta`$를 구분해야 합니다. Qwen2.5에 혼합 가중치 0.8과 학습 반경 0.25를 사용한 뒤, 시험 교란을 0부터 0.25까지 바꿉니다. 아래는 가장 큰 시험 교란에서 나온 KL 발산입니다. (출처: [5.5절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=9) · [표 3](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10))

| 자료 | 단일 라벨 | 적대적 학습 제외 | 전체 방법 |
| --- | ---: | ---: | ---: |
| SNLI | 0.709 | 0.346 | 0.336 |
| MNLI | 0.757 | 0.293 | 0.264 |
| SummEval | 0.836 | 0.735 | 0.612 |
| MT-Bench | 0.848 | 0.846 | 0.689 |

표 3에서는 네 자료와 여섯 교란 수준을 조합한 24개 조건 모두에서 전체 방법의 KL이 가장 낮습니다. 다만 이 실험은 고정한 설정으로 별도로 보고됐습니다. 예컨대 교란이 0인 SNLI의 전체 방법 KL은 0.324입니다. 따라서 표 1의 0.23과 표 3의 0.336을 곧바로 빼서 교란의 영향으로 해석하면 안 됩니다. 표 3 안에서의 변화는 0.324에서 0.336입니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7) · [표 3](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10))

### 📖 **Chapter 6: Conclusion**

저자들은 사람의 응답 분포를 직접 학습하는 KL 손실, 최빈 응답을 활용하는 보조 손실, 목표 분포의 표본 오차에 대응하는 적대적 학습을 결론에서 다시 연결합니다. 주된 실험 근거는 서로 다른 모델과 과제에서 단일 라벨 방식보다 사람의 응답 분포에 가까워졌다는 점입니다. (출처: [6절](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=9))

#### Limitations

저자들은 두 가지 한계를 명시합니다. 첫째, 모델이 판단 하나를 뽑아 이유를 생성하더라도 그 설명은 선택한 판단에만 해당합니다. 도입부 사례라면 3점을 준 이유를 설명해도 1점과 5점을 준 사람이 왜 있었는지는 여전히 남습니다. 둘째, 수집 비용 때문에 한 문항에 여러 사람이 답한 자료가 드뭅니다. 저자들은 설명 가능성과 효율 개선을 후속 과제로 적었습니다. (출처: [Limitations](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10))

#### Acknowledgments and Disclosure of Funding, References, NeurIPS Paper Checklist

논문은 연구비와 컴퓨팅 지원 내역을 밝힌 뒤 참고문헌과 학회 체크리스트를 싣습니다. 저자들은 재현에 필요한 실험 조건을 5절과 부록 F에, 코드와 데이터는 보충 자료에 제공했다고 답했습니다. 이 리뷰에서 확인한 범위는 학회본에 수록된 방법과 결과, 프롬프트입니다. 보충 코드로 학습을 다시 수행하지는 않았습니다. (출처: [연구 지원과 참고문헌](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10) · [체크리스트 4번](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=16) · [5–7번](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=17))

### 📖 **Chapter A: Effectiveness under a Fixed Annotation Budget**

#### A.1 Experimental Setup

사람의 응답을 더 많이 쓸 수 있었기 때문에 좋은 결과가 나온 것일까요? 저자들은 SNLI에서 총 응답 수를 약 8,000건으로 맞추고 문항 수와 문항당 평가자 수의 비중을 바꿉니다. 첫 두 조건에서는 기존 응답에서 각각 한 개와 세 개를 무작위로 고르고, 세 번째 조건에서는 다섯 개를 모두 씁니다. 한 표만 주어진 조건의 목표는 단일 라벨 학습에 해당합니다. (출처: [부록 A.1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=22))

#### A.2 Results and Analysis

| 문항 수 × 문항당 응답 수 | 한 번 순회한 시간 | KL 발산 | 정확도 |
| --- | ---: | ---: | ---: |
| 8,000 × 1 | 21.9분 | 0.32 | 89.1% |
| 2,667 × 3 | 9.6분 | **0.25** | 88.9% |
| 1,600 × 5 | 5.7분 | 0.29 | 89.1% |

세 표를 모은 조건의 KL이 가장 낮았습니다. 반면 정확도는 양쪽 조건보다 0.2%포인트 낮았습니다. 저자들은 응답 수를 늘리면서도 다양한 문항을 확보하는 것이 중요하다고 해석합니다. 처리할 문항이 줄어 한 번 순회하는 시간도 짧아집니다. 표에 기록한 시간은 모델이 학습 문항을 한 번 처리하는 데 든 시간입니다. (출처: [부록 A.2 표 4](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=22))

### 📖 **Chapter B: Further Validation on Modern Benchmarks**

#### B.1 Benchmark Datasets

ChaosNLI는 3,113개 문항에 각각 100개의 판단을 수집했습니다. HelpSteer2는 언어 모델 답변의 유용성, 정확성, 일관성, 복잡성, 장황함을 각각 다섯 단계로 평가합니다. HelpSteer2-Preference의 여섯 가지 선호 강도 중 −3과 −2는 한쪽 우세로, −1과 1은 동점으로, 2와 3은 다른 쪽 우세로 묶었습니다. (출처: [부록 B.1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=22) · [자료별 세부 조건](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=23))

#### B.2 Results and Analysis

Qwen2.5에서 단일 라벨 학습을 분포 정렬로 바꾸면 KL은 ChaosNLI에서 1.22에서 0.41, HelpSteer2에서 0.76에서 0.63, HelpSteer2-Preference에서 0.57에서 0.49로 낮아졌습니다. 하지만 HelpSteer2의 정확도는 60.5%에서 60.0%로, 선호 비교에서는 71.4%에서 71.3%로 소폭 낮아졌습니다. LLaMA3.1에서도 세 과제의 KL이 모두 줄었고 선호 비교 정확도는 71.6%에서 73.8%로 높아졌습니다. (출처: [부록 B.2 표 5](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=23))

### 📖 **Chapter C: Out-of-Distribution Generalization**

이번에는 SNLI로만 미세 조정하고 추가 적응 없이 ChaosNLI 시험 문항에 적용합니다. 표 5와 달리 학습과 평가에 쓴 데이터셋이 다른 조건입니다. 두 과제 모두 전제와 가설의 관계를 묻지만 사람의 판단을 모은 밀도는 문항당 5명과 100명으로 차이가 큽니다. (출처: [부록 C](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=23))

| SNLI로 학습한 모델 | ChaosNLI KL, 단일 → 분포 | ChaosNLI 정확도, 단일 → 분포 |
| --- | ---: | ---: |
| Qwen2.5-7B | 1.01 → 0.31 | 66.5% → 67.8% |
| LLaMA3.1-8B | 1.15 → 0.46 | 60.3% → 62.7% |

표 6은 두 모델 모두 두 지표의 개선에 유의성 표시를 붙였습니다. 저자들은 이를 문장 추론 자료가 바뀌어도 평가자 간 이견에 관한 학습이 전이된다는 근거로 봅니다. (출처: [표 6](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24))

### 📖 **Chapter D: Analysis of Computational Efficiency**

분포를 다섯 번 바꾸는 동안 모델 출력은 고정됩니다. 이때 기울기를 계산하는 대상은 항목 수만큼의 성분을 갖는 목표 분포입니다. 언어 모델 전체를 거슬러 올라가 파라미터의 기울기를 매번 다시 계산할 필요가 없습니다. (출처: [부록 D](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=23) · [계산 과정](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24))

Qwen2.5-7B와 A100 한 장으로 같은 MNLI 자료를 처리할 때 단일 라벨 방식은 한 번 순회하는 데 23.4분, 분포 정렬은 28.3분 걸렸습니다. 처리량은 초당 5.70건에서 4.71건으로 줄었습니다. 부록 A에서는 총 응답 수를 고정하고 문항 수를 바꿨고 여기서는 같은 자료에 학습 절차를 추가했습니다. 그래서 두 실험의 시간 변화가 반대 방향입니다. (출처: [표 4](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=22) · [표 7](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24))

### 📖 **Chapter E: Detailed Main Results with Standard Deviations**

표 8과 9는 미세 조정을 다섯 번 실시한 결과의 평균과 표준편차를 제공합니다. LLaMA3.1의 SNLI에서 정확도 평균은 모두 92.4%였지만 KL은 단일 라벨 0.69 ± 0.02, 분포 정렬 0.28 ± 0.01이었습니다. 같은 모델의 SummEval 정확도는 45.7% ± 0.8%에서 47.3% ± 0.6%로 올랐고 유의성 표시가 붙었습니다. (출처: [부록 E 표 8](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24) · [표 9](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=25))

### 📖 **Chapter F: Prompts**

SummEval은 G-Eval의 지시문을 일부 조정해 기준별로 점수 하나를 쓰게 합니다. 구성의 일관성은 주요 내용이 논리적 순서로 이어지는지, 사실 일치성은 기사로 뒷받침되지 않는 내용이 있는지 확인합니다. 유창성은 요약문 자체의 문법과 어휘, 문장 구조를 살피고, 관련성은 핵심 정보가 담겼는지와 불필요한 반복이 있는지를 함께 봅니다. (출처: [구성](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=25) · [사실 일치성](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=26) · [유창성](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=27) · [관련성](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=28))

MT-Bench에서는 순서나 길이에 과도하게 좌우되지 않도록 지시하고 `a`, `b`, `tie` 중 하나만 고르게 합니다. SNLI와 MNLI에서는 전제와 가설을 읽고 `entailment`, `neutral`, `contradiction` 중 하나를 출력하게 합니다. 답의 위치와 형식을 고정하니 모델이 실제로 적은 한 단어와 그 자리에 올 수 있던 후보들의 확률을 구분할 수 있습니다. (출처: [MT-Bench 지시문](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=29) · [NLI 지시문](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=30))

### 📖 **Chapter G: Ethical Consideration**

저자들은 교육, 콘텐츠 검토, 동료 심사에서 대량 평가의 부담을 덜 가능성을 제시합니다. 동시에 학습에 쓴 사람의 판단에 편향이 있으면 자동 평가가 이를 반영하거나 증폭할 위험도 지적합니다. 관측한 평가자들의 응답 비율과 잘 맞는다는 결과만으로 그 판단이 공정하다고 결론 내리기는 어렵습니다. (출처: [부록 G](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=30))

## 실험 결과 심층 분석

**분포 개선의 크기와 정확도 개선의 크기를 따로 읽어야 합니다.** 예컨대 Qwen2.5의 MNLI에서 KL은 0.64에서 0.23으로 약 64% 감소했습니다. 같은 행의 정확도 차이는 0.1%포인트입니다. 반면 MT-Bench의 정확도는 1.4%포인트 올랐지만 원문 표에는 이 차이에 유의성 표시가 없습니다. 표 9에서 해당 정확도의 5회 표준편차는 각각 1.0%포인트와 1.4%포인트입니다. (출처: [표 1](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7) · [표 9](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=25))

표 1의 유의성 표시는 단일 라벨 방식과의 비교에 적용됩니다. 미세 조정하지 않은 GPT-4o와의 차이나 모든 구성 요소의 효과에 같은 판정을 적용할 근거는 없습니다. 평균과 표준편차, 유의성 기준은 제시되지만 주 실험의 구체적인 검정명과 신뢰구간은 논문에 보고되지 않았습니다. (출처: [표 1의 설명](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=7) · [체크리스트 7번](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=17) · [부록 E](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24))

**어떤 변화에 견디는지도 실험마다 다릅니다.** 표 3은 기존 시험 문항에서 응답 비율을 바꿉니다. 표 6은 같은 유형의 과제를 유지하면서 새로운 데이터셋으로 옮깁니다. 전자는 정답으로 쓰는 비율이 달라질 때의 민감도를, 후자는 학습하지 않은 문항 집합에서도 단일 라벨 방식보다 분포를 잘 맞히는지를 보여 줍니다. (출처: [표 3](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10) · [표 6](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=24))

## 기술적 함의와 응용

제가 이 논문을 요약 평가에 적용한다면, 자동 채점 결과에 최빈 점수와 다섯 점수의 비율을 함께 표시하겠습니다. 앞의 두 요약이 모두 3점이라도 두 번째에는 양 끝 점수에 표가 있습니다. 평가 기준을 다시 읽거나 실제 평가자의 의견을 살펴볼 대상을 고를 때 유용한 정보입니다. 소수 의견의 이유까지 확인하려면 별도의 근거가 필요하다는 점은 저자들의 설명 가능성 논의와도 맞닿아 있습니다. (출처: [저자들이 밝힌 한계](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=10))

자료를 설계할 때도 목표에 따라 판단이 달라집니다. 약 8,000개의 응답을 배분한 SNLI 실험에서 분포를 가장 잘 맞힌 조건과 최빈 응답 정확도가 가장 높았던 조건은 달랐습니다. 평가자들의 의견 차이까지 보존하려면 사람에게 몇 문항을 물을지와 같은 문항에 몇 명의 판단을 모을지를 함께 정해야 합니다. (출처: [부록 A 표 4](https://proceedings.neurips.cc/paper_files/paper/2025/file/2b1a5611403691061e6b279d13f3d0c6-Paper-Conference.pdf#page=22))
