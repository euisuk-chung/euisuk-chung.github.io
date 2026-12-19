---
type: "Blog Post"
title: "[Anthropic][Science] (26.06.05) NMR 스펙트럼에서 분자 구조를 거꾸로 추정할 수 있을까"
description: "분자 구조에서 스펙트럼을 예측하는 것과 스펙트럼에서 구조를 찾는 실험의 차이를 설명합니다."
date: "2026-06-05"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/making-claude-a-chemist"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-ed5216ce-4c7a-4756-a0a4-63e8bb25d50b"
    resource: "https://www.anthropic.com/research/making-claude-a-chemist"
    title: "Making Claude a chemist"
    last_modified: "2026-11-13T22:37:05.639Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-chemist/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-making-claude-a-chemist/"
---

앤스로픽의 핵자기공명(NMR) 연구에서 Claude Opus 4.7이 기록한 수치 중 하나가 91.2%입니다. 스펙트럼을 주면 열에 아홉은 분자 구조를 맞혔다는 뜻일까요? 이 숫자가 나온 실험에서는 모델이 처음부터 분자 구조를 알고 있었습니다. 맞혀야 할 건 수소 신호가 스펙트럼의 어느 위치에 나타날지였습니다. (출처: [앤스로픽 연구 소개](https://www.anthropic.com/research/making-claude-a-chemist) · [백서 그림 4](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=8))

## 두 방향을 따로 시험했습니다

포도당과 과당은 둘 다 탄소 6개, 수소 12개, 산소 6개로 이루어져 있습니다. 분자식으로는 구별할 수 없지만 원자가 연결된 방식은 다릅니다. NMR을 쓰는 이유가 여기에 있습니다. 원자핵 주변의 환경에 따라 신호가 나타나는 위치가 달라지기 때문에 분자식만으로 알기 어려운 구조의 차이를 살펴볼 수 있습니다. (출처: [분자식과 구조의 차이](https://www.anthropic.com/research/making-claude-a-chemist))

한쪽 실험에서는 화합물 20개의 구조를 주고 수소와 탄소의 신호 위치를 예측하게 했습니다. 다른 쪽에서는 분자식과 측정한 신호 목록 등을 주고 가능한 구조를 찾게 했습니다. 이쪽은 15문제입니다. 두 실험에 쓸 화합물은 따로 골랐습니다. (출처: [두 과제의 설계](https://www.anthropic.com/research/making-claude-a-chemist#claude-vs-chemdraw-on-nmr-prediction-and-structure-elucidation) · [백서 5쪽의 선정 기준](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=5))

## 평균 오차가 작으면 허용 범위에 든 신호도 많을까

신호 예측에는 구조가 비슷한 화합물을 한 계열로 묶어 네 계열에서 다섯 개씩 골랐습니다. 분자 구조를 한 줄의 문자열로 표현하는 SMILES를 입력으로 썼습니다. Claude Opus 4.7, Opus 4.6, Sonnet 4.6은 같은 질문에도 답이 달라질 수 있어 화합물마다 세 번씩 실행했습니다. 같은 입력에 같은 결과를 내는 ChemDraw와 MestReNova는 한 번씩 실행했습니다. (출처: [백서 5쪽의 도구별 비교 조건](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=5))

가상의 수소 신호 하나를 예로 들어 보겠습니다. 스펙트럼 가로축에서 신호가 나타나는 위치를 화학적 이동이라고 하고, 단위는 ppm을 씁니다. 실험값이 4.00 ppm인데 모델이 4.10 ppm으로 예측했다면 차이는 0.10 ppm입니다. 3.90 ppm으로 예측해도 차이의 크기는 같습니다. 이렇게 방향을 빼고 오차의 크기만 평균한 값이 평균 절대 오차(MAE)입니다. (출처: [백서 5~6쪽의 오차 계산 기준](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=5))

![수소와 탄소의 평균 절대 오차를 Claude 세 모델과 전용 소프트웨어 두 종류에서 비교한 막대그래프](/img/reviews/2026/anthropic-research-chemist/mae.png)

수소와 탄소의 눈금 범위가 다릅니다. 같은 열에서 막대가 짧을수록 평균 오차가 작습니다. (출처: [백서 그림 2](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=7))
{: .caption}

수소에서 Opus 4.7의 MAE는 0.079 ppm으로 가장 작았습니다. 다만 MestReNova의 수소 오차는 401개 중 267개만으로 계산했습니다. 백서에서는 넓은 범위에 걸친 신호가 빠져 있어 전체를 예측한 도구와 직접 비교하기 어렵다고 설명합니다. 탄소에서는 Opus 4.7이 1.375 ppm, MestReNova가 1.484 ppm으로 연구진은 두 도구의 성적이 비슷하다고 봤습니다. (출처: [백서 6쪽의 해석과 평가 범위](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=6) · [그림 2의 수치](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=7))

이번에는 합격선을 정해 봅시다. 수소는 실험값에서 ±0.20 ppm, 탄소는 ±1.0 ppm 이내면 맞았다고 셉니다. 앞의 예에서는 두 예측이 모두 기준을 통과합니다. 수소 신호를 4.21 ppm으로 예측하면 기준을 벗어납니다. 이때는 4.21 ppm과 5.00 ppm이 똑같이 실패 한 건으로 집계됩니다. 평균 오차에서는 차이가 꽤 큰 두 예측이죠. (출처: [백서 6쪽의 허용 기준](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=6))

![Opus 4.7이 수소 원자 기준 91.2%, 탄소 원자 기준 65.9%로 허용 오차 안에 든 비율을 비교한 그림](/img/reviews/2026/anthropic-research-chemist/tolerance.png)

수소는 원자 401개, 탄소는 225개를 기준으로 계산했습니다. Claude는 세 번의 평균입니다. (출처: [백서 그림 4 위쪽](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=8))
{: .caption}

여기서 나온 수소 원자 기준 91.2%를 화합물 단위로 바꿔 읽을 수는 없습니다. 연구진은 화합물마다 수소 신호의 MAE가 가장 작은 도구도 따로 골랐습니다. Opus 4.7이 1위를 한 화합물은 20개 중 평균 11.7개였습니다. 세 번의 결과를 평균해서 소수점이 붙었습니다. 신호가 허용 범위에 드는 것과 다른 도구보다 오차가 작은 것은 별개의 조건입니다. (출처: [백서 그림 4 아래쪽](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=8))

## 쉬운 문제와 어려운 문제에 주어진 정보가 달랐습니다

이제 방향을 바꿔 보겠습니다. 구조 추정에서는 Opus 4.7에 고해상도 질량 분석으로 얻은 분자식과 수소·탄소의 1차원 NMR 신호 목록을 줬습니다. 한 문제를 세 번씩 풀게 했고, 한 번에 구조 후보를 최대 세 개까지 순위를 매겨 내도록 했습니다. 따라서 아래 그림의 ‘3/3’은 세 번의 실행이 모두 성공했다는 뜻입니다. 매번 첫 번째 후보가 정답이었다고 해석할 근거는 이 그림에 없습니다. (출처: [백서 10쪽의 후보 제출 방식](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=10) · [그림 9의 집계 단위](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=11))

![추가 단서 없는 여덟 문제는 모두 3회 성공했고 출발 물질을 알려 준 일곱 문제는 네 문제가 3회, 세 문제가 2회 성공한 결과](/img/reviews/2026/anthropic-research-chemist/results.png)

각 칸은 세 번 중 정답 구조를 제시한 횟수입니다. 위아래 두 줄은 입력 조건이 다릅니다. (출처: [백서 그림 9](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=11))
{: .caption}

비교적 단순한 여덟 문제에서는 총 24회 모두 성공했습니다. 구조가 복잡한 일곱 문제에는 출발 물질의 구조를 추가로 알려 줬습니다. 네 문제에서 세 번씩, 나머지 세 문제에서 두 번씩 성공했으니 합하면 21회 중 18회입니다. 단서가 없으면 모델이 추론을 반복하다가 최종 구조를 내놓지 못하는 경우가 있어 연구진이 입력을 바꿨다고 합니다. (출처: [백서 11쪽의 문제별 결과](https://assets.claude.com/07441e654ad3dfeb0cd090e9361511562825d012.pdf#page=11) · [입력 조건을 바꾼 이유](https://www.anthropic.com/research/making-claude-a-chemist#limitations))

추가 단서가 있던 쪽의 성공률이 낮다고 해서 단서가 방해됐다고 볼 수 있을까요? 두 집단은 문제의 난도도 다릅니다. 단서의 효과를 보려면 같은 일곱 문제를 놓고 출발 물질의 구조를 알려 줄 때와 알려 주지 않을 때를 비교해야 합니다.

연구진은 2차원 NMR과 입체화학을 평가에서 제외했습니다. 원자가 어떻게 연결됐는지 찾아도 공간에서 어떻게 배치됐는지까지 확정한 것은 아닙니다. 복잡한 천연물도 평가하지 않았습니다. 이번 결과에서 구조 추정 능력을 보려면 첫머리의 91.2%보다 마지막 그림에서 모델이 받은 단서와 문제별로 몇 번 같은 정답을 찾아냈는지에 주목하는 편이 좋습니다. (출처: [평가 범위와 한계](https://www.anthropic.com/research/making-claude-a-chemist#limitations))
