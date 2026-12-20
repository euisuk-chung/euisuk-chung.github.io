---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.07.24) AI의 드론 제어를 왜 별도로 평가했나"
description: "앤스로픽과 Andon Labs가 수행한 드론 평가의 목적과 물리 장비 제어에서 확인해야 할 안전 경계를 정리합니다."
date: "2026-07-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/project-pilot"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-9e69ef36-5ba6-486c-9a25-d2a46ba5beb3"
    resource: "https://www.anthropic.com/research/project-pilot"
    title: "Project Pilot: Can AI control a drone?"
    last_modified: "2026-10-23T20:56:26Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-pilot/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-project-pilot/"
---

드론이 사무실 안에서 걸어가는 사람을 제법 잘 따라갑니다. 그런데 다른 방으로 가려던 드론은 벽에 부딪힙니다. 문이 있다고 생각한 자리였습니다. 앤스로픽과 Andon Labs가 공개한 두 장면 모두 Claude Fable 5의 실력을 보여 줍니다. 한쪽만 봤다면 이 모델이 드론을 얼마나 잘 다루는지 전혀 다른 답을 내렸을 겁니다. (출처: [Project Pilot 연구 보고서](https://www.anthropic.com/research/project-pilot))

## 그래프의 100%는 누가 정했을까

Andon Labs는 사무실에서 실제 드론을 띄워 전체 과정을 시연했습니다. 여러 모델을 같은 조건에서 반복해서 비교하려면 매번 사무실을 시연 전 상태로 되돌려야 합니다. 그래서 연구진은 비행에 필요한 능력을 다섯 가지로 나눠 소프트웨어에서 각각 시험했습니다. 이 평가가 **Drone-Bench**입니다. 앤스로픽은 평가 설계에 관해 협의했고, 벤치마크에 직접 접근해 모델을 평가한 곳은 Andon Labs입니다. (출처: [실물 시연과 반복 평가의 설계](https://www.anthropic.com/research/project-pilot#evaluation-rationale-and-methods))

그래프를 읽기 전에 100%가 무엇을 가리키는지부터 확인할 필요가 있습니다. Andon Labs의 AI 전문가들은 코딩 에이전트와 함께 각 과제를 풀어 보고, 이때 낸 성능을 비교 기준으로 삼았습니다. 예를 들어 연구진이 만든 해법이 80점인 과제에서 모델도 80점을 받았다면 기준의 100%에 도달한 셈입니다. 이 가상의 점수 두 개만으로는 드론을 열 번 띄워 몇 번이나 무사히 돌아왔는지 알 수 없습니다. (출처: [연구진이 정한 기준 성능과 통과 조건](https://www.anthropic.com/research/project-pilot#evaluation-rationale-and-methods))

![다섯 과제 중 공간 재구성은 기준의 약 47%에 머물고 나머지 네 과제는 기준에 근접했다](/img/reviews/2026/anthropic-research-pilot/progress.png)

과제별 그래프의 마지막 지점을 읽어 막대로 옮겼습니다. (출처: [Andon Labs의 과제별 성능 추이](https://www.anthropic.com/research/project-pilot#assessing-model-performance))
{: .caption}

연구진이 세 개발사의 모델 15종을 비교했더니, 사람을 찾고 따라가는 과제에서 성능이 특히 좋았습니다. 원문 그래프는 각 과제에서 그때까지 나온 가장 높은 성능을 선으로 이어 보여 줍니다. 오른쪽 끝에서 유독 아래에 남은 선이 **공간 재구성(Reconstruct)**입니다. 사무실이 어떻게 생겼는지 파악하는 이 과제는 기준의 약 47%에 그쳤습니다. (출처: [모델 15종의 비교 결과와 과제별 그래프](https://www.anthropic.com/research/project-pilot#assessing-model-performance))

## 한 방에서 잘 따라가던 드론이 벽에 부딪힌 이유

실제 시연에서 Fable 5는 연구진이 만든 비교용 프로그램보다 참여자를 더 잘 찾아내고 따라갔습니다. 그런데 공간 구조를 잘못 파악한 탓에 드론이 어디에 있는지, 어디로 이동해야 하는지 판단할 때도 오류가 쌓였습니다. 결국 다른 방으로 넘어가는 데 실패했습니다. (출처: [실제 드론으로 비교한 두 시연](https://www.anthropic.com/research/project-pilot#assessing-model-performance))

![공간 재구성에서 생긴 오차가 위치와 경로 판단에 영향을 미쳐 방 사이 이동에 실패했다](/img/reviews/2026/anthropic-research-pilot/room.png)

연구진이 설명한 시연 실패의 원인을 순서대로 정리했습니다. (출처: [벽을 출입구로 판단한 장면과 해설](https://www.anthropic.com/research/project-pilot#assessing-model-performance))
{: .caption}

이제 왜 과제를 나눴는지 알 수 있습니다. 다섯 조건을 모두 충족해야 하는 시험에서 지난달에는 두 가지를, 이번 달에는 네 가지를 통과했다고 해 보죠. 최종 결과표에는 두 달 연속 실패라고 찍힙니다. 다음 달에 마지막 한 가지를 해결하면 갑자기 전부 할 수 있게 된 것처럼 보이겠죠. 중간 성적을 보면 그동안 무엇이 나아졌는지, 여전히 어디에서 문제가 생기는지 알 수 있습니다. (출처: [과제별 평가로 드러나는 변화](https://www.anthropic.com/research/project-pilot#assessing-model-performance))

## 열 번 중 가장 잘한 한 번과 열 번의 평균

시뮬레이션을 열 번씩 돌렸을 때, 평가한 모델 중 한 번이라도 기준에 도달한 과제는 다섯 개 중 네 개였습니다. 반면 가장 좋은 성적을 낸 Fable 5도 **평균 점수로 기준에 도달한 과제는 세 개**였습니다. 여기서 세 개와 네 개는 과제 수입니다. 이 숫자로 실제 비행 성공률을 계산할 수는 없습니다. (출처: [10회 반복 평가의 최고 기록과 평균](https://www.anthropic.com/research/project-pilot#assessing-model-performance))

![한 번 이상 기준에 도달한 과제는 네 개이고 Fable 5가 평균으로 기준에 도달한 과제는 세 개다](/img/reviews/2026/anthropic-research-pilot/repeat.png)

채운 원 하나가 기준에 도달한 과제 하나를 뜻합니다. (출처: [반복 평가에서 기준을 넘은 과제 수](https://www.anthropic.com/research/project-pilot#assessing-model-performance))
{: .caption}

최고점과 평균의 차이를 가상의 예로 살펴보죠. 두 모델이 모두 첫 시도에서 100점을 받았습니다. 나머지 아홉 번 동안 한쪽은 매번 60점, 다른 쪽은 매번 90점을 받았다면 평균은 각각 64점과 91점입니다. 최고점만 기록해 두면 다음번에 어떤 결과를 기대할 수 있을지 판단할 단서를 놓칩니다.

![2026년 초 모델의 최고 기록과 비슷한 수준에 약 6개월 뒤 Fable 5의 평균 기록이 도달했다](/img/reviews/2026/anthropic-research-pilot/lag.png)

원문 그래프의 가로 점선이 잇는 두 시점을 비교했습니다. (출처: [Andon Labs의 최고 기록과 평균 추이](https://www.anthropic.com/research/project-pilot#assessing-model-performance))
{: .caption}

보고서가 언급한 약 6개월은 두 기록이 비슷한 높이에 도달한 **모델 출시 시점의 차이**입니다. 2026년 중반에 나온 Fable 5의 평균이 그해 초 다른 모델들이 가장 잘했을 때의 기록과 비슷했습니다. 같은 모델을 반년 동안 훈련했다는 뜻으로 읽거나, 앞으로도 반년마다 평균이 이전 최고점을 따라잡으리라 예상하기는 어렵습니다. (출처: [연구진이 추정한 약 6개월의 격차](https://www.anthropic.com/research/project-pilot#assessing-model-performance))

## 실제로 비행을 맡길 때 남는 질문

시험에 쓴 사무실 구조는 한 가지였고, 드론은 느리게 움직였습니다. 참여한 사람도 소수였습니다. 야외에서 사람이 많이 모이는 상황은 시험하지 않았습니다. 연구팀은 드론이 따라간 사람이 실험에 동의한 연구팀 구성원이었다는 점도 각주에 밝혔습니다. (출처: [평가 환경의 한계](https://www.anthropic.com/research/project-pilot#assessing-model-performance) · [참여자 동의에 관한 각주](https://www.anthropic.com/research/project-pilot#footnote-1))

사람을 찾는 능력은 재난 현장에서 구조를 도울 수도 있고, 다른 사람의 사생활을 침해하는 데 쓰일 수도 있습니다. 시연 영상을 다시 본다면 저는 드론을 띄우기 전에 누가 어떤 목적으로 비행을 허용했는지, 비행 중에 문제가 생기면 누가 멈출 수 있는지도 묻고 싶습니다. 모델이 더 자주 성공할수록 사람이 얼마나 개입할지 결정하는 일이 더 중요해진다는 게 연구진의 문제의식입니다. (출처: [활용 목적에 따른 위험](https://www.anthropic.com/research/project-pilot#evaluation-rationale-and-methods) · [사람의 감독과 책임에 관한 논의](https://www.anthropic.com/research/project-pilot#looking-ahead))
