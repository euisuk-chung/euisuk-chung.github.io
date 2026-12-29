---
type: "Blog Post"
title: "[OpenAI][Publication] (16.10.11) 역동역학 모델로 시뮬레이션에서 현실로 옮기기"
description: "탄성 줄을 단 로봇 팔의 궤적을 따라가며 시뮬레이터가 예측한 다음 관측값으로 실제 팔에 보낼 명령을 학습하는 방법을 살펴봅니다."
date: "2016-10-11"
tags:
  - "OpenAI"
resource: "https://openai.com/index/transfer-from-simulation-to-real-world-through-learning-deep-inverse-dynamics-model/"
generated:
  by: "process:openai-research"
  at: "2026-12-28T21:01:32+09:00"
sources:
  - id: "2ZZmVEyWQzyQ87GA34Sa8g"
    resource: "https://openai.com/index/transfer-from-simulation-to-real-world-through-learning-deep-inverse-dynamics-model/"
    title: "Transfer from simulation to real world through learning deep inverse dynamics model"
    last_modified: "2026-12-18T02:39:40.119Z"
  - id: "arXiv:1610.03518v1"
    resource: "https://arxiv.org/abs/1610.03518v1"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-transfer-inverse-dynamics/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/YzhjHpmyMqc"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=YzhjHpmyMqc">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

로봇 팔 중간에 탄성 줄을 걸고 팔을 앞뒤로 흔들어 봅니다. 줄이 팽팽해지는 쪽으로 움직일 때와 줄이 당겨 주는 쪽으로 돌아올 때, 같은 크기의 명령을 보내면 팔이 같은 거리만큼 움직일까요?

