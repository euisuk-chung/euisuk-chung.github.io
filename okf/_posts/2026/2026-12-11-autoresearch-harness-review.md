---
type: "Paper Review"
title: "[Paper Review] Demystifying the Autoresearch Harness — 지난 실험을 다시 펼쳐 보는 에이전트"
description: "같은 모델과 실험 루프에서 시도별 기록을 펼쳐 보는 폴딩과 한동안 쓰지 않은 스킬을 삭제하는 정책이 연구 에이전트의 성능에 미치는 영향을 살펴봅니다."
date: "2026-12-11"
tags:
  - "Paper Review"
  - "AI Agent"
  - "머신러닝"
  - "OpenAI"
resource: "https://arxiv.org/abs/2611.28244v1"
generated:
  by: "process:blog-review"
  at: "2026-12-11T06:06:43+09:00"
sources:
  - id: "arxiv:2611.28244v1"
    resource: "https://arxiv.org/abs/2611.28244v1"
    title: "Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents"
    author: "Kelvin Kiu-Wai Tam, Newt Hue-Nam K. Nguyen, Tianshi Zheng, Yunxiang Mo, Weihan Li, Zhongwei Xie, Chiu Yeung Tang, Jui-Yu Ho, Yangqiu Song, Ginny Y. Wong, Simon See"
status: "stable"
year: "2026"
analyzed_at: "2026-12-11T05:59:39+09:00"
source_authors:
  - "Kelvin Kiu-Wai Tam"
  - "Newt Hue-Nam K. Nguyen"
  - "Tianshi Zheng"
  - "Yunxiang Mo"
  - "Weihan Li"
  - "Zhongwei Xie"
  - "Chiu Yeung Tang"
  - "Jui-Yu Ho"
  - "Yangqiu Song"
  - "Ginny Y. Wong"
  - "Simon See"
source_id: "2611.28244"
source_revision: "2611.28244v1"
source_title: "Demystifying the Autoresearch Harness: How Context and Skills Shape Self-Evolving Agents"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.28244v1"
visual_sources:
  - path: "/img/reviews/2026/autoresearch-harness-review/figure-2-autoresearch-loop.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28244v1#S1.F2"
    caption: "반복 실험 루프와 메모리 정책 여섯 가지. Kelvin Kiu-Wai Tam 외, 그림 2, PDF 3쪽, 그림 영역 재단, CC BY 4.0."
    page: 3
    figure: 2
  - path: "/img/reviews/2026/autoresearch-harness-review/figure-3-context-and-progress.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28244v1#S5.F3"
    caption: "이전 시도 노출량, 문맥 토큰 수, 최고 기록 갱신률. Kelvin Kiu-Wai Tam 외, 그림 3, PDF 9쪽, 그림 영역 재단, CC BY 4.0."
    page: 9
    figure: 3
  - path: "/img/reviews/2026/autoresearch-harness-review/figure-4-skill-retrieval.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28244v1#S5.F4"
    caption: "라이브러리·관리 효과 분해와 모델별 스킬 검색 행동. Kelvin Kiu-Wai Tam 외, 그림 4, PDF 10쪽, 그림 영역 재단, CC BY 4.0."
    page: 10
    figure: 4
  - path: "/img/reviews/2026/autoresearch-harness-review/figure-5-mlevolver-comparison.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.28244v1#S6.F5"
    caption: "MLEvolver, AIDE, OpenEvolve의 메달률, 속도 기준 통과율, 반복별 최고 성능. Kelvin Kiu-Wai Tam 외, 그림 5, PDF 11쪽, 그림 영역 재단, CC BY 4.0."
    page: 11
    figure: 5
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/w_AUgLtbTV8"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=w_AUgLtbTV8">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

