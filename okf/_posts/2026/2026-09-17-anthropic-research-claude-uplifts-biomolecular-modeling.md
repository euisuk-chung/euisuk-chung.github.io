---
type: "Blog Post"
title: "[Anthropic][Science] (26.09.17) 생체분자 모형에서 계산 시간과 메모리를 어떻게 읽을까"
description: "앤스로픽이 공개한 생체분자 모델 실행 성능의 개선과 측정 범위를 설명합니다."
date: "2026-09-17"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "article-19136af8-e16d-48f9-a051-9165c35170cc"
    resource: "https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling"
    title: "How Claude is uplifting biomolecular modeling"
    last_modified: "2026-11-13T22:37:05.592Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-modeling/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-uplifts-biomolecular-modeling/"
---

40분씩 기다리던 계산이 네 배 빨라졌다면, 이제 10분 뒤에 결과를 보러 가도 될까요? 앤스로픽이 공개한 생체분자 모델의 속도 그래프에서 먼저 눈여겨볼 곳은 세로축입니다. **Forward pass speed-up**이라고 적혀 있습니다. 데이터를 읽기 시작한 순간부터 결과를 확인할 때까지 줄곧 시계를 돌린 건 아닙니다. (출처: [앤스로픽의 연구 소개](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling) · [구조 예측 모델의 속도 그래프](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))

## 40분 가운데 모델이 계산한 시간

앤스로픽은 Claude를 이용해 4주도 안 돼 공개 모델 30여 개의 실행 성능을 개선했다고 밝혔습니다. 수치 정밀도에 작은 차이를 허용했을 때 평균 속도는 기존의 약 4배였고, 출력이 같아야 하는 조건에서는 2배에 가까웠습니다. 4주는 코드를 개선하는 데 걸린 기간이고, 4배는 개선한 코드로 모델을 실행했을 때의 속도입니다. (출처: [발표 요약과 비교 조건](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling))

![입력 준비와 결과 확인 사이에서 모델이 예측값을 계산하는 순전파 구간](/img/reviews/2026/anthropic-research-modeling/clock.png)

모델이 입력을 받아 예측값을 계산하는 구간을 순전파라고 합니다. (출처: [구조 예측 그래프의 측정 구간을 바탕으로 그린 도식](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))
{: .caption}

가상의 예를 들어 보겠습니다. 총 40분 가운데 순전파에 24분이 걸리고, 데이터를 준비하고 출력을 확인하는 데 16분이 걸립니다. 순전파만 네 배 빨라지면 이 구간은 6분으로 줄어듭니다. 앞뒤의 16분은 그대로 남으니 결과를 보는 시점은 **22분 뒤**입니다.

![기존 40분과 변경 후 22분에서 계산 시간만 24분에서 6분으로 줄어든 예시](/img/reviews/2026/anthropic-research-modeling/minutes.png)

설명용으로 가정한 시간입니다. 전체로 보면 18분을 아꼈고 속도는 약 1.8배가 됐습니다.
{: .caption}

## 평균 4배 옆에 붙은 모델 수

원문의 구조 예측 그래프에는 모델별 결과와 이를 모은 작은 그래프가 함께 있습니다. 기존 속도를 1로 두고 비교한 오른쪽 아래 그래프를 옮겨 봤습니다. (출처: [구조 예측 모델의 순전파 속도 비교](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))

![기존 대비 Exact는 14개 모델 평균 1.6배, Fast는 13개 평균 4.2배, Big은 14개 평균 3.5배](/img/reviews/2026/anthropic-research-modeling/panel.png)

각 설정의 평균과 모델 수를 표시했습니다. 개별 모델의 값과 오차 막대는 원문에서 확인할 수 있습니다. (출처: [속도 그래프 오른쪽 아래 패널 재구성](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))
{: .caption}

출력을 동일하게 유지한 Exact는 14개 모델에서 평균 1.6배였습니다. Fast는 13개에서 4.2배, 메모리 사용량을 줄인 Big은 14개에서 3.5배였습니다. 발표 요약의 ‘2배에 가깝다’와 여기서 본 ‘1.6배’는 집계 범위가 다릅니다. 요약에는 구조 예측 외에 다른 종류의 모델도 들어갑니다. 이 그래프 안에서도 Fast에 들어간 모델 수가 다른 두 설정과 다릅니다. (출처: [전체 연구 범위](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling) · [구조 예측 그래프와 캡션](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))