시뮬레이터에 줄이 없다면 그 안에서 잘 움직이던 팔도 실제로는 목표 궤적에서 벗어날 겁니다. 팔을 어디까지 움직일지는 이미 정해져 있습니다. 그렇다면 줄의 탄성부터 다시 측정해야 할까요? 2016년 OpenAI 연구팀은 시뮬레이터에서 **한 번 더 움직인 뒤에 보일 관측값**을 구하고, 실제 로봇이 그 값에 가까워지려면 어떤 명령을 보내야 할지 학습했습니다. (출처: [OpenAI 연구 소개](https://openai.com/index/transfer-from-simulation-to-real-world-through-learning-deep-inverse-dynamics-model/) · [Christiano 외, 논문 그림 1](https://arxiv.org/pdf/1610.03518v1#page=3))

## 다음 관절 각도를 알고 있다면

설명을 위해 관절 하나만 생각해 보겠습니다. 지금 각도가 30도이고 시뮬레이터에서 명령을 한 번 내렸더니 32도가 됐습니다. 실제 팔에 같은 명령을 보냈더니 31도까지만 움직였습니다. 이때 부족한 1도를 다음 명령에 그대로 더해도 될까요?

팔이 아직 가속하는 중인지, 반대 방향으로 움직이다 막 멈췄는지에 따라 결과가 달라질 수 있습니다. 기어가 맞물리기 전의 유격처럼 관절 각도 하나로는 알기 어려운 조건도 있습니다. 그래서 연구팀은 최근 관측값과 그 사이에 보낸 명령을 함께 봤습니다. 예시에서 30도까지 어떻게 왔는지 알려 주고, 다음에 32도가 되려면 지금 어떤 명령이 필요한지 묻는 식입니다. (출처: [논문 III.A–B절](https://arxiv.org/pdf/1610.03518v1#page=3))

이 과정을 한 제어 주기만큼 풀어 쓰면 아래와 같습니다. 최근까지의 기록을 h로 줄여 썼습니다. (출처: [논문 III.B절](https://arxiv.org/pdf/1610.03518v1#page=3))

```math
\begin{aligned}
a_s &= \pi_s(h) \\
\hat{o}_{t+1} &= o(T_s(h,a_s)) \\
a_r &= \phi(h,\hat{o}_{t+1})
\end{aligned}
```

1. 시뮬레이터에서 쓰던 정책이 최근 기록을 보고 명령을 고릅니다. 식의 첫 번째 항에서 아래첨자 s는 시뮬레이터를 가리킵니다.
2. 순동역학 모델 T가 그 명령을 실행했을 때의 다음 상태를 계산합니다. 여기에 관측 함수 o를 적용하면 센서로 읽을 목표값이 나옵니다. 앞에서 예로 든 32도입니다.
3. 역동역학 모델 φ가 최근 기록과 목표값을 받아 실제 팔에 보낼 명령을 내놓습니다. 마지막 아래첨자 r은 실제 로봇을 뜻합니다. 팔을 한 번 움직이고 새로 읽은 관측값을 기록에 넣어 다시 계산합니다.

두 환경에서 제어할 수 있는 자유도가 같고 관측값이 서로 대응한다면, 로봇에 명령을 보내는 형식은 달라도 됩니다. 가령 시뮬레이터에서는 관절 하나에 명령을 하나 보내고, 실물에서는 서로 반대쪽으로 당기는 케이블 두 개를 조절할 수도 있습니다. 다만 연구팀은 환경 차이가 작을 때 기존 명령에 보정값을 더하는 방식도 썼습니다. 이 경우에는 원래 명령도 필요하고 두 값을 더할 수 있어야 합니다. (출처: [논문 4쪽](https://arxiv.org/pdf/1610.03518v1#page=4) · [논문 6쪽의 보정식](https://arxiv.org/pdf/1610.03518v1#page=6))

## 학습할 때는 방금 보낸 명령을 가립니다

앞의 예에서 실제 팔이 31도까지 움직였다고 해 보죠. 목표였던 32도에 미치지 못한 기록도 쓸모가 있습니다. **30도에서 출발해 31도에 도착한 명령**은 정확히 알고 있기 때문입니다. 이 명령을 정답으로 두고, 명령 직전까지의 기록과 실제로 도착한 31도를 신경망에 넣습니다. 여기에 목표였던 32도를 넣으면 31도까지만 움직인 명령을 32도로 가는 정답으로 가르치게 됩니다. (출처: [논문 III.C절](https://arxiv.org/pdf/1610.03518v1#page=4))

| 구분 | 최근 기록에 덧붙이는 값 | 모델이 맞힐 명령 |
| --- | --- | --- |
| 학습 | 실제로 관측한 31도 | 방금 보낸 명령 |
| 실행 | 시뮬레이터가 예측한 32도 | 지금 보낼 명령 |

그렇다고 31도에 도착한 기록만 쌓아서는 32도로 가는 명령을 제대로 배웠는지 알기 어렵습니다. 연구팀은 현재 모델로 로봇을 움직이다가 일부 시점에 명령을 바꿔 주변 동작도 수집했습니다. 매번 크게 흔들면 정작 따라가야 할 경로에서 멀어집니다. 반대로 거의 바꾸지 않으면 비슷한 예시만 쌓입니다. 이 점 때문에 어떤 구간에서 데이터를 모았는지가 중요합니다. (출처: [논문 III.D절](https://arxiv.org/pdf/1610.03518v1#page=4))

모델 자체는 단순합니다. 관측값과 행동, 다음 관측값을 한 벡터로 이어 붙이고 평균 0, 분산 1로 정규화합니다. 각각 256개 유닛을 둔 완전연결 은닉층 두 개에 ReLU를 쓰고 마지막 층에서 명령을 출력합니다. 실제 환경에서 매번 동작에 점수를 매길 필요는 없지만, 명령과 그 결과를 짝지은 실제 기록은 있어야 합니다. (출처: [논문 III.E절](https://arxiv.org/pdf/1610.03518v1#page=4) · [논문 IV.A절](https://arxiv.org/pdf/1610.03518v1#page=5))

## 직전 기록을 더 주면 얼마나 빨리 배울까

시뮬레이터 두 개를 두고 한쪽의 중력이나 모터 잡음을 바꾸면 조건을 통제하면서 비교할 수 있습니다. 아래는 한 발로 뛰는 Hopper와 사람 모양의 Humanoid에서 전문가 정책 성능의 75%에 도달할 때까지 모은 샘플 수입니다. 토크가 클 때 주는 벌점은 뺐습니다. 예를 들어 중력이 커져 더 큰 힘을 써야 하는데 여기에 벌점을 매기면, 동작을 얼마나 잘 따라 했는지 해석하기 어려워집니다. (출처: [논문 그림 3과 각주 2](https://arxiv.org/pdf/1610.03518v1#page=5) · [논문 그림 4](https://arxiv.org/pdf/1610.03518v1#page=6))

| 환경 | 모터 잡음 조건 | 이력 제외 | 이력 포함 |
| --- | --- | ---: | ---: |
| Hopper | 없음 | 31,000 | 24,000 |
| Hopper | 표준편차 1.0, 상관 0.9 | 157,000 | 121,000 |
| Humanoid | 없음 | 13,000 | 16,000 |
| Humanoid | 표준편차 1.0, 상관 0.9 | 미보고(N/A) | 미보고(N/A) |

바로 전 명령이 어느 쪽으로 빗나갔는지 알면 다음에도 비슷한 오차가 날 때 도움이 되겠죠. 잡음이 시간에 따라 이어지는 Hopper 조건에서는 이력을 넣자 필요한 샘플이 36,000개 줄었습니다. 그런데 잡음이 없는 Humanoid에서는 오히려 3,000개 늘었습니다. 표의 빈칸도 0개로 계산할 수 없습니다. 이력의 효과를 보려면 환경과 잡음 조건을 맞춘 뒤 같은 행에서 비교해야 합니다. (출처: [논문 그림 4](https://arxiv.org/pdf/1610.03518v1#page=6))

## 탄성 줄을 걸었을 때 팔은 얼마나 빗나갔을까

실제 Fetch 로봇에서는 팔 중간에 탄성 줄을 걸고 빠르게 왕복시켰습니다. 초당 10번 위치 명령을 보냈고, 비교 대상으로 시뮬레이터의 상태를 목표로 삼는 PD 제어기를 썼습니다. PD 제어기는 목표에서 얼마나 벗어났는지와 그 오차가 얼마나 빠르게 변하는지를 함께 봅니다. 여기서 측정한 값은 시뮬레이터와 실제 로봇에서 관측한 궤적 사이의 정규화 거리입니다. (출처: [논문 IV.B절](https://arxiv.org/pdf/1610.03518v1#page=6))

![탄성 줄을 연결한 Fetch 팔의 평균 정규화 거리는 역동역학 모델 3.72%, PD 제어 4.49%입니다.]({{ '/img/reviews/2016/openai-research-transfer-inverse-dynamics/figure.png' | relative_url }})

Fetch 팔 왕복 실험 10회의 평균입니다. 거리가 작을수록 목표 궤적에 가깝습니다. (출처: [논문 그림 5 수치로 다시 그린 그래프](https://arxiv.org/pdf/1610.03518v1#page=7))
{: .caption}

두 평균의 차이는 0.77%포인트입니다. 이 수치로 팔을 열 번 흔들어 몇 번 성공했는지, 손끝이 몇 센티미터 빗나갔는지는 알 수 없습니다. 논문은 그림 5의 설명에서 분산을 언급하고 표에는 ± 값을 붙였습니다. 이 표기만으로 신뢰구간이나 통계적 유의성을 판단하기도 어렵습니다. (출처: [논문 그림 5](https://arxiv.org/pdf/1610.03518v1#page=7))

## 카메라로 팔을 본다면

처음 예에서 30도와 32도를 두 환경에 그대로 쓸 수 있었던 이유는 관절 각도가 같은 대상을 같은 기준으로 나타낸다고 가정했기 때문입니다. 카메라가 보는 팔은 어떨까요? 관절 각도가 같아도 조명이 달라지면 픽셀값이 바뀝니다. 시뮬레이터가 제시한 다음 화면과 실제 카메라 영상의 차이 중 얼마가 팔의 움직임 때문인지부터 가려야 합니다. 연구팀도 영상과 깊이 센서의 관측 차이를 남은 문제로 꼽았습니다. (출처: [논문 V절](https://arxiv.org/pdf/1610.03518v1#page=7))

비슷한 실험을 설계한다면 팔을 같은 자세에 멈춰 놓고 양쪽 센서가 어떤 값을 내놓는지부터 비교해 보겠습니다. 멈춰 있을 때도 관측값이 어긋나는 경우와, 같은 자세에서 명령을 보낸 뒤에야 차이가 벌어지는 경우는 손볼 곳이 다릅니다. 후자라면 목표를 정하는 기존 정책을 유지한 채 그 목표에 도달하는 명령을 다시 배워 볼 만합니다.
