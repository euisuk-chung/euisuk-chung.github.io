---
type: "Paper Review"
title: "[Paper Review] Aurora: Towards Universal Generative Multimodal Time Series Forecasting"
description: "Aurora가 글과 시계열 이미지로 과거 구간의 가중치와 미래 파형을 정하는 과정을 살펴보고, 다섯 벤치마크에서 제로샷 예측 성능을 비교합니다."
date: "2026-12-18"
tags:
  - "Paper Review"
  - "시계열"
  - "Transformer"
  - "딥러닝"
  - "머신러닝"
resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-18T11:31:11+09:00"
sources:
  - id: "iclr-2026-a8e18adf6489fd3a27417d128660eaa9"
    resource: "https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf"
    title: "Aurora: Towards Universal Generative Multimodal Time Series Forecasting"
    author: "Xingjian Wu, Jianxin Jin, Wanghui Qiu, Peng Chen, Yang Shu, Bin Yang, Chenjuan Guo"
status: "stable"
year: "2026"
analyzed_at: "2026-12-18T11:31:11+09:00"
source_authors:
  - "Xingjian Wu"
  - "Jianxin Jin"
  - "Wanghui Qiu"
  - "Peng Chen"
  - "Yang Shu"
  - "Bin Yang"
  - "Chenjuan Guo"
source_document_sha256: "74927c80d1a5737c7e38e1a799a1c918c1281c8cc70f20d37224b9f7bb3cede7"
source_id: "iclr-2026-a8e18adf6489fd3a27417d128660eaa9"
source_revision: "iclr-2026-proceedings-a8e18adf6489fd3a27417d128660eaa9"
source_title: "Aurora: Towards Universal Generative Multimodal Time Series Forecasting"
source_type: "paper"
source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf"
visual_sources:
  - path: "/img/reviews/2026/aurora-multimodal-forecasting/forecast-paths.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4"
    page: 4
    figure: "Figure 2"
    caption: "예측 조건과 생성 시작점을 구성하는 두 경로. Wu 외, 그림 2와 알고리즘 1을 바탕으로 리뷰어가 작성한 도식."
  - path: "/img/reviews/2026/aurora-multimodal-forecasting/mse-by-domain.svg"
    kind: "reviewer-diagram"
    source_url: "https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8"
    page: 8
    table: "Table 1"
    caption: "TimeMMD의 분야별 제로샷 MSE 감소율. Wu 외, 표 1과 표 12의 평균값에서 리뷰어가 계산한 Sundial 대비 감소율."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/MeQzDBhLE7E"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=MeQzDBhLE7E">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

매달 비슷한 시기에 수요가 치솟는 두 시계열을 처음 100개월까지만 본다고 해 보겠습니다. 두 수열 모두 완만하게 상승하면서 봉우리가 조금씩 높아집니다. 이후에도 비슷하게 움직일까요? 논문 부록의 실제 사례에서 관광 시계열은 한동안 크게 치솟았다가 다시 낮아지고, 다른 월별 시계열은 규칙적인 봉우리를 유지하면서 꾸준히 상승합니다. 과거의 모양만 보고 두 경우를 구별하기가 쉽지 않습니다. (출처: [부록 C.1, 그림 10](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=30))

Xingjian Wu 등의 ICLR 2026 논문 **Aurora**는 관측값에 두 가지 단서를 더합니다. 하나는 그 시계열이 어떤 상황에서 나왔는지 알려 주는 글입니다. 다른 하나는 관측값을 주기별로 한 줄씩 쌓아 만든 이미지입니다. 모델은 이 단서로 과거의 어느 구간에 더 주목할지 정하고, 미래에 나타날 법한 주기와 추세를 조합합니다. 이 조합에서 출발해 여러 가지 미래를 생성하므로 예측값이 얼마나 흩어지는지도 볼 수 있습니다. (출처: [초록](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=1) · [그림 2](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4) · [3.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6))

