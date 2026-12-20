---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.07.09) 언어 모델이 로봇을 어느 층에서 제어할 때 잘 작동할까"
description: "앤스로픽의 로봇 평가에서 관절 직접 제어와 학습된 제어기를 사용하는 방식의 차이를 살펴봅니다."
date: "2026-07-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-plays-robotics"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-ee18f994-1ff7-4275-abb6-459121e24375"
    resource: "https://www.anthropic.com/research/claude-plays-robotics"
    title: "Claude plays robotics"
    last_modified: "2026-10-23T20:56:34Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-robotics/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-plays-robotics/"
---

사무실을 걷던 사족 로봇 앞에 작은 쓰레기통이 있었습니다. 카메라 화면을 본 Claude Opus 4.6도 쓰레기통을 알아봤습니다. 화면 정중앙에 그어 둔 십자선보다 왼쪽에 있으니 지나가도 된다고 판단했죠. 그런데 로봇은 쓰레기통에 다리가 걸렸고, 연구진이 멈출 때까지 쓰레기통을 몇 미터나 끌고 갔습니다. (출처: [Anthropic의 실제 Go2 주행 관찰](https://www.anthropic.com/research/claude-plays-robotics#whats-the-bottleneck))

이때 Claude가 한 일은 어디까지였을까요? 다리 네 개를 어떤 순서로 움직일지 정하는 일과, 지금 이대로 직진해도 될지 판단하는 일은 다릅니다. 앤스로픽의 Frontier Red Team은 언어 모델에 맡기는 일을 바꿔 가며 로봇이 어디까지 움직이는지 살펴봤습니다. (출처: [Claude plays robotics](https://www.anthropic.com/research/claude-plays-robotics))

## 판단을 어느 층에 맡기는지가 중요합니다

예를 들어 로봇이 오른쪽으로 기울기 시작했다고 해 보겠습니다. 직접 제어 방식에서는 모델이 관측값을 받아 모터마다 얼마만큼의 토크를 줄지 정합니다. 코드로 제어할 때는 모델이 파이썬 함수를 미리 짭니다. 로봇이 기울 때마다 이 함수가 센서 값을 읽고 바로 다음 동작을 계산합니다. (출처: [직접 제어와 코드 제어의 차이](https://www.anthropic.com/research/claude-plays-robotics#simple-settings))

![모터 토크를 매번 정하는 방식과 제어 코드를 작성하는 방식, 이미 학습한 보행 제어기를 활용하는 방식의 차이](/img/reviews/2026/anthropic-research-robotics/control.png)

언어 모델이 결정하는 내용을 기준으로 세 가지 방식을 나눴습니다. (출처: [제어 방식의 정의](https://www.anthropic.com/research/claude-plays-robotics#simple-settings) · [사족 로봇의 보행 제어](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))
{: .caption}

이미 걷는 법을 익힌 제어기가 있으면 조이스틱을 쓰듯 지시할 수 있습니다. 언어 모델은 전방 영상을 보고 앞뒤와 좌우로 움직일 속도, 회전 속도를 정합니다. 그 속도에 맞춰 다리를 움직이는 건 보행 제어기의 몫입니다. 연구진은 이 세 가지 외에 모델이 강화학습으로 제어기를 처음부터 훈련하는 방식도 실험했습니다. (출처: [이동 제어와 강화학습](https://www.anthropic.com/research/claude-plays-robotics#direct-control-is-bad-but-improving) · [조이스틱 방식의 입력과 출력](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))

### 로봇은 답을 기다려 주지 않습니다

이 연구의 다리 달린 로봇을 실시간으로 제어하려면 초당 약 83번, 대략 12밀리초마다 한 번씩 명령을 내려야 했습니다. 당시 모델은 추론 모드를 꺼도 한 번 응답하는 데 약 2.5~5초가 걸렸습니다. 그래서 직접 제어 실험에서는 모델이 다음 동작을 계산하는 동안 시뮬레이션을 멈췄습니다. (출처: [저수준 이동 제어의 응답 속도](https://www.anthropic.com/research/claude-plays-robotics#direct-control-is-bad-but-improving) · [실험에서 지연 시간을 다룬 방법](https://www.anthropic.com/research/claude-plays-robotics#latency))

시간을 멈춰 줘도 시작 자세에 따라 결과가 달랐습니다. Opus 4.6은 직접 제어로 이미 서 있는 Go2의 균형을 유지할 수 있었지만, 쓰러진 Go2를 일으켜 세우지는 못했습니다. 코드로 제어했을 때는 균형 유지 실험의 상한인 2초에 거의 도달했습니다. 이 기록만 보고 실제 로봇이 모델의 응답을 기다리며 균형을 잡을 수 있다고 해석하기는 어렵습니다. (출처: [Go2의 직접 제어와 코드 제어 결과](https://www.anthropic.com/research/claude-plays-robotics#direct-control-is-bad-but-improving))

## 언어 모델과 제어기의 역할을 나눴을 때

이번에는 걷는 동작을 보행 제어기에 맡겼습니다. 연구진은 파란색 X가 그려진 탁자 찾기, 정해진 순서로 지점 방문하기 등 11개 과제를 냈습니다. Opus 4.6과 4.7의 종합 점수만 보면 변화가 작습니다. 개별 과제를 꺼내 보면 이야기가 달라집니다. (출처: [이동 과제 11개와 종합 점수](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))

![Opus 4.7은 4.6보다 회전 오차 수정에서 24점, 출발점 복귀에서 11점 높고 보이지 않는 벽 우회에서 12점 낮다](/img/reviews/2026/anthropic-research-robotics/route.png)

각 모델이 가장 좋은 성적을 낸 추론 설정에서 세 과제의 점수 차이를 계산했습니다. (출처: [Opus 4.6과 4.7의 과제별 비교](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))
{: .caption}

가령 회전 명령을 내린 뒤 카메라를 보면 생각보다 덜 돌았다는 걸 알 수 있습니다. 이걸 알아채고 방향을 바로잡는 과제에서는 4.7이 24점 앞섰습니다. 반면 목표가 눈앞에 보이는데 보이지 않는 벽에 막혀 우회해야 하는 과제에서는 15%에서 3%로 떨어졌습니다. 이미 내린 명령의 오차를 고치는 일과 막힌 길을 돌아갈 경로를 다시 짜는 일에서 결과가 엇갈렸습니다.

## 로봇 팔에 전용 모델을 붙이면 누가 누구를 도울까

이번엔 고정식 로봇 팔로 접시를 집어 가스레인지 위에 올려놓는 과제를 생각해 보겠습니다. 모델은 카메라 영상과 집게의 힘 센서 값을 받습니다. 접시의 좌표는 따로 주지 않습니다. 직접 제어 조건에서는 모델이 팔 끝의 움직임과 집게 동작을 나타내는 값 일곱 개를 매번 결정합니다. (출처: [Franka Panda 로봇 팔의 직접 제어](https://www.anthropic.com/research/claude-plays-robotics#direct-control-is-bad-but-improving))

여기에 영상과 언어 지시를 받아 행동을 제안하는 VLA(Vision-Language-Action) 모델인 MolmoAct를 붙였습니다. 언어 모델은 제안을 그대로 보내거나 일부를 고치거나 아예 다른 동작으로 바꿀 수 있습니다. 어느 쪽에 도움이 됐는지 보려면 비교 기준이 두 개 필요합니다. (출처: [MolmoAct와 언어 모델의 역할 분담](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))

![LIBERO 40개 과제에서 Opus 4.6 직접 제어 성공률은 3.5%, MolmoAct와 함께 쓰면 76%, MolmoAct 단독은 86%다](/img/reviews/2026/anthropic-research-robotics/result.png)

시뮬레이션 과제 40개를 각각 다섯 번씩 시험했습니다. 두 그림의 왼쪽 패널에서 과제 성공률을 옮겼습니다. (출처: [직접 제어 결과](https://www.anthropic.com/research/claude-plays-robotics#direct-control-is-bad-but-improving) · [VLA를 쓴 결과와 단독 기준선](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap) · [시행 횟수](https://www.anthropic.com/research/claude-plays-robotics#appendix))
{: .caption}

Opus 4.6 입장에선 과제를 끝까지 마친 비율이 3.5%에서 76%로 뛰었습니다. 그런데 MolmoAct를 혼자 두면 성공률이 86%였습니다. 여기에 Opus 4.6이 개입하면서 오히려 10%포인트 낮아진 셈입니다.

그렇다면 제안을 항상 따르는 게 좋을까요? 연구진은 MolmoAct 혼자서는 기준 실험에서 한 번도 완수하지 못한 과제 세 개를 따로 준비했습니다. Opus 4.6이 제안을 그대로 전달한 비율은 기존 과제에서 77%, 새 과제에서 27%였습니다. 이 비율은 동작을 나타내는 값 일곱 개를 모두 그대로 보낸 경우만 셉니다. 잘못된 제안을 거르는 일과 더 나은 동작을 찾아 과제를 끝내는 일은 구분해야 합니다. (출처: [익숙한 과제와 새 과제에서 제안을 따른 비율](https://www.anthropic.com/research/claude-plays-robotics#tools-bridge-some-of-the-gap))

## 카메라 영상에서 한 점을 짚어 물을 수 있다면

연구진은 집게에 달린 카메라 화면에 빨간 커서를 띄웠습니다. 모델은 커서를 옮겨 그 지점에 무슨 물체가 있는지, 거리가 얼마나 되는지 물을 수 있었습니다. (출처: [커서와 깊이 지도, 물체별 영역 표시 예시](https://www.anthropic.com/research/claude-plays-robotics#whats-the-bottleneck))

![Mythos Preview가 기본 영상만 받았을 때 50회 중 3회, 커서를 썼을 때 50회 중 16회에 성공했다](/img/reviews/2026/anthropic-research-robotics/aid.png)

Mythos Preview의 로봇 팔 직접 제어 실험입니다. 점 하나가 시도 한 번이며, 진한 점은 성공 횟수를 나타냅니다. (출처: [시각 보조 도구별 성공률](https://www.anthropic.com/research/claude-plays-robotics#whats-the-bottleneck) · [10개 과제의 실험 구성](https://www.anthropic.com/research/claude-plays-robotics#appendix))
{: .caption}

기본 영상만 봤을 때 6%였던 성공률이 커서를 쓰자 32%로 올랐습니다. 이 실험은 과제 10개만 골라 조건마다 50번씩 진행했습니다. 모델도 과제 수도 달라서 앞서 본 76%와 바로 비교할 수는 없습니다.

처음의 쓰레기통으로 돌아가 보겠습니다. 로봇이 어느 쪽을 향하는지 가늠할 때는 카메라의 십자선이 도움이 됐습니다. 하지만 화면 중앙에서 살짝 벗어난 물체도 로봇 다리에는 걸릴 수 있습니다. 그래서 “Claude가 로봇을 움직였다”는 말을 들으면 두 가지를 먼저 확인해 볼 만합니다. 모델이 직접 정한 동작은 무엇이었고, 그 동작을 결정할 때 어떤 정보를 볼 수 있었을까요?
