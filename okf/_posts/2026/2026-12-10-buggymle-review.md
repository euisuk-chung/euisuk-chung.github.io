---
type: "Paper Review"
title: "[Paper Review] BuggyMLE — 점수가 돌아온 코드에서 버그가 정말 고쳐졌는지 보는 법"
description: "BuggyMLE가 코드 복잡도로 머신러닝 수리 과제의 난이도를 조정하고, 점수 회복과 결함 제거를 나누어 9B 에이전트의 수리 능력을 평가하는 방법을 살펴봅니다."
date: "2026-12-10"
tags:
  - "Paper Review"
  - "AI Agent"
  - "머신러닝"
  - "강화학습"
  - "Qwen"
resource: "https://arxiv.org/abs/2611.25088v1"
generated:
  by: "process:blog-review"
  at: "2026-12-10T06:07:42+09:00"
sources:
  - id: "arxiv:2611.25088v1"
    resource: "https://arxiv.org/abs/2611.25088v1"
    title: "BuggyMLE: Scaling Machine Learning Engineering Difficulty with Bug Injection"
    author: "John Wu, Rushi Qiang, Yuchen Zhuang, Guowang Li, Girish Narayanswamy, Max Xu, Sam Schmidgall, Mark Malhotra, Shwetak Patel, Jimeng Sun, Daniel McDuff, Bo Dai, Xin Liu"
status: "stable"
year: "2026"
analyzed_at: "2026-12-10T06:02:00+09:00"
source_authors:
  - "John Wu"
  - "Rushi Qiang"
  - "Yuchen Zhuang"
  - "Guowang Li"
  - "Girish Narayanswamy"
  - "Max Xu"
  - "Sam Schmidgall"
  - "Mark Malhotra"
  - "Shwetak Patel"
  - "Jimeng Sun"
  - "Daniel McDuff"
  - "Bo Dai"
  - "Xin Liu"
source_id: "2611.25088"
source_revision: "2611.25088v1"
source_title: "BuggyMLE: Scaling Machine Learning Engineering Difficulty with Bug Injection"
source_type: "paper"
source_url: "https://arxiv.org/abs/2611.25088v1"
visual_sources:
  - path: "/img/reviews/2026/buggymle-review/figure-2-cci-calibration.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25088v1#S3.F2"
    caption: "CCI와 8개 벤치마크의 평균 해결률 및 LOBO 예측을 비교합니다. John Wu 외, 그림 2, PDF 6쪽, 여백 재단, CC BY 4.0."
    page: 6
    figure: 2
  - path: "/img/reviews/2026/buggymle-review/figure-3-benchmark-pipeline.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25088v1#S3.F3"
    caption: "정상 저장소 선별부터 패치 검증까지 이어지는 네 단계입니다. John Wu 외, 그림 3, PDF 8쪽, 여백 재단, CC BY 4.0."
    page: 8
    figure: 3
  - path: "/img/reviews/2026/buggymle-review/figure-7-curriculum-training.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/html/2611.25088v1#S5.F7"
    caption: "세 난이도 단계에서의 보상과 에피소드당 평균 턴입니다. John Wu 외, 그림 7, PDF 14쪽, 여백 재단, CC BY 4.0."
    page: 14
    figure: 7
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/99x1HGxP3ew"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=99x1HGxP3ew">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