이 논문에서 **제로샷 예측**은 새로운 데이터셋의 학습 구간으로 모델 가중치를 추가로 조정하지 않고 예측한다는 뜻입니다. 예측 시점까지 관측한 값은 여전히 입력합니다. 텍스트가 있으면 함께 읽고, 없어도 관측값에서 이미지를 만들 수 있습니다. 저자들은 사전학습에서 평가 데이터셋을 제외했고, 텍스트가 있는 TimeMMD에서 제로샷으로 평가했을 때 Sundial 대비 평균제곱오차가 평균 27.0% 감소했다고 보고합니다. (출처: [4.1~4.3절, 표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [부록 A.1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=19))

| 원문 순서 | 다루는 내용 |
| --- | --- |
| 1 Introduction | 비슷한 과거에서 서로 다른 미래가 나오는 문제 |
| 2 Related Works | 2.1 시계열 예측, 2.2 시계열 파운데이션 모델 |
| 3 Aurora | 3.1 토큰화·압축·정렬, 3.2 조건 생성과 원형을 활용한 플로 매칭 |
| 4 Experiments | 4.1 실험 설정, 4.2 멀티모달, 4.3 단일 입력, 4.4 단기 예측, 4.5 모델 분석 |
| 5 Conclusion 및 후속 기록 | 결론, 감사의 글, 윤리·재현성, 참고문헌, 언어 모델 사용 내역 |
| 부록 A~E | 실험 세부 설정, 전체 결과, 시각화, 추가 모델 분석, 관련 연구 |

## 핵심 기여와 혁신성

**어떤 정보를 옮겨 쓸 수 있을까요?** 여러 분야의 시계열로 미리 훈련한 범용 예측기를 시계열 파운데이션 모델이라고 합니다. 논문에서 검토한 기존 범용 모델은 관측값에 드러난 미세한 차이를 이용합니다. 한편 사고 보고서처럼 숫자 밖에 있는 정보까지 읽는 지도학습 모델은 대체로 대상 데이터셋에 맞게 훈련합니다. 저자들은 새로운 분야에 곧바로 적용하면서도 그 분야의 설명을 읽을 수 있는 모델을 목표로 삼았습니다. (출처: [1절, 그림 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=2) · [2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=3))

Aurora의 기여는 문맥이 예측을 바꾸는 두 지점을 분명히 나눈 데 있습니다. **과거를 읽을 때**는 텍스트와 이미지에서 얻은 점수를 과거 구간끼리의 관련도에 더합니다. **미래를 생성할 때**는 같은 단서로 주기와 추세의 기본 파형인 원형(prototype)을 섞어 출발점을 만듭니다. 여기에 무작위 잡음을 더하므로 매번 조금씩 다른 출발점에서 예측을 시작합니다. (출처: [3.1.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=5) · [3.2.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7))

이 구분은 실험을 해석할 때도 유용합니다. 텍스트를 추가하면 얼마나 달라지는지, 텍스트를 그대로 두고 과거 구간에 가중치를 주는 방식만 바꾸면 얼마나 달라지는지, 생성의 출발점을 바꾸면 얼마나 달라지는지를 각각 살펴볼 수 있습니다. (출처: [표 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10) · [표 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37) · [표 19](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=38))

## 기술적 세부사항

### 미래 한 구간을 만드는 과정

모델의 처리 단위는 **패치**입니다. 연속된 관측값 몇 개를 하나로 묶은 구간입니다. 패치를 모델이 처리할 수 있는 숫자 벡터로 바꾸면 토큰이 됩니다. 사전학습 설정에서 패치 하나는 48개 시점이고, 과거 11개 토큰을 읽어 미래 4개 토큰을 예측합니다. 이 설정을 관측값 개수로 바꾸면 과거 528개로 미래 192개를 예측하는 셈입니다. 실제 평가에서는 데이터의 주기에 맞춰 패치 길이를 바꿉니다. (출처: [식 1~2](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4) · [부록 A.4](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

![시계열과 이미지, 글에서 예측 조건을 계산하는 경로와 원형에 잡음을 더해 시작점을 정하는 경로가 합쳐지는 구조]({{ '/img/reviews/2026/aurora-multimodal-forecasting/forecast-paths.svg' | relative_url }})

왼쪽은 예측 조건, 오른쪽은 생성 시작점을 구하는 과정입니다. 리뷰어가 다시 그렸습니다. (출처: [그림 2, PDF 4쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4) · [알고리즘 1, PDF 6쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6))
{: .caption}

다음은 한 번의 추론을 요약한 의사코드입니다. 조건은 미래의 각 구간에서 어떤 방향으로 값을 바꿔야 할지 알려 주는 벡터입니다. 시작점은 그 지시에 따라 실제로 바꿔 나갈 값입니다. (출처: [식 22~23 및 알고리즘 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6) · [식 24~25](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7))

```text
입력  과거 관측값, 사용할 수 있는 텍스트, 미래 토큰 수 F, 적분 횟수 J
이미지 ← 관측값을 주기에 맞춰 행으로 쌓아 변환
조건[1..F] ← 과거와 보조 정보를 합친 표현에서 계산
원형[1..F] ← 각 미래 위치에 맞춰 기본 파형을 가중합
각 미래 위치 i에 대해
    예측[i] ← 원형[i] + 표준 정규 잡음
    j = 0부터 J−1까지
        속도 ← 속도망(현재 시각 j/J, 예측[i], 조건[i])
        예측[i] ← 예측[i] + 속도 / J
반환  예측[1]부터 예측[F]까지 차례로 연결한 경로
```

### 평가에서 구별할 두 질문

TimeMMD와 TSFM-Bench에서는 한 시점에 대표값을 하나씩 내는 점예측의 오차를 봅니다. 평균제곱오차(MSE)는 큰 오차에 더 무거운 벌점을 주고, 평균절대오차(MAE)는 오차의 크기를 그대로 평균합니다. ProbTS에서는 가능한 값들의 분포를 평가하는 연속순위확률점수(CRPS)와 실제 값의 크기로 보정한 절대오차(NMAE)를 봅니다. 네 지표 모두 작을수록 좋습니다. EPF와 TFB에서는 과거 정보가 제한된 단기 예측을 따로 평가합니다. (출처: [4.3~4.4절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=9) · [부록 A.5, 식 26~29](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=23))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

저자들은 경제·교통·기상·보건처럼 의사결정에 예측이 필요한 분야에서 출발합니다. 특정 분야에서 오랫동안 관찰한 규칙을 다른 분야에 적용하려 하면 문제가 생깁니다. 예를 들어 그림 1의 고속도로 교통량에는 출퇴근 시간의 주기가 드러나고, 시카고의 기온에는 한랭전선이 들어왔다는 설명이 붙습니다. 전자는 관측값 안에서 반복을 찾을 수 있고 후자는 급격한 변화를 설명하는 사건이 중요합니다. (출처: [1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=1) · [그림 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=2))

그림 1은 기존 연구를 두 축으로 정리합니다. 하나는 수치만 쓰는지 여러 형태의 입력을 함께 쓰는지, 다른 하나는 대상 과제에서 처음부터 학습하는지 여러 분야에서 먼저 학습하는지입니다. Aurora는 여러 입력을 함께 읽는 능력 자체를 사전학습합니다. 이를 위해 표본별 설명이 붙은 학습 자료, 문맥으로 과거를 읽는 인코더, 미래 파형을 생성하는 디코더를 함께 설계합니다. 2절은 이 두 축을 기존 모델에 적용합니다. (출처: [1절 기여 목록](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=2) · [2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=3))

### 📖 **Chapter 2: Related Works**

#### 2.1 Time Series Forecasting

Autoformer, TimesNet, PatchTST, DLinear 등은 관측값 내부의 시간적 규칙을 추출합니다. 텍스트를 함께 쓰는 접근 안에서도 글의 출처가 다릅니다. 저자들의 분류에서 Time-LLM과 CALF는 수열 자체의 특성을 문장으로 표현해 입력하고, GPT4MTS와 TATS는 외부에서 얻은 분야별 정보도 활용합니다. 이 구분은 뒤에서 사전학습용으로 만든 설명과 실제 과제에서 주어지는 글을 구별하는 기준이 됩니다. (출처: [2.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=3))

#### 2.2 Time Series Foundation Models

저자들은 대규모 사전학습 덕분에 새 시계열을 바로 예측하는 사례를 소개합니다. Sundial, MOIRAI, Chronos, Lag-Llama 등은 미래가 여러 방향으로 갈 가능성을 분포로 제시할 수도 있습니다. 여기서 연구진이 던지는 질문은 과거가 비슷해도 분야에 따라 분포의 중심과 모양을 바꿀 수 있느냐는 것입니다. 3절은 그 판단에 필요한 정보를 모델 안으로 전달하는 방법을 설명합니다. (출처: [2.2절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=3))

### 📖 **Chapter 3: Aurora**

여러 변수가 있는 시계열도 변수별로 나누어 처리합니다. 예를 들어 측정 단위가 달라 값의 범위가 크게 벌어질 수 있으므로 각 입력 시계열을 자체 통계량으로 정규화합니다. 이 과정을 되돌릴 수 있게 구성한 방법이 RevIN입니다. 인코더는 각 변수의 과거와 보조 정보를 함께 표현하고, 디코더는 그 표현에서 미래 구간들을 만듭니다. (출처: [3절 도입](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=3) · [그림 2 및 3.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4))

#### 3.1 Encoding

**3.1.1 Multimodal Tokenization**에서 수치는 왼쪽을 채워 길이를 맞춘 뒤 겹치지 않는 패치로 나눕니다. 각 패치에 선형 변환을 적용해 시간 토큰을 만듭니다. 이미지를 만드는 과정에서는 먼저 어떤 주기로 행을 나눌지 정해야 합니다. 식 3의 주파수 인덱스는 뒤에 나오는 미래 토큰 수와 구별하기 위해 여기서 소문자 $`f`$로 씁니다. (출처: [식 1~2](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4) · [식 3~7](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=5))

```math
A=\mathrm{Amp}(\mathrm{FFT}(X)),\qquad
f=\arg\max A,\qquad P=\lceil T/f\rceil
```

길이 $`T`$의 관측열 $`X`$에 고속 푸리에 변환(FFT)을 적용하면 반복 속도별로 신호의 크기를 구할 수 있습니다. 진폭 배열 $`A`$에서 가장 큰 성분의 위치 $`f`$를 찾고, 전체 길이를 그 값으로 나눠 올림한 $`P`$를 한 행의 길이로 씁니다. 각 행을 한 주기로 맞추면 같은 열에는 주기 안에서 같은 위치에 해당하는 값들이 놓입니다. 여러 행에서 봉우리가 같은 열에 나타나는지, 조금씩 옆으로 이동하는지를 이미지로 살필 수 있습니다.

왼쪽을 더 채워 행의 길이를 맞춘 뒤 이 2차원 배열을 세 채널로 복제하고 크기를 조정합니다. 이렇게 만든 이미지를 작은 조각으로 나눠 비전 트랜스포머(ViT)에 넣습니다. 글은 BERT의 어휘에 맞게 분할해 토큰으로 바꿉니다. 그림 2는 사전학습한 두 인코더를 고정한 상태로 표시합니다. (출처: [그림 2](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=4) · [식 4~9](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=5))

**3.1.2 Token Distillation**은 많은 이미지 조각과 단어에서 예측에 필요한 단서를 압축하는 단계입니다. 예컨대 긴 보고서에서도 추세 변화와 관계있는 표현은 몇 단어일 수 있습니다. 학습 가능한 소수의 질의 벡터가 이미지나 문장의 토큰 전체를 훑으면서 자신과 관련된 내용을 가중합합니다. 한쪽 표현으로 다른 쪽 정보를 찾아오는 이 연산을 교차 어텐션이라고 합니다. 질의의 개수가 곧 압축 후 토큰 수가 됩니다. (출처: [식 8~11](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=5))

**3.1.3 Multimodal Alignment**에서는 각 시간 토큰이 어떤 이미지 토큰과 어떤 텍스트 토큰에 관련되는지 먼저 구합니다. $`V_{\mathrm{Attn}}`$과 $`T_{\mathrm{Attn}}`$은 각각 이미지와 텍스트에 대한 정규화 전 점수입니다. 다음은 식 14~16을 시간 토큰의 차원 $`d_{\mathrm{time}}`$을 유지해 정리한 것입니다. (출처: [식 12~14](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=5) · [식 15~18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6))

```math
\begin{aligned}
\mathrm{Corr}&=V_{\mathrm{Attn}} W T_{\mathrm{Attn}}^\top \\
S&=\frac{QK^\top+\mathrm{Corr}}{\sqrt{d_{\mathrm{time}}}} \\
O&=\mathrm{Softmax}(S)V
\end{aligned}
```

$`W`$는 이미지 토큰과 텍스트 토큰 사이의 관계를 학습하는 행렬입니다. 행렬곱 결과인 $`\mathrm{Corr}`$의 한 칸은 **한 과거 구간이 어떤 이미지 특징에 가깝고 다른 구간이 어떤 문구에 가까운지**를 연결합니다. 과거 토큰이 11개라면 결과는 11행 11열입니다. 그래서 시간 토큰에서 만든 질의 $`Q`$와 키 $`K`$의 유사도 행렬에 그대로 더할 수 있습니다.

보정한 점수 $`S`$를 행별로 합이 1인 가중치로 바꾸고 시간 토큰의 값 벡터 $`V`$를 가중합하면 $`O`$가 됩니다. 원 입력을 더해 정규화하고 각 토큰을 신경망으로 변환합니다. 마지막으로 이 시간 표현을 질의로 삼아 이미지와 텍스트의 내용을 각각 다시 읽은 뒤 세 표현을 더합니다. 먼저 어떤 과거를 읽을지 바꾸고, 이어 해당 과거에 맞는 보조 정보를 직접 전달하는 순서입니다. (출처: [식 15~21](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6))

#### 3.2 Decoding

**3.2.1 Condition Decoding**에서는 결합한 과거 표현의 마지막 토큰을 미래 구간 수 $`F`$만큼 복제합니다. 첫 번째 트랜스포머는 뒤쪽 위치를 미리 참조할 수 없도록 가리고, 두 번째는 각 위치에서 과거 전체를 다시 조회합니다. 이때 위치에 따라 벡터를 회전시켜 상대적인 거리를 반영하는 RoPE를 씁니다. 결과는 미래 구간마다 하나씩 주어지는 조건 벡터 $`h_i`$입니다. (출처: [식 22~23](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6))

**3.2.2 Prototype-Guided Flow Matching**에서는 시작점을 정합니다. 저자들은 삼각함수·지수함수·로그함수·다항함수로 초기화한 파형을 학습합니다. 이 파형을 모은 행렬이 원형 저장소 $`\mathcal P`$입니다. 검색기는 글과 이미지의 표현, 미래 위치 정보를 이용해 각 원형에 줄 가중치를 정합니다. (출처: [그림 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6) · [식 24 및 설명](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7))

```math
\widetilde P_i=\sum_{m=1}^{M}D_{im}\mathcal P_m,\qquad
y_i^{(0)}=\widetilde P_i+\epsilon_i,\quad
\epsilon_i\sim\mathcal N(0,I)
```

$`D_{im}`$은 미래 구간 $`i`$에서 기본 파형 $`m`$에 부여한 가중치입니다. 전체 $`M`$개에 대해 합이 1이 되도록 소프트맥스를 적용합니다. 따라서 하나의 미래 구간 안에서 상승 추세와 주기적 진동이 함께 나타날 수 있습니다. 가중합 $`\widetilde P_i`$에 표준 정규 잡음 $`\epsilon_i`$을 더하면 출발점 $`y_i^{(0)}`$이 됩니다.

**플로 매칭**은 출발점에서 실제 미래 구간으로 가려면 중간의 각 위치에서 어느 방향으로 얼마나 움직여야 하는지 학습하는 방법입니다. 아래 식의 $`t`$는 생성 과정에서 얼마나 진행했는지를 나타내며 0에서 1까지 변합니다. 실제 관측 시각과 구분해야 합니다. (출처: [식 25](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7))

```math
\begin{aligned}
y_i^{(t)}&=(1-t)y_i^{(0)}+t y_i^{(1)} \\
u_i&=y_i^{(1)}-y_i^{(0)} \\
\mathcal L(\theta,h_i)&=\mathbb E_{t,y_i^{(0)},y_i^{(1)}}
\left\|v_t^\theta(y_i^{(t)}\mid h_i)-u_i\right\|^2
\end{aligned}
```

학습할 때는 정답 $`y_i^{(1)}`$을 알고 있으므로 두 끝점을 잇는 직선 위에서 중간 위치 $`y_i^{(t)}`$를 만들 수 있습니다. 이 직선을 한 단위 시간에 이동하는 속도를 위에서 $`u_i`$로 줄여 썼습니다. 매개변수 $`\theta`$를 가진 속도망은 현재 위치와 조건을 받아 이 속도를 추정하고, 추정값과 목표 속도 사이의 제곱거리 평균을 줄입니다. 조건에 따라 층 정규화의 변환을 바꾸는 AdaLN이 조건을 신경망에 전달합니다.

추론할 때는 정답을 모르므로 현재 위치에서 추정한 속도에 한 걸음의 길이 $`1/J`$를 곱해 위치를 갱신합니다. 이 과정을 $`J`$번 반복한 뒤 미래 구간들을 이어 붙입니다. **한 경로를 완성하는 걸음 수**와 **잡음을 바꿔 생성한 경로 수**는 별개입니다. 다음 장의 표본 수 실험은 후자를 바꿉니다. (출처: [알고리즘 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6) · [추론 절차](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7) · [그림 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10))

### 📖 **Chapter 4: Experiments**

#### 4.1 Experimental Settings

연구진은 여러 공개 시계열에 표본별 설명을 붙여 사전학습 자료를 구성했습니다. 평가에는 TimeMMD, TSFM-Bench, ProbTS, EPF, TFB를 배정했습니다. 비교군은 11개 시계열 파운데이션 모델과 각 과제의 학습 자료로 훈련한 지도학습 모델들입니다. 그림 4의 요약 수치를 이해하려면 비교할 때마다 상대 모델이 어떤 입력과 얼마만큼의 학습 자료를 썼는지 살펴봐야 합니다. (출처: [그림 4, 4.1절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7) · [비교군](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8))

#### 4.2 Multimodal Forecasting

표 1의 왼쪽은 Aurora가 글까지 읽을 수 있는 조건에서 다른 단일 입력 파운데이션 모델과 비교한 제로샷 결과입니다. 오른쪽은 Aurora만 대상 학습 자료의 10%로 추가 학습하고, 다른 멀티모달 모델은 전체 학습 자료를 사용한 결과입니다. 이처럼 일부 자료로만 추가 학습하는 조건을 논문에서는 퓨샷(few-shot)이라고 부릅니다. 아래는 분야별 네 가지 예측 길이에 걸쳐 평균한 MSE입니다. (출처: [표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 12](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=25))

| TimeMMD 분야 | Aurora 제로샷 | Sundial 제로샷 | Aurora 10% | GPT4MTS 전체 학습 |
| --- | ---: | ---: | ---: | ---: |
| Agriculture | 0.272 | 0.373 | 0.212 | 0.225 |
| Climate | 0.865 | 1.154 | 0.862 | 1.182 |
| Economy | 0.033 | 0.291 | 0.016 | 0.017 |
| Energy | 0.255 | 0.272 | 0.230 | 0.262 |
| Environment | 0.276 | 0.336 | 0.265 | 0.323 |
| Health | 1.553 | 1.970 | 1.343 | 1.464 |
| Security | 72.475 | 70.441 | 70.062 | 71.487 |
| Social Good | 0.838 | 1.036 | 0.814 | 0.920 |
| Traffic | 0.161 | 0.271 | 0.157 | 0.203 |

제로샷에서 저자들이 보고한 평균 MSE 감소율은 Sundial 대비 27.0%, VisionTS 대비 31.2%입니다. 10%를 학습한 Aurora와 전체 학습 모델을 비교하면 GPT4MTS 대비 12.8%, CALF 대비 24.5%라고 보고합니다. Climate와 Environment에서는 제로샷 Aurora의 MSE도 표의 전체 학습 모델들보다 낮습니다. (출처: [4.2절, 표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8))

#### 4.3 Unimodal Forecasting

실제 예측에서는 글을 구할 수 없는 경우도 있습니다. 이를 대비해 사전학습 중 텍스트를 무작위로 가립니다. 논문에서 단일 입력은 사용자가 수열만 제공한다는 뜻입니다. 주기별 이미지는 이 수열만으로 만들 수 있어 계속 사용합니다. 따라서 부록에서 이미지 경로까지 없앤 Time-Only 실험과 구분해야 합니다. (출처: [4.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37))

TSFM-Bench에서 저자들은 평균 MSE가 Time-MoE 대비 15.1%, ROSE 대비 22.9% 낮았다고 보고합니다. ProbTS의 평균 CRPS 감소율은 전체 학습 모델 CSDI 대비 21.5%, 제로샷 MOIRAI 대비 38.3%였습니다. 표 2와 3에서 대시는 해당 모델의 사전학습에 포함되어 평가에서 제외된 데이터셋이고, 빗금은 실행 시간이 지나치게 길었던 경우입니다. 모델마다 비교할 수 있는 데이터셋의 범위가 다릅니다. (출처: [4.3절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 2~3](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=9))

#### 4.4 Short-term Forecasting

EPF는 전력 가격의 단기 예측을 평가합니다. 미국 PJM 시장에서 Aurora의 MSE는 0.084, 제로샷 Sundial과 전체 학습 TimeXer는 각각 0.088입니다. 북유럽 NP 시장에서는 같은 순서로 0.288, 0.256, 0.238입니다. 어느 시장에서 측정하는지에 따라 순위가 바뀝니다. (출처: [표 4](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=9) · [표 7](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

TFB에서는 단변량 시계열을 여러 관측 빈도에 걸쳐 평가합니다. 저자들은 8,068개를 대상으로 한 평균을 그림 5에 제시합니다. 기준 예측의 오차로 절대오차의 척도를 맞추는 MASE와 예측값·실제값의 크기를 함께 고려하는 백분율 오차 지표 msMAPE를 사용합니다. 부록의 평균 행에서 Aurora는 각각 2.134와 19.964, Sundial은 2.158과 20.096입니다. (출처: [그림 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10) · [표 10~11](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=24))

#### 4.5 Model Analysis

구성 요소를 하나씩 빼는 실험에서 변형 1은 표준 자기 어텐션을 쓰고, 변형 2는 원형 없이 표준 정규 잡음에서 생성을 시작합니다. 변형 3은 두 변경을 함께 적용합니다. 아래 두 분야에서는 어느 쪽을 바꿨을 때 MSE가 크게 오르는지가 다릅니다. (출처: [표 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10))

| 분야 | Aurora | 변형 1 | 변형 2 | 변형 3 |
| --- | ---: | ---: | ---: | ---: |
| Economy | 0.033 | 0.277 | 0.045 | 0.296 |
| Social Good | 0.838 | 1.012 | 1.425 | 1.487 |

무역수지(Economy)에서는 과거 구간을 읽는 방식을 바꾼 쪽에서, 실업률(Social Good)에서는 생성의 출발점을 바꾼 쪽에서 오차가 더 많이 늘었습니다. 두 분야 모두 두 변경을 함께 적용했을 때 오차가 가장 높습니다. (출처: [표 5](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10) · [표 7의 분야 정의](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

이어서 그림 6은 ProbTS 전체 데이터셋의 평균 점수를 경로 수에 따라 표시합니다. 경로를 50개에서 100개, 120개로 늘릴 때 CRPS는 0.184, 0.168, 0.166으로, NMAE는 0.198, 0.190, 0.187로 낮아집니다. 100개 이후에도 점수는 개선되지만 이 그림에서 추가로 얻는 차이는 작아집니다. (출처: [그림 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10))

### 📖 **Chapter 5: Conclusion**

저자들은 과거 구간에 주목하는 방법과 미래를 생성하는 방법에 분야별 지식을 함께 반영했다는 점을 강조합니다. 다섯 벤치마크의 결과를 근거로 텍스트 제공 여부나 예측 결과의 형태가 달라져도 하나의 사전학습 모델을 적용할 수 있다고 결론짓습니다. (출처: [5절](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=10))

**감사의 글과 윤리·재현성 진술**에서 연구 지원과 교신저자 Chenjuan Guo를 밝히고, 공개 자료에 개인 식별 정보가 없으며 사람을 대상으로 실험하지 않았다고 설명합니다. 저자들은 코드와 체크포인트를 공개했다고 명시합니다. 참고문헌에 이어 **언어 모델 사용 내역**에서는 BERT가 모델 안에서 글을 읽는 역할을 맡고 GPT-4는 사전학습 자료에 붙일 설명을 만드는 데 사용했다고 구분합니다. (출처: [감사의 글과 윤리·재현성 진술](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=11) · [언어 모델 사용 내역](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=19))

### 📖 **Chapter A: Experimental Details**

#### A.1 Cross-domain Multimodal Time Series Corpus

ERA5, IoT, Monash, UEA, UCR 등의 자료를 모아 10억 개가 넘는 시점으로 사전학습용 시계열을 구성합니다. 날씨·에너지·보건·경제처럼 평가와 같은 분야도 있지만 자료의 출처는 분리했습니다. 따라서 이 논문의 제로샷 평가에서 측정하는 능력은 이미 접한 분야를 포함해 새 데이터셋으로 옮겨 가는 능력입니다. (출처: [그림 7과 부록 A.1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=19))

글을 붙일 때는 GPT-4에 도메인 설명과 수열을 주고 표본별 문장을 생성하게 했습니다. 다른 GPT-4가 일차 검수를 맡고, 품질이 낮으면 다시 생성합니다. 이어 사람이 표본을 확인해 프롬프트를 손보거나 묶음 전체를 다시 만들지 결정합니다. 그림 8에는 교통사고, 기업 주가, 하천 수위, 산업단지 전력 소비 사례가 나옵니다. 예를 들어 전력 소비 설명에는 절전 사업 뒤 사용량이 줄었으며 향후에도 감소할 수 있다는 전망이 들어갑니다. 이는 사전학습용으로 생성한 문장의 예입니다. (출처: [부록 A.1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=19) · [그림 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=20))

#### A.2 Baselines

표 6은 12개 지도학습 모델과 11개 파운데이션 모델의 구현 출처를 분류합니다. TSDiff와 CSDI는 확률예측, GPT4MTS와 TATS는 멀티모달 예측, PatchTST와 TimeXer는 수치 예측 비교에 등장합니다. 같은 표에 구현 출처가 묶여 있어도 각 결과표의 학습 조건은 개별적으로 확인해야 합니다. (출처: [표 6](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=21))

#### A.3 Benchmarks

TimeMMD의 아홉 분야 중 여섯 분야는 6·8·10·12시점 앞까지 예측합니다. 주 단위인 Energy와 Health는 12·24·36·48주, 일 단위인 Environment는 48·96·192·336일입니다. TSFM-Bench와 ProbTS에서 공통으로 쓰는 ETTh1도 평가 시작점을 옮기는 간격은 각각 1시점과 96시점입니다. 같은 이름의 자료라도 예측을 시작하는 시점의 집합이 달라집니다. (출처: [부록 A.3](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=21) · [표 7](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

#### A.4 Experimental Settings

사전학습은 80GB NVIDIA A800 8대에서 약 30일이 걸렸습니다. 배치 크기는 8,192이고 AdamW의 초기 학습률은 $`5\times10^{-5}`$입니다. StepLR로 학습률을 단계적으로 줄였습니다. 평가에서는 과거 토큰 수를 11개로 유지했습니다. 비교 모델은 마지막 미완성 배치도 평가에 포함합니다. TSFM-Bench와 ProbTS의 전체 학습 비교 모델은 입력 길이 96을 사용했고, EPF의 비교 모델은 168시간으로 다음 24시간을 예측했습니다. (출처: [부록 A.4](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

#### A.5 Evaluation Metrics

식 26과 27은 변수와 미래 시점을 모두 순회하며 각각 제곱오차와 절대오차를 평균합니다. 식 28의 CRPS는 미래 한 시점에 대한 누적분포 전체를 비교합니다. (출처: [식 26~29](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=23))

```math
\mathrm{CRPS}=\int_{\mathbb R}
\left(F(z)-I\{x\le z\}\right)^2\,dz
```

$`F(z)`$는 예측값이 기준값 $`z`$ 이하일 확률입니다. 연구진은 생성 경로 100개 중 그 조건을 만족하는 비율로 이 확률을 근사합니다. 관측한 실제 값이 $`x`$이면 지시함수 $`I\{x\le z\}`$는 조건을 만족할 때 1, 그 밖에는 0입니다. 모든 기준값에 대해 둘 사이의 제곱 차이를 적분합니다. 반면 NMAE는 모든 변수와 시점의 절대오차 합을 실제 값의 절댓값 합으로 나눕니다.

#### A.6 Model Configurations

시간 인코더는 1층, 디코더는 9층, 속도망은 3층입니다. 모델 차원은 256, 피드포워드 신경망의 내부 차원은 512입니다. 기본 원형 수는 1,000개이고, 토큰 압축과 어텐션 점수 계산에 쓰는 모듈은 각각 1층입니다. 전체 매개변수는 2억 1,080만 개입니다. (출처: [표 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=23))

#### A.7 Efficiency Analysis

Environment에서 예측 길이 336, 배치 크기 1일 때 Aurora의 곱셈·누산 연산량은 18.329G, 최대 GPU 메모리는 1,265MB, 추론 시간은 83.5ms였습니다. 같은 조건에서 Sundial은 81.3ms, VisionTS는 7.4ms였습니다. 그림 9는 배치 크기를 64로 바꾸고 ETTh1 등 다섯 데이터셋에서 학습과 추론에 소비한 시간을 초 단위로 나눠 보여 줍니다. 두 실험은 측정 단위와 배치 크기가 다릅니다. (출처: [표 9, 그림 9](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=24))

### 📖 **Chapter B: Full Results**

표 10~11의 TFB 평균을 관측 빈도별로 나누면 시간 단위 자료의 MASE는 Aurora 2.006, Sundial 1.699입니다. 이어 표 12에서는 TimeMMD를 예측 길이별로 분해합니다. 농업 자료에서 제로샷 Aurora와 MOIRAI의 평균 MSE는 모두 0.272입니다. 6개월 예측은 각각 0.184와 0.187, 12개월 예측은 0.365와 0.357로 순서가 달라집니다. (출처: [표 10~11](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=24) · [표 12](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=25))

표 13~14는 본문에서 하나로 묶은 전력 변압기 데이터 ETT를 네 종류로 나눕니다. ETTh1에서 Aurora와 Sundial의 평균 MSE는 각각 0.386과 0.411입니다. 확률예측을 평가한 별도 실험에서 같은 두 모델의 평균 CRPS는 0.306과 0.296입니다. 앞서 본 평가 간격까지 다르므로 두 결과는 각 벤치마크의 과제에 맞춰 해석할 수 있습니다. (출처: [표 13](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=26) · [표 14](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=27))

표 15는 제로샷 Aurora와 전체 학습 모델을 비교합니다. Weather에서 Aurora와 iTransformer의 MSE는 0.230과 0.258, Traffic에서는 0.524와 0.428입니다. 표 16은 작은 모델에 대상 자료의 10% 또는 20%만 주는 경우를 따로 다룹니다. TimeMMD Environment에서 PatchTST의 MSE는 10%일 때 0.652, 20%일 때 0.485이고 Aurora는 제로샷에서 0.276, 10%에서 0.265입니다. (출처: [표 15](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=28) · [표 16](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=29))

### 📖 **Chapter C: Showcases**

#### C.1 Showcases of datasets with similar histories but distinct futures

도입에서 살펴본 관광과 월별 시계열에 이어 그림 11은 연간 시계열과 금융 시계열의 증가 속도가 갈라지는 사례를 제시합니다. 그림 12와 13에서는 각각 같은 CIF 자료 안의 두 수열, 같은 비트코인 자료 안의 두 수열을 비교합니다. 이런 차이는 분야가 같을 때도 생깁니다. 분야 이름에 더해 각 구간의 구체적인 상황을 담은 글에 주목한 이유를 이해할 수 있습니다. (출처: [그림 10~11](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=30) · [그림 12~13](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=31))

#### C.2 Visualization of the PrototypeBank

그림 14는 학습한 기본 파형 1,000개를 펼쳐 보입니다. 모양이 닮아도 진폭이나 위상, 즉 얼마나 크게 흔들리고 어느 시점에 봉우리가 오는지가 다를 수 있습니다. 이 차이가 있어야 같은 주기를 유지하면서도 봉우리의 크기와 시점이 다른 조합을 만들 수 있습니다. (출처: [그림 14](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=32))

#### C.3 Visualization of generated prototypes for predictions

그림 15~17은 차례로 TSFM-Bench, TFB, TimeMMD에서 모델이 조합한 원형과 최종 예측, 실제 값, 80% 구간을 표시합니다. 예컨대 그림 17(e)의 Health에서는 저점에서 위로 휘어 오르는 원형이 선택되고, 최종 예측은 저점 부근에서 잠시 머문 뒤 상승합니다. 그림 17(h)의 Traffic은 짧은 구간 안에서도 오르내림이 있는 원형을 씁니다. 작은 삽화에 나타난 원형과 최종 예측 곡선을 구별해 읽을 수 있습니다. (출처: [그림 15](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=33) · [그림 16](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=34) · [그림 17](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=35))

#### C.4 Visualization of Modality-Guided Attention Weights

그림 18의 Agriculture 예시에서 과거를 48개 관측값씩 T1부터 T4까지 나눕니다. 마지막 구간 T4가 첫 구간 T1에 주는 가중치는 보조 정보로 어텐션을 조정하기 전 0.178에서 조정 후 0.412가 됩니다. 저자들은 하락 뒤 반등하는 모양에 주목합니다. 이어 Climate와 Economy에서는 T3와 T4의 관계를, Social Good에서는 T4와 T2의 관계를 강조합니다. Social Good에서 T4가 T2에 주는 가중치는 0.241에서 0.327로 변합니다. 식 16의 점수 보정이 실제로 과거 구간의 비중을 어떻게 바꾸는지 보여 주는 예입니다. (출처: [그림 18~20](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=36) · [그림 21](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37))

### 📖 **Chapter D: More Model Analytics**

표 17에서 원형 수를 500개, 1,000개, 5,000개로 늘리면 Environment의 MSE는 0.302, 0.276, 0.268로 낮아집니다. Energy는 0.271, 0.255, 0.260이므로 기본 설정인 1,000개에서 가장 낮습니다. (출처: [표 17](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37))

표 18은 입력을 바꾸고 표 19는 어텐션 보정 방식을 바꿉니다. Traffic에서 전자의 MSE는 시간 정보만 사용하면 0.345, 글을 더하면 0.271, 시간 정보에 이미지만 더하면 0.198, 셋을 함께 쓰면 0.161입니다. 후자에서 텍스트로만 보정하면 0.184, 이미지로만 보정하면 0.188, 둘을 연결하는 학습 행렬 $`W`$를 빼면 0.166입니다. **모델에 어떤 정보가 들어가는가**와 **그중 어떤 정보로 구간 사이의 관계를 계산하는가**를 분리한 실험입니다. (출처: [표 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37) · [표 19](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=38))

표 20은 제로샷 모델끼리, 표 21은 모든 모델이 대상 자료의 10%씩을 학습했을 때를 비교합니다. Environment에서 GPT4MTS의 MSE가 본문 표 1에서는 0.323, 표 21에서는 0.738인 이유는 앞 표가 전체 학습, 뒤 표가 10% 학습 조건이기 때문입니다. 두 표에서 Aurora의 10% 학습 MSE는 0.265입니다. (출처: [표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 20~21](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=38))

### 📖 **Chapter E: Related Works**

부록의 마지막 장은 경제·교통·보건·기상·에너지에 걸친 시계열 분석 과제를 소개합니다. 예측 외에도 이상 탐지, 분류, 결측값 복원, 불규칙하게 관측된 자료의 예측과 움직임 예측이 포함됩니다. 이어 합성곱·순환 신경망으로 시간 관계를 표현하는 연구, 트랜스포머로 시점 사이의 의존성을 학습하는 연구, 비교적 단순한 다층 신경망을 쓰는 연구, 시간적 특성을 손실함수에 반영하는 연구를 차례로 정리합니다. Aurora가 실제로 평가한 범위는 이 가운데 미래 관측값을 예측하는 과제입니다. (출처: [부록 E](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=39))

## 실험 결과 심층 분석

### 평균 27.0%는 무엇을 평균한 값일까요?

TimeMMD 표 1의 아홉 분야는 MSE의 크기가 크게 다릅니다. 예를 들어 제로샷 Aurora의 무역수지 MSE는 0.033, 재난·긴급 지원금(Security) MSE는 72.475입니다. 이 숫자를 곧바로 더하면 큰 값이 합계에 큰 영향을 줍니다. 아래 그림에서는 각 분야에서 Sundial의 MSE를 분모로 놓고 두 모델의 차이를 비율로 계산했습니다. (출처: [표 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 7](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22))

![제로샷 MSE 감소율은 무역수지에서 88.7%, 교통에서 40.6%이며 재난·긴급 지원금에서는 오히려 2.9% 증가합니다.]({{ '/img/reviews/2026/aurora-multimodal-forecasting/mse-by-domain.svg' | relative_url }})

TimeMMD의 분야별 제로샷 MSE 감소율입니다. 리뷰어가 분야별 평균값에서 계산해 그렸습니다. (출처: [표 1, PDF 8쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8) · [표 12, PDF 25쪽](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=25))
{: .caption}

무역수지는 $`(0.291-0.033)/0.291`$이므로 약 88.7% 감소합니다. 재난·긴급 지원금은 70.441에서 72.475로 약 2.9% 증가합니다. 이렇게 계산한 아홉 비율에 같은 가중치를 주면 감소율 평균이 약 26.99%로, 저자들이 보고한 27.0%와 일치합니다. 교통량과 무역수지에서는 평균보다 차이가 크고, 휘발유 가격(Energy)에서는 차이가 6.2%입니다. (출처: [표 1의 제로샷 평균값](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=8))

### 어느 실험이 텍스트의 효과를 보여 줄까요?

제로샷 모델끼리의 비교에는 모델 구조와 사전학습 자료의 차이까지 포함됩니다. Aurora 안에서 글을 더했을 때의 차이를 보려면 표 18의 **시간과 이미지를 함께 쓴 열**에서 **세 입력을 모두 쓴 열**로 이동하면 됩니다. 교통의 MSE는 0.198에서 0.161로, 기후는 1.228에서 0.865로 낮아집니다. 같은 표에서 기후는 시간과 글을 함께 썼을 때 1.167이므로 이 분야에서는 글만 더한 쪽이 이미지만 더한 쪽보다 오차가 작습니다. (출처: [표 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37))

### 예측 분포와 실험 결과의 신뢰도

ProbTS의 Weather에서 Aurora와 Sundial의 CRPS는 각각 0.070과 0.087이고, Electricity에서는 0.085와 0.081입니다. 분포를 평가해도 데이터셋에 따라 순서가 바뀝니다. 부록 그림의 80% 구간은 개별 시계열의 미래 예측에 붙습니다. 모델 간 평균 성능 차이에 대한 유의성 검정과 신뢰구간은 논문에 보고되지 않았습니다. (출처: [표 3](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=9) · [식 28](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=23) · [그림 15](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=33))

재현할 때 확인할 조건으로는 데이터 분할, 예측 시작점의 간격, 과거 토큰 수, 마지막 배치 포함 여부, 분포를 근사하는 표본 수가 있습니다. 여기서 확인한 값은 저자들의 실험표와 그 표에서 직접 계산한 비율입니다. 모델을 다시 학습해 얻은 측정치는 포함하지 않았습니다. (출처: [표 7과 부록 A.4](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=22) · [부록 A.5](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=23))

## 기술적 함의와 응용

이 연구에서 실무적으로 눈여겨볼 부분은 보조 정보의 출처입니다. 도로 교통량을 예측할 때 관측값을 주기별로 쌓은 이미지는 출퇴근 패턴이 반복되는 모습을 보여 줄 수 있습니다. 사고 보고서는 특정 구간의 교통량이 평소와 달라진 배경을 알려 줄 수 있습니다. 같은 수열을 다른 형태로 표현하는 일과 외부에서 사건 정보를 얻는 일이 예측에 각각 어떤 도움을 주는지 나누어 볼 수 있습니다. (출처: [그림 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=2) · [그림 8](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=20) · [표 18](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=37))

제 해석으로는 Aurora의 설계를 가장 잘 드러내는 질문은 두 가지입니다. **과거의 어느 구간을 다시 참고할 것인가? 미래를 그리기 시작할 때 어떤 모양에서 출발할 것인가?** 전자는 시간 토큰 사이의 어텐션에, 후자는 원형을 섞어 만든 초기 분포에 반영됩니다. 같은 문맥을 두 결정에 활용하되 생성할 때마다 잡음을 달리하는 구조가, 하나의 과거에서 여러 미래를 예측하는 Aurora의 핵심입니다. (출처: [식 15~16](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=6) · [식 24~25](https://proceedings.iclr.cc/paper_files/paper/2026/file/a8e18adf6489fd3a27417d128660eaa9-Paper-Conference.pdf#page=7))
