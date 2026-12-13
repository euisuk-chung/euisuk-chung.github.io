---
type: "Paper Review"
title: "[Paper Review] Universal Brain Model — 서로 다른 다섯 뇌 신호를 한 모델이 읽는 법"
description: "Universal Brain Model이 다섯 기록 장치에 하나의 인코더를 공유하는 방법과 NeuralBench의 점수, 데이터 분할, 공개 가중치가 뜻하는 범위를 살펴봅니다."
date: "2026-12-13"
tags:
  - "Paper Review"
  - "Transformer"
  - "시계열"
  - "딥러닝"
resource: "https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf"
generated:
  by: "process:blog-review"
  at: "2026-12-13T22:02:21+09:00"
sources:
  - id: "github-paper:facebookresearch/universal-brain/paper/universal_brain_model.pdf"
    resource: "https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf"
    title: "Universal Brain Model: a unified architecture to scale with human brain activity"
  - id: "repo:facebookresearch/universal-brain"
    resource: "https://github.com/facebookresearch/universal-brain/tree/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed"
    title: "Universal Brain Model source code"
  - id: "facebookresearch:neuralbench"
    resource: "https://facebookresearch.github.io/neuroai/stable/neuralbench/"
    title: "NeuralBench benchmark documentation"
status: "stable"
year: "2026"
analyzed_at: "2026-12-13T22:02:21+09:00"
source_document_sha256: "7719f454614eb0ce5547ea691ca3a7163a29a3cee65a5f09e368f7b6b6357e51"
source_id: "github-paper:facebookresearch/universal-brain/paper/universal_brain_model.pdf"
source_revision: "github-pdf-8bb91c7dfe6336eb3839436aee4568d4b9bad0ed"
source_title: "Universal Brain Model: a unified architecture to scale with human brain activity"
source_type: "paper"
source_url: "https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf"
visual_sources:
  - path: "/img/reviews/2026/universal-brain-model-review/universal-brain-training-flow.svg"
    kind: "reviewer-diagram"
    source_url: "https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3"
    caption: "장치별 토크나이저와 공통 인코더가 사전학습과 과제 적응에서 어떻게 이어지는지 정리한 리뷰어 도식입니다. 원문 그림 2a, PDF 3–4쪽 및 구현을 참고했습니다."
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/_g5aN8M_JCc"
    title="논문 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=_g5aN8M_JCc">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 논문 개요와 전체 구조

같은 사람이 같은 이야기를 듣더라도, 두피에 붙인 EEG 전극과 fMRI 스캐너가 내놓는 기록은 다릅니다. EEG에서는 전압이 빠르게 변하고, fMRI에서는 뇌 부위별로 혈액 산소화와 관련된 신호가 더 느리게 달라집니다. 센서의 배열도, 1초 동안 기록하는 값의 개수도 다릅니다. 지금까지는 각 장치에 맞춰 입력과 모델, 평가 방법을 따로 정하는 일이 흔했습니다. 그러면 데이터가 적은 장치로 연구할 때 다른 장치에서 축적한 기록을 활용하기가 어려워집니다. (출처: [논문 1절, PDF 2쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=2))

