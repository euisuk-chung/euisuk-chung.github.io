---
type: "Model Review"
title: "[Model Review] Vidu S3 — 영상이 재생되는 동안 다음 장면을 바꾸는 법"
description: "Vidu S3의 실시간 아바타·편집·게임 렌더링을 기술 보고서 순서대로 살펴보고, 1080p 추론 구조와 평가·공개 범위를 대조합니다."
date: "2026-12-13"
tags:
  - "Model Review"
  - "Computer Vision"
  - "Transformer"
  - "딥러닝"
resource: "https://arxiv.org/pdf/2612.05429v3"
generated:
  by: "process:blog-review"
  at: "2026-12-13T22:22:08+09:00"
sources:
  - id: "arxiv:2612.05429v3"
    resource: "https://arxiv.org/pdf/2612.05429v3"
    title: "Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming"
    author: "Jintao Zhang et al."
    last_modified: "2026-12-09"
  - id: "shengshu:vidu-s3:launch"
    resource: "https://www.genspi.com/en/vidu-s3/"
    title: "Vidu S3: A Globally Leading Model for Real-Time Interaction and Editing, Now Open Source"
    author: "ShengShu Technology"
  - id: "github:shengshu-ai/vidu-s3"
    resource: "https://github.com/shengshu-ai/Vidu-S3/tree/c03189aacaf4aed85d3cb26ef35ddae150c3086f"
    title: "Vidu S3 inference repository"
  - id: "hf:genspi/vidu-s3"
    resource: "https://huggingface.co/GensPI/Vidu-S3"
    title: "Vidu S3 public model card"
status: "stable"
year: "2026"
analyzed_at: "2026-12-13T22:22:08+09:00"
source_id: "arxiv:2612.05429"
source_revision: "2612.05429v3"
source_sha256: "c39ee8730f1d7113ea169c8127202ef578a6409fbb2188d6bac939f1043ebf63"
source_type: "model"
source_url: "https://arxiv.org/pdf/2612.05429v3"
visual_sources:
  - path: "img/reviews/2026/vidu-s3-model-review/self-replay-forcing.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2612.05429v3#page=7"
    caption: "모델이 먼저 만든 영상에서 연속 구간을 뽑아 다시 생성합니다. 빨간 화살표는 선택한 구간 안에서만 전파되는 그래디언트입니다."
    page: 7
    figure: "5"
  - path: "img/reviews/2026/vidu-s3-model-review/avatar-agentic-system.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2612.05429v3#page=9"
    caption: "대화 모델의 음성과 상태 머신의 영상 프롬프트가 아바타 모델에서 만납니다."
    page: 9
    figure: "8"
  - path: "img/reviews/2026/vidu-s3-model-review/game-rendering-flow.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2612.05429v3#page=15"
    caption: "왼쪽 엔진이 움직임과 장면을 만들고, 오른쪽 렌더러가 스타일에 맞춰 화면을 그립니다."
    page: 15
    figure: "13"
  - path: "img/reviews/2026/vidu-s3-model-review/editing-local-examples.png"
    kind: "paper-figure"
    source_url: "https://arxiv.org/pdf/2612.05429v3#page=31"
    caption: "(a) 춤추는 인물을 바꾸고 모자를 추가한 예. (b) 넥타이를 지우고 야간 거리로 배경을 바꾼 예입니다."
    page: 31
    figure: "29"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/A_O23p4y0Ag"
    title="모델 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=A_O23p4y0Ag">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

## 기술 보고서 개요와 전체 구조