이미지 분류 모델로 Kaggle 제출 파일을 만든다고 생각해 보겠습니다. 검증 점수는 좋은데 제출 결과가 바닥이라면, 모델을 새로 학습해야 할까요? 논문에는 라벨 인덱스가 어긋나 검증 점수는 그대로인데 테스트 점수만 떨어진 사례가 나옵니다. 이 경우에는 제출 파일을 만드는 경로까지 확인해야 원인을 찾을 수 있습니다. BuggyMLE는 이런 기능 오류를 통제된 환경에서 만들고, 코드 에이전트의 수정이 점수를 얼마나 회복했는지와 결함을 실제로 고쳤는지를 함께 평가합니다. (출처: [§5 RQ7 관찰 가능성](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px7) · [부록 C.5 오류 사례](https://arxiv.org/html/2611.25088v1#A3.SS5))

John Wu 외의 §1은 기존 코딩 과제와 ML 저장소 수리 사이의 간극을 짚습니다. §2는 선행 벤치마크와 도구 환경을 비교하고, §3은 코드 복잡도 지수와 오류 생성·수리 절차를 정의합니다. §4에서 비교 모형과 지표를 고정한 뒤 §5에서 난이도별 훈련, 실제 수리, 다른 코딩 과제로의 전이를 분석합니다. §6과 부록 A–F는 결과의 적용 범위, 분할, 채점과 상세 결과를 보완합니다. 이 글은 2026년 11월 18일 제출본 arXiv v1을 읽었습니다. (출처: [arXiv 제출 이력](https://arxiv.org/abs/2611.25088v1) · [원문 목차](https://arxiv.org/html/2611.25088v1))

## 핵심 기여와 혁신성

- **난이도를 세 축으로 기술합니다.** 저장소 규모, 의존 관계, 패치 범위에서 얻은 수치를 CCI(Code Complexity Index)로 묶어 공개 코딩 벤치마크 8개의 평균 해결률과 대조합니다. 이때 패치 복잡도가 가장 큰 가중치를 얻습니다. (출처: [§3.1 CCI](https://arxiv.org/html/2611.25088v1#S3.SS1))
- **점수 회복과 결함 제거를 함께 확인합니다.** 정상 저장소를 기준으로 오류를 주입한 뒤, 원상복구와 오류 단독 재현으로 채점에 사용할 결함 기록을 만듭니다. 이 기록과 다시 실행한 점수로 패치를 평가합니다. (출처: [§3.2 BuggyMLE](https://arxiv.org/html/2611.25088v1#S3.SS2))
- **난이도를 섞는 순서의 효과를 비교합니다.** Qwen3.5-9B를 쉬운 패치에서 어려운 패치로 훈련해 난이도별 단일 훈련 및 강화학습 전 체크포인트와 비교합니다. 같은 22개 과제에서 중간 난이도까지의 성과와 가장 어려운 티어의 실패를 함께 보고합니다. (출처: [§4 실험](https://arxiv.org/html/2611.25088v1#S4) · [표 2](https://arxiv.org/html/2611.25088v1#S5.T2))

## 기술적 세부사항

코드 패치의 **hunk**는 diff에서 가까운 수정 행을 묶어 보여 주는 변경 블록입니다. 기능 오류 하나가 여러 블록에 걸칠 수 있고, 블록 하나에 여러 변경이 담길 수도 있습니다. CCI에서는 이 블록 수를 보지만, BuggyMLEBench-Lite는 오라클 기록을 토대로 검증된 결함을 세어 티어를 구성합니다. (출처: [§3.1 피처 정의](https://arxiv.org/html/2611.25088v1#S3.SS1) · [§3.4 평가 티어](https://arxiv.org/html/2611.25088v1#S3.SS4))

지표는 같은 수정 결과에도 서로 다른 질문을 던집니다. 교육용 예로 높을수록 좋은 점수가 정상 0.90, 오류 상태 0.50, 수리 후 0.70이라고 해 보겠습니다. 정상 대비 비율인 Recovery는 약 78%입니다. 반면 오류가 떨어뜨린 0.40 중 0.20을 되찾았으니 progress는 50%입니다. Kaggle percentile은 수리 후 점수 0.70을 대회의 리더보드 순위 분포에 놓아야 알 수 있습니다. (출처: [§3.2 수리 채점](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px3) · [§4 보고 지표](https://arxiv.org/html/2611.25088v1#S4))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

코딩 에이전트가 파일에서 정답 한 줄을 찾는 상황과 ML 저장소의 동작이 어긋난 이유를 찾는 상황에는 차이가 있습니다. 후자에서는 데이터 전처리, 학습 모드, 평가지표, 예측 제출 형식이 이어지고, 코드는 끝까지 실행되면서 점수만 낮을 수도 있습니다. 연구진은 난이도가 왜 달라지는지 설명할 수 있는 축과, 원하는 난이도에서 실험을 반복할 수 있는 과제 생성법을 함께 제안합니다. (출처: [§1 Introduction](https://arxiv.org/html/2611.25088v1#S1))

8개 공개 벤치마크에서 얻은 CCI는 과제 생성의 기준선으로 쓰입니다. BuggyMLE는 정상 동작하는 ML 저장소를 출발점으로 삼아 패치의 규모를 조정하고, 원래 코드와 비교할 수 있는 이점을 채점에 활용합니다. 이 과정에서 합성 과제의 규모와 별도로 검사할 수 있는 결함 근거를 확보합니다. (출처: [§1 Introduction](https://arxiv.org/html/2611.25088v1#S1) · [§3 Methodology](https://arxiv.org/html/2611.25088v1#S3))

### 📖 **Chapter 2: Related Work**

#### 2.1 Coding and ML Benchmarks

코딩 평가에서는 짧은 함수 구현과 실제 저장소 이슈 해결이 서로 다른 능력을 봅니다. ML 평가에서도 최종 제출 점수를 높이는 과제와 이미 작동하던 저장소에서 오류를 찾아 수리하는 과제의 출발점이 다릅니다. BuggyMLE는 후자의 수리 과정에서 저장소, 수정 범위, 실행 결과를 함께 다룹니다. (출처: [§2.1 Coding and ML Benchmarks](https://arxiv.org/html/2611.25088v1#S2.SS1))

#### 2.2 Environment Scope and Tooling

도구를 쓰는 에이전트에서는 모델의 텍스트 응답뿐 아니라 파일을 읽고 고치고 실행하는 과정이 결과에 들어갑니다. 동일한 모델이라도 실행 환경과 문맥·턴 예산이 바뀌면 탐색할 수 있는 범위가 달라집니다. 이 논문은 ML 작업의 실행 환경을 제공하고 비교 모델에 같은 평가 과제와 프롬프트를 사용합니다. (출처: [§2.2 Environment Scope and Tooling](https://arxiv.org/html/2611.25088v1#S2.SS2) · [§4 비교 설정](https://arxiv.org/html/2611.25088v1#S4))

#### 2.3 Synthetic Task and Data Generation

기존 저장소의 실제 이슈를 수집하면 현실의 복잡성을 유지할 수 있지만, 특정 규모의 결함을 균일하게 확보하기는 어렵습니다. 연구진은 데이터와 실행 환경이 준비된 저장소 안에서 오류를 만들고, 변경 위치를 기록하는 방식을 택합니다. 이렇게 만든 문제의 현실성과 평가 기준은 부록 C의 오류 사례, 독립 판단, 실무 원칙 분류에서 다시 검토합니다. (출처: [§2.3 Synthetic Task and Data Generation](https://arxiv.org/html/2611.25088v1#S2.SS3) · [부록 C](https://arxiv.org/html/2611.25088v1#A3))

### 📖 **Chapter 3: Methodology**

#### 3.1 Code Complexity Index

CCI를 산출하는 첫 단계는 벤치마크마다 과제 수준의 10개 피처에서 중앙값을 얻는 것입니다. 저장소 그룹은 코드 행 수·파일 수·최대 디렉터리 깊이, 의존성 그룹은 의존 관계 수·최대 의존 사슬, 패치 그룹은 변경 파일·hunk·추가 행·삭제 행·전체 변경량을 사용합니다. 과제 하나의 패치 크기는 이 계산의 입력 중 하나이며, 여기서 산출하는 대표 CCI의 단위는 벤치마크입니다. (출처: [§3.1 식 1](https://arxiv.org/html/2611.25088v1#S3.SS1) · [부록 A.1 피처 통계](https://arxiv.org/html/2611.25088v1#A1.SS1))

피처의 원자료는 일부 큰 값에 치우칠 수 있어 로그를 취한 뒤, 벤치마크 사이에서 평균 0과 표준편차 1이 되도록 바꿉니다. 식 (2)의 $`f_i`$는 벤치마크의 피처 중앙값, $`\mu_i`$와 $`\sigma_i`$는 8개 벤치마크에서 로그 변환 값의 평균과 표준편차입니다. 그룹 평균을 구한 뒤 그룹별 분산도 1로 맞춥니다. (출처: [§3.1 식 2](https://arxiv.org/html/2611.25088v1#S3.SS1))

```math
z_i = \frac{\log(1+f_i)-\mu_i}{\sigma_i},
\qquad
\bar z_{\mathcal G} = \frac{1}{|\mathcal G|}\sum_{i\in\mathcal G} z_i
```

다음으로 벤치마크 $`b`$에서 모델 $`m`$의 해결률 $`\pi_{m,b}`$를 세 그룹 점수에 연결합니다. 식 (3)의 로짓은 확률 수준의 해결률을 로그 오즈로 옮깁니다. 과제가 많은 벤치마크에 더 큰 가중치를 주고, 같은 벤치마크에 속한 모델들의 결과가 서로 관련될 수 있어 표준오차는 벤치마크 단위로 묶습니다. (출처: [§3.1 식 3](https://arxiv.org/html/2611.25088v1#S3.SS1))

```math
\log\frac{\pi_{m,b}}{1-\pi_{m,b}}
= \beta_0 + \beta_{\mathrm{repo}}\bar z_{\mathrm{repo},b}
+ \beta_{\mathrm{dep}}\bar z_{\mathrm{dep},b}
+ \beta_{\mathrm{patch}}\bar z_{\mathrm{patch},b}
```

해결률이 낮아질수록 복잡도가 커지도록 절편을 제외한 가중합에 음수를 붙입니다. 원점수 $`\mathrm{CCI}_b`$를 기준 8개 벤치마크의 최솟값과 최댓값으로 정규화한 것이 최종 척도 $`\mathrm{CCI}^{\mathrm{scaled}}_b`$입니다. 새 과제 묶음이나 티어는 이 평균, 분산, 가중치와 범위를 고정한 상태로 같은 척도에 투영합니다. 패치 그룹의 계수 크기는 의존성 그룹의 약 세 배였으며, 이는 해당 설계와 표본에서 얻은 연관성입니다. (출처: [§3.1 식 4–5](https://arxiv.org/html/2611.25088v1#S3.SS1) · [부록 A.3 그룹 기여](https://arxiv.org/html/2611.25088v1#A1.SS3))

```math
\mathrm{CCI}_b=-\left(
\beta_{\mathrm{repo}}\bar z_{\mathrm{repo},b}
+\beta_{\mathrm{dep}}\bar z_{\mathrm{dep},b}
+\beta_{\mathrm{patch}}\bar z_{\mathrm{patch},b}\right),
\qquad
\mathrm{CCI}^{\mathrm{scaled}}_b=\frac{\mathrm{CCI}_b-\min_{b'}\mathrm{CCI}_{b'}}
{\max_{b'}\mathrm{CCI}_{b'}-\min_{b'}\mathrm{CCI}_{b'}}
```

그림 2(a)에서 0.951은 8개 기준 벤치마크를 전부 사용해 CCI와 **평균 해결률**에 맞춘 선형 회귀의 설명력입니다. 그림 2(b)의 0.048은 벤치마크를 하나씩 제외하고 남은 7개로 다시 적합했을 때의 평균 절대 오차로, 해결률 약 4.8%p에 해당합니다. 그래프의 점 하나는 벤치마크 하나이므로, 이 결과만으로 개별 결함 하나의 해결 확률을 읽을 수는 없습니다. (출처: [그림 2 CCI 적합과 교차 검증](https://arxiv.org/html/2611.25088v1#S3.F2) · [부록 A.2 LOBO 절차](https://arxiv.org/html/2611.25088v1#A1.SS2))

![왼쪽은 8개 벤치마크의 CCI와 평균 해결률을, 오른쪽은 벤치마크를 하나씩 제외해 예측한 해결률과 실제 해결률을 비교합니다.]({{ '/img/reviews/2026/buggymle-review/figure-2-cci-calibration.png' | relative_url }})

(a) 8개 벤치마크에서 CCI와 평균 해결률의 관계. (b) 한 벤치마크씩 제외해 적합한 뒤 나온 예측과 실제 평균 해결률. (출처: [John Wu 외, BuggyMLE 그림 2, PDF 6쪽, 여백 재단](https://arxiv.org/html/2611.25088v1#S3.F2) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

#### 3.2 BuggyMLE Framework

**정상 저장소 선별.** 짧은 시간 안에 실행할 수 있고, 반복했을 때 지표가 안정적이며, 코드 변경이 성능에 반영되는 저장소를 고릅니다. 안정적인 기준 실행이 있어야 수정 후의 지표를 비교하고, 원래부터 흔들리던 점수를 새 오류의 효과로 오해할 가능성을 낮출 수 있습니다. (출처: [§3.2 저장소 선별](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px1))

**오류 주입.** 목표 파일 수, hunk 수, 변경 행 수를 정해 변형을 만들고, 실제 실행 결과로 오류의 효과를 확인합니다. 기준점의 분산을 측정한 경우 표준편차 세 배보다 큰 성능 저하를 사용하고, 분산을 측정하지 않은 경우에는 10% 이상 저하를 기준으로 삼습니다. 실행 중단도 오류 효과로 취급합니다. 실행을 마친 변형에서는 채점 가능한 지표가 있어야 하고, 주입 단계에는 최대 다섯 차례의 피드백을 줍니다. (출처: [§3.2 오류 주입](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px1))

**결함 귀속.** 원래 저장소와 변형 저장소를 모두 보는 오라클은 변경을 탐욕적으로 되돌려 정상 점수를 회복하는 집합을 찾습니다. 후보 변경을 정상 저장소에 따로 적용한 실행을 통해 단독 영향도 확인합니다. 따라서 점수에 영향을 준 결함과 영향이 없는 교란 변경을 구분해 기록할 수 있습니다. 이 탐욕적 탐색에서 얻은 집합은 기준 점수를 회복시킨 되돌리기 조합입니다. (출처: [§3.2 결함 귀속](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px2) · [부록 B.6 오라클 감사](https://arxiv.org/html/2611.25088v1#A2.SS6))

**수리 평가.** 에이전트는 오류가 있는 저장소를 받고 패치를 제출합니다. 평가자가 새로 실행해 지표를 채점한 뒤, 실행 경로가 유지됐는지와 검증된 결함마다 원인이 고쳐졌는지를 확인합니다. 정답 diff와 똑같이 수정할 필요는 없어서, 오류의 기제를 해결하는 리팩터링도 인정합니다. (출처: [§3.2 수리 평가](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px3) · [부록 E.3 채점자](https://arxiv.org/html/2611.25088v1#A5.SS3))

![정상 ML 저장소 선별, 오류 주입, 오라클의 결함 귀속, 수리 평가를 왼쪽에서 오른쪽으로 보여 줍니다.]({{ '/img/reviews/2026/buggymle-review/figure-3-benchmark-pipeline.png' | relative_url }})

(a) 정상 저장소 선별. (b) 오류 주입. (c) 거꾸로 되돌리기와 오류별 단독 적용. (d) 지표와 결함 수정 확인. (출처: [John Wu 외, BuggyMLE 그림 3, PDF 8쪽, 여백 재단](https://arxiv.org/html/2611.25088v1#S3.F3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

식 (6)에서 $`m_{\mathrm{baseline}}`$은 정상 코드로 실행한 점수이고 $`m_{\mathrm{fixed}}`$는 수리한 코드의 점수입니다. 낮을수록 좋은 지표에서는 비율 방향을 바꿉니다. 완전 수리에는 Recovery 0.99 이상, 정상적인 실행 경로 유지, 확인된 결함 전부의 수정이 필요합니다. 표 2에 보고하는 평균 Recovery는 비율을 0과 1 사이로 제한한 뒤의 평균입니다. (출처: [§3.2 식 6 및 완전 수리 조건](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px3) · [§4 보고 지표](https://arxiv.org/html/2611.25088v1#S4))

```math
\mathrm{recovery}
= \frac{m_{\mathrm{fixed}}}{m_{\mathrm{baseline}}}
\quad\text{(higher is better)};
\qquad
\mathrm{recovery}
= \frac{m_{\mathrm{baseline}}}{m_{\mathrm{fixed}}}
\quad\text{(lower is better)}
```

$`m_{\mathrm{buggy}}`$는 오류를 넣은 코드의 점수입니다. progress의 분모는 정상 점수와 오류 점수의 차이, 분자는 수리로 되찾은 차이입니다. Kaggle percentile은 수리 후 지표를 실제 대회 리더보드의 점수 분포에 대입해 얻습니다. 결과 파일이 유효하지 않으면 percentile은 0으로 처리합니다. (출처: [§3.2 progress 정의](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px3) · [§4 보고 지표](https://arxiv.org/html/2611.25088v1#S4))

```math
p=\mathrm{clip}\left(
\frac{m_{\mathrm{fixed}}-m_{\mathrm{buggy}}}
{m_{\mathrm{baseline}}-m_{\mathrm{buggy}}},\,0,\,1\right)
```

#### 3.3 Training with a Difficulty Curriculum

연구진은 먼저 다섯 교사 모델의 검증된 풀이 기록 2,724개로 지도 미세조정(SFT)을 진행했습니다. 이어 교사 기록으로 조정한 Qwen3.8-27B가 생성해 검증을 통과한 풀이 기록 411개로 한 차례 더 SFT를 진행합니다. 논문이 여기서 RFT라 부르는 단계는 생성 결과 중 기준을 통과한 기록을 골라 학습시키는 단계입니다. 표 2의 **SFT Only**에는 이 단계까지 들어 있습니다. (출처: [§3.3 훈련 절차](https://arxiv.org/html/2611.25088v1#S3.SS3) · [부록 B.2 SFT 데이터](https://arxiv.org/html/2611.25088v1#A2.SS2))

그다음 GRPO 강화학습은 동일한 훈련용 저장소 40개의 부분집합에서 1–5, 10–12, 30–34 hunk 세 구간을 차례로 거칩니다. 같은 오류 저장소에서 얻은 풀이들 사이에 상대적인 보상을 매기는 방식입니다. 중간·어려운 구간에서는 열화 중 회복한 비율과 오라클이 확인한 오류 수정 비율을 함께 보상하므로, 일부 오류만 고쳐 높은 점수를 얻은 풀이에서도 추가 개선 신호가 남습니다. (출처: [§3.3 난이도 커리큘럼](https://arxiv.org/html/2611.25088v1#S3.SS3) · [부록 B.3 RL 데이터](https://arxiv.org/html/2611.25088v1#A2.SS3) · [부록 D.1 보상](https://arxiv.org/html/2611.25088v1#A4.SS1))

#### 3.4 BuggyMLEBench-Lite

전체 오류 생성 자료는 저장소 222개에서 실행 검증한 변형 6,674개를 포함합니다. 핵심 수리 평가는 별도의 Kaggle 대회 22개를 사용하며, 대회마다 1·5·10·50 Bugs 티어를 평가합니다. 낮은 세 티어는 알려진 결함을 남기면서 불필요한 변경을 되돌린 버전입니다. 가장 어려운 티어는 확장된 저장소의 23–60개 결함을 포함하며, 이름의 50은 모든 과제에 같은 결함 수가 들어 있다는 뜻으로 쓰이지 않습니다. (출처: [§3.4 BuggyMLEBench-Lite](https://arxiv.org/html/2611.25088v1#S3.SS4) · [부록 B.4 티어 생성](https://arxiv.org/html/2611.25088v1#A2.SS4))

정상 코드가 올리는 Kaggle 순위의 평균은 낮은 세 티어에서 49.1퍼센타일, 확장 티어에서 52.0퍼센타일입니다. 따라서 문제는 상위권 솔루션을 새로 발명하는 것보다, 이미 존재하는 기준 코드가 내던 성능을 회복하는 데 초점을 둡니다. 동일 대회를 난이도별로 다시 쓰는 구성은 대회의 데이터와 목적을 비교적 고정한 채 결함의 부담을 바꿉니다. (출처: [§3.4 평가 티어의 기준 점수](https://arxiv.org/html/2611.25088v1#S3.SS4))

### 📖 **Chapter 4: Experiments**

연구진은 동일한 LoRA 기반 Qwen3.5-9B로 세 훈련 조건을 더 비교했습니다. **SFT Only**는 All Difficulties에서 GRPO 직전의 체크포인트입니다. **Easy Only**는 1–5 hunk의 교사 기록 936개와 쉬운 구간 GRPO를 사용합니다. **Hard Only**는 30 hunk 이상의 교사 기록 628개와 30–34 hunk GRPO를 사용합니다. 세 강화학습 실험 모두 해당 난이도의 검증 점수로 평가 체크포인트를 선택했습니다. 이 설정에서는 서로 다른 SFT 구성과 RL 난이도를 묶어 비교하므로, 표 2의 차이를 어려운 RL 과제를 추가한 효과 하나로만 읽으면 범위가 넓어집니다. (출처: [§4 실험 설계](https://arxiv.org/html/2611.25088v1#S4) · [부록 D.1 훈련 설정](https://arxiv.org/html/2611.25088v1#A4.SS1) · [부록 D.2 선택 기준](https://arxiv.org/html/2611.25088v1#A4.SS2))

외부 비교군은 비용을 낮춘 모델 5종과 프런티어 모델 5종으로 나뉩니다. 기본 Qwen3.5-9B는 비용 비교군에 포함됩니다. 각 모델은 같은 샌드박스와 프롬프트로 티어별 과제 22개를 한 번씩 풉니다. 기본 설정은 문맥 98,304 토큰과 40·60·80·80턴입니다. Claude Opus 5.5 등 일부 모델은 낮은 두 티어에도 80턴을 썼고, 10·50 Bugs의 80턴 한도는 모든 모델에 공통입니다. 완전 수리, 평균 Recovery, 대회 percentile을 따로 보고합니다. (출처: [§4 비교 모델·평가 지표](https://arxiv.org/html/2611.25088v1#S4) · [부록 E.2 모델 설정](https://arxiv.org/html/2611.25088v1#A5.SS2))

전이 실험의 과제는 ML 수리 훈련 자료 밖에서 가져옵니다. SWE-bench Lite에서는 일반 저장소의 이슈 300개를 풀고, LiveCodeBench v6의 경진대회형 문제 1,055개에는 도구 없이 한 턴으로 답합니다. LiveCodeBench는 문제당 두 응답을 뽑아 pass@1을 추정합니다. 샌드박스에서 기존 코드를 고치는 능력과, 독립된 문제에서 알고리즘 코드를 쓰는 능력을 별도로 관찰하는 구성입니다. (출처: [§4 전이 실험](https://arxiv.org/html/2611.25088v1#S4))

### 📖 **Chapter 5: Results**

#### RQ1. 난이도를 올리면 해결률은 어떻게 바뀌나요?

14개 모델 중 13개에서 난이도가 올라갈 때 완전 수리율이 증가하지 않았습니다. 티어별 최고 완전 수리율도 1 Bug의 95.5%에서 50 Bugs의 9.1%로 낮아졌습니다. 10 Bugs에서는 All Difficulties가 4/22개, Claude Opus 5.5가 3/22개, Claude Sonnet 5.5가 7/22개를 완전히 고쳤습니다. 평균 Recovery는 각각 81.1%, 92.2%, 86.4%였습니다. Opus의 점수가 더 많이 돌아왔어도 결함 전부를 지운 과제는 더 적었습니다. (출처: [§5 RQ1 및 표 2](https://arxiv.org/html/2611.25088v1#S5.T2) · [그림 8(a) 점수 회복과 완전 수리](https://arxiv.org/html/2611.25088v1#S5.F8))

#### RQ2. 어려운 훈련을 섞으면 쉬운 수리에도 도움이 되나요?

All Difficulties의 단일 결함 완전 수리율은 72.7%로, SFT Only와 Easy Only의 50.0%보다 높았습니다. 한편 Hard Only는 22.7%였습니다. 연구진은 어려운 구간을 포함한 훈련 결과와, 어려운 사례에만 노출된 훈련 결과를 나란히 놓습니다. 앞의 비교는 쉬운 과제 훈련이 포함된 전체 커리큘럼에 해당합니다. (출처: [§5 RQ2](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px2) · [표 2](https://arxiv.org/html/2611.25088v1#S5.T2))

#### RQ3. 쉬운 과제부터 훈련하면 어려운 과제에 도움이 되나요?

Easy Only는 5 Bugs와 10 Bugs에서 완전 수리가 없었습니다. 10 Bugs를 기준으로 Hard Only가 9.1%, All Difficulties가 18.2%였습니다. 그림 7(b)에서는 가장 어려운 훈련 구간에서 에피소드가 짧아지는 변화가 두드러집니다. 부록 D.2는 이 구간 초반 턴 한도를 80에서 60으로 낮춘 뒤 일시적인 보상 하락이 있었고, 평가에 사용한 체크포인트 전에는 보상이 회복됐다고 설명합니다. 그림 7은 80턴으로 진행한 처음 20단계를 제외합니다. (출처: [§5 RQ3](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px3) · [그림 7](https://arxiv.org/html/2611.25088v1#S5.F7) · [부록 D.2 턴 제한](https://arxiv.org/html/2611.25088v1#A4.SS2))

![위쪽은 쉬움, 중간, 어려움 순으로 훈련한 보상과 검증 점수이고, 아래쪽은 단계별 평균 사용 턴과 턴 한도입니다.]({{ '/img/reviews/2026/buggymle-review/figure-7-curriculum-training.png' | relative_url }})

(a) 구간별 보상과 검증 점수. (b) 같은 구간에서의 에피소드당 평균 턴. (출처: [John Wu 외, BuggyMLE 그림 7, PDF 14쪽, 여백 재단](https://arxiv.org/html/2611.25088v1#S5.F7) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

#### RQ4. 지도학습과 강화학습은 각각 무엇을 바꿨나요?

SFT 후에는 도구 호출의 문법 오류가 줄고, 파일 전체를 새로 쓰는 대신 필요한 부분을 수정합니다. All Difficulties는 강화학습까지 거치면서 오류가 들어 있는 파일을 더 자주 수정하고, 확인용 임시 스크립트도 덜 실행했습니다. 논문은 파이프라인을 재실행한 횟수만으로 모델의 차이를 설명하기 어렵다고 봅니다. 어느 파일을 의심하고 실행 결과로 의심을 좁혔는지가 행동 차이를 더 잘 보여 줍니다. (출처: [§5 RQ4](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px4) · [부록 F.1 수리 과정](https://arxiv.org/html/2611.25088v1#A6.SS1))

#### RQ5. 다른 코딩 과제로도 이어지나요?

SWE-bench Lite의 해결률은 기본 모델 24.3%에서 All Difficulties 33.0%로 올랐습니다. 같은 표에서 에피소드당 토큰은 79.4만에서 61.6만, 도구 호출 성공률은 75.5%에서 98.8%로 바뀌었습니다. LiveCodeBench v6의 전체 pass@1은 69.3%에서 71.3%로 올랐습니다. 표 3의 두 성능 차이는 기본 모델과 과제별로 짝지어 구한 부트스트랩 95% 신뢰구간이 0을 포함하지 않았습니다. SFT Only는 두 평가에서 각각 18.3%, 61.3%였으므로, 강화학습 전후의 흐름까지 함께 볼 수 있습니다. (출처: [§5 RQ5 및 표 3](https://arxiv.org/html/2611.25088v1#S5.T3))

#### RQ6. 주입한 결함은 얼마나 현실적인가요?

논문에서 LLM 평가자는 검사한 결함의 절반 가까이에 현실성 4–5점(5점 만점)을 줬습니다. 별도로 한 도메인 전문가가 무작위 표본 30개 중 27개를 실제 ML 코드에 나타날 법하다고 판단했습니다. 높은 현실성 점수를 받은 결함은 검사한 모델 전반에서 해결률이 낮았습니다. 이때 전문가 표본은 실제로 볼 법한지를 평가하며, 전체 결함의 실행 효과는 별도의 오라클 감사에 근거합니다. (출처: [§5 RQ6](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px6) · [부록 C.2 전문가 평가](https://arxiv.org/html/2611.25088v1#A3.SS2) · [부록 C.4 현실성 구간](https://arxiv.org/html/2611.25088v1#A3.SS4))

#### RQ7. 어떤 결함이 관찰하기 어렵나요?

검증 로그에 이상이 보이는 오류와 테스트 예측 경로에서만 드러나는 오류를 비교합니다. 라벨 인덱스가 어긋난 한 사례는 검증 점수 0.953을 유지했지만 테스트 점수를 0.017로 떨어뜨렸습니다. 에이전트가 검증 로그만 읽으면 손댈 곳을 놓치기 쉽습니다. 그림 8(b)–(d)의 결함 단위 비교는 1·5·10 Bugs에서 따로 감사한 10개 모델의 결과입니다. 논문은 그 비교에서 입력 모달리티보다 관찰 가능성이 강하게 드러났고, 출력 형식 관련 오류에서도 모델 간 차이가 있었다고 보고합니다. (출처: [§5 RQ7](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px7) · [그림 8 결함 단위 감사](https://arxiv.org/html/2611.25088v1#S5.F8))

### 📖 **Chapter 6: Conclusion**

구조적 피처와 평균 해결률을 연결한 CCI는 이 논문에서 통제된 난이도 조정의 기준이 됩니다. 저자들은 이를 더 일반적으로 적용하려면 독립적으로 만든 합성 과제를 포함해 평가 범위를 넓혀야 한다고 적습니다. CCI의 피처는 코드의 구조에서 오므로 문제의 의미를 이해하는 데 드는 어려움까지 담지 않습니다. 논문이 예로 든 FrontierCS Algo 같은 독립 프로그램 문제에서는 저장소 단위 과제만큼 잘 예측하지 못했습니다. ML 솔루션을 처음부터 만드는 과제의 전이 성적 역시 평가 설정마다 달랐습니다. (출처: [§6 Conclusion](https://arxiv.org/html/2611.25088v1#S6) · [부록 F.3 전이 결과](https://arxiv.org/html/2611.25088v1#A6.SS3))

#### Acknowledgments

저자들은 리더보드 데이터를 공개해 준 오픈소스 벤치마크 커뮤니티에 감사를 표합니다. CCI의 기준선은 이 공개 결과를 활용합니다. (출처: [Acknowledgments](https://arxiv.org/html/2611.25088v1#S6.SS0.SSSx1))

#### References

참고문헌에서 MLE-Bench는 ML 대회 과제를 구성하는 출발점이고, SWE-bench Lite와 LiveCodeBench는 다른 코딩 과제에서의 전이 평가에 쓰입니다. 이 세 벤치마크는 각각 ML 대회, 저장소 이슈, 독립 프로그래밍 문제의 평가 문맥을 제공합니다. (출처: [원문 참고문헌](https://arxiv.org/html/2611.25088v1#bib) · [§4 평가 설계](https://arxiv.org/html/2611.25088v1#S4))

### Appendix A. CCI Validation and Scaling Sweep

#### A.1 Feature Definitions and Benchmark Statistics

열 개 피처의 중앙값을 벤치마크별로 나란히 놓습니다. 저장소가 길어도 수정이 집중된 경우와, 수정량이 적어도 여러 파일로 퍼진 경우를 따로 읽을 수 있습니다. 이 분리가 뒤의 그룹별 적합에 들어갑니다. (출처: [부록 A.1 피처 통계](https://arxiv.org/html/2611.25088v1#A1.SS1))

#### A.2 Pipeline Ablations and LOBO Stability

연구진은 로그 변환, 연결 함수, 피처 조합을 바꿔 적합을 다시 비교합니다. LOBO에서는 빼 둔 벤치마크의 점수를 나머지로 추정합니다. 원문은 범위 안의 해결률을 예측할 수 있는 모형들을 비교한 결과, 세 그룹을 모두 쓰는 낮은 차원의 모형을 사용합니다. (출처: [부록 A.2 적합 민감도](https://arxiv.org/html/2611.25088v1#A1.SS2))

#### A.3 Feature Group Contributions

단위 분산으로 맞춘 세 그룹에서는 회귀 계수의 크기를 비교할 수 있습니다. 패치가 가장 큰 기여를 하고 저장소 규모와 의존성 그룹이 뒤를 이었습니다. 따라서 이 표본에선 저장소가 얼마나 길었는지와 함께 수리가 얼마나 넓게 퍼지는지를 읽는 편이 적절합니다. (출처: [부록 A.3 그룹 기여](https://arxiv.org/html/2611.25088v1#A1.SS3))

#### A.4 Model Capability vs. Benchmark Difficulty

모델 ID나 외부 지능 지수를 추가한 설정도 비교합니다. 같은 벤치마크 안에서는 모델 능력의 차이가 관찰되지만, 이 추가 변수를 쓴 모형은 여기서 새 벤치마크의 평균 해결률을 더 잘 예측하지 못했습니다. 모델 선택의 효과와 벤치마크 간 평균을 추정하는 문제는 구분됩니다. (출처: [부록 A.4 모델 능력과 난이도](https://arxiv.org/html/2611.25088v1#A1.SS4))

#### A.5 Controlled 200-Task Scaling Sweep

합성 Kaggle 저장소 190개와 사람이 만든 PyHealth 저장소 10개에서 각각 같은 원본에 1·10·30 hunk의 예산을 비교합니다. 여섯 상용 수리 모델에 점수 회복 → 오라클 결함 확인 → 수리의 원칙적 타당성 순으로 채점 조건을 더해도, 난이도에 따른 하락 방향은 유지됐습니다. 합성 Kaggle의 10 hunk에서 Claude Opus 5는 엄격한 기준 점수를 69% 회복했지만, 검증된 오류 수정까지 적용하면 53%였습니다. 평가에서 중도 미완료 실행은 제외한 수치입니다. (출처: [부록 A.5 고정 저장소 실험과 그림 14](https://arxiv.org/html/2611.25088v1#A1.SS5))

### Appendix B. Dataset Splits and Oracle Audit

#### B.1 Held-Out Partition

한 저장소에서는 여러 오류 주입본과 훈련 기록을 만들 수 있습니다. 연구진은 이를 개별 풀이 단위로 섞지 않고, 출처 계열별 저장소 이름의 SHA-256 해시를 정렬해 하위 20%를 떼었습니다. 이렇게 확보한 37개 저장소 과제는 난이도별 검증에 사용되며, 최종 Lite가 사용하는 22개 대회 과제와도 분리됩니다. (출처: [부록 B.1 분할과 표 8](https://arxiv.org/html/2611.25088v1#A2.SS1) · [부록 B.5 중복 검사](https://arxiv.org/html/2611.25088v1#A2.SS5))

#### B.2 SFT Corpora

교사와 RFT 기록은 여러 턴의 수리 과정 전체를 담습니다. 학습용 기록에는 Recovery 0.96 이상, 오류가 들어 있는 모듈을 거치는 실행 경로 유지, 명시적 종료가 필요했습니다. 이 0.96은 학습 기록 수집 문턱이고, 최종 Lite 완전 수리의 0.99 및 결함 전부의 수정 조건과 구분됩니다. (출처: [부록 B.2 SFT 필터](https://arxiv.org/html/2611.25088v1#A2.SS2) · [§3.2 최종 수리 조건](https://arxiv.org/html/2611.25088v1#S3.SS2.SSS0.Px3))

#### B.3 RL Pools

세 난이도 구간은 같은 훈련 저장소 40개에서 모은 변형들을 씁니다. 평가용 풀은 별도로 보류한 과제로 구성합니다. 이 설계는 훈련 원본의 분야나 구성이 단계마다 바뀌는 효과를 줄이고, 단계가 넘어갈 때 hunk 범위를 바꿀 수 있게 합니다. (출처: [부록 B.3 RL 자료](https://arxiv.org/html/2611.25088v1#A2.SS3))

#### B.4 BuggyMLEBench-Lite Difficulty Ladder

이미 결함이 들어 있는 저장소에서 일부 오류를 순서대로 되돌려 낮은 티어를 만듭니다. 1·5·10 Bugs는 원래 오류의 일부를 남기는 사다리이고, 가장 어려운 티어는 모듈이 더 많은 확장 저장소에서 구성합니다. 따라서 10에서 50으로 넘어갈 때는 결함 수와 저장소 규모가 함께 바뀝니다. (출처: [부록 B.4 난이도 사다리](https://arxiv.org/html/2611.25088v1#A2.SS4) · [표 2 티어 설명](https://arxiv.org/html/2611.25088v1#S5.T2))

#### B.5 Split Disjointness

표 14는 각각의 훈련 및 검증 자료가 37개 보류 과제와 최종 Lite 과제에 얼마나 겹치는지 보여 줍니다. 37개 평가 풀은 보류 집합 자체이고, 나열된 나머지 훈련·훈련 측 검증 집합은 그 보류 집합이나 Lite와 중복이 없습니다. SFT 체크포인트를 보던 훈련 측 검증과, RL에서 쓰인 별도의 보류 풀을 구분하는 이유입니다. (출처: [부록 B.5 표 14](https://arxiv.org/html/2611.25088v1#A2.SS5))

#### B.6 Oracle Attribution and Repair Audit

낮은 티어의 오라클 복구는 대부분 원래 점수에 일치하며, 표 15에서 남은 상대 차이는 가장 큰 경우에도 0.007%입니다. 확장 티어에서는 기준 코드를 두 번 실행해 재현성을 보고, 1,068개의 주입 오류를 정상 코드에서 각각 실행해 1,042개(97.6%)가 단독으로 테스트 성능을 낮추거나 실행을 중단시켰는지 확인했습니다. 이 수치의 분모는 오라클이 단독 검사한 1,068개 변형입니다. (출처: [부록 B.6 표 15 및 확장 티어 감사](https://arxiv.org/html/2611.25088v1#A2.SS6))

### Appendix C. BuggyMLEBench-Lite Bug Anatomy and Examples

#### C.1 Isolated Metric Impact

오류를 하나씩 깨끗한 저장소에 적용해 검증과 테스트 점수 변화의 분포를 봅니다. 테스트만 떨어뜨리는 오류와 두 점수를 모두 떨어뜨리는 오류를 구분할 수 있고, 단독 효과의 합을 전체 패치의 결과로 가정할 필요도 줄어듭니다. (출처: [부록 C.1 결함 단독 영향](https://arxiv.org/html/2611.25088v1#A3.SS1))

#### C.2 Realism and Expert Calibration

평가용 LLM은 오류가 실무에서 생길 법한지를 등급으로 나누고, 도메인 전문가는 별도 무작위 표본을 읽습니다. 이 판단은 실행해 점수가 떨어졌는지를 묻는 테스트와 다른 성격입니다. 기능적으로 영향을 주는 오류가 얼마나 익숙한 실무 실수처럼 보이는지도 기록합니다. (출처: [부록 C.2 현실성 및 전문가 비교](https://arxiv.org/html/2611.25088v1#A3.SS2))

#### C.3 Transferable Engineering Practices

Lite-Original에서 패치의 79%는 다른 ML 저장소에도 적용할 수 있는 원칙으로 분류됐습니다. 입력과 라벨을 한 순서로 이동하고, 전처리 상태는 훈련 데이터로 맞추며, 체크포인트의 비교 방향은 평가지표에 맞추는 경우가 해당합니다. 나머지에는 동작에 영향을 주지 않는 변경과 좁은 범위의 하이퍼파라미터 변경이 포함됐습니다. (출처: [부록 C.3 표 16](https://arxiv.org/html/2611.25088v1#A3.SS3))

#### C.4 Resolution by Realism Stratum

원문은 모델 판단과 더불어 Claude Sonnet 5의 패치에 주입 행이 남았는지도 봅니다. 삭제만 있었던 패치는 이 비교에서 제외했고, 높은 현실성 점수의 주입 행을 전부 제거한 비율은 16%, 낮은 점수 구간은 27–28%였습니다. 같은 저장소에 여러 결함이 공존하므로 부록은 이 숫자의 미세한 차이보다 여러 모델에서 관찰된 방향을 강조합니다. (출처: [부록 C.4 현실성 구간 분석](https://arxiv.org/html/2611.25088v1#A3.SS4))

#### C.5 Representative Injected Bugs

대표 사례는 작은 코드 변경이 데이터 배열과 라벨의 불일치, 학습·추론 설정 불일치, 잘못된 순서의 출력으로 나타날 수 있음을 보여 줍니다. 이때 주목할 부분은 변경된 줄 수보다 코드 데이터가 기대한 위치와 의미를 유지하는지입니다. (출처: [부록 C.5 예시](https://arxiv.org/html/2611.25088v1#A3.SS5))

### Appendix D. Curriculum Training Details

#### D.1 Pipeline, Rewards, and Hyperparameters

변형된 저장소 하나에서 GRPO가 풀이 궤적 여덟 개를 뽑고, 보상을 같은 집단의 평균과 표준편차 기준으로 정규화합니다. All Difficulties의 첫 단계는 정상 점수에 가까워지는 정도, 정상 파일과의 유사도, 주입 위치와 수정 범위의 겹침을 사용합니다. 이후 구간 및 Easy Only와 Hard Only는 아래의 원문 식 (8)을 사용합니다. 여기서 $`p(\tau)`$는 종전 열화 중 회복한 비율이고, $`j(\tau)`$는 평가 모델이 해결했다고 본 결함의 비율입니다. 부분 수리 0.5점, 평가 불가 시 progress 대체, 실행 중단이나 부적절한 실행 경로에 대한 고정 감점도 부록에 명시됩니다. (출처: [부록 D.1 식 7–8 및 표 18](https://arxiv.org/html/2611.25088v1#A4.SS1))

```math
R_{\mathrm{judge}}(\tau)=0.5\,p(\tau)+0.5\,j(\tau)
```

#### D.2 Training Dynamics and Checkpoint Selection

Easy Only, Hard Only, All Difficulties에서 각 난이도 검증 성능이 정점에 달한 체크포인트를 고릅니다. 쉬운 구간과 이후 구간은 보상식이 바뀌므로, 그림 7에서 구간을 가로질러 보상의 높이를 같은 척도처럼 비교하기는 어렵습니다. 어려운 구간의 80턴 실행을 포함한 전체 경로는 그림 22에서 따로 확인할 수 있습니다. (출처: [부록 D.2 체크포인트와 턴 한도](https://arxiv.org/html/2611.25088v1#A4.SS2))

### Appendix E. Execution Harness and Evaluation Setup

#### E.1 Sandbox Harness and Episode Protocol

에이전트는 미리 준비된 샌드박스 안에서 파일을 읽고 수정하고, 실행 결과를 받은 뒤 제출을 마칩니다. 평가 프로토콜은 학습·평가 실행에 필요한 환경과 작업 지시를 고정합니다. 부록의 메시지 양식과 도구 규약은 도구 결과를 다음 턴에 어떻게 전달하고 어느 시점에 답안을 고정하는지 설명합니다. (출처: [부록 E.1 실행 환경과 종료](https://arxiv.org/html/2611.25088v1#A5.SS1))

#### E.2 Baseline Model Configurations

비교 모델마다 사용할 수 있는 추론 설정, 문맥 한도와 출력 예산을 나열합니다. 따라서 동일 과제·채점 방식에서 얻은 표 2의 결과도 모델 호출 조건과 별개로 해석할 수 없습니다. LiveCodeBench에서는 저장소 샌드박스 대신 도구를 끈 단일 턴 설정을 씁니다. (출처: [부록 E.2 모델별 설정](https://arxiv.org/html/2611.25088v1#A5.SS2) · [§4 전이 실험](https://arxiv.org/html/2611.25088v1#S4))

#### E.3 LLM Judges and Code Review

수리 평가는 다시 실행한 지표와 원인을 살핀 코드 검토를 함께 사용합니다. 수리 단위 검토자는 오라클이 남긴 설명과 패치를 보고 원인별로 확인합니다. 연구진은 통제된 규모 실험과 SFT 자료를 선별할 때는 저장소 수준의 평가를, Lite의 완전 수리와 강화학습 보상에서는 결함별 평가를 사용했다고 적습니다. (출처: [부록 E.3 검토자 역할](https://arxiv.org/html/2611.25088v1#A5.SS3) · [부록 B.2 학습 기록](https://arxiv.org/html/2611.25088v1#A2.SS2))

### Appendix F. Extended Experimental Results

#### F.1 Representative Repair Trajectories

Aerial Cactus의 5 Bugs에서 기본 모델은 80턴에 오류 3개를 고치고 종료하지 못했고, All Difficulties는 14턴에 5개를 고쳐 종료했습니다. Detecting Insults의 1 Bug에서는 기본 모델이 작은 검증 점수 차이를 좇는 동안 훈련 모델이 제출 경로에서 결함을 찾았습니다. Spooky Authors의 10 Bugs에서는 훈련 모델이 여러 파일을 먼저 수정하고 남은 점수 차이로 세부 원인을 좁혔습니다. 이 세 기록은 §5의 평균적인 행동 변화를 구체적인 과제에서 보여 줍니다. (출처: [부록 F.1 그림 23–25](https://arxiv.org/html/2611.25088v1#A6.SS1))

#### F.2 Full BuggyMLEBench-Lite Breakdown

평균 점수 뒤에 있는 판정 경로를 세분합니다. 일부 에피소드는 좋은 패치를 만들기 전에 도구·문맥 예산에 막히고, 일부는 실행에 성공해도 점수나 개별 결함 조건을 통과하지 못합니다. 50 Bugs에서 All Difficulties는 모든 에피소드가 턴 또는 문맥 한도에 도달했습니다. 같은 완전 수리율 0%에도 수리 중 어디서 멈췄는지 차이가 있습니다. (출처: [부록 F.2 판정 및 종료 유형](https://arxiv.org/html/2611.25088v1#A6.SS2))

#### F.3 Extended OOD Benchmarks

기존 코드의 수리 외에, 경진대회 설명만으로 독립 스크립트를 만드는 경우, 빈 샌드박스에 단일 파일을 만드는 경우, 전체 저장소를 새로 만드는 경우를 비교합니다. All Difficulties의 기본 모델 대비 평균 percentile 차이는 차례로 +1.5, −6.2, +2.1점이었고, 모두 통계적으로 유의하지 않았습니다. 일반 Python 저장소를 대상으로 한 DeepSWE 결과도 따로 제시합니다. 저자들은 처음부터 ML 솔루션을 만드는 능력을 꾸준히 개선하려면 해당 목표를 직접 최적화하는 방법을 언급합니다. (출처: [부록 F.3 표 23 및 해석](https://arxiv.org/html/2611.25088v1#A6.SS3))

## 실험 결과 심층 분석

아래 표는 원문 표 2에서 예산 비교군의 기본 모델, 훈련군과 대표 프런티어 비교군의 **완전 수리율**을 옮겼습니다. 각 칸의 분모는 22개 과제라 한 과제가 약 4.55%p에 해당합니다. 표에는 평균 Recovery나 Kaggle percentile을 섞지 않았습니다. (출처: [표 2 완전 수리 및 비교군](https://arxiv.org/html/2611.25088v1#S5.T2))

| 모델 | 1 Bug | 5 Bugs | 10 Bugs | 50 Bugs |
| --- | ---: | ---: | ---: | ---: |
| 기본 Qwen3.5-9B | 13.6% | 0.0% | 0.0% | 0.0% |
| SFT Only | 50.0% | 4.5% | 0.0% | 0.0% |
| Easy Only | 50.0% | 0.0% | 0.0% | 0.0% |
| Hard Only | 22.7% | 18.2% | 9.1% | 0.0% |
| All Difficulties | 72.7% | 22.7% | 18.2% | 0.0% |
| Claude Opus 5.5 | 95.5% | 31.8% | 13.6% | 9.1% |
| Claude Sonnet 5.5 | 90.9% | 27.3% | 31.8% | 0.0% |
| Gemini 3.8 Flash | 27.3% | 13.6% | 13.6% | 4.5% |

가령 10 Bugs에서 All Difficulties와 Opus 5.5의 완전 수리 차이는 과제 한 개이고, 평균 Recovery에서는 순서가 반대입니다. 50 Bugs에서는 All Difficulties의 완전 수리가 없었습니다. 이 비교는 9B 모델이 이 설정에서 어느 오류 묶음을 끝까지 고쳤는지를 보여 줍니다. 원문 표 2의 점 추정치와, 표 3이 기본 모델 대비 차이에 신뢰구간을 붙인 방식은 구분해 읽을 필요가 있습니다. (출처: [표 2 수리 결과](https://arxiv.org/html/2611.25088v1#S5.T2) · [표 3 부트스트랩 표기](https://arxiv.org/html/2611.25088v1#S5.T3))

| 전이 평가 | 조건 | 기본 Qwen3.5-9B | All Difficulties | 차이 |
| --- | --- | ---: | ---: | ---: |
| SWE-bench Lite | 저장소 이슈 300개, resolved pass@1 | 24.3% | 33.0% | +8.7%p |
| LiveCodeBench v6 | 문제 1,055개, 문제당 응답 2개, 도구 없이 한 턴, pass@1 | 69.3% | 71.3% | +2.0%p |

두 차이의 짝지은 95% 부트스트랩 신뢰구간은 0을 포함하지 않습니다. 반면 부록 F.3의 처음부터 만드는 ML 과제 세 설정에서는 percentile 차이가 유의하지 않았습니다. 전이 여부를 판단하려면 어떤 상태에서 일을 시작했는지와 어떤 출력을 성공으로 세는지를 함께 봐야 합니다. (출처: [§4 실험](https://arxiv.org/html/2611.25088v1#S4) · [표 3 일반 코딩 전이](https://arxiv.org/html/2611.25088v1#S5.T3) · [부록 F.3 ML 생성](https://arxiv.org/html/2611.25088v1#A6.SS3))

## 기술적 함의와 응용

ML 코드 수리를 평가한다면, 차이가 관측된 점수와 수정에 성공한 결함의 목록을 함께 기록하면 무엇이 회복됐는지 설명하기 쉽습니다. 깨끗한 기준점이 있으면 단독 오류 적용과 원복 실험이 그런 기록의 근거가 됩니다. 출력 파일에서 나타나는 오류를 보려면 검증과 테스트가 서로 어떤 코드 경로를 지나가는지도 살펴야 합니다. (출처: [§3.2 오라클과 수리 평가](https://arxiv.org/html/2611.25088v1#S3.SS2) · [§5 관찰 가능성](https://arxiv.org/html/2611.25088v1#S5.SS0.SSS0.Px7))

이 논문의 CCI는 벤치마크 묶음의 구조적 부담을 비교하거나 같은 저장소에서 난이도 구간을 나누는 데 활용할 수 있습니다. CCI가 높아졌을 때 평균 해결률이 떨어지는 관찰을 출발점으로 삼되, 독립적인 데이터에서 범위를 확인하고 개별 문제의 의미나 검증 가능성은 별도로 살피는 것이 원문의 결론과 맞닿습니다. (출처: [§3.1 CCI](https://arxiv.org/html/2611.25088v1#S3.SS1) · [§6 적용 범위](https://arxiv.org/html/2611.25088v1#S6))