GPU 코드를 고치다가 성능이 멈췄다고 가정해 보겠습니다. 훨씬 앞선 실험에서 비슷한 병목을 만났다면 당시 코드와 측정값을 확인해 다음 시도를 고를 수 있습니다. 언어 모델이 코드를 쓰고 평가 결과를 받아 다시 시도하는 **자동 연구 에이전트**도 같은 문제를 겪습니다. 시도 수가 늘수록 모든 기록을 한 프롬프트에 넣기 어렵습니다. 이 논문은 에이전트가 과거 실험을 얼마나 넓게 보고, 필요할 때 얼마나 자세히 다시 읽을 수 있는지 비교합니다. (출처: [§1 서론](https://arxiv.org/html/2611.28244v1#S1))

저자는 모델과 실행 도구를 연결하는 **하네스** 안에서 두 종류의 메모리를 다룹니다. 시도 기록에는 코드와 점수, 오류 등 그 실험에서 일어난 일이 남습니다. 스킬 라이브러리에는 특정 상황이 다시 나타났을 때 쓸 수 있도록 여러 시도에서 얻은 교훈이 쌓입니다. 먼저 공통 실험 루프와 기준선을 정한 뒤 하나씩 정책을 바꾸고, 서로 다른 두 벤치마크에서 반복 과정과 최종 성능을 비교합니다. 고정 원문은 arXiv v1입니다. (출처: [§3 메모리 메커니즘](https://arxiv.org/html/2611.28244v1#S3) · [arXiv v1 서지](https://arxiv.org/abs/2611.28244v1))

| 원문 순서 | 다루는 내용 |
| --- | --- |
| 1. Introduction → 2. Related Work | 반복 실험에서 커지는 메모리와 기존 자동 연구 |
| 3. Memory Mechanisms | 공통 루프, 최신 기록 우선 기준선, 문맥 정책 두 가지와 스킬 정책 세 가지 |
| 4. Experiments → 5. Analysis | 세 모델·두 벤치마크의 단일 정책 비교와 기록·검색 행동 분석 |
| 6. MLEvolver → 7. Conclusion | 폴딩과 삭제를 합친 하네스 비교 및 결론 |
| Limitations → References → 부록 A–F | 적용 범위, 평가·샘플링·추가 실험·스킬 사례·프롬프트 |

## 핵심 기여와 혁신성

- **여섯 설정을 같은 루프에 올려 비교했습니다.** 기준선과 각 변형은 같은 모델, 문제별 시작 해법, 평가를 공유합니다. 문맥을 바꾸는 두 설정과 스킬을 바꾸는 세 설정을 분리했으므로 어느 정책을 바꿨을 때 차이가 생기는지 추적할 수 있습니다. (출처: [§3 메모리 정책](https://arxiv.org/html/2611.28244v1#S3) · [그림 2](https://arxiv.org/html/2611.28244v1#S1.F2))
- **시도별 요약과 원본을 함께 유지하는 폴딩을 평가했습니다.** 한 줄씩 훑어보고 중요한 기록만 자세히 다시 읽는 방식입니다. 세 모델과 두 벤치마크를 조합한 여섯 조건에서 폴딩이 각 열의 최고 성능을 냈습니다. 커널의 최대 19.2% 향상은 gpt-6-luna에서 최신 기록 우선 기준선 대비 기하평균 속도 배율의 상대 변화입니다. (출처: [§4.2 표 1](https://arxiv.org/html/2611.28244v1#S4.T1) · [§5.1 문맥 분석](https://arxiv.org/html/2611.28244v1#S5.SS1))
- **스킬을 기록하는 효과와 관리하는 효과를 따로 측정했습니다.** 관리 없이 스킬을 쓰는 기준선은 스킬을 껐을 때보다 평균 2.1% 높았습니다. 스킬 삭제는 관리하지 않는 기준선과 비교해 평균 4.1%를 더 높였습니다. 저자들은 폴딩과 삭제를 결합한 MLEvolver를 구성해 다른 하네스 두 가지와도 비교했습니다. (출처: [§5.2 스킬 효과 분해](https://arxiv.org/html/2611.28244v1#S5.SS2) · [§6 시스템 비교](https://arxiv.org/html/2611.28244v1#S6))

## 기술적 세부사항

한 번의 반복에서 에이전트는 이전 실험을 바탕으로 새 접근을 시도할지, 현재 해법을 개선할지, 실패 원인을 고칠지 결정합니다. 스킬 선택기는 해당 문제의 라이브러리에서 이번 행동에 필요한 교훈을 고릅니다. 코딩 모델은 문제, 상시 규칙, 선택한 스킬, 시도 기록으로 해법을 작성합니다. 평가 후 점수와 실행 결과가 기록되며, 스킬 작성 단계에서는 다른 시도에도 쓸 교훈을 남길 수 있습니다. 이때 스킬은 모델이 기록하는 자연어 지침입니다. (출처: [§3.1 반복 루프](https://arxiv.org/html/2611.28244v1#S3.SS1))

```math
C_t=[T,\,R_t,\,K_t,\,\Phi(H_t)],
\qquad |C_t|\le B
```

식 (1)의 $`C_t`$는 반복 $`t`$에서 코딩 모델이 받는 문맥입니다. $`T`$는 과제 설명, $`R_t`$는 매번 포함하는 상시 규칙, $`K_t`$는 이번에 고른 스킬, $`H_t`$는 지금까지의 전체 시도 기록입니다. 정책 $`\Phi`$가 그 기록을 문맥에 어떤 형태로 배치할지 결정합니다. $`|C_t|`$는 토큰 수이며 기본 실험의 상한 $`B`$는 32,000입니다. (출처: [§3.1 식 (1)](https://arxiv.org/html/2611.28244v1#S3.E1))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

서론은 아이디어를 내고, 구현하고, 돌려 보고, 결과를 평가해 다음 아이디어를 고르는 작업부터 설명합니다. 여러 번의 실행을 버티려면 어떤 실험이 실패했는지 찾을 수 있어야 하고, 자주 쓰는 교훈을 너무 많은 후보 가운데서 골라낼 수 있어야 합니다. 전자는 프롬프트 길이, 후자는 검색 후보의 중복과 잡음에서 제약을 받습니다. (출처: [§1 서론](https://arxiv.org/html/2611.28244v1#S1))

![위쪽은 시도 기록과 스킬을 읽고 실험하고 결과를 다시 기록하는 루프, 아래쪽은 기준선과 다섯 메모리 정책 비교]({{ '/img/reviews/2026/autoresearch-harness-review/figure-2-autoresearch-loop.png' | relative_url }})

위는 행동 선택부터 평가·스킬 기록까지의 공통 루프입니다. 아래는 기준선에 더해 어느 메모리 항목을 바꿨는지 보여 줍니다. (출처: [Kelvin Kiu-Wai Tam 외, 그림 2, arXiv v1 PDF 3쪽, 그림 영역 재단](https://arxiv.org/html/2611.28244v1#S1.F2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

저자들은 탐색 전략, 프롬프트, 도구가 동시에 달라지는 시스템 비교에서 각 메모리 정책의 기여를 분리하기 어렵다고 봅니다. 그림 2의 초록 칸은 시도 기록을 공급하는 방식만 바꾼 경우입니다. 보라 칸은 라이브러리 항목이나 상시 규칙을 관리하는 방법을 바꾼 경우입니다. 이 구도를 바탕으로 공통 루프 안에서 정책을 비교한 뒤, 두 축의 유력한 정책을 결합합니다. (출처: [§1 문제 설정](https://arxiv.org/html/2611.28244v1#S1) · [그림 2](https://arxiv.org/html/2611.28244v1#S1.F2))

### 📖 **Chapter 2: Related Work**

#### 자동 연구의 하네스와 메모리

FunSearch와 AlphaEvolve는 프로그램 데이터베이스를, AIDE는 후보 해법의 트리를, ML-Master는 선별한 실행 로그를 활용합니다. 에이전트 메모리 연구에는 문맥에 정보를 넣었다 빼는 방식, 완료된 하위 목표를 요약하는 방식, 반복에서 얻은 교훈을 재사용하는 방식도 있습니다. 이 논문은 평가 점수가 매회 돌아오는 긴 실행에 초점을 두고, 정책을 같은 하네스 안에서 비교합니다. (출처: [§2 하네스와 메모리](https://arxiv.org/html/2611.28244v1#S2.SS0.SSS0.Px1))

#### AI4AI 벤치마크

MLAgentBench·MLE-Bench 계열은 에이전트가 모델링과 학습 파이프라인을 개선하는 능력을, KernelBench·TritonBench는 빠르고 정확한 GPU 커널을 작성하는 능력을 봅니다. 저자는 MLE-Bench와 KernelBench에서 매 시도에 평가 신호를 얻을 수 있다는 점을 활용해 최종 산출물과 중간 개선 경로를 함께 비교합니다. (출처: [§2 AI4AI 벤치마크](https://arxiv.org/html/2611.28244v1#S2.SS0.SSS0.Px2))

### 📖 **Chapter 3: Memory Mechanisms**

#### 3.1 The Iterative Self-Evolution Loop

시도 기록 $`H_t=(a_0,\dots,a_{t-1})`$는 같은 문제를 푸는 동안 이어집니다. $`a_0`$는 비교군에 공통으로 주는 시작 해법이고, 이후 $`a_i`$에는 생성한 해법·추론 기록·평가 피드백이 들어갑니다. 행동 선택기는 새 접근 제안, 현재 해법 개선, 실패 디버깅 중 하나를 고릅니다. 스킬 선택기는 그 행동과 문맥에 맞는 교훈을 고르고, 스킬 작성기는 평가 후 재사용 가능한 내용을 발견한 경우에만 새 항목을 남깁니다. (출처: [§3.1 시도와 기록](https://arxiv.org/html/2611.28244v1#S3.SS1) · [부록 F 프롬프트](https://arxiv.org/html/2611.28244v1#A6))

#### 3.2 Baseline

기준선인 **최신 기록 우선 절단**은 문맥의 나머지 토큰 예산 $`B_H`$에 맞는 가장 긴 연속 구간을 마지막 시도부터 담습니다. 오래된 시도는 먼저 빠지고 다시 가져올 수 없습니다. 스킬 라이브러리는 이 기록 절단과 별도로 작동합니다. 앞선 시도에서 추출했던 교훈은 그대로 쌓이며, 선택되면 코딩 프롬프트에 들어갑니다. 따라서 이 기준선에도 교훈을 저장하고 검색하는 기능이 있습니다. (출처: [§3.2 기준선과 식 (2)](https://arxiv.org/html/2611.28244v1#S3.SS2))

#### 3.3 Context Management

**폴딩(folding)**은 각 시도마다 어떤 전략을 썼고 어떤 결과가 나왔는지 짧은 요약으로 남깁니다. 시도 요약 목록에서 필요한 항목을 골라 전체 기록을 다시 펼칩니다. 아래 식에서 $`\hat{a}_i`$는 원래 시도 $`a_i`$의 요약이며, $`U_t`$는 이번에 펼치기로 고른 시도들의 인덱스 집합입니다. $`\oplus`$는 두 기록 묶음을 이어 붙인다는 뜻입니다. 선택된 기록은 우선순위대로 문맥에 들어가며 시도 기록에 할당된 예산에서 멈춥니다. (출처: [§3.3 폴딩과 식 (3)](https://arxiv.org/html/2611.28244v1#S3.E3) · [부록 F 그림 13·14](https://arxiv.org/html/2611.28244v1#A6.F13))

```math
\Phi_{\mathrm{fold}}(H_t)
=(\hat a_0,\ldots,\hat a_{t-1})\oplus(a_i)_{i\in U_t}
```

**컴팩션(compaction)**은 예산에 닿을 때 최근 시도 묶음 $`\tau`$를 남기고 그보다 앞선 묶음 $`h`$를 기존 요약 $`m`$에 통합합니다. 식 (4)의 $`S`$는 새 요약을 만드는 함수입니다. 요약은 목표, 중요한 세부 정보, 현재 상태를 정해진 구조로 남깁니다. 이렇게 합쳐진 기록은 개별 시도 원본을 다시 펼칠 수 없습니다. (출처: [§3.3 컴팩션과 식 (4)](https://arxiv.org/html/2611.28244v1#S3.E4))

```math
m\leftarrow S(m,h),\qquad
\Phi_{\mathrm{comp}}(H_t)=m\oplus\tau
```

#### 3.4 Skill Management

스킬 라이브러리 $`L_t`$는 문제마다 비어 있는 상태로 시작합니다. **삭제**는 교훈 $`k`$가 연속해서 선택되지 않은 횟수 $`u_k(t)`$를 세고, 5회가 되면 라이브러리에서 뺍니다. 식 (5)의 집합은 삭제 뒤 **남아 있는** 항목입니다. 시도 기록이나 상시 규칙에는 적용하지 않습니다. (출처: [§3.4 삭제와 식 (5)](https://arxiv.org/html/2611.28244v1#S3.E5))

```math
\{k\in L_t : u_k(t)\lt\tau_d\},\qquad \tau_d=5
```

**병합**은 새 스킬 $`k'`$의 임베딩 $`e(k')`$을 기존 스킬의 임베딩과 비교합니다. 코사인 유사도가 가장 큰 이웃 $`k^*`$를 찾아 유사도가 0.8 이상이면 교훈을 하나로 합칩니다. 문턱을 넘지 못하면 새 항목으로 추가합니다. **승격**은 얼마나 자주 선택됐는지와 최고 기록을 갱신한 시도에서 함께 쓰였는지를 봅니다. 개선 시도에 한 번 이상 기여한 것으로 기록된 후보는 상시 규칙으로 옮길 수 있습니다. 옮긴 항목은 라이브러리에서 빠지고 이후 모든 코딩 프롬프트에 들어갑니다. (출처: [§3.4 병합과 식 (6)](https://arxiv.org/html/2611.28244v1#S3.E6) · [§3.4 승격](https://arxiv.org/html/2611.28244v1#S3.SS4.SSS0.Px3))

```math
k^*=\arg\max_{k\in L_t}\cos(e(k'),e(k))
```


### 📖 **Chapter 4: Experiments**

#### 4.1 Experimental Setup

gpt-oss-120b, gpt-6-luna, gpt-6-sol을 각 정책에 사용했습니다. MLE-Bench에서는 저난도 6개, 중간 난도 4개 대회에서 각각 100회 시도했습니다. 각 대회 지표의 방향과 척도가 다르므로, 실행에서 가장 좋은 제출 점수 $`s_i`$를 무정보 기준 $`s_i^0`$과 금메달 경계 $`s_i^{\mathrm{gold}}`$ 사이의 위치로 변환합니다. RMSE처럼 값이 낮을수록 좋은 지표에서도 분자와 분모의 부호가 함께 바뀌므로 두 기준점이 유지됩니다. 예컨대 무정보 RMSE가 10, 금메달 경계가 2, 현재 최저가 6이면 이 척도에서는 50입니다. 금메달 경계를 넘으면 100을 초과할 수 있습니다. (출처: [§4.1 식 (7)·(8)](https://arxiv.org/html/2611.28244v1#S4.E7) · [부록 B.3–4](https://arxiv.org/html/2611.28244v1#A2.SS3))

```math
\mathrm{GNS}_i
=100\frac{s_i-s_i^0}{s_i^{\mathrm{gold}}-s_i^0},
\qquad
\mathrm{GNS}
=\frac{\sum_{i=1}^{N}w_i\,\mathrm{GNS}_i}{\sum_{i=1}^{N}w_i}
```

두 번째 식에서 $`N`$은 대회 수, $`w_i`$는 난도별 가중치입니다. 이 실험에서는 저난도에 1, 중간 난도에 2를 부여합니다. KernelBench의 50문제는 개별 연산 20개, 합성 연산 20개, 전체 모델 10개이며 반복 한도는 문제당 50회입니다. 같은 입력으로 PyTorch Eager와 출력이 일치하는지 확인하고, 문제별 최선의 유효 커널을 기준으로 속도 배율의 기하평균을 집계합니다. 기하평균은 문제별 배율을 곱한 뒤 문제 수만큼의 제곱근을 취하는 평균이라 큰 배율 하나에 산술평균보다 덜 좌우됩니다. (출처: [§4.1 평가 설정](https://arxiv.org/html/2611.28244v1#S4.SS1) · [부록 A 평가 절차](https://arxiv.org/html/2611.28244v1#A1))

#### 4.2 Main Results

표의 왼쪽 세 수치는 GNS이고 오른쪽 세 수치는 PyTorch Eager 대비 기하평균 속도 배율입니다. 마지막 열은 각 열의 기준선 대비 상대 변화를 논문이 평균한 값입니다. (출처: [§4.2 표 1](https://arxiv.org/html/2611.28244v1#S4.T1))

| 정책 | GNS oss | GNS luna | GNS sol | 속도 oss | 속도 luna | 속도 sol | 평균 상대 변화 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 기준선 | 70.5 | 86.1 | 93.2 | 1.17× | 1.46× | 2.16× | — |
| 폴딩 | 76.1 | 89.7 | 94.7 | 1.29× | 1.74× | 2.34× | +8.6% |
| 컴팩션 | 71.6 | 86.4 | 91.6 | 1.16× | 1.47× | 2.20× | +0.3% |
| 삭제 | 73.8 | 87.6 | 94.1 | 1.25× | 1.54× | 2.26× | +4.1% |
| 병합 | 73.7 | 87.1 | 94.0 | 1.22× | 1.47× | 2.19× | +2.2% |
| 승격 | 73.6 | 87.0 | 94.3 | 1.24× | 1.48× | 2.24× | +3.0% |

폴딩은 여섯 열 모두에서 최고였고, 커널에서의 상대 향상 폭은 8.3~19.2%였습니다. 최대값인 19.2%는 gpt-6-luna의 1.46×에서 1.74×로 바뀐 경우입니다. 스킬 관리 세 방식은 모두 각 열의 기준선을 넘었고 삭제가 평균에서 앞섰습니다. 특정 열에서는 순위가 달라집니다. 예컨대 gpt-6-sol의 GNS에서는 승격 94.3이 삭제 94.1보다 높습니다. 컴팩션은 6개 열 중 2개에서 하락했고 전체 평균 변화는 +0.3%였습니다. (출처: [§4.2 표 1 및 결과 해설](https://arxiv.org/html/2611.28244v1#S4.SS2))

반복을 반으로 나눠 보면 여섯 정책과 세 모델의 평균에서 커널 속도 배율은 전반에 65.2%, 후반에 추가 7.4% 개선됐습니다. GNS는 전반 41.6점, 후반 2.9점 올랐습니다. 폴딩은 중간 시점에 여섯 조건 중 다섯 곳에서, 마지막에는 여섯 곳에서 앞섰습니다. 초반에 큰 폭으로 개선되지만 후반에도 수정할 여지가 남았다는 점을 다음 절에서 최고 기록 갱신률로 살핍니다. (출처: [§4.2 반복별 결과](https://arxiv.org/html/2611.28244v1#S4.SS2.SSS0.Px4) · [부록 C 그림 6](https://arxiv.org/html/2611.28244v1#A3.F6))

### 📖 **Chapter 5: Analysis**

#### 5.1 How Context Affects Agent Performance

최고 기록 갱신률은 같은 실행의 모든 이전 시도를 이긴 시도의 비율입니다. 첫 10% 구간에서 기준선 35.3%, 컴팩션 36.3%, 폴딩 35.4%로 비슷했습니다. 시도가 충분히 쌓인 뒤에는 각각 10.2%, 9.7%, 12.0%였습니다. 후기의 폴딩은 기준선보다 1.8%p 높았으며, 기준선을 분모로 삼으면 약 18%의 상대 차이입니다. (출처: [§5.1 그림 3](https://arxiv.org/html/2611.28244v1#S5.F3))

![세 문맥 정책의 이전 시도 노출량, 토큰 수, 첫 10%와 나머지 구간의 최고 기록 갱신률]({{ '/img/reviews/2026/autoresearch-harness-review/figure-3-context-and-progress.png' | relative_url }})

왼쪽은 프롬프트에 들어간 이전 시도와 문맥 크기입니다. 오른쪽은 반복 초반과 이후에 최고점을 새로 기록한 시도의 비율입니다. (출처: [Kelvin Kiu-Wai Tam 외, 그림 3, arXiv v1 PDF 9쪽, 그림 영역 재단](https://arxiv.org/html/2611.28244v1#S5.F3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

기준선은 평균 18.4k 토큰을 쓰며 6.2건의 시도 전체를 담았습니다. 폴딩은 평균 12.1k 토큰에 시도 42.0건을 노출했습니다. 요약으로 보이는 기록까지 합친 수치입니다. 컴팩션도 평균 12.1k 토큰을 사용했지만, 이전 시도를 하나의 요약에 모았고 후기 갱신률은 더 낮았습니다. 이 비교에서는 토큰 수가 같은 두 압축 정책 사이에서도 예전 실험을 골라 회수하는 구조에 따라 개선 경로가 달랐습니다. (출처: [§5.1 문맥 사용량과 갱신률](https://arxiv.org/html/2611.28244v1#S5.SS1))

#### 5.2 Separating Skill-Library and Management Gains

작성기와 검색기를 끈 No-Skill과 일반 기준선을 비교하면 라이브러리의 효과를 볼 수 있습니다. 관리 기능이 없는 라이브러리를 썼을 때 여섯 조건의 평균 성능이 2.1% 높았습니다. 그 기준선에 삭제를 적용했을 때 +4.1%, 승격은 +3.0%, 병합은 +2.2%였습니다. gpt-oss-120b의 MLE-Bench에서 실행 종료 시 삭제 정책은 31개를 남겼고, 일반 기준선은 312개, 승격은 상시 규칙까지 합쳐 330개였습니다. 검색 후보를 줄이면서 성능이 오른 사례를 같은 조건에서 확인할 수 있습니다. (출처: [§5.2 효과 분해](https://arxiv.org/html/2611.28244v1#S5.SS2) · [부록 E.2 그림 8](https://arxiv.org/html/2611.28244v1#A5.F8))

![스킬 저장 및 관리의 성능 변화, 모델별 프롬프트당 스킬 선택 수, 개선형과 보호형 스킬 비중]({{ '/img/reviews/2026/autoresearch-harness-review/figure-4-skill-retrieval.png' | relative_url }})

(a)는 라이브러리 사용과 관리로 얻은 성능 이득, (b)는 모델별 스킬 선택 수와 기준선 대비 개선 폭, (c)는 선택된 스킬의 목적별 비중입니다. (출처: [Kelvin Kiu-Wai Tam 외, 그림 4, arXiv v1 PDF 10쪽, 그림 영역 재단](https://arxiv.org/html/2611.28244v1#S5.F4) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

#### 5.3 Model Differences in Skill Retrieval and Orientation

프롬프트당 스킬 검색 수는 설정에 따라 gpt-oss-120b 6.4~7.1개, gpt-6-luna 1.2~1.9개, gpt-6-sol 0.5~0.6개였습니다. 논문은 점수 향상을 노리는 구현·최적화 지침을 개선형(offensive), 정확성·실패 방지를 위한 지침을 보호형(defensive)으로 분류합니다. 그림 4(c)에서 개선형은 각각 53.1%, 30.2%, 25.4%입니다. 저자들은 이 선택 행동의 차이가 백본에 따라 관리 이득이 달라진 이유 중 하나라고 해석합니다. (출처: [§5.3 모델별 검색](https://arxiv.org/html/2611.28244v1#S5.SS3) · [부록 E.1 분류 기준](https://arxiv.org/html/2611.28244v1#A5.SS1))

### 📖 **Chapter 6: MLEvolver: Combining the Best Choice in Each Dimension**

#### 6.1 Setup

이 절에서 폴딩과 삭제를 함께 넣은 **MLEvolver**를 비교합니다. AIDE는 후보 트리에서 초안 작성·개선·디버깅을 하고, OpenEvolve는 섬으로 나뉜 프로그램 집단에서 부모와 참고 프로그램을 골라 수정합니다. 세 하네스 모두 gpt-6-sol, 32K 문맥, 문제당 100회 한도를 사용했습니다. 대회는 MLE-Bench Lite의 22개, 커널은 KernelBench Level 3의 50개로, 4절의 단일 정책 실험과 표본이 다릅니다. (출처: [§6.1 비교 설정](https://arxiv.org/html/2611.28244v1#S6.SS1))

#### 6.2 Results

MLEvolver의 72.7%는 대회 22개 중 동메달 이상에 도달한 16개의 비율입니다. 금메달은 10개였습니다. KernelBench의 $`\mathrm{fast}_1`$ 94%는 정확성 검사를 통과하고 PyTorch Eager보다 빠른 커널을 찾은 문제가 50개 중 47개였다는 뜻입니다. 더 엄격한 $`\mathrm{fast}_2`$는 참조보다 2배를 초과하는 커널이 나온 문제 31개(62%)를 셌습니다. 속도 배율의 평균과 특정 속도 조건을 충족하는 문제의 비율은 별개의 지표입니다. (출처: [§6.1 지표](https://arxiv.org/html/2611.28244v1#S6.SS1.SSS0.Px3) · [§6.2 그림 5](https://arxiv.org/html/2611.28244v1#S6.F5))

![MLEvolver, AIDE, OpenEvolve의 메달률과 커널 속도 기준 통과율, 반복별 최고 GNS와 기하평균 속도 배율]({{ '/img/reviews/2026/autoresearch-harness-review/figure-5-mlevolver-comparison.png' | relative_url }})

위쪽은 대회의 메달률과 커널 문제의 속도 기준 통과율입니다. 아래쪽은 반복별 최고 GNS와 기하평균 속도 배율입니다. (출처: [Kelvin Kiu-Wai Tam 외, 그림 5, arXiv v1 PDF 11쪽, 그림 영역 재단](https://arxiv.org/html/2611.28244v1#S6.F5) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

GNS에서는 20회째의 97.4점, 커널에서는 10회째 2.08×가 이미 두 비교군의 최종값을 넘었습니다. 대회에서는 최종 98.1점이었고, 커널에서는 50회째 2.67×에서 100회째 2.99×로 올랐습니다. 저자들이 맞춘 예산은 반복 횟수와 문맥 상한입니다. 각 반복의 호출 구조까지 같았던 4절의 실험은 정책별 효과를, 6절의 실험은 탐색 방식도 다른 하네스 전체의 성과를 보여 줍니다. (출처: [§6.1 예산](https://arxiv.org/html/2611.28244v1#S6.SS1.SSS0.Px2) · [§6.2 반복별 결과](https://arxiv.org/html/2611.28244v1#S6.SS2.SSS0.Px2))

#### 6.3 Discussion

저자들은 시도 요약 목록이 이미 시도한 방향을 알려 주고, 성공과 실패를 만든 구체적인 코드·점수·실행 출력을 다시 펼쳐 볼 수 있게 한다고 설명합니다. 스킬 라이브러리는 이 기록에서 도출한 교훈을 따로 제공하고, 삭제 정책은 최근에 선택되지 않은 항목을 정리합니다. 예컨대 정확성 오류의 원인을 찾을 때에는 관련 실험을 펼치고, 같은 원인으로 실패했던 여러 실험을 비교해 얻은 교훈은 별도 스킬로 검색하는 식입니다. (출처: [§6.3 기록·스킬 해설](https://arxiv.org/html/2611.28244v1#S6.SS3))

저자의 해석에 따르면 대회에서는 모델 종류와 특성 표현을 바꾸는 일이 많아 서로 다른 후보를 시도하는 전략이 유리할 수 있습니다. 실제로 AIDE와 OpenEvolve의 GNS 격차는 실행이 진행되며 각각 3.5→1.4%, 15.4→2.6%로 줄었습니다. 커널에서는 이미 정확한 해법에 최적화를 하나씩 쌓는 편이 유효할 수 있습니다. 50회 이후 MLEvolver의 커널 속도 배율은 11.9% 올랐고, AIDE와 OpenEvolve는 각각 0.8%, 5.2% 올랐습니다. (출처: [§6.3 해법 공간과 개선 경로](https://arxiv.org/html/2611.28244v1#S6.SS3.SSS0.Px3))


### 📖 **Chapter 7: Conclusion**

저자는 폴딩이 여섯 조건에서 가장 높은 성능을 기록했고, 스킬은 저장과 관리가 각각 이득을 내며, 어떤 교훈을 가져오는지는 백본에 따라 달랐다고 정리합니다. 두 메모리 정책을 함께 사용한 MLEvolver는 같은 반복 한도의 시스템 비교에서도 가장 높은 메달률과 커널 속도 기준 통과율을 기록했습니다. (출처: [§7 결론](https://arxiv.org/html/2611.28244v1#S7))

#### Limitations

평가는 한 문제를 순차적으로 개선하는 루프를 중심으로 합니다. 저자들은 병렬 탐색에서는 여러 경로가 문맥과 스킬을 나누어 사용하므로 이번 결과의 적용 범위를 확인하지 못했다고 명시합니다. Claude Code와 Codex처럼 도구 호출과 내부 수정이 열린 형태로 이루어지는 에이전트도 비교 대상에 넣지 않았습니다. 라이브러리는 각 과제에서 초기화했으므로, 다른 분야로 스킬을 옮기거나 여러 과제에서 교훈을 추출하는 효과는 후속 연구 범위입니다. (출처: [원문 한계](https://arxiv.org/html/2611.28244v1#Sx1))

#### References

방법의 출발점은 에이전트 문맥 관리와 경험 재사용 연구이고, 정량 실험의 기반은 MLE-Bench·KernelBench입니다. 대회 GNS의 정규화 아이디어는 강화학습에서 쓰인 사람 기준 점수와 연결합니다. 시스템 비교에서는 후보 트리와 프로그램 집단에 근거한 기존 하네스를 기준으로 삼습니다. (출처: [원문 참고문헌](https://arxiv.org/html/2611.28244v1#bib) · [§4.1 평가 설정](https://arxiv.org/html/2611.28244v1#S4.SS1))

### Appendix A. KernelBench Protocol and Evaluation Details

**A.1 평가 환경과 시간 측정.** 전용 NVIDIA GH200에서 같은 입력을 기준 구현과 제출 커널에 넣어 수치가 일치하는지 점검합니다. 실행 시간은 여러 측정값의 중앙값을 사용합니다. 저자들은 반복 컴파일·실행에서 운영체제와 드라이버의 순간적인 지연이 나올 수 있다는 점을 이유로 들었습니다. (출처: [부록 A.1](https://arxiv.org/html/2611.28244v1#A1.SS1))

**A.2 층화 표본.** 유효한 속도 비교가 어려운 문제를 제외한 238개를 계산 구조별 28개 층으로 나눕니다. 식 (9)의 $`n=50`$은 전체 표본 수, $`N_h`$는 층 $`h`$에 속한 후보 수, $`\hat{\sigma}_h`$는 해당 층에서 로그 속도 배율의 보정된 산포 추정치입니다. 이 두 값을 곱해 층별 표본 수 $`n_h`$를 배분합니다. 층마다 적어도 한 과제를 뽑고, 레벨별 20·20·10개를 맞춥니다. 후보 부분집합 3,000개 중 기준 실행 시간의 분포와 레벨 구성이 원래 집합에 가까운 것을 택했습니다. (출처: [부록 A.2 표본 구성과 식 (9)](https://arxiv.org/html/2611.28244v1#A1.SS2))

```math
n_h=n\frac{N_h\,\hat{\sigma}_h}{\sum_{k=1}^{H}N_k\,\hat{\sigma}_k}
```

**A.3 평가 무결성.** 기준 출력과 제출 구현을 분리하고, 컴파일 전 정적 검사와 실행 중 수치 환경 검사를 병행합니다. 정확성·실행 조건이 유효한 코드만 최고 성능 후보가 됩니다. 프롬프트의 지침에 더해 평가기에서 직접 유효성을 확인합니다. (출처: [부록 A.3 평가 안전장치](https://arxiv.org/html/2611.28244v1#A1.SS3))

### Appendix B. MLE-Bench Protocol and Evaluation Details

**B.1 대회 구성.** 표 3의 열 개 대회는 표·텍스트·음성·이미지를 포함합니다. 공식 준비 스크립트와 분할을 유지했고, 정책별 성능 순위는 대회 선정에 쓰지 않았습니다. **B.2 기준점.** AUC의 무정보 기준이 0.5, Pearson 상관의 기준이 0처럼 지표별 출발점이 다릅니다. 금메달 기준은 MLE-Bench가 제공하는 최종 비공개 리더보드의 등수 기준값입니다. (출처: [부록 B.1 대회 목록](https://arxiv.org/html/2611.28244v1#A2.SS1) · [부록 B.2 표 4](https://arxiv.org/html/2611.28244v1#A2.T4))

**B.3–5 정규화·금메달 기준·가중치.** 식 (10)과 (11)은 앞서 설명한 GNS를 적용합니다. 무효 제출은 반복 한도를 소모하지만 최선 점수에는 반영되지 않습니다. 최고 성적이 금메달 경계를 넘으면 100을 초과하는 GNS를 그대로 유지하고, 중간 난도 대회에는 저난도의 두 배 가중치를 줍니다. **B.6 실행.** 매 반복에서 코딩 모델의 해법을 한 번 실행한 뒤 제출 파일의 열과 행 수를 검사하고 채점기에 전달합니다. (출처: [부록 B.3–5](https://arxiv.org/html/2611.28244v1#A2.SS3) · [부록 B.6 실행 절차](https://arxiv.org/html/2611.28244v1#A2.SS6))

### Appendix C. Evolution Dynamics on Each Design

그림 6의 각 곡선은 해당 반복 시점까지의 최고값을 기록합니다. 커널은 50개 문제의 최선 속도 배율을 기하평균하고, 대회에서는 열 개 대회에서 그때까지 얻은 GNS를 집계합니다. 다음 시도가 나빴더라도 종전 최고점이 유지되는 형태이므로, 5절의 시도별 갱신률과 함께 보면 개선이 일어난 빈도와 최종 성능을 구분할 수 있습니다. (출처: [부록 C 그림 6](https://arxiv.org/html/2611.28244v1#A3.F6))

### Appendix D. Effect of Context Window Size

gpt-6-luna 및 100회 반복으로 MLEvolver의 문맥 한도를 32K에서 128K로 바꿨습니다. 메달률은 59.1→63.6%, 금메달률은 27.3→31.8%였고, 커널 $`\mathrm{fast}_1`$은 72→78%, $`\mathrm{fast}_2`$는 10→20%였습니다. 이 결과는 같은 폴딩·삭제 정책에서 문맥 크기를 바꾼 경우이며, 본문 6절의 gpt-6-sol 94%와는 모델이 다릅니다. (출처: [부록 D 그림 7](https://arxiv.org/html/2611.28244v1#A4.F7))

### Appendix E. Behavior Data on Each Design

**E.1 개선형과 보호형 스킬.** 중요 목적을 기준으로 점수를 올리기 위한 모델링·커널 최적화 교훈과 오류·시간 초과·잘못된 수치 결과를 예방하기 위한 교훈을 구분합니다. 표 5를 보면 gpt-oss-120b의 개선형 선택 비율도 MLE-Bench의 34.8%와 KernelBench의 71.6%로 달라, 그림 4(c)의 종합값과 함께 과제별 차이를 읽을 수 있습니다. (출처: [부록 E.1 표 5](https://arxiv.org/html/2611.28244v1#A5.T5))

**E.2 라이브러리 성장.** 그림 8은 작성한 교훈에서 삭제하거나 병합에 흡수된 항목을 제외한 수를 추적합니다. 승격 정책에서는 상시 규칙도 포함하고, 삭제 정책의 목록이 비교적 작게 유지됩니다. **E.3 병합과 승격 사례.** 한 병합 사례에서는 여러 교훈을 합치는 과정에서 구체적인 구문을 잃어 이후 같은 오류를 고치지 못했습니다. 한 승격 사례에서는 LightGBM에 유용했던 규칙이 신경망이 최선이 된 뒤에도 계속 들어갔습니다. 저자들이 짚은 점은 교훈 내용뿐 아니라 적용 조건도 보존해야 한다는 것입니다. (출처: [부록 E.2 그림 8](https://arxiv.org/html/2611.28244v1#A5.F8) · [부록 E.3 사례](https://arxiv.org/html/2611.28244v1#A5.SS3))

### Appendix F. Prompt Templates

그림 9~12는 공통 단계의 프롬프트입니다. 행동 선택은 이전 시도와 평가에 근거해 한 행동을 정하고, 스킬 선택은 그 행동에 적용할 교훈을 고릅니다. 코딩은 선택된 행동과 자료로 해법을 작성하며, 스킬 작성은 여러 시도의 차이를 통해 재사용 가능한 내용을 추출합니다. 그림 13~17은 정책별로 추가되는 시도 펼치기, 시도 요약, 압축 요약, 의미 병합, 상시 규칙 승격을 보여 줍니다. (출처: [부록 F 그림 9~17](https://arxiv.org/html/2611.28244v1#A6))

## 실험 결과 심층 분석

대회에서 동메달 이상을 받은 비율은 MLEvolver가 AIDE보다 13.6%p 높지만, GNS 차이는 1.4점입니다. 메달률은 일정한 문턱을 넘은 대회 수를 세고, GNS는 무정보에서 금메달까지의 간격을 연속 점수로 나타냅니다. 커널에서도 94%는 조건을 만족한 **문제의 비율**, 2.99×는 문제별 성능 배율의 **기하평균**입니다. (출처: [§6.2 그림 5](https://arxiv.org/html/2611.28244v1#S6.F5))

| 최종 지표 | MLEvolver | AIDE | OpenEvolve |
| --- | ---: | ---: | ---: |
| Lite 대회 동메달 이상 | 72.7% | 59.1% | 63.6% |
| Lite 대회 금메달 | 45.5% | 31.8% | 31.8% |
| Lite 최종 GNS | 98.1 | 96.7 | 95.6 |
| Level 3 정확하고 1× 초과 | 94% | 78% | 70% |
| Level 3 정확하고 2× 초과 | 62% | 26% | 14% |
| Level 3 최종 기하평균 속도 배율 | 2.99× | 1.85× | 1.41× |

4절은 공통 루프에서 다른 부품을 고정하므로 폴딩과 삭제 각각의 기여를 살펴보기 좋습니다. 6절은 시스템 선택에 가까운 비교로, 서로 다른 탐색 전략의 결과까지 포함합니다. 표 1과 그림 5의 차이에 대한 신뢰구간이나 유의성 검정은 해당 결과에 보고되지 않았습니다. 표본 목록, 평가 방식, 프롬프트가 부록에 나와 있어 실험을 구성하는 절차는 추적할 수 있습니다. (출처: [§4 표 1](https://arxiv.org/html/2611.28244v1#S4.T1) · [§6 그림 5](https://arxiv.org/html/2611.28244v1#S6.F5) · [부록 A·B·F](https://arxiv.org/html/2611.28244v1#A1))

## 기술적 함의와 응용

반복 연구 시스템에서 한 번의 실험을 재검토하려면 검색할 수 있는 짧은 기록과 당시 근거를 담은 전체 기록이 각각 필요합니다. 폴딩은 그 두 수준을 연결합니다. 스킬 삭제는 특정 유형의 오류나 개선 방향에서 재사용할 교훈을 남기되, 최근 검색에서 쓰이지 않는 항목이 후보 목록을 계속 점유하지 않도록 합니다. 어떤 실험을 다시 열었고 그 실험의 어느 교훈을 실제로 가져왔는지 따로 관찰하면 두 정책이 작동하는 지점을 찾기 쉽습니다. (출처: [§3 메모리 메커니즘](https://arxiv.org/html/2611.28244v1#S3) · [§5 행동 분석](https://arxiv.org/html/2611.28244v1#S5))

같은 과제에 구현과 평가를 여러 차례 반복한 이 연구에서는, 폴딩으로 오래된 실험을 다시 회수할 수 있게 되면서 후반부 최고 기록 갱신률이 높아졌습니다. 스킬 관리의 효과는 백본이 어떤 교훈을 얼마나 검색하는지와 함께 달라졌습니다. 하네스와 모델을 함께 평가할 때, 기존 해법을 얼마나 쉽게 재검토하고 교훈을 실제로 가져오는지까지 보면 최종 점수 뒤의 차이를 이해할 수 있습니다. (출처: [§5 문맥과 검색 행동](https://arxiv.org/html/2611.28244v1#S5) · [원문 한계](https://arxiv.org/html/2611.28244v1#Sx1))