Hubert Banville 등 Meta FAIR 연구진과 공동 저자들은 각 장치의 신호를 서로 다른 입력층에서 처리한 뒤, 하나의 트랜스포머 인코더에서 읽게 했습니다. 학습 데이터에는 EEG, MEG, 두개강내 EEG(iEEG), fMRI, fNIRS의 약 11만 3,100시간이 들어갑니다. 다섯 장치로 넓힌 NeuralBench에서는 각 장치의 전체 점수에서 모두 1위였고, 132개 과제–장치 조합 중 73%에서 상위 3위에 들었습니다. 이 점수는 장치별로 정해진 과제와 평가 절차에서 얻은 결과입니다. 같은 연구의 부록에서 두 장치의 동시 기록을 함께 넣은 별도 평가에서는 세 데이터셋 중 EEG와 fNIRS를 측정한 암산 과제에서만 더 좋은 단일 장치보다 점수가 올랐습니다. (출처: [논문 그림 2, PDF 3쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [논문 4절, PDF 11쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=11), [부록 B.5, PDF 52쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=52))

| 원문 순서 | 읽을 내용 |
| --- | --- |
| 1. Introduction | 장치별 데이터·모델·평가의 분절 |
| 2. Methods | NeuralBench, 장치별 토큰과 공통 인코더, 사전학습 데이터 |
| 3. Results | 장치별 성능, 스케일링과 절제 실험, 다섯 응용 예, 표현의 해석 |
| 4. Discussion | 스케일링, 모델과 평가의 한계, 연구 활용과 공개 범위 |
| A. Supplementary Methods | 평가 프로토콜, 비교 모델, 데이터, 학습 설정, 모델 카드, 세부 응용 |
| B. Supplementary Results | 과제별 수치, 절제, 크기, 강건성, 장치 간 전이, 진동 정보, 평가 민감도 |
| C. Supplementary Discussion | 관련 연구와 평가 절차의 한계 |

(출처: [커밋 고정 논문 PDF](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf))

## 핵심 기여와 혁신성

연구진은 장치에 맞는 신호 변환과 여러 장치가 공유할 수 있는 표현 학습을 분리했습니다. EEG·MEG·iEEG는 채널이나 전극 접점의 짧은 기록을 합성곱으로 변환합니다. fMRI의 영역이나 fNIRS의 광원–검출기 쌍은 각각에 맞는 선형 변환을 거칩니다. 이후 토큰에 기록 위치와 시각을 더하고 같은 인코더를 적용합니다. 특정 장치의 신호가 적어도 공유 인코더는 다른 장치의 학습 배치에서도 업데이트됩니다. (출처: [논문 2절, PDF 3–4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3))

학습에는 두 신호가 함께 쓰입니다. 첫째, 뇌 기록 대부분을 가리고 남은 부분으로 가린 기록을 예측합니다. 둘째, 일부 기록에서 실험 참가자가 보거나 들은 자극의 특징을 뇌 기록으로부터 예측합니다. 효과를 분리한 절제 실험에서 사전학습은 전체 장치에서 점수를 올렸고, 자극 예측을 더했을 때는 MEG와 fMRI에서 95% 구간이 0을 벗어났습니다. 다섯 장치 공동 사전학습을 장치별 사전학습과 비교했을 때는 MEG와 iEEG의 차이가 뚜렷했습니다. 비교에는 같은 크기·학습 단계와 단일 장치 쪽에 공동 학습의 5분의 1 배치가 사용됐습니다. (출처: [그림 4, PDF 6쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=6), [부록 B.2, PDF 50쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

## 기술적 세부사항

### 토큰에 기록 위치와 시간을 담는 법

논문의 입력 표현을 기호로 옮기면 다음과 같습니다. $`m`$은 기록 장치, $`x_{m,i}`$는 그 장치의 한 공간 단위에서 잘라낸 신호, $`i`$는 패치 번호입니다. $`E_m`$은 장치별 입력층입니다. $`\mathbf r_i`$는 공통 MNI 좌표계의 3차원 위치이며 고정 푸리에 특징 $`\phi`$로 변환합니다. $`t_i`$는 기록 창 시작에서 패치 중심까지의 초이며 사인파 시간 임베딩 $`\psi`$를 붙입니다. $`\mathbf e_m`$은 학습된 장치 임베딩이고, $`\mathbf a_{m,i}`$는 알려진 경우에만 쓰는 센서 종류·방향·해부학적 영역 등의 추가 정보입니다. 같은 시각의 토큰에 공통 시간 기준을 쓰면서 기록 장치와 측정 위치도 구분할 수 있습니다. (출처: [논문 2절, PDF 3–4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [부록 A.4, PDF 40쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=40))

```math
\begin{aligned}
\mathbf z_{m,i} &= E_m(x_{m,i})+\phi(\mathbf r_i)+\psi(t_i)\\
&\quad+\mathbf e_m+\mathbf a_{m,i}
\end{aligned}
```

| 장치 | 측정하는 것 | 사전학습에서 토큰을 만드는 단위 |
| --- | --- | --- |
| EEG | 두피 전극에 나타나는 전위 | 채널 하나의 0.5초, 합성곱 |
| MEG | 머리 주변의 자기장 | 센서 하나의 0.5초, 합성곱 |
| iEEG | 두개강 안 전극에서 기록한 전위 | 접점 하나의 0.5초, 합성곱 |
| fMRI | 혈액 산소화 수준에 민감한 BOLD 신호 | 피질 영역이나 피질하 구획 하나의 2초, 영역별 투영과 공통 투영 |
| fNIRS | 빛으로 추정한 산소화·탈산소화 헤모글로빈 농도 변화 | 광원–검출기 쌍 하나의 2초, 선형 투영 |

(출처: [논문 그림 2, PDF 3쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [부록 A.4와 표 S5, PDF 40–42쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=40))

![장치별 입력층에서 기록 위치와 시간을 담은 토큰을 만들고, 사전학습의 공통 인코더와 디코더 및 평가의 과제별 헤드로 이어지는 흐름]({{ '/img/reviews/2026/universal-brain-model-review/universal-brain-training-flow.svg' | relative_url }})

하나의 기록 창을 장치에 맞춰 토큰화한 뒤, 사전학습에서는 가린 신호와 자극 특징을 예측하고 평가에서는 과제별 헤드가 토큰을 읽습니다. 원문 그림 2a와 공개 설정을 참고해 다시 그린 리뷰어 도식입니다. (출처: [논문 그림 2a, PDF 3–4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [장치·자극 마스킹 설정 코드](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/launch.py#L308-L335))
{: .caption}

가령 연구 설정의 EEG 기록을 200 Hz로 읽는다면, 채널 하나의 0.5초 패치는 100개 샘플입니다. 8초 창에 64개 채널을 고르면 최대 1,024개의 뇌 토큰이 생깁니다. 학습 시 75%를 가리므로 이 예에서 인코더가 읽는 뇌 토큰은 256개입니다. 이 사전학습 입력은 장치 하나의 기록 창입니다. 디코더는 인코더의 표현을 써서 가려진 위치의 예측을 만듭니다. fMRI와 fNIRS는 16초 창을 2초씩 나누며, 자극과의 정렬에는 혈류 반응을 고려한 5초 지연을 사용합니다. (출처: [논문 2절, PDF 3–4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [부록 A.4와 표 S5, PDF 40–42쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=40))

가려진 구간의 정답도 장치에 따라 다릅니다. EEG·MEG·iEEG·fNIRS는 표준화한 패치를 잔차 벡터 양자화로 4단계의 코드에 대응시키고, 각 코드의 분류 손실을 계산합니다. 첫 단계가 설명하고 남긴 오차를 다음 단계가 다시 근사하는 방식입니다. 단계별 코드북은 512개 항목이며 iEEG만 2,048개입니다. fMRI와 iEEG에서는 패치를 평균제곱오차로도 복원합니다. 패치를 표준화하면 크기 정보가 빠지므로 로그 표준편차를 따로 예측하고, fMRI에서는 평균도 예측합니다. 글·음성·이미지 및 영상 프레임이 있는 경우 고정된 Llama-3.2-3B, w2v-BERT 2.0, DINOv2-L이 뽑은 특징을 50ms 단위로 붙이며, 이 자극 토큰은 전부 가린 채 회귀 목표로만 사용합니다. (출처: [논문 2절, PDF 4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=4), [부록 A.4 및 표 S5, PDF 40–42쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=40))

### 서로 다른 지표를 장치 안에서 합치는 법

NeuralBench의 검색 과제는 테스트 창 $`i`$의 예측을 자극 후보 $`M`$개와 비교합니다. 코사인 유사도로 정렬했을 때 실제 자극의 순위가 $`r_i`$라면, 참 자극보다 뒤에 놓인 오답의 비율이 $`1-(r_i-1)/(M-1)`$입니다. 이를 테스트 창 $`N`$개에서 평균한 것이 식 S2의 검색 AUC입니다. 후보 100개 중 정답이 11위라면 해당 창의 기여는 $`89/99`$입니다. 이 지표의 무작위 기준은 0.5이고, 사례 실험 그림 5a의 100장 중 top-1 적중률은 무작위 기준이 1%인 별도 지표입니다. (출처: [부록 A.1.5 식 S2, PDF 32쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=32), [논문 그림 5a, PDF 8쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=8))

```math
\mathrm{AUC}
=\frac{1}{N}\sum_{i=1}^{N}
\left(1-\frac{r_i-1}{M-1}\right)
```

과제 점수 $`s`$는 세 시드에서 평균한 원래 지표입니다. 연구진은 더미 예측기의 점수 $`s_{\mathrm{dummy}}`$를 0, 해당 지표의 완벽한 점수 $`s_{\mathrm{perfect}}`$를 1로 놓고 식 S3으로 바꿉니다. $`\mathrm{clip}`$은 결과를 0과 1 사이로 제한합니다. 예를 들어 완벽이 1, 더미 기준이 0.50인 과제에서 0.70을 얻으면 보고 눈금으로 40점입니다. 장치별 점수는 같은 범주의 과제를 먼저 평균하고 범주를 다시 균등 평균해 100점 눈금에 놓습니다. 따라서 EEG와 fMRI의 점수 차이를 장치의 우열로 읽을 수 없습니다. 그림 1의 **각 과제 최고 모델 대비 비율**도 이 절대 점수와 구분해야 합니다. (출처: [논문 그림 1, PDF 1쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=1), [부록 A.1.6 식 S3, PDF 32쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=32))

```math
\widetilde s
=\mathrm{clip}\left(
  \frac{s-s_{\mathrm{dummy}}}{s_{\mathrm{perfect}}-s_{\mathrm{dummy}}},
  0,1
\right)
```

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

서론은 장치마다 관찰할 수 있는 현상이 다르다는 점에서 출발합니다. EEG·MEG는 밀리초 변화, fMRI는 초 단위의 혈류 반응을 읽으며, iEEG는 직접 삽입한 전극 주변을 기록합니다. 장치마다 기록 방식이 다르면 연구 데이터와 모델이 나뉘기 쉽습니다. 논문은 특히 기록이 적은 MEG와 fNIRS에서 이미 모인 다른 장치의 데이터를 활용하기 어렵다는 문제를 짚습니다. 이미지·언어·행동 같은 실험 정보도 기존 모델들의 사전학습에는 자주 쓰이지 않았습니다. (출처: [논문 1절, PDF 2쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=2))

평가에서도 모델마다 데이터와 읽기 헤드가 다르면, 성능 차이가 사전학습 덕분인지 확인하기 어렵습니다. 저자들은 EEG에서 시작한 NeuralBench를 다섯 장치로 확장하는 동시에, 조건을 공유하는 장치별 평가에 하나의 공동 사전학습 인코더를 넣습니다. 이렇게 두 문제를 같이 다루므로 이후 결과에서는 공동 학습의 효과와 평가 방식의 영향을 따로 비교할 수 있습니다. (출처: [논문 1–2절, PDF 2쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=2))

### 📖 **Chapter 2: Methods**

**Benchmark.** 발표 당시 핵심 평가 묶음은 공개 데이터셋 99개와 참가자 약 1만 5,200명을 포함합니다. 중복을 제거한 과제는 74개이며 같은 과제를 여러 장치에서 평가한 경우를 각각 세면 132개입니다. 장치별 집계에 쓰이는 범주는 시각, 청각·언어, 운동, 집행 기능, 상태, 임상, 개인 특성 일곱 가지입니다. 별도의 Signal 범주에는 아티팩트와 동시 기록 등 신호 자체의 속성을 예측하는 과제가 들어갑니다. 이 범주는 논문에 보고되지만 132개와 장치별 전체 점수에서는 제외됩니다. (출처: [논문 2절 및 그림 2b, PDF 2–3쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=2), [부록 A.1.1, PDF 29쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=29))

비교모델 60개는 파운데이션 모델 40개와 과제 특화 모델 20개로 구성되며, 수작업 특징 기반 비교군도 따로 둡니다. 사전학습 모델의 읽기 방식은 동결 인코더의 선형·어텐션 프로브, 어텐션 프로브와 LoRA, 어텐션 프로브와 전체 파인튜닝 네 가지입니다. 프로브는 인코더 표현에서 과제의 답을 읽는 작은 모델입니다. 어텐션 프로브는 토큰별 가중치를 학습해 특정 채널과 시점에 있는 신호를 살립니다. LoRA와 전체 조정에서는 처음 3에포크 동안 어텐션 프로브부터 학습한 뒤 인코더를 부분 또는 전체 조정합니다. (출처: [논문 2절 및 그림 2b, PDF 2–3쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [부록 A.1.7, PDF 33쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=33))

**Architecture.** 각 사전학습 입력은 한 장치에서 얻은 창입니다. 장치별 토크나이저를 지난 창은 같은 너비의 토큰으로 표현되며, 공통 좌표와 시간 정보를 갖습니다. 인코더는 가려지지 않은 뇌 토큰을 읽고, 4층 공유 디코더는 가려진 신호와 조건에 따라 자극 특징을 예측합니다. 이때 다른 장치가 정확히 같은 시각에 무슨 신호를 냈는지 맞춰 보도록 학습하지 않습니다. 이 차이는 동시 두 장치를 받아들이는 부록 결과의 해석에도 중요합니다. (출처: [논문 2절, PDF 3–4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [부록 B.5, PDF 52쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=52))

**Pretraining data.** 사전학습 코퍼스의 기록 시간은 iEEG 61,100시간, EEG 42,300시간, fMRI 6,500시간, MEG 1,600시간, fNIRS 1,500시간입니다. 세부 값은 반올림되며 전체는 약 113,100시간으로 보고됩니다. 데이터는 526개 공개 연구에서 왔고 참가자 약 38,100명은 연구별 인원수를 합한 값입니다. 훈련 배치에 뽑히는 창 비율은 달랐습니다. 자극 유무를 포함한 장치별 풀에 시간의 4제곱근에 비례해 기회를 주고, 풀 안에서 연구를 다시 뽑아 EEG·MEG·iEEG·fMRI·fNIRS 비중을 약 29·15·30·17·9%로 맞췄습니다. 이 표본 구성은 장치별 손실 가중치에도 반영됩니다. (출처: [논문 2절, PDF 4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=4), [부록 A.4–A.5, PDF 41–43쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=41))

평가 과제–장치 조합의 95개에 대해서는 해당 데이터셋 전체를 사전학습에서 제외했습니다. 나머지 37개에는 벤치마크와 같은 데이터셋의 사전학습 기록이 남지만 검증·테스트에 쓰는 기록은 통제했습니다. 부록은 과제별로 참가자나 자극을 분리하고 테스트 자극 주변 구간까지 제외하는 절차를 밝힙니다. 이 차이를 기록하기 위해 과제별 결과 그림에 사전학습과 데이터셋이 겹치는 막대를 빗금으로 표시합니다. (출처: [논문 2절, PDF 4쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=4), [부록 A.4 및 C.2, PDF 41·59쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=41))

### 📖 **Chapter 3: Results**

#### 3.1 Performance across devices

전체 파인튜닝 기준으로 다섯 장치에서 1위를 기록했습니다. iEEG에서는 2위와 11.2점 차이고 MEG에서는 1.8점 차이라 장치별 차이의 크기는 다릅니다. 범주와 장치를 짝지은 35개 칸 중 24개 1위는 전 비교군을 포함했을 때입니다. 그림 3c처럼 수작업 특징을 제외하고 장치별 과제 특화 모델을 최고 모델 하나로 대표하면 25개 칸입니다. 시각·청각 및 언어·운동·집행 기능의 86개 조합 중 52개에서 1위였던 데 비해 임상·개인 특성의 28개 조합에서는 6개였습니다. (출처: [논문 3.1절 및 그림 3, PDF 4–6쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=4))

| NeuralBench | Universal Brain Model large | 2위 | 점수 차이 |
| --- | ---: | --- | ---: |
| EEG v2.0 | 46.9 | NeuroRVQ 44.2 | +2.7 |
| MEG v1.0 | 38.5 | REVE 36.7 | +1.8 |
| iEEG v1.0 | 43.5 | PopT 32.3 | +11.2 |
| fMRI v1.0 | 52.9 | CortexMAE-F 50.5 | +2.4 |
| fNIRS v1.0 | 36.1 | GeoNIRS 30.3 | +5.8 |

그림 3a의 전체 파인튜닝 점수를 옮겼습니다. 각 수치는 과제별 지표를 더미 0·완벽 100으로 환산해 합친 장치별 점수이며, 시드 3개의 평균입니다. 마지막 열은 두 점수의 단순 차이입니다. (출처: [그림 3a, PDF 5쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=5))

읽기 헤드를 선형 프로브로 바꾸면 여러 파운데이션 모델이 전체 조정 점수의 절반도 유지하지 못했습니다. 연구진은 같은 비교에서 LoRA가 전체 조정 점수의 95–100%, 동결 인코더의 어텐션 프로브가 70–90%를 유지했다고 보고합니다. EEG와 MEG에서는 선형 프로브로 정한 다른 파운데이션 모델의 순위와 전체 조정 순위의 Kendall $`\tau`$가 각각 0.10과 0.07입니다. 선형 탐침 결과는 뇌 신호 표현에 들어 있는 정보뿐 아니라 그 정보를 얼마나 단순한 형태로 꺼낼 수 있는지도 반영합니다. (출처: [논문 3.1절 및 그림 3d, PDF 5–6쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=6))

#### 3.2 Scaling and ablations of Universal Brain Model

**스케일링.** 다섯 크기(인코더 160만–3억 800만 파라미터)를 같은 창 수와 9만 학습 단계에서 비교했습니다. 크기당 사전학습은 1회입니다. 다섯 장치에서 연산량이 늘 때 검증 손실이 감소했고, 학습 끝점에 맞춘 멱법칙의 $`R^2`$는 EEG 0.95에서 fMRI 0.996 사이였습니다. 모델 다섯 크기의 검증 손실과 다운스트림 점수 순위 상관은 EEG·MEG·fMRI에서 Spearman $`\rho=-1`$, iEEG·fNIRS에서 $`-0.9`$였습니다. 작은 표본에서 관찰한 범위의 관계이며, 비교 리더보드의 large는 이 실험과 별도로 39만 6천 단계까지 더 학습했습니다. (출처: [논문 3.2절 및 그림 4, PDF 6–7쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=7), [부록 B.3, PDF 50쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

**사전학습·자극·공동 학습.** 같은 구조를 과제별로 처음부터 학습시킨 경우와 비교하면, 사전학습 모델은 132개 조합 중 112개에서 더 높은 점수를 얻었습니다. 차이는 장치별 평균에서 모두 95% 구간이 0을 벗어났습니다. 자극은 기록 시간으로 약 3%에 있었고 재표집 후 창의 약 25%에 걸쳤습니다. 같은 예산으로 자극 예측을 추가했을 때 132개 중 77개가 개선됐고, 장치별 집계에서는 MEG +2.4점과 fMRI +1.9점이 뚜렷했습니다. (출처: [논문 3.2절, PDF 7쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=7), [부록 B.2, PDF 50쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

공동 사전학습을 장치 하나만 쓴 경우와 비교하자 MEG +2.9점과 iEEG +1.4점의 95% 구간이 0을 벗어났고 fMRI는 −0.3점으로 구간이 0을 포함했습니다. 연구진은 EEG와 MEG가 대체로 같은 신경 활동원에서 정보를 얻는다는 점을 들어, MEG가 더 풍부한 EEG 자료의 표현을 활용했을 가능성을 언급합니다. 이 실험은 어떤 다른 장치가 기여했는지 하나씩 제거해 밝히지는 않습니다. (출처: [논문 3.2절, PDF 7쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=7), [부록 B.2, PDF 50쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

#### 3.3 구체적인 과제에서 확인한 성능

아래 다섯 실험은 전체 리더보드와 다른 질문을 묻습니다. 앞에서는 여러 과제의 집계 순위를 비교했고, 여기서는 각 과제에 맞춰 만든 모델이나 특징을 같은 실험 안에서 비교합니다. (출처: [논문 3.3절과 그림 5, PDF 7–9쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=8))

| 과제와 평가 범위 | UBM | 비교군 |
| --- | ---: | --- |
| EEG에서 본 이미지 찾기, 100장 중 1위 정답률 | 6.6% | NeuroRVQ 5.2% |
| MEG에서 본 이미지 찾기, 같은 지표 | 5.4% | Brain-OF 3.7% |
| fMRI에서 본 이미지 찾기, 같은 지표 | 15.9% | CortexMAE-F 13.8% |
| MEG로 키보드 입력 판별, 23명의 문자 정확도 중앙값 | 0.71 | Brain2Qwerty v1 0.63 |
| ECoG로 악력 추적, 16명 기록에서 측정값과의 Pearson 상관 | 0.65 | 주파수 대역 파워와 ridge 회귀 0.39 |
| 수면 EEG에서 단계 판별, 시험 기록 31밤의 균형 정확도 | 0.79 | 로그 대역 파워에 같은 선형 분류기 적용 0.69 |

이미지 실험은 뇌 신호에서 DINOv2 이미지 특징을 예측하고, 시험 후보 100장에서 가장 가까운 이미지를 고릅니다. 무작위로 1위를 고를 때의 정확도는 1%입니다. 세 장치 모두 이전 비교군보다 높았지만 절대 적중률은 표에 나온 범위였습니다. 문자 실험에서는 건강한 참가자가 실제 키보드를 사용했고, 두 모델은 같은 학습 자료와 Llama-3.2-3B 후처리를 썼습니다. 이 비교에서는 UBM이 Brain2Qwerty의 문장 헤드를 재사용합니다. 수면 단계 실험에서는 UBM 인코더를 고정하고 선형 분류기만 학습했습니다. (출처: [논문 3.3절, PDF 8–9쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=9), [부록 A.6, PDF 44쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=44))

뇌전증 발작 검출은 후향 분석입니다. 개발 세트에서 시간당 오경보 1회를 기준으로 임계값을 정하고 평가 환자 43명에 적용했습니다. 그중 발작이 있었던 34명의 환자별 검출률을 비교할 때 UBM이 평균 75%, SeizureTransformer가 60%였습니다(Wilcoxon $`p=0.03`$). 임계값을 평가 데이터에서 다시 고르면 76%와 69%($`p=0.27`$), 사전학습 자료에 없던 환자 9명에서는 82%와 46%($`p=0.08`$)였고, 이 두 차이는 유의하지 않았습니다. 이 모델의 헤드는 각 시점 전후의 정보를 함께 읽으므로 연구 결과는 이미 수집된 기록을 다룬 범위로 해석해야 합니다. (출처: [논문 3.3절, PDF 9쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=9), [부록 A.6, PDF 44쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=44))

#### 3.4 무엇이 표현에 남는가

이야기를 듣는 MEG 기록 48건을 평균한 뒤 음성 특징의 첫 번째 주성분을 비교한 결과 Pearson $`r=0.87`$이었습니다. 영화를 본 fMRI 참가자 48명에서 같은 방식으로 비교한 값은 이미지 특징 $`r=0.84`$, 음성 특징 $`r=0.97`$입니다. 주성분은 수많은 특징 중 변화가 가장 큰 한 방향이고, 기록을 평균해 구한 수치입니다. 그림 6은 그 방향의 시간 변화가 얼마나 비슷했는지 보여 줍니다. (출처: [논문 3.4절과 그림 6a, PDF 9–10쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=10))

채널을 75% 가린 뒤 세 대표 시점의 공간 지도를 비교하면 MEG는 $`r=0.85\text{–}0.89`$, fMRI는 $`r=0.70\text{–}0.92`$였습니다. fMRI의 영역별 복원에서는 시각 피질이 높았고($`r`$ 최고 0.72), 안와전두피질·내측 측두엽·피질하 영역은 0.03–0.17이었습니다. 가림 비율 50%, 75%, 90%에서 가장 가까운 관측 채널 세 개로 보간한 값과도 비교했습니다. 그림 6d의 두 장치와 세 가림 비율, 총 여섯 조건에서 모델이 앞섰습니다. (출처: [논문 3.4절과 그림 6b–d, PDF 9–10쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=10))

그림 7은 다른 검사를 합니다. EEG·MEG·iEEG·fMRI에서 세 과제씩 골라 원시 신호 또는 동결 인코더의 토큰에 같은 ridge 회귀를 붙였습니다. 공간별 예측 성능 지도의 순위 상관 중앙값은 0.69, 시간별 예측 곡선의 상관 중앙값은 0.93이었습니다. 공간과 시간을 모두 사용한 판독에서는 12개 과제 중 10개에서 토큰 판독이 원시 신호 판독을 유의하게 앞섰습니다. 일부 운동 fMRI 과제에서 강한 영역이 더 넓게 나타났고, 저자들은 iEEG 운동 과제에서 고주파 대역의 파워가 토큰에 남는다는 것을 추가 검사했습니다. (출처: [논문 3.4절과 그림 7, PDF 10–11쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=11), [부록 B.6, PDF 52–54쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=52))

### 📖 **Chapter 4: Discussion**

**스케일과 자극 주석.** 서로 다른 기존 모델들을 나란히 놓으면 모델이 크다고 높은 점수를 얻는 경향은 약했습니다. 저자들은 UBM 계열 안에서 학습 레시피를 고정하고 크기를 바꿨을 때 관찰한 경향을 별개로 봅니다. 자극을 예측하는 사전학습의 장치별 효과도 달랐습니다. 이에 저자들은 수집량과 함께 무슨 자극을 언제 제시했는지 잘 기록한 데이터의 가치를 강조합니다. (출처: [논문 4절, PDF 11–12쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=12))

**모델과 평가의 범위.** 사전학습 범위는 공개된 사람의 기록입니다. 동물 자료, 칼슘 영상, 단일 뉴런의 스파이크 데이터는 포함하지 않았습니다. 저자는 구조 MRI, 심전도와 임상 점수 등 추가 자료를 후속 방향으로 제안합니다. 벤치마크에서는 뇌–컴퓨터 인터페이스 과제에 비해 기억 과제가 드물고, MEG·fNIRS에 공개 자료가 상대적으로 적습니다. 특히 개인 단위 진단의 작은 시험 집단과 우연 수준에 가까운 점수 때문에 순위를 가리기 어렵습니다. 더 큰 코호트와 비공개 시험 세트가 필요한 이유입니다. (출처: [논문 4절, PDF 12쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=12))

**연구 적용과 공개 범위.** 저자들은 전문 모델의 판독 헤드를 공통 인코더와 조합하는 방향을 제안하며, 그 예로 Brain2Qwerty 헤드를 재사용했습니다. GitHub의 코드는 MIT 라이선스이고, v0.1 학습 가중치는 공개 허용이 확인된 하위 데이터로 학습한 xtiny·tiny·small·base 네 가지가 CC BY-NC 4.0으로 배포됐습니다. 각각의 인코더는 160만·530만·2,100만·8,500만 파라미터입니다. 주 결과의 large는 인코더 3억 800만, 장치 입력 투사층을 포함하면 3억 5,400만으로, 공개 4종에 들어 있지 않습니다. 모델 카드가 밝힌 large의 학습 비용은 H100 8장으로 약 73시간, 합계 약 590 GPU-시간입니다. (출처: [논문 4절, PDF 12쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=12), [부록 A.5 모델 카드, PDF 43쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=43), [공개 체크포인트 목록](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/README.md#L29-L45), [프로젝트 라이선스](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/README.md#L168-L170))

### 📖 **Appendix A: Supplementary Methods**

#### A.1 NeuralBench 설계와 실험 절차

**과제·Extended·Lite.** 각 과제의 설정이 데이터셋, 전처리, 분할, 목표, 손실과 평가지표를 고정합니다. 일곱 평가 범주 외에 인공물·해부·동시 기록을 모은 Signal 실험 다섯 개는 별도로 보고하고 집계에서 제외합니다. Extended가 같은 과제를 여러 데이터셋에서 비교하는 데 쓰인다면, Lite는 모델 비교를 빨리 반복하려고 각 범주에서 대표 데이터셋 하나씩을 택합니다. EEG·MEG·iEEG·fMRI는 각 일곱 개를 갖습니다. fNIRS는 전체 평가 비용이 낮아 별도 Lite가 없습니다. (출처: [부록 A.1.1–A.1.3, PDF 29–31쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=29))

**과제 채택과 시드 신뢰도.** 촬영 환경, 조건이 제시된 순서, 참가자 움직임이나 같은 자극으로 정답을 알아낼 수 있는 과제는 통제 실험을 거칩니다. 또 표준 적응 방식 AP-FT에서 시드를 바꿔도 모델 간의 차이가 일관적인지 확인합니다. 원문 식 S1에서 $`k`$는 시드 수입니다. 식은 모델 간 평균제곱 $`\mathrm{MS}_{\mathrm{between}}`$에서 모델 내 시드 간 평균제곱 $`\mathrm{MS}_{\mathrm{within}}`$를 뺀 뒤 모델 간 값으로 나눕니다. 결과가 0.75 이상인 주 데이터셋만 과제를 대표할 수 있습니다. 분자에서 시드가 만든 변동을 빼므로 모델끼리 비슷하고 각 모델 안의 변동이 크면 신뢰도가 낮아집니다. (출처: [부록 A.1.2, PDF 30쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=30))

```math
\mathrm{ICC}(1,k)=
\frac{\mathrm{MS}_{\mathrm{between}}-\mathrm{MS}_{\mathrm{within}}}
{\mathrm{MS}_{\mathrm{between}}}
```

**분할·지표·집계·적응.** 원 데이터가 제공한 분할, 학습에 쓰지 않은 자극, 학습에 쓰지 않은 참가자, 같은 참가자의 별도 세션이나 기록 후반부를 과제에 맞춰 구분합니다. 세 시드는 가중치 초기화와 드롭아웃만 바꾸고 데이터 순서와 분할을 고정합니다. 벤치마크 검증 세트가 조기 종료 체크포인트를 고릅니다. 분류의 균형 정확도, 다중 레이블 macro F1, 회귀의 Pearson 상관, 검색 AUC, 수면 시작 과제의 시간 오차처럼 평가 단위도 다릅니다. S3으로 점수를 맞춘 뒤 범주를 균등하게 평균하며, 재사용 실험에서는 선형 또는 어텐션 헤드를 붙여 인코더를 고정하거나 함께 조정합니다. (출처: [부록 A.1.4–A.1.7, PDF 31–33쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=31))

**fMRI의 혼입 요인·비용·공개.** 뇌 신호 없이 촬영 기관 정보만 써도 일부 진단을 거의 최고 모델 수준으로 맞혔습니다. ADHD 분할은 기관 안에서 레이블 수를 맞추고, 치매는 ADNI의 일부 센터를 통째로 시험에 남겼습니다. IBC 과제에서는 시행 순서가 정답을 알려주지 않도록 분할했습니다. 부록은 장치별 저장·학습 비용, EEG v2 및 MEG·iEEG·fMRI·fNIRS v1의 실험 설정도 설명합니다. 배포 도구는 NeuralFetch로 공급처에서 데이터를 받아 NeuralSet으로 전처리하고, NeuralTrain으로 학습하며, NeuralBench로 평가하도록 연결합니다. (출처: [부록 A.1.8–A.1.10, PDF 33–36쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=33), [NeuralBench 공식 문서](https://facebookresearch.github.io/neuroai/stable/neuralbench/))

#### A.2 비교 모델

저자들은 더미, 도메인별 수작업 특징, 과제 모델, 사전학습 모델의 설정을 장치별로 공개합니다. fMRI 비교군은 사전학습 때 사용했던 공간 표현을 가능한 한 유지했고, 전처리 조정도 부록에 기록했습니다. 예를 들어 볼륨을 배운 모델과 피질 표면을 배운 모델을 평가할 때 둘 다 같은 형태의 수치 배열을 강제로 받게 하지는 않았습니다. 공통점은 과제와 데이터 분할이며 입력 전처리까지 동일하다고 해석하면 비교 설정을 놓치게 됩니다. (출처: [부록 A.1.8·A.2, PDF 33–34쪽·36–39쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=36))

#### A.3 데이터 출처

NeuralBench 과제별 데이터셋·공급처를 별도로 정리하고, 사전학습에서 겹치는 데이터셋과 시험 구간 제외 규칙을 A.4에서 설명합니다. 예를 들어 저자들은 Spacetop의 fMRI 기록만 사전학습에 쓰고 그 자극은 사용하지 않았다고 명시합니다. 기록이 공개됐다는 사실과 각 데이터셋의 이용 조건은 구별해서 읽어야 합니다. (출처: [부록 A.3–A.4, PDF 39–40쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=39))

#### A.4 학습 레시피와 공개 구현

fMRI는 피질 360곳과 피질하 47곳을 합친 407개 영역을 처리합니다. 입력과 예측 자극에는 공통 시간 격자를 쓰고, 신호 예측값의 목표는 표준화합니다. 가장 큰 비교 모델은 9,000단계까지 학습률을 올린 뒤 36만 단계에 이를 때까지 일정하게 유지했고, 마지막 3만 6천 단계에서 0으로 낮췄습니다. 계열 크기를 비교한 실험은 별도의 9만 단계 일정입니다. (출처: [부록 A.4, PDF 39–43쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=40))

고정 커밋에서 전처리기 `Processor`는 장치 설정의 추출기를 고르고 입력 `x`를 구성합니다. 장치별 설정에 위치 추출기가 있으면 채널 위치도 넘깁니다. fMRI 입력에서는 영역 위치가 설정으로 정해져 별도 채널 좌표를 넘기지 않습니다. 학습 설정의 시간 격자와 위치 구성, 장치별 마스킹은 `launch.py`에 연결돼 있습니다. 체크포인트 로더는 장치·크기에 맞는 가중치를 고른 뒤 인코더 구성을 의존 패키지 `neuraltrain[pretrain]==0.5.0`에 위임합니다. 공개 레포는 전처리와 학습·평가를 연결하는 설정과 래퍼를 제공하며, 핵심 모델 계층의 구현 경계는 그 의존 패키지까지 이어집니다. 여기서는 고정 커밋을 정적으로 읽어 연결을 확인했습니다. (출처: [전처리기](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/processor.py#L24-L102), [시간과 위치 설정](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/launch.py#L177-L195), [마스킹 설정](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/launch.py#L308-L335), [체크포인트 로더](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/checkpoints.py#L123-L137), [패키지 의존성](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/pyproject.toml#L27-L31))

#### A.5 모델 카드

모델 카드는 파라미터·학습 비용·평가 범위와 함께 공개 인간 자료를 이용할 때의 윤리적 고려를 밝힙니다. 참가자 규모는 연구별 집계라는 점에 유의해야 합니다. 공개 가중치는 연구용이며, 모델 카드는 개인에 대한 임상 진단·모니터링·의사결정이나 특성·정신 상태·건강 추론을 범위 밖으로 명시합니다. 목표 집단·장치·과제에서 검증하지 않은 사용도 범위 밖입니다. (출처: [부록 A.5, PDF 43–44쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=43))

#### A.6 타이핑과 발작 검출의 재현 조건

타이핑 실험은 훈련 84문장과 별도 시험 26문장을 구분하고, 두 모델이 함께 쓰는 언어 모델 보정 강도는 검증 문장에서 정했습니다. 발작 실험은 같은 코퍼스로 비교 모델을 다시 학습하고, 검출 후처리와 SzCORE 사건 단위 채점 규칙을 통일했습니다. UBM의 판독 헤드는 0.5초마다 앞뒤를 포함한 60초의 정보를 사용합니다. (출처: [부록 A.6, PDF 44쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=44))


### 📖 **Appendix B: Supplementary Results**

#### B.1 과제별 성적

그림 S3–S7에서는 시드 세 개 평균과 표준오차, 순위 및 사전학습 데이터 중첩을 과제별로 볼 수 있습니다. UBM이 장치 집계에서 1위여도 모든 과제를 맞히는 것은 아닙니다. 예를 들어 일부 iEEG 음소·음절 과제에서는 더미 예측과 거의 같은 점수를 얻은 모델이 여럿입니다. iEEG의 과제 분할은 참가자 외 일반화와 같은 참가자의 다른 기록 일반화를 각각 묻기도 하므로 그래프의 분할 표기가 중요합니다. (출처: [부록 B.1 및 그림 S3–S7, PDF 45–49쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=45))

#### B.2 어떤 학습 요소가 점수를 올렸나

세 절제 실험에서 다섯 장치를 평균한 변화는 사전학습 +10.4점, 자극 예측 추가 +1.6점, 공동 사전학습 +1.0점입니다. 각 실험은 서로 다른 기준 조건과 비교한 결과입니다. 특히 공동 학습은 비교 대상 장치가 본 배치 수를 맞추고 나머지 네 장치가 추가된 조건을 평가하므로, 고정된 전체 계산 예산에서 가장 좋은 데이터 조합을 찾는 실험과는 질문이 다릅니다. (출처: [논문 그림 4 및 부록 B.2, PDF 6쪽·50쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

#### B.3 같은 토큰 수를 본 모델 크기 비교

다섯 크기에 같은 코퍼스와 샘플링, 가림, 1,024개 창 배치, 9만 단계를 적용했습니다. 각 크기가 본 양은 약 9,200만 창과 940억 뇌 신호 토큰입니다. 인코더 너비에 맞춰 최대 학습률을 조정했습니다. 그림 S8에서 첫 9,000단계 이후 EEG·MEG·iEEG·fMRI는 더 큰 모델이 더 낮은 검증 손실을 유지했습니다. 크기마다 한 번 학습한 이 실험이 관찰한 데이터 효율성입니다. (출처: [부록 B.3 및 그림 S8, PDF 50–51쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=50))

#### B.4 어느 조건에서 강건했나

학습 레이블을 줄이면 UBM은 레이블 3%부터 다섯 장치에서 모두 1위였고 EEG·iEEG에서는 1%에서도 1위였습니다. 센서를 여덟 개로 줄인 경우 fMRI를 제외하고 선두였으며, MEG·iEEG에서는 두 개일 때도 선두였습니다. 잡음 수준 −18dB의 fMRI에서는 비교 기준 점수의 65%를 유지했습니다. 레이블 축소는 학습·검증에, 센서 축소와 잡음은 학습·검증·시험 모두에 적용했습니다. (출처: [부록 B.4와 그림 S9, PDF 51–52쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=51))

연구진은 EEG에 한해 깨끗한 자료에서 학습하고 시험 자료만 훼손하는 절차도 비교했습니다. −6dB 잡음에서 모델들의 점수 유지율 중앙값은 시험만 훼손했을 때 9%, 모든 분할을 훼손했을 때 48%였습니다. 8개 채널 조건은 각각 17%와 87%였습니다. 두 절차는 하위 순위도 다르게 매깁니다. 그림 S9를 읽을 때는 모델이 바뀐 종류의 입력에 적응할 기회가 있었는지 확인해야 합니다. (출처: [부록 B.4 Sweep protocol, PDF 51쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=51))

#### B.5 다른 장치의 기록 예측과 동시 입력

동시에 기록한 자료를 이용한 별도 실험에서는 iEEG에서 두피 EEG를 예측한 상관계수가 UBM 0.36, DIVER-1 0.24였습니다. 방향을 뒤집어 EEG에서 iEEG를 예측하면 UBM 0.48, NeuroRVQ 0.35였습니다. 두 장치의 동시 기록을 같이 입력해 같은 레이블을 예측한 실험에서는 세 데이터셋 중 EEG+fNIRS 암산 과제만 더 나은 단일 장치를 앞섰습니다. 동결 인코더는 +4.7점으로 유의했고, 미세 조정한 인코더는 +2.5점으로 유의하지 않았습니다. 저자들은 같은 시점의 여러 장치 표현을 직접 맞추는 사전학습을 후속 방향으로 제시합니다. (출처: [부록 B.5 및 그림 S10, PDF 52–53쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=52))

#### B.6 토큰에 남는 진동 정보

iEEG 운동 과제에서 다섯 주파수 대역의 로그 파워로 회귀하면 $`r=0.62`$, 토큰을 쓰면 $`r=0.73`$였습니다. 연구진은 토큰으로 접점과 패치별 고감마 파워를 높은 정확도로 추정할 수 있음을 보였습니다. 이 분석은 토큰이 원래 파형의 시점별 값보다 넓은 범위의 특성을 선형 헤드에 전달할 수 있음을 보여 줍니다. (출처: [부록 B.6과 그림 S11, PDF 52–54쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=54))

#### B.7 벤치마크 규칙에 얼마나 민감한가

Lite의 순위와 전체 평가의 상관은 기준 모델에서 iEEG 0.72, 나머지 세 장치 0.94–0.98이었습니다. 참가자별 레이블을 창 단위 대신 기록 단위로 집계하는 선택은 전체 순위를 크게 바꾸지 않았지만 해당 과제 내부의 순위를 바꿨습니다. 범주 평균 대신 과제 평균을 쓰는 등 다섯 대안 집계를 시험하니, 과제별 최고 모델 점수를 상한으로 삼은 MEG에서만 REVE가 UBM을 앞섰습니다. EEG Lite에서는 모델별 하이퍼파라미터 탐색의 최고점이 공통 기본값보다 평균 1.4점 높았습니다. (출처: [부록 B.7.1–B.7.4, PDF 54–56쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=54))

fMRI 임상 세 과제는 특히 판독 방식에 민감했습니다. 같은 동결 인코더에 장면 창 단위와 기록 전체 단위의 선형·어텐션 헤드를 붙이자 네 가지 판독에서 서로 다른 세 모델이 1위였습니다. 네 판독을 평균한 모델끼리의 최대 차이는 1.5점이었고, 세 과제 평균의 약 95% 구간은 ±4점이었습니다. 이 표로 임상 과제의 우열을 안정적으로 가리기는 어렵습니다. (출처: [부록 B.7.5 및 표 S7, PDF 57쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=57))

### 📖 **Appendix C: Supplementary Discussion**

**관련 연구.** 저자들은 대조 학습, 가린 신호 복원, 잠재 표현 예측, 미리 훈련한 토크나이저의 이산 코드 예측을 비교합니다. 장치 하나를 대상으로 한 연구가 많고 여러 장치를 다루는 기존 연구도 있습니다. UBM의 비교는 다섯 사람 뇌 기록 매체를 다루면서 공통 인코더의 표현을 같은 장치별 과제 설정에서 평가하는 데 초점이 있습니다. (출처: [부록 C.1, PDF 57–58쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=57))

**혼입 요인과 사전학습 중첩.** 기록 기관 외에도 운동 상상 실험의 조건 순서나 단어 길이·빈도로 정답의 일부를 맞힐 수 있습니다. 그림 S3–S7의 빗금은 이러한 지름길과 별개로 사전학습 자료에 같은 데이터셋 기록이 포함된 경우를 표시합니다. UBM에는 EEG 35개 중 15개, MEG 24개 중 17개, iEEG 27개 중 1개, fMRI 26개 중 3개, fNIRS 20개 중 1개의 주 데이터셋 기록이 겹쳤으며 각 과제의 시험 자료는 제외했습니다. MEG의 공통 헤드가 채널 축을 평균해 채널 구조를 보존하는 경쟁 모델에 불리한 사례도 나옵니다. 저자들은 fMRI 임상 비교에 큰 코호트, 기관을 통제한 반복 분할, 기록 전체를 읽는 공통 헤드와 움직임·나이·성별 통제가 필요하다고 제안합니다. (출처: [부록 C.2, PDF 59쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=59), [사전학습 시험 구간 제거 코드](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/universal_brain/neuralbench_holdout.py#L631-L653))

## 실험 결과 심층 분석

**모델 크기만큼 비교 설정을 확인해야 합니다.** 그림 3a의 1위는 장치마다 여러 범주에 걸쳐 평균적으로 성능이 높다는 뜻입니다. 예를 들어 fMRI의 전체 점수는 UBM 52.9였으나, 임상 세 과제에 동결 인코더와 네 헤드를 써서 따로 평가한 표 S7에서 UBM의 평균 균형 정확도는 51.2%였습니다. 서로 다른 데이터 범위와 척도를 사용했으므로 두 수치를 빼서 임상 성능이 얼마나 내려갔는지 계산할 수 없습니다. 과제별 결과를 읽을 때는 비교군, 정답 레이블과 분할, 어떤 헤드를 학습했는지를 함께 확인하는 편이 정확합니다. (출처: [그림 3 및 표 S7, PDF 5쪽·57쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=57))

**새 자극, 새 참가자, 새 기관은 난이도가 다릅니다.** 같은 사람이 들은 새 문장을 평가하는 분할에서 모델은 그 사람의 신호 특징을 학습 단계에서 볼 수 있습니다. 새 참가자 분할은 그 도움 없이 성능을 재고, 새 기관 분할은 기록 환경 변화까지 포함합니다. 세 시드의 표준오차는 동일한 분할에서 모델 초기화와 드롭아웃이 달라졌을 때의 변동만 보여 줍니다. 사전학습과 같은 데이터 출처를 쓸 때도 시험 구간 제외와 완전히 독립된 수집 환경에서의 재평가는 서로 다른 증거입니다. (출처: [부록 A.1.4·A.4·C.2, PDF 31쪽·39–40쪽·59쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=31))

## 기술적 함의와 응용

다른 기록 형식을 묶고 싶은 연구자는 UBM의 경계를 참고할 수 있습니다. 장치별 입력층이 단위와 파형의 차이를 처리하고, 공통 위치·시간 정보가 인코더의 입력을 맞추며, 과제별 헤드가 무엇을 예측할지 정합니다. 레이블이 적다면 먼저 고정 인코더에 단순한 헤드를 붙여 수작업 특징과 비교해 볼 수 있습니다. 표현을 더 많이 활용하려면 어텐션 헤드나 미세 조정이 필요할 수 있고, 그 효과 역시 같은 분할에서 비교해야 합니다. (출처: [논문 2–3절, PDF 3–6쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=3), [NeuralBench 공식 문서](https://facebookresearch.github.io/neuroai/stable/neuralbench/))

공개 체크포인트로 직접 연구할 때는 버전과 학습 데이터 범위를 기록해야 합니다. 공개 base에서 재현한 점수를 논문의 large 결과와 비교하려면 모델 크기, 학습 코퍼스, 판독 방식의 차이가 함께 들어간다는 점을 감안해야 합니다. 발작·수면 예시의 근거는 각각 정해진 기록과 측정 절차에서 나온 후향적 연구 결과입니다. 연구자가 새로운 데이터에서 확인해야 할 질문은 입력 장치의 변화인지, 사람이나 기관의 변화인지, 실시간 판독 조건의 변화인지에 따라 달라집니다. (출처: [부록 A.5–A.6, PDF 43–44쪽](https://raw.githubusercontent.com/facebookresearch/universal-brain/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/paper/universal_brain_model.pdf#page=43), [공개 체크포인트 목록](https://github.com/facebookresearch/universal-brain/blob/8bb91c7dfe6336eb3839436aee4568d4b9bad0ed/README.md#L29-L45))