평균을 내는 방식에 따라서도 답이 달라집니다. 작업 A와 B를 한 번씩 실행한다고 가정해 보겠습니다. A는 10분에서 5분으로, B는 90분에서 15분으로 줄었습니다.

![작업 A의 속도는 두 배, 작업 B는 여섯 배가 된 가상 사례](/img/reviews/2026/anthropic-research-modeling/mean.png)

두 작업의 속도 배율과 총 실행 시간을 따로 계산해 보는 예시입니다.
{: .caption}

작업별 배율인 2와 6의 산술평균은 4입니다. 두 작업을 차례로 마칠 때까지 잰 시간은 100분에서 20분으로 줄었으니 이쪽은 5배입니다. 원래 오래 걸리던 B에서 75분을 아낀 덕분입니다. 내 작업이 언제 끝날지 궁금할 때는 각 작업에 원래 몇 분씩 걸렸는지도 알아야 합니다.

## 같은 출력과 비슷한 평가 결과

합격선이 80점인 시험에서 두 답안이 81점과 83점을 받았다고 해 보겠습니다. 둘 다 합격했다는 사실만으로 점수가 같은지, 같은 문제를 틀렸는지는 알 수 없습니다.

앤스로픽은 분자들이 맞닿는 부분을 얼마나 잘 예측했는지 여러 사례를 모아 평가했습니다. 이 평가에서 기본 설정과 빠른 설정 사이에 통계적으로 뚜렷한 차이를 찾지 못했다고 보고했습니다. 개별 입력에서 출력값이 하나하나 일치하는지 확인하려면 별도의 비교가 필요합니다. (출처: [빠른 설정과 기본 설정의 평가 결과](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#accelerating-protein-structure-prediction-and-design-models))

## 메모리가 줄어도 예측을 따로 확인하는 이유

어떤 작업에 최대 12GB가 필요하고 지금 쓸 수 있는 메모리가 8GB라면, 다른 장비에서 그 작업이 2분 만에 끝났더라도 내 장비에서는 메모리가 4GB 부족합니다. 실행 시간과 함께 메모리를 가장 많이 쓴 순간의 사용량도 봐야 합니다.

연구팀은 입력 크기를 토큰 수로 표시했습니다. 여기서 토큰은 단백질의 아미노산, 핵산의 뉴클레오타이드, 작은 분자와 이온의 원자 등을 세는 단위입니다. 앤스로픽은 GPU 노드 한 대에서 1만 토큰을 넘는 입력을 처리하고 실험으로 확인한 구조와 잘 맞는 예측을 얻은 사례를 소개했습니다. (출처: [토큰의 의미](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling) · [큰 입력에 대한 결과 비교](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#enabling-modeling-of-massive-biomolecular-systems))

![큰 입력을 계산한 뒤 실험 구조와 잘 맞은 사례와 맞지 않은 사례를 구분한 도식](/img/reviews/2026/anthropic-research-modeling/results.png)

원문 그림의 위 세 줄과 아래 한 줄에 해당하는 사례를 나눴습니다. 줄 수는 성공률을 나타내지 않습니다. (출처: [대규모 입력 그림과 캡션 재구성](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#enabling-modeling-of-massive-biomolecular-systems))
{: .caption}

그림 맨 아래에는 더 큰 입력의 계산을 끝냈지만 실제 구조와 맞지 않았던 사례도 있습니다. 이 비교에 등장하는 장비는 한 노드에 GPU가 8개였습니다. ‘한 노드에서 실행했다’고 할 때 GPU 하나로 계산했다고 읽으면 장비 규모부터 달라집니다. (출처: [대규모 입력 사례와 장비 설명](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling#enabling-modeling-of-massive-biomolecular-systems))

처음의 40분으로 돌아오면, 다음번에 결과를 확인하러 갈 시각을 정하는 데 가장 유용한 기록은 지난번에 순전파가 차지한 24분입니다. 거기에 비교한 모델과 출력 조건까지 같아야 그래프의 속도 배율을 내 작업에 대입해 볼 수 있습니다.