영상 속 인물이 책을 읽고 있습니다. 화면이 재생되는 도중 “책을 내려놓고, 부채를 들어 춤춰 줘”라고 말하면 어떻게 될까요? 다음 장면에는 부채가 등장해야 하고, 조금 전까지 책을 들고 앉아 있었다는 사실도 이어져야 합니다. Vidu S3가 다루는 건 이렇게 영상이 흘러가는 동안 새 입력을 받고, 이미 벌어진 일을 이어받아 다음 장면을 만드는 문제입니다. 논문의 부채 춤 예에서도 시스템은 일어나서 책을 내려놓는 동작을 먼저 배치합니다. (출처: [보고서 2.4.1절·그림 9](https://arxiv.org/pdf/2612.05429v3#page=10))

칭화대와 ShengShu Technology 연구진은 이 문제를 세 갈래로 풉니다. Avatar는 음성에 맞춰 말하고 움직입니다. Editing은 들어오는 영상의 동작을 따라가면서 옷과 배경 등을 바꿉니다. Game은 코드가 구현한 게임을 실행해 장면을 만들고, 비디오 모델이 그 장면을 원하는 스타일로 다시 그립니다. arXiv 초판은 12월 3일에 제출됐고, 글은 12월 9일 개정본 v3를 읽었습니다. 공식 안내는 12월 7일 가중치 공개를 예고했고, 배포 목록에는 Avatar와 Editing의 Pro·Mini가 올라 있습니다. (출처: [arXiv 개정 이력](https://arxiv.org/abs/2612.05429v3), [공식 출시 안내](https://www.genspi.com/en/vidu-s3/), [공개 모델 카드](https://huggingface.co/GensPI/Vidu-S3))

| 원문 순서 | 읽을 내용 |
| --- | --- |
| 1. Introduction | 실시간 영상에 계속 입력을 받는 이유와 S2에서 달라진 범위 |
| 2. Vidu S3-Avatar | 데이터 준비, 스트리밍 학습, 1080p 추론, 대화·동작 조율 |
| 3. Vidu S3-Editing | 편집 전후 데이터 쌍, 프레임 정렬 어텐션, 추론 그래프 |
| 4. Vidu S3-Game | 게임 코드와 상태, 엔진의 RGB 프레임, 스타일 렌더링 |
| 5. Real-Time Spatial Video Generation, Editing, and Gaming | 좌우 눈에 대응하는 영상 생성·편집 |
| 6. Experiments | 500개 평가 사례, 공개 벤치마크, 항목별 결과와 사람 평가 |
| 7. Conclusion | 세 가지 스트리밍 시스템의 결과 |

## 핵심 기여와 혁신성

실시간 생성에서는 앞서 나온 화면이 다음 화면의 입력이 됩니다. 앞 장면에서 손에 든 소품이 잘못 그려지면 다음 장면에서 그 오류가 이어질 수 있습니다. 이에 S3는 이전 버전 S2의 Self-Replay Forcing을 계승합니다. 모델이 실제로 생성한 영상에서 구간을 골라 다시 학습시키는 방식입니다. 또 입력과 출력의 시간 대응으로 원본 동작을 보존하고, 기본 모델이 만든 저해상도 영상 표현에 한 단계의 고해상도 보정을 적용합니다. (출처: [보고서 2.2절과 3.2절](https://arxiv.org/pdf/2612.05429v3#page=6), [편집 모델의 학습과 보정](https://arxiv.org/pdf/2612.05429v3#page=13))

게임은 실시간 영상이 갖는 역할을 더 뚜렷하게 보여 줍니다. 플레이어가 문을 열었다는 사실은 게임 엔진의 상태에 남습니다. 엔진이 만든 프레임에는 문의 위치와 열린 각도가 담기고, 렌더러는 금속 질감이나 조명을 입힙니다. 논문의 Game 평가도 이 두 층 중 **렌더링한 짧은 영상**을 대상으로 합니다. 어떤 게임 규칙이 실행됐는지는 별도 근거가 필요합니다. (출처: [보고서 4.2절·그림 13](https://arxiv.org/pdf/2612.05429v3#page=15), [실험 범위·표 6](https://arxiv.org/pdf/2612.05429v3#page=39))

## 기술적 세부사항

### 짧은 영상 조각에 조건을 넣는 방법

DiT는 영상의 압축 표현인 **잠재 표현(latent)**에서 노이즈를 줄이는 Transformer입니다. Avatar에서는 영상·음성·텍스트를 따로 토큰으로 바꾸고, 결합 어텐션에서 함께 읽습니다. 영상은 첫 블록에서 모든 입력에 같은 피드포워드 층을 쓰고, 다음 블록부터는 입력마다 일부 전문가 층을 고르는 MoE를 사용합니다. 음성과 텍스트의 피드포워드 층은 밀집형입니다. 음성 토큰은 DAC의 오디오 잠재 표현에 Wav2Vec2의 특징을 결합해 해당 영상 구간에 맞춥니다. (출처: [보고서 그림 4와 2.2절](https://arxiv.org/pdf/2612.05429v3#page=5), [모델과 입력 조건](https://arxiv.org/pdf/2612.05429v3#page=6))

Avatar는 약 0.5초 분량을 한 조각(chunk)으로 다룹니다. 같은 설명으로 이어지는 여러 조각은 한 세그먼트입니다. 아래 식에서 i는 조각 번호, t는 노이즈 수준, x는 영상 잠재 표현, ε은 가우시안 노이즈입니다. t가 0에 가까우면 영상 쪽, 1에 가까우면 노이즈 쪽입니다. 예측기 f는 이 잠재 표현과 함께 첫 프레임, 선택 참조 이미지, 현재 조각의 음성, 해당 세그먼트의 텍스트, 이전 조각 캐시를 받아 노이즈 방향으로의 속도를 추정합니다. 기존 조각의 일부는 시작 참조에 가까운 토큰과 최근 조각을 포함하는 캐시로 남습니다. (출처: [보고서 2.2절·식 1](https://arxiv.org/pdf/2612.05429v3#page=6))

```math
\begin{aligned}
x_{t_i}^{i} &= (1-t_i)x_0^{i}+t_i\epsilon_i,\qquad v_i^\star=\epsilon_i-x_0^{i},\\
\hat v_i &= f_{\theta}^{\mathrm{ar}}(x_{t_i}^{i},t_i,r_{\mathrm{first}},r_{\mathrm{ref}},a_i,c_i,h_{\lt i}).
\end{aligned}
```

### 기본 영상과 고해상도 보정

한 번에 까다로운 고해상도 장면을 만들면 조각마다 계산량이 커집니다. 기본 모델은 낮은 해상도에서 동작과 구도를 먼저 잡습니다. FastVS2R 보정기는 현재 조각과 최근 저해상도 잠재 표현으로 새 위치만 확대한 뒤, 고정된 양의 노이즈를 섞고 DiT 한 번으로 정리합니다. 직전 조각의 마지막 고화질 프레임은 다시 인코딩해 다음 조각의 깨끗한 기준으로 씁니다. Avatar 보정기는 같은 구간의 음성까지 읽어 입 모양을 보정하며, Editing 보정기는 영상 조건을 사용합니다. 여기서 1080p는 최종 출력 해상도에 관한 설명입니다. (출처: [보고서 그림 6과 식 5–6](https://arxiv.org/pdf/2612.05429v3#page=7), [Avatar 보정기](https://arxiv.org/pdf/2612.05429v3#page=8), [Editing 보정기](https://arxiv.org/pdf/2612.05429v3#page=14))

## 챕터별 상세 리뷰

### 📖 **Chapter 1: Introduction**

서론은 완성된 영상을 받는 방식과, 요청이 시간에 따라 계속 들어오는 방식을 비교합니다. 전자는 시간축 전체를 한 번에 처리하는 확산 모델을 쓰기 좋습니다. 후자는 아직 도착하지 않은 음성과 행동을 기다릴 수 없으므로 현재까지의 입력에서 영상을 이어야 합니다. 보고서는 사용자마다 실시간과 오프라인 영상 수요가 비슷하고 오프라인 영상이 여러 차례 재생된다고 가정해 생성 요청량을 비교합니다. 그 계산은 서론의 가정에 따른 예시입니다. S1의 음성 아바타와 S2의 큰 몸동작·참조 변경·편집·공간 영상 이후, S3는 게임 렌더링을 더합니다. (출처: [보고서 1절](https://arxiv.org/pdf/2612.05429v3#page=2), [기여 항목](https://arxiv.org/pdf/2612.05429v3#page=3))

### 📖 **Chapter 2: Vidu S3-Avatar**

#### 2.1 Data Preparation

계속학습(CT)에는 S2의 자료에 라이브 방송과 말하는 인물 등의 영상 클립을 더합니다. 장면 품질, 가림, 음성·영상 동기, 화면에 보이는 화자를 차례로 확인해 쓸 구간을 고릅니다. 지도 미세조정(SFT)은 일부 샘플을 사람이 검토해 고릅니다. 중간에 소품을 들거나 내려놓고, 옷이나 배경을 바꾸는 자료가 부족한 경우에는 영상 중간에 변화가 생긴 사례를 합성합니다. 예를 들어 물건이 공중에 튀어나오지 않고 손과 함께 화면으로 들어오는지 확인합니다. (출처: [보고서 2.1절·그림 2–3](https://arxiv.org/pdf/2612.05429v3#page=3), [합성 및 선별 방식](https://arxiv.org/pdf/2612.05429v3#page=4))

음성은 영상 타이밍을 유지한 채 음악과 배경음에서 분리합니다. 1차 추출에서 빠진 작은 음절은 별도 음원 분리 결과와 잔여 오디오에 같은 시간·주파수로 나타날 때 복원합니다. (출처: [보고서 2.1절·음성 분리](https://arxiv.org/pdf/2612.05429v3#page=4))

같은 클립에는 두 눈금으로 설명을 붙입니다. 전체 설명은 등장인물·장소·사건의 순서를 담습니다. 구간 설명은 그때 무슨 자세와 외형에서 어떤 동작이 이어지고, 카메라와 소품이 어떻게 바뀌는지 기록합니다. 스트리밍에서는 짧은 지시의 시작 상태가 앞 구간의 마지막 상태에 의존하므로, 구간별 설명이 필요합니다. (출처: [보고서 2.1절·시간 계층 캡션](https://arxiv.org/pdf/2612.05429v3#page=4), [캡션 구성 예](https://arxiv.org/pdf/2612.05429v3#page=5))

#### 2.2 Method

연구진은 먼저 조각 전체를 볼 수 있는 양방향 모델을 학습합니다. 영상 조각마다 노이즈 수준을 따로 뽑고, 모든 조각의 속도를 한 번에 맞힙니다. 실시간 단계에서는 시간 어텐션을 **블록 인과적**으로 바꿉니다. 현재 조각은 이미 처리한 조각과 자신의 블록을 읽으며, 앞으로 들어올 조각은 보지 않습니다. Hybrid Forcing 단계에서는 깨끗한 과거 정답을 주는 방식과 과거 정답에 노이즈를 넣는 방식을 섞습니다. (출처: [보고서 2.2절·식 2–3](https://arxiv.org/pdf/2612.05429v3#page=6))

Self-Replay Forcing(SRF)에서는 먼저 그래디언트 없이 모델 자신의 영상을 생성합니다. 그중 연속 구간 [a,b]를 골라 다시 노이즈를 넣습니다. 이 구간만 미분 가능한 한 번의 계산으로 재생하고, 구간 앞의 캐시는 고정합니다. 재생 구간 안에서는 뒤 조각에서 계산한 오차가 앞 조각으로 역전파될 수 있습니다. 오래된 캐시까지 역전파를 이어가지 않으므로 전체 시퀀스를 재생하는 데 드는 메모리를 줄입니다. (출처: [보고서 2.2절·그림 5](https://arxiv.org/pdf/2612.05429v3#page=7))

![자가회귀로 만든 영상에서 연속 구간을 골라 다시 노이즈를 넣고, 앞의 캐시를 고정한 채 재생하여 두 손실로 학습하는 도식]({{ '/img/reviews/2026/vidu-s3-model-review/self-replay-forcing.png' | relative_url }})

모델이 먼저 만든 영상에서 연속 구간을 뽑아 다시 생성합니다. 빨간 화살표는 선택한 구간 안에서만 전파되는 그래디언트입니다. (출처: [Zhang 외, 그림 5 · PDF 7쪽 · 원본 크롭](https://arxiv.org/pdf/2612.05429v3#page=7), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

식 4에서 DMD는 재생한 결과의 분포를 맞추는 손실입니다. 두 번째 항은 VAE 디코더 D로 복원한 프레임을 LPIPS와 DINOv2 특징으로 보는 지각 손실이며, λ는 이 항의 비중입니다. 두 종류의 손실이 각각 영상 표현의 분포와 복원 화면의 특징을 학습에 반영합니다. 최종 보정기 FastVS2R-Avatar도 학습 중에 모델이 만든 참조를 받아, 실제 추론에서 직전 보정 결과가 다시 들어오는 조건을 반영합니다. (출처: [보고서 2.2절·식 4](https://arxiv.org/pdf/2612.05429v3#page=7), [보정기의 학습과 추론](https://arxiv.org/pdf/2612.05429v3#page=8))

```math
\mathcal L_{\mathrm{SRF}}(\theta)
= \mathcal L_{\mathrm{DMD}}(\hat x_0^{a:b})
+ \lambda_{\mathrm{perc}}\mathcal L_{\mathrm{perc}}(D(\hat x_0^{a:b})).
```

#### 2.3 Inference Infrastructure

논문은 1080p 스트리밍을 뒷받침하는 최적화를 네 종류로 정리합니다. 층별 민감도에 따라 SageAttention, SpargeAttention, SLA를 섞어 쓰고, MoE의 선형층은 W4A8로 가중치 4비트·활성값 8비트로 처리합니다. 묶음 행렬곱과 Triton/CUDA 커널 융합은 작은 연산의 호출과 메모리 왕복을 줄입니다. GPU 여러 장에는 토큰과 Q·K·V 투사를 나누고, MoE 가중치도 분산합니다. 서로 의존하지 않는 통신과 계산을 겹치도록 배치해 기다리는 시간을 줄입니다. (출처: [보고서 2.3절·그림 7](https://arxiv.org/pdf/2612.05429v3#page=8), [커널 및 병렬화](https://arxiv.org/pdf/2612.05429v3#page=9))

#### 2.4 Agentic System

**2.4.1 VLM Agent.** 시각·언어 모델은 사용자가 캐릭터를 걸어오게 한 것인지, 카메라를 앞으로 움직이라고 한 것인지 구분합니다. 꽃다발을 든 캐릭터가 손을 흔들어야 한다면 자유로운 손을 쓰는 계획을 세웁니다. 여러 동작을 부탁받으면 현재 상태에서 필요한 전환까지 계획에 추가합니다. **2.4.2 Omni Dialogue Model.** 대화 모델은 동작 계획과 병렬로 음성 답변을 만듭니다. 영상 모델은 같은 시간 구간의 음성으로 입술 움직임을 맞춥니다. (출처: [보고서 2.4절·그림 8](https://arxiv.org/pdf/2612.05429v3#page=9), [2.4.1–2.4.2절·그림 9](https://arxiv.org/pdf/2612.05429v3#page=10))

![사용자 입력에서 VLM 계획과 음성 답변이 병렬로 출발하고 상태 머신의 프롬프트와 함께 아바타 모델로 들어가는 구조]({{ '/img/reviews/2026/vidu-s3-model-review/avatar-agentic-system.png' | relative_url }})

대화 모델의 음성과 상태 머신의 영상 프롬프트가 아바타 모델에서 만납니다. (출처: [Zhang 외, 그림 8 · PDF 9쪽 · 원본 크롭](https://arxiv.org/pdf/2612.05429v3#page=9), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

**2.4.3 State Machine.** 상태 머신은 다음 장면의 시작 자세, 손에 든 물건, 계속 유지할 참조 이미지를 구간 사이에 넘깁니다. 예를 들어 “앉기”의 예정된 끝 자세는 이후 장면에 전달됩니다. 참조 이미지 교체는 새 후보를 대기 상태에 두고 엔진의 응답이 예상 목록과 일치할 때 확정합니다. 논문은 계획상 완료, 엔진이 수락한 제어, 화면 관찰을 구별합니다. 고정 커밋에서도 상태 갱신 코드가 응답의 참조 ID 목록을 확인하는 것을 볼 수 있습니다. (출처: [보고서 2.4.3절](https://arxiv.org/pdf/2612.05429v3#page=10), [11쪽의 참조 확정 절차](https://arxiv.org/pdf/2612.05429v3#page=11), [참조 갱신 확인 코드](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/director/recap/runtime/session_reducer.py#L3243-L3292))

### 📖 **Chapter 3: Vidu S3-Editing**

#### 3.1 Data Preparation

편집 모델이 배우는 자료는 시간축이 맞는 원본 영상과 편집 영상의 쌍입니다. 인물·배경 교체는 마스크와 움직임 전이로 두 영상의 구도와 타이밍을 맞춥니다. 손에 쥔 물건의 모양이 크게 달라질 때는 정지 프레임에서 자연스러운 손 접촉을 먼저 확인한 뒤 같은 카메라 경로로 움직입니다. 스타일 참조는 목표 영상과 다른 인물·배경을 담게 만들어, 모델이 참고 이미지의 내용을 그대로 복사하는 것을 줄입니다. 실시간용 설명은 편집 전에도 알 수 있는 요청만, 양방향 학습용 설명은 편집 결과와 보존한 동작까지 담습니다. (출처: [보고서 3.1절·그림 10](https://arxiv.org/pdf/2612.05429v3#page=11), [편집 데이터와 캡션](https://arxiv.org/pdf/2612.05429v3#page=12))

#### 3.2 Method

원본 영상 토큰, 스타일·인물 등의 참조 토큰, 노이즈가 섞인 출력 토큰은 같은 문맥에 놓입니다. M-RoPE 위치 정보로 원본·출력·참조를 구별하면서, **프레임 정렬 어텐션**은 출력 프레임이 같은 시간의 원본 프레임에만 접근하도록 제한합니다. 예를 들어 원본에서 왼팔을 드는 순간을 보면, 바뀐 옷도 그 시점의 팔을 따라야 합니다. 참조 이미지 정보는 모든 출력 프레임에 공유됩니다. 식 8은 Avatar의 음성 조건 대신 현재 원본 영상 조각 s를 받아 출력 영상의 속도를 예측합니다. 과거 캐시는 편집된 영상의 이력입니다. (출처: [보고서 3.2절·그림 11·식 8](https://arxiv.org/pdf/2612.05429v3#page=13))

```math
\hat v_i = f_{\theta}^{\mathrm{edit,ar}}(x_{t_i}^{i},t_i,s_i,r,c_i,h_{\lt i}).
```

영상 전체를 보는 편집 모델에서 인과적 모델을 초기화한 뒤, Avatar처럼 자기 출력 이력으로 학습합니다. 이때 편집된 조각에 다시 노이즈를 넣어 재생해도 원본의 시간 대응은 유지합니다. 고해상도 보정 단계는 직전 출력 창의 마지막 프레임과 VAE의 시간 상태를 이어 씁니다. (출처: [보고서 3.2절·인과적 학습](https://arxiv.org/pdf/2612.05429v3#page=13), [편집 보정기](https://arxiv.org/pdf/2612.05429v3#page=14))

#### 3.3 Inference Infrastructure

Editing은 프레임만 생성하고 원본 오디오를 유지합니다. 조각당 처리하는 프레임과 복원 단계가 줄면서, 연산 호출·스케줄링 같은 고정 비용의 비중이 커집니다. 해상도별 토큰 상한을 정해 버퍼를 미리 잡고, 실제로 들어온 길이만 어텐션에 넘깁니다. 이로써 같은 해상도 프리셋에서 크기와 참조 개수가 다른 요청에도 하나의 전체 네트워크 CUDA Graph를 재사용합니다. 공개 Editing Pro 설정에서도 그래프 준비와 기본 모델·보정기의 GPU 그룹을 확인할 수 있습니다. (출처: [보고서 3.3절](https://arxiv.org/pdf/2612.05429v3#page=14), [Editing Pro 설정](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/configs/engine/editing_infer.yaml#L1-L11))

### 📖 **Chapter 4: Vidu S3-Game**

#### 4.1 Data Preparation

Game의 학습 쌍은 같은 순간의 단순한 RGB 장면과 정교한 목표 영상으로 구성합니다. 실제 게임·영상에서 구도와 움직임을 따라 단순한 3D 장면을 복원하는 경로와, 합성 3D 세계에서 직접 프레임을 뽑아 영상 모델로 스타일을 바꾸는 경로를 함께 씁니다. 각 영상의 스타일 참조는 다른 장면에서 가져오도록 구성했습니다. 이렇게 하면 RGB 입력은 공간·움직임·기본 색을, 참조는 질감·빛 같은 외관을 맡습니다. (출처: [보고서 4.1절·그림 12](https://arxiv.org/pdf/2612.05429v3#page=14), [두 가지 데이터 경로](https://arxiv.org/pdf/2612.05429v3#page=15))

#### 4.2 Method

코딩 에이전트는 최초 게임 설명으로 장면과 규칙을 만듭니다. 진행 중에는 플레이 기록과 대화, 세계 상태를 바탕으로 이야기 에이전트가 다음 사건을 쓰고, 역할 에이전트가 NPC의 대화와 결정을 맡습니다. 새 사건에 필요한 동작이 없으면 코딩 에이전트가 실행 코드를 갱신합니다. 엔진은 같은 세션의 상태를 유지하며, 카메라가 보고 있는 구도를 단순한 RGB 프레임으로 출력합니다. RGB를 쓰면 깊이 지도나 물체 종류만 있는 입력에서 빠지는 옷 색이나 새 인물의 기본 형태도 렌더러에 전달할 수 있습니다. (출처: [보고서 4.2절·그림 13](https://arxiv.org/pdf/2612.05429v3#page=15), [게임 상태와 RGB 입력](https://arxiv.org/pdf/2612.05429v3#page=16))

![게임 에이전트와 엔진이 단순한 RGB 프레임을 만들고, 스트리밍 렌더러가 스타일 참조와 이전 문맥을 써서 최종 영상을 만드는 과정]({{ '/img/reviews/2026/vidu-s3-model-review/game-rendering-flow.png' | relative_url }})

왼쪽 엔진이 움직임과 장면을 만들고, 오른쪽 렌더러가 스타일에 맞춰 화면을 그립니다. (출처: [Zhang 외, 그림 13 · PDF 15쪽 · 원본 크롭](https://arxiv.org/pdf/2612.05429v3#page=15), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

#### 4.3 Inference Infrastructure

렌더러는 Editing에서 쓴 DiT, 프레임 정렬 어텐션, 스트리밍 최적화를 재사용합니다. 식 9에서 편집의 원본 영상 조각 자리에 게임 엔진의 RGB 조각을 넣고, 별도의 스타일 이미지를 계속 제공합니다. 한 사람의 입력으로 게임 화면을 즉시 바꾸는 데 필요한 실행 흐름과 화면을 그리는 계산 흐름이 이 지점에서 연결됩니다. (출처: [보고서 4.2–4.3절·식 9](https://arxiv.org/pdf/2612.05429v3#page=17))

### 📖 **Chapter 5: Real-Time Spatial Video Generation, Editing, and Gaming**

공간 영상은 왼눈과 오른눈에 조금씩 다른 화면을 주어 깊이를 느끼게 합니다. Avatar는 먼저 단안 영상으로 생성하고, 시간에 따라 안정화한 깊이로 양쪽 눈의 위치 차이를 계산합니다. 화면을 가로로 움직일 때 드러나는 빈 곳은 채웁니다. Editing은 단안 입력이면 먼저 편집하고 나중에 좌우 눈 영상을 만들며, 스테레오 입력이면 좌우를 가로로 붙여 같은 조건으로 한 번에 편집합니다. Game은 VR에서 고개를 돌릴 때 엔진이 두 시점의 RGB를 먼저 만들고, 두 화면을 한 입력으로 처리해 같은 스타일을 적용합니다. 보고서는 이 기능을 소개하지만 S2 대비 공간 영상 품질을 별도 점수로 비교하지는 않습니다. (출처: [보고서 5절·그림 15](https://arxiv.org/pdf/2612.05429v3#page=17), [스테레오 편집과 게임](https://arxiv.org/pdf/2612.05429v3#page=18), [공식 출시 안내의 공간 영상 설명](https://www.genspi.com/en/vidu-s3/))

### 📖 **Chapter 6: Experiments**

#### 6.1 Experimental Setup

**6.1.1 Tasks and Benchmarks.** 내부 S3-Bench는 500개 사례입니다. Avatar는 7개 과제에 21개씩 총 147개이며, 제어가 주어지는 60초·120초 영상을 평가합니다. Editing의 229개에는 5–15초와 60–180초의 사례, 여러 편집을 조합한 169개가 포함됩니다. Game은 5초 렌더링 89개, 10초 월드 모델링 35개입니다. 별도로 MoChaBench, HOIVG, GroundedInter, RefVIE-Bench, TryAny-Bench, Sparkle에서 각 벤치마크 고유 지표를 사용합니다. (출처: [보고서 6.1.1절·그림 16](https://arxiv.org/pdf/2612.05429v3#page=18), [평가 사례 구성](https://arxiv.org/pdf/2612.05429v3#page=19))

**6.1.2 Baselines.** Avatar는 S2, LTX-2, PixVerse R2 Persona, LongCat-Video-Avatar 1.6, AptAvatar, TaoMate-R1과 비교했습니다. Editing에서는 XMAX X2.1과 Decart Lucy 2.6처럼 여러 참조를 한 장으로 합쳐 입력받은 모델과, SANA-Streaming처럼 텍스트와 영상만 받은 모델이 있습니다. Game의 월드 모델 트랙도 키·카메라 제어와 엔진 RGB 등 시스템마다 다른 입력을 씁니다. (출처: [보고서 6.1.2절](https://arxiv.org/pdf/2612.05429v3#page=19), [게임의 비교 조건](https://arxiv.org/pdf/2612.05429v3#page=39))

**6.1.3 Metrics and Evaluation Protocols.** Avatar의 내부 종합 점수는 0–1인 안정성 등의 값을 1–5로 환산하고 적용 가능한 항목을 같은 비중으로 평균합니다. 음성 구동은 gemini-3.8-flash, 나머지 6개 상호작용 과제는 gemini-4-argon이 채점합니다. Editing은 gemini-4-argon이 원본과 출력의 시간 겹침 구간을 평가합니다. 편집 달성·참조 충실도·원본 보존·시간 안정성·시각 품질의 가중치는 30:15:20:10:10이며, 참조가 없으면 해당 항목을 제외하고 가중치를 다시 맞춥니다. 그래서 Avatar와 Editing의 1–5 척도는 같은 의미로 더할 수 없습니다. (출처: [보고서 6.1.3절](https://arxiv.org/pdf/2612.05429v3#page=20))

연구진은 사람 평가에서도 모델 이름을 가리고 좌우 위치를 무작위화했습니다. 평가자는 항목마다 S3 선호(B), 동률(S), 비교 모델 선호(G)를 고릅니다. Game의 동률 보정 선호도는 동률을 양쪽에 절반씩 배분합니다. 예를 들어 SolarRenderer와의 89개 비교에서는 S3 선호 37개, 동률 27개, 비교군 선호 25개였으므로 약 56.7%입니다. 실제로 S3를 고른 사례의 비율은 41.6%입니다. (출처: [보고서 식 10과 사람 평가 절차](https://arxiv.org/pdf/2612.05429v3#page=21), [표 6 및 집계 예시](https://arxiv.org/pdf/2612.05429v3#page=39), [원래 투표 수 예시](https://arxiv.org/pdf/2612.05429v3#page=40))

```math
P_{\mathrm{S3}}=\frac{B+\tfrac12 S}{G+S+B}.
```

#### 6.2 Streaming Avatar Generation

음성 구동 MoChaBench의 142개 짝에서 S3의 Sync-C는 6.6674, 제공된 참조 영상은 6.4090이었습니다. 낮을수록 좋은 Sync-D도 7.9544 대 8.1481이었습니다. THEval의 152개 평가에서 참조에 가까울수록 높은 8개 정규화 지표의 평균은 0.8573입니다. 머리 움직임의 역동성을 재는 개별 점수가 0.3268로 가장 낮았습니다. HOIVG에서는 TaoMate-R1 대비 8개 중 6개 지표가 높았고, GroundedInter에서는 제공 음성을 사용한 비교군 중 모든 지시 단계를 마친 비율이 S3 56.93%, LongCat 22.06%, AptAvatar 21.64%였습니다. 자기 생성 음성을 쓴 TaoMate-R1의 50.00%는 같은 순위 집계에서 빠집니다. (출처: [보고서 6.2절](https://arxiv.org/pdf/2612.05429v3#page=21), [표 2와 비교 조건](https://arxiv.org/pdf/2612.05429v3#page=23))

| S3-Bench-Avatar 과제 | S3 Overall | S2 Overall |
| --- | ---: | ---: |
| 음성 구동 생성 | 4.601 | 4.478 |
| 영상 중 소품 바꾸기 | 3.509 | 3.182 |
| 즉시 옷 갈아입기 | 3.888 | 3.090 |
| 즉시 배경 바꾸기 | 3.751 | 2.749 |
| 영상 중 옷 갈아입기 | 3.215 | 2.713 |
| 카메라 움직임 | 3.526 | 3.216 |
| 새 배경으로 걸어 들어가기 | 3.382 | 2.736 |

표 1에서 뽑은 값입니다. S3는 모든 과제에서 종합 점수가 가장 높았습니다. 다만 즉시 옷 교체의 3.888과 달리, 동작 중 교체는 3.215였고 안정성은 0.520, 연속성은 0.338이었습니다. 새 배경으로 걸어가는 과제의 지시 준수도 0.304였습니다. 저자는 이런 점진적 전환에서 지시와 시간 연속성을 개선할 여지가 있다고 봅니다. 23–29쪽은 사람 평가와 카메라, 걷기, 소품, 의상, 배경 변화 사례를 이어 보여 줍니다. (출처: [보고서 표 1](https://arxiv.org/pdf/2612.05429v3#page=22), [보고서 6.2절·과제별 한계](https://arxiv.org/pdf/2612.05429v3#page=23))

#### 6.3 Streaming Video Editing

내부 229개 전체 세트에서 S3는 3.53, XMAX X2.1은 3.13이었습니다. 원본 보존이 3.80 대 3.06으로 가장 크게 벌어졌습니다. 60초를 넘는 사례를 뺀 세트에서는 S3 3.50, XMAX 3.11, Decart Lucy 2.6은 3.07입니다. Decart와의 사람 비교는 결과가 확보된 161개에서 했으며 S3 선호 73.3%, 동률 13.7%, Decart 선호 13.0%입니다. XMAX와의 229개 비교에는 S3 선호 95.2%, 동률 4.4%, XMAX 선호 0.4%가 보고됐습니다. (출처: [보고서 표 3](https://arxiv.org/pdf/2612.05429v3#page=30), [사람 평가 사례 수](https://arxiv.org/pdf/2612.05429v3#page=21), [사람 평가 결과·그림 30](https://arxiv.org/pdf/2612.05429v3#page=32))

![왼쪽은 춤 동작을 유지하며 인물과 모자를 변경하고 오른쪽은 같은 동작 위에 넥타이 제거와 야간 거리 배경을 적용한 예시]({{ '/img/reviews/2026/vidu-s3-model-review/editing-local-examples.png' | relative_url }})

(a) 춤추는 인물을 바꾸고 모자를 추가한 예. (b) 넥타이를 지우고 야간 거리로 배경을 바꾼 예입니다. (출처: [Zhang 외, 그림 29 · PDF 31쪽 · 원본 크롭](https://arxiv.org/pdf/2612.05429v3#page=31), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

공개 RefVIE-Bench는 120개 사례에서 S3가 3.6750/5, JoyAI-Video-Edit가 3.1139/5입니다. TryAny-Bench에서는 각각 6.7942/10과 6.5566/10이며, 시각 충실도 점수는 JoyAI가 6.461로 S3의 6.369보다 높았습니다. 편집 방법에 관심이 있다면 순위와 함께 원본 동작의 동기화나 물체 형태 보존에 어떤 차이가 났는지도 볼 수 있습니다. 공식 출시 페이지의 TryAny 종합 점수는 6.7921입니다. 이 글의 수치 표기는 개정본 v3의 표 4를 따랐습니다. Sparkle의 458개 배경 교체에서는 S3 3.1488, JoyAI 3.1469로, 차이는 0.0019였습니다. (출처: [보고서 표 4](https://arxiv.org/pdf/2612.05429v3#page=30), [표 5](https://arxiv.org/pdf/2612.05429v3#page=31), [공식 출시 안내의 편집 결과](https://www.genspi.com/en/vidu-s3/))

#### 6.4 Code-Driven Gaming

| 평가 트랙 | 비교 상대 | S3 선호 | 동률 | 상대 선호 | S3 동률 보정 |
| --- | --- | ---: | ---: | ---: | ---: |
| 렌더링 · 89개 × 5초 | SolarRenderer | 41.6% | 30.3% | 28.1% | 56.74% |
| 렌더링 · 89개 × 5초 | StreamRender-H3 | 49.4% | 34.8% | 15.7% | 66.85% |
| 렌더링 · 89개 × 5초 | Invoker-Render | 58.4% | 28.1% | 13.5% | 72.47% |
| 월드 모델 · 35개 × 10초 | Happy Oyster | 77.1% | 20.0% | 2.9% | 87.14% |
| 월드 모델 · 35개 × 10초 | Genie 4 | 80.0% | 20.0% | 0.0% | 90.00% |
| 월드 모델 · 35개 × 10초 | Hy-Nomas | 82.9% | 11.4% | 5.7% | 88.57% |
| 월드 모델 · 35개 × 10초 | LingBot World 2.0 | 91.4% | 5.7% | 2.9% | 94.29% |

표는 전체 선호도입니다. SolarRenderer의 동작 품질에서는 93.3%가 동률이었고, Genie 4와의 영상 품질 및 시간 연속성은 동률 보정으로 50%였습니다. Genie 4는 스타일을 준 시작 이미지, 장면 설명, 키 입력을 받았고 S3-Game은 코딩 에이전트가 만든 게임을 키로 조작해 얻은 RGB 영상을 받았습니다. 저자들이 평가 범위로 밝힌 것은 5초·10초 클립의 영상 품질, 동작, 일관성, 선호입니다. 실행 중 코드 변경, 게임 규칙의 정확성, 장면을 넘긴 상태 보존은 이 실험의 측정 항목에 들어 있지 않습니다. (출처: [보고서 표 6과 비교 조건](https://arxiv.org/pdf/2612.05429v3#page=39), [트랙별 세부 결과](https://arxiv.org/pdf/2612.05429v3#page=40))

### 📖 **Chapter 7: Conclusion**

보고서는 음성으로 조작하는 인물, 원본 동작을 유지하는 편집, 엔진이 제공한 장면을 다시 그리는 게임의 세 사례를 정리합니다. 각 시스템은 현재 조건에서 쓸 수 있는 장면을 빠르게 낸 뒤, 다음 조건이 들어오면 그에 맞는 화면을 이어갑니다. 연구진은 다중 GPU 최적화와 고해상도 보정으로 실시간 1080p를 보고했으며, 후반 평가에서는 과제별 시각 품질과 일관성을 수치로 제시합니다. (출처: [보고서 7절](https://arxiv.org/pdf/2612.05429v3#page=45))

## 평가 결과 심층 분석

**어떤 점수가 무엇을 말하는가.** 내부 Editing의 3.53은 평가 모델이 지시·원본 보존 등을 가중 평균한 값입니다. Game의 90.00%는 Genie 4 대비 사람의 전체 선호에 동률의 절반까지 넣은 값입니다. Sparkle에서는 458개 사례를 네 범주로 균등 집계했을 때 S3의 점수가 0.0019 높았지만, 표 5는 이 차이에 대한 신뢰구간이나 유의성 검정을 보고하지 않습니다. 전체 선호와 개별 항목, 평가 모델과 사람의 판정은 같은 숫자로 환산하기 어렵습니다. (출처: [보고서 6.1.3절](https://arxiv.org/pdf/2612.05429v3#page=20), [Sparkle 표 5](https://arxiv.org/pdf/2612.05429v3#page=31), [게임 표 6](https://arxiv.org/pdf/2612.05429v3#page=39))

**‘실시간 1080p’에서 읽어야 할 단위.** Avatar의 약 0.5초는 기본 모델이 다루는 **영상 조각의 길이**입니다. 사용자 요청의 전체 왕복 시간에는 음성 처리·계획, 영상 생성·보정, 전송과 재생이 들어갑니다. 논문과 출시 안내는 출력 해상도와 최적화 내용을 설명하며, 한 가지 종단 간 응답 시간 수치를 제시하지 않습니다. 공개 Studio 설정의 권장은 NVIDIA GPU 8장(각 32GB 이상 권장)이며 오프라인 CLI 구성은 4장입니다. 예를 들어 Avatar Pro와 Editing Pro 설정에서 기본 모델과 보정기는 각각 GPU 4장에 배정됩니다. (출처: [보고서 2.2–2.3절](https://arxiv.org/pdf/2612.05429v3#page=6), [공식 출시 안내의 추론 조건](https://www.genspi.com/en/vidu-s3/), [로컬 환경 요구 사항](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/README.md#L61-L90), [Avatar Pro GPU 설정](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/configs/engine/avatar_infer.yaml#L1-L11))

## 기술적 함의와 응용

공개 레포는 **Studio → Director → Engine**의 구성입니다. Studio는 브라우저에서 설명·영상·참조를 받습니다. Director는 Avatar에서 대화 음성과 동작용 설명을 만들고, Editing에서는 텍스트와 참조를 편집 설명으로 바꿉니다. Engine은 Pro·Mini 기본 모델과 과제별 보정기로 영상 프레임을 만든 뒤 H.264 스트림으로 보냅니다. 이 흐름과 설정은 레포를 정적으로 확인했으며, 모델을 구동해 성능을 다시 측정하지는 않았습니다. (출처: [고정 커밋의 구성 문서](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/README.md#L31-L59))

| 공개 과제 | Pro 기본 모델 (전체 / 활성) | Mini 기본 모델 | 공용 보정기 |
| --- | ---: | ---: | ---: |
| Avatar | 132.8B / 23.6B | 19.2B | 12.9B |
| Editing | 125.0B / 15.8B | 12.8B | 6.5B |

공개 Pro는 MoE 기본 모델의 W4A8 가중치, Mini는 밀집형 INT8 가중치를 제공합니다. 같은 과제의 Pro·Mini는 보정기를 공유합니다. 활성 파라미터는 한 번의 계산에서 쓰이는 부분을 뜻하며, 전체 전문가의 가중치를 보관하는 데 드는 용량과는 구분됩니다. 보고서가 다룬 Game은 확인한 공개 가중치 목록에 없습니다. (출처: [모델 사양](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/README.md#L46-L59), [공개 모델 카드의 체크포인트](https://huggingface.co/GensPI/Vidu-S3#checkpoints))

공식 출시 페이지에서는 웹 체험과 엔터프라이즈 API를 안내합니다. 별도로 GitHub의 커뮤니티 모델 라이선스는 대한민국·미국·영국·EU를 적용 제외 지역으로 지정하고, 그 지역에서 계약상 권리를 행사하려면 별도 서면 허가를 요구합니다. 공개 다운로드 링크와 지역별 라이선스 조건을 함께 확인해야 하는 이유입니다. (출처: [공식 출시 채널](https://www.genspi.com/en/vidu-s3/), [배포 라이선스 `I–II](https://github.com/shengshu-ai/Vidu-S3/blob/c03189aacaf4aed85d3cb26ef35ddae150c3086f/LICENSE#L15-L28))

Vidu S3의 공통 설계는 **무엇이 움직일지 정하는 일과 그 움직임을 화면으로 만드는 일을 나누는 것**입니다. Avatar에는 음성과 계획이, Editing에는 원본 영상이, Game에는 실행 중인 엔진이 다음 화면의 단서를 줍니다. 이 단서가 어디에서 오고 얼마나 오래 이어지는지 보면, 보고서의 화질 점수와 실제 상호작용에서 경험하는 연속성을 더 구체적으로 읽을 수 있습니다.
