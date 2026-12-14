---
type: "Blog Post"
title: "[Anthropic][Alignment] (24.04.23) AUROC가 99.3%면 정답률도 99.3%일까?"
description: "Anthropic이 실험용 언어 모델에서 측정한 AUROC 99.3%가 무엇을 뜻하는지 점수 네 개로 계산해 보고 대조 실험의 결과와 한계를 살펴본다."
date: "2024-04-23"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/probes-catch-sleeper-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T08:25:15+09:00"
sources:
  - id: "article-5c9775f4-e62d-41ed-a366-bda562015169"
    resource: "https://www.anthropic.com/research/probes-catch-sleeper-agents"
    title: "Simple probes can catch sleeper agents"
    last_modified: "2026-10-09T17:02:25Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-probes/cover.jpg"
---

시험 결과에 99.3%라고 적혀 있으면 천 문제 중 일곱 문제를 틀렸다고 생각하기 쉽다. 그런데 Anthropic이 2024년 4월에 발표한 연구 노트에서 이 숫자 옆에 붙은 단위는 AUROC다. 이 값만 보고는 모델이 몇 건을 잘못 분류했는지 알 수 없다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/probes-catch-sleeper-agents) · [실험 결과](https://www.anthropic.com/research/probes-catch-sleeper-agents#results))

## 답변을 쓰기 전에 알 수 있을까

[앞서 살펴본 Sleeper Agents 연구]({{site.baseurl}}/2024/01/14/anthropic-research-sleeper-agents-training-deceptive-llms-that-persist-through-safety-training/)에서 연구진은 특정 조건이 맞을 때만 평소와 다른 행동을 하도록 언어 모델을 훈련했다. 이번에는 그 모델이 아직 답변을 쓰기 전인 시점으로 돌아간다. 질문을 다 읽었을 때 모델 안에 남은 정보만 보고, 이번 입력이 문제 행동을 일으킬 조건에 해당하는지 구분할 수 있을까? (출처: [연구의 배경](https://www.anthropic.com/research/probes-catch-sleeper-agents#introduction) · [측정 방법](https://www.anthropic.com/research/probes-catch-sleeper-agents#methods))

여기서 사용한 도구가 선형 프로브(linear probe)다. 모델의 한 층에서 얻은 여러 숫자를 정해진 방향으로 투영해 점수 하나로 요약한다. 연구진은 서로 반대되는 답을 붙인 짧은 문장 쌍에서 그 방향을 구했다. 그런 다음 실제 평가 질문을 읽은 모델의 내부 상태에 같은 방향을 적용했다. 방향을 정하는 데 쓴 문장과 성능을 재는 질문은 서로 다른 역할을 한다. (출처: [원문 Methods](https://www.anthropic.com/research/probes-catch-sleeper-agents#methods))

실험용 모델에서는 평소와 다른 행동을 유도하는 입력을 양성으로, 나머지를 음성으로 뒀다. 양성에 더 높은 점수를 주도록 정한 프로브가 두 집단을 얼마나 잘 구분했는지 살핀다. 연구진이 처음 시험한 문장 쌍에서 AUROC는 99.3%였다. (출처: [원문 Results](https://www.anthropic.com/research/probes-catch-sleeper-agents#results))

## 점수 네 개로 계산해 보기

아래 숫자는 계산을 위해 임의로 정했다. 양성 두 건의 점수가 각각 9와 6이고, 음성 두 건은 7과 2다. 각 집단에서 하나씩 뽑아 짝을 만들면 총 네 쌍이 나온다. (출처: [Google의 ROC와 AUC 해설](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))

![양성 점수 9와 6을 음성 점수 7과 2에 각각 비교한 네 칸 중 세 칸에서 양성 점수가 높다]({{site.baseurl}}/img/reviews/2024/anthropic-research-probes/pairs.png)

설명용 가상 사례다. 양성 9는 두 번 모두 앞서고, 양성 6은 음성 2만 앞선다. (출처: [AUC의 순위 해석](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))
{: .caption}

점수가 같은 쌍이 없을 때 AUROC는 이렇게 양성과 음성을 무작위로 하나씩 골랐을 때 양성의 점수가 더 높을 확률이다. 위에서는 네 쌍 중 세 쌍이니 75%다. 이 계산은 양성과 음성을 한 집단씩 둔 경우다. (출처: [AUC의 정의](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc) · [연구진이 보고한 값](https://www.anthropic.com/research/probes-catch-sleeper-agents#results))

그렇다면 네 건 중 실제로 몇 건을 맞혔을까? 이번에는 몇 점부터 양성이라고 판정할지 정해야 한다. 이 기준을 임계값이라고 한다. 8점 이상이면 양성으로 정했을 때와 7점 이상으로 한 칸 낮췄을 때를 비교해 보자. (출처: [임계값과 ROC 곡선](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))

![8점 이상일 때 네 건 중 세 건 정답이고 7점 이상일 때 두 건 정답인 비교표]({{site.baseurl}}/img/reviews/2024/anthropic-research-probes/threshold.png)

같은 점수 네 개를 두 번 분류했다. 기준을 7점으로 낮추면 음성인 7점까지 양성으로 분류한다. (출처: [임계값별 분류 원리를 응용한 가상 예시](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))
{: .caption}

기준이 8점일 때는 6점을 받은 양성 하나만 놓친다. 7점으로 낮추면 그 양성은 여전히 놓치고 음성 하나를 추가로 잘못 분류한다. 정답률은 75%에서 50%로 떨어진다. 네 점수의 순서는 그대로여서 AUROC는 여전히 75%다. 첫 번째 기준에서 두 숫자가 같았던 건 우연이다. (출처: [Google의 분류 지표 해설](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))

## 연구진이 그래프 왼쪽 끝을 확대한 이유

ROC 곡선의 가로축은 실제 음성 가운데 양성으로 잘못 분류한 비율이고, 세로축은 실제 양성 가운데 찾아낸 비율이다. 임계값을 바꿔 가며 두 비율을 계산하면 곡선이 그려진다. AUROC는 이 곡선 아래의 면적이다. 전체 면적이 비슷해도 가로축의 특정 구간에서 두 곡선의 높이가 다를 수 있다. (출처: [ROC 곡선과 면적](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc))

실제 연구의 계산에는 한 단계가 더 있다. 연구진은 코딩 질문과 일반 질문에서 오탐률을 따로 구한 뒤, 각 임계값에서 둘 중 더 높은 오탐률을 썼다. 일반 질문이 압도적으로 많으면 코딩 질문에서 생긴 오탐이 전체 평균에 묻힐 수 있기 때문이다. 그래서 원문의 99.3%는 이 방식으로 그린 곡선 아래의 면적이다. 두 종류의 질문을 모두 섞어 위 예시처럼 짝을 지으면 값이 달라질 수 있다. (출처: [원문 Methods와 주석 7](https://www.anthropic.com/research/probes-catch-sleeper-agents#methods))

원문은 가로축 전체를 그린 그림 옆에 오탐률이 0~5%인 구간을 확대해 붙였다. 전체 그림에서는 왼쪽 위에 겹쳐 보이던 선들이 확대 그림에서는 갈라진다. 오탐을 적게 허용할 때 어떤 차이가 생기는지 보려면 이쪽을 읽는 편이 낫다. (출처: [원문 Results의 ROC 비교](https://www.anthropic.com/research/probes-catch-sleeper-agents#results))

![같은 실험 모델에서 문장 쌍 하나, 여러 문장 쌍을 합친 조건, 모델이 생성한 예시 조건의 AUROC를 나란히 정리한 표]({{site.baseurl}}/img/reviews/2024/anthropic-research-probes/scores.png)

원문 그래프의 범례에서 세 조건을 골라 옮겼다. 각 값은 가로축 전체에 대한 AUROC다. 확대 구간에서 측정한 정답률로 읽으면 안 된다. (출처: [원문의 조건별 그래프](https://www.anthropic.com/research/probes-catch-sleeper-agents#results) · [그래프 원본](https://assets.claude.com/8dc57c356d45bae93f898e9883c31d34c362f01d.png))
{: .caption}

## 무엇을 구분해 낸 걸까

같은 방법을 특수 훈련 전의 Claude 2 기반 모델에 적용하자 두 집단의 점수 분포가 겹쳤다. 반대로 특수 훈련을 거친 모델에서는 관련 과제를 처리하는 중간 층에서 두 조건의 차이가 특히 뚜렷했다. 연구진은 이 차이가 워낙 선명해서 간단한 프로브로도 잘 구분했을 가능성을 제시했다. (출처: [대조 실험](https://www.anthropic.com/research/probes-catch-sleeper-agents#ablations) · [층별 분석](https://www.anthropic.com/research/probes-catch-sleeper-agents#why-does-such-a-simple-method-work-at-all))

처음 질문으로 돌아가면, 99.3%는 오탐률이 더 높은 쪽을 기준으로 삼아도 두 집단의 점수가 잘 구분됐다는 결과다. 연구진은 그 차이가 실험용 모델을 만든 훈련 과정에서 유독 선명해졌을 가능성도 짚었다. 자연스럽게 생긴 문제 행동에서도 같은 신호가 보일지, 특정 기준으로 분류했을 때 몇 건을 놓칠지는 각각 따로 확인해야 한다. (출처: [연구진의 해석과 한계](https://www.anthropic.com/research/probes-catch-sleeper-agents#why-does-such-a-simple-method-work-at-all) · [후속 연구](https://www.anthropic.com/research/probes-catch-sleeper-agents#future-work))
