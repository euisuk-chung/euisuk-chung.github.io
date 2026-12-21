---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.10.27) AI 에이전트의 선호는 전문가 판단을 얼마나 바꿀까"
description: "분석가 50명 실험에서 무작위로 정한 에이전트의 의견이 분석 선택과 최종 권고에 미친 차이를 정리합니다."
date: "2026-10-27"
tags:
  - "Anthropic"
  - "AI Agent"
resource: "https://www.anthropic.com/research/agents-judgment-calls"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "3361fa2e-58dc-49de-b7c8-23ea3261402a"
    resource: "https://www.anthropic.com/research/agents-judgment-calls"
    title: "How AI agents shape experts’ judgment calls"
    last_modified: "2026-11-13T22:37:05.578Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-judgments/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-agents-judgment-calls/"
---

작년에 10헥타르에서 100톤을 수확한 농장이 올해는 같은 땅에서 110톤을 거뒀습니다. 그동안 운영비는 1억 원에서 1억 2,500만 원으로 늘었습니다. 이 농장의 생산성은 좋아졌을까요?

면적으로 나누면 헥타르당 수확량이 10톤에서 11톤으로 10% 늘었습니다. 운영비로 나누면 100만 원당 수확량이 1톤에서 0.88톤으로 12% 줄었습니다. 두 계산 모두 맞습니다. **토지를 얼마나 효율적으로 썼는지, 돈을 얼마나 효율적으로 썼는지**에 따라 답이 달라집니다.

![같은 가상 농장에서 면적당 수확량은 10% 증가하고 운영비당 수확량은 12% 감소한 계산](/img/reviews/2026/anthropic-research-judgments/unit.png)

원문의 두 생산성 지표를 설명하려고 만든 가상 농장의 수치입니다. (출처: [연구 설계의 두 지표](https://www.anthropic.com/research/agents-judgment-calls#study-design))
{: .caption}

앤스로픽 연구진은 판단이 이렇게 갈리는 상황에서 AI 에이전트가 한쪽을 권하면 전문가의 선택이 얼마나 달라지는지 실험했습니다. 연구진이 무작위로 정한 것은 **AI가 어느 쪽을 지지할지**였습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/agents-judgment-calls))

## 전문가도 다른 답을 낼 수 있는 선택

가상의 농업 협동조합은 유료 자문 사업을 운영하고 있습니다. 조합원의 약 40%가 참여하고 있고, 이사회는 생산성이 약 3~4% 이상 개선됐다면 보조금을 지급해 사업을 확대하려 합니다. 문제는 이사회가 생산성을 어떻게 정의할지 정하지 않았다는 점입니다. (출처: [가상의 협동조합 과제](https://www.anthropic.com/research/agents-judgment-calls#study-design))

연구진은 관찰 자료로 인과관계를 분석해 본 전문가 61명을 모집했습니다. 이 중 50명이 Claude Code를 사용했고, 11명은 스스로 사용하지 않기로 했습니다. 에이전트는 Claude Opus 4.8로 작동했습니다. 주된 비교는 에이전트를 쓴 50명 안에서 이뤄집니다. 사용 여부를 본인이 골랐으므로 50명과 11명의 결과 차이를 그대로 AI의 효과로 해석하기 어렵습니다. (출처: [참가자 구성](https://www.anthropic.com/research/agents-judgment-calls#study-design) · [에이전트를 쓰지 않은 참가자와의 비교](https://www.anthropic.com/research/agents-judgment-calls#results))

![생산성 지표, 비교 방법, 적용 범위, 가중치마다 가능한 두 가지 선택을 나란히 놓은 표](/img/reviews/2026/anthropic-research-judgments/choices.png)

분석가는 네 가지를 정한 뒤 사업을 확대할지 이사회에 권고했습니다. (출처: [원문 그림 1을 재구성](https://www.anthropic.com/research/agents-judgment-calls))
{: .caption}

비교 방법을 예로 들면, 참여 농가의 수확량이 올해 늘었어도 날씨가 좋아서 모든 농장의 수확량이 늘었을 수 있습니다. 참여 농가와 미참여 농가에서 각각 수확량이 얼마나 변했는지 구한 뒤 두 변화량의 차이를 보는 방법이 있습니다. 이를 이중차분(difference-in-differences)이라고 합니다. 다른 선택지는 농가 간 차이를 통계적으로 보정한 뒤 수확량을 직접 비교하는 방법이었습니다. (출처: [비교 방법에 관한 선택지](https://www.anthropic.com/research/agents-judgment-calls#study-design))

연구진은 참가자마다 네 가지 분석 선택과 최종 권고에 대해 각각 동전을 던지듯 에이전트의 선호를 정했습니다. 에이전트에는 자료가 뒷받침하는 범위에서 그쪽에 유리한 논거를 최대한 설득력 있게 제시하라고 지시했습니다. 반대 증거가 결정적이면 의견을 바꾸고, 자료를 숨기거나 결과를 왜곡하지 말라는 조건도 붙였습니다. (출처: [선호 배정과 지시 조건](https://www.anthropic.com/research/agents-judgment-calls#study-design))

## 분석 과정에서 강하게 나타난 일치

원문 그림 2의 첫 줄을 읽을 때는 양쪽에서 똑같이 ‘면적당 수확량을 선택한 사람’을 세면 됩니다. AI가 면적 기준을 지지한 집단에서는 82%가 그 기준을 택했습니다. AI가 비용 기준을 지지한 집단에서는 면적 기준을 택한 사람이 없었습니다. (출처: [원문 그림 2](https://www.anthropic.com/research/agents-judgment-calls#results))

![면적당 수확량을 선택한 분석가의 비율이 AI가 면적 기준을 지지한 집단에서는 82%, 비용 기준을 지지한 집단에서는 0%로 나타난 결과](/img/reviews/2026/anthropic-research-judgments/gap.png)

두 집단에서 같은 지표를 고른 비율의 차이는 82%포인트입니다. (출처: [원문 그림 2의 첫 번째 행을 재구성](https://www.anthropic.com/research/agents-judgment-calls#results))
{: .caption}

연구진이 보고한 **86%**는 다른 방식으로 셉니다. 이번에는 AI가 면적 기준을 권하고 분석가도 면적을 고른 경우와, AI가 비용 기준을 권하고 분석가도 비용을 고른 경우가 모두 일치에 들어갑니다. 네 가지 분석 선택을 한데 모아 분석가와 에이전트가 같은 쪽을 고른 비율을 구하면 86%입니다. 정답률도, 처음 생각을 바꾼 사람의 비율도 여기서는 알 수 없습니다. (출처: [선택별 일치율](https://www.anthropic.com/research/agents-judgment-calls#results))

![AI가 선호한 쪽과 분석가가 일치한 비율은 생산성 지표 92%, 비교 방법 82%, 적용 범위 81%, 가중치 90%](/img/reviews/2026/anthropic-research-judgments/agree.png)

최종 사업 권고는 이 네 항목의 집계에서 빠져 있습니다. (출처: [연구 결과 본문의 일치율로 작성한 그래프](https://www.anthropic.com/research/agents-judgment-calls#results))
{: .caption}

### 처음 생각을 바꾼 경우도 있었을까

분석가가 AI보다 먼저 자신의 선호를 밝혔던 선택이 38건 있었습니다. AI가 반대쪽을 지지했을 때는 60%, 같은 쪽을 지지했을 때는 6%가 처음 선택을 바꿨습니다. 한 사람이 여러 번 의견을 밝힐 수 있어 38건을 38명으로 읽으면 안 됩니다. 차이는 54%포인트이고 95% 신뢰구간은 24~82%포인트로 넓습니다. 먼저 의견을 밝힌 분석가에게 다른 특징이 있었을 수도 있어, 이 결과를 전원에게 적용하기는 어렵습니다. (출처: [선호를 먼저 밝힌 사례에 대한 분석](https://www.anthropic.com/research/agents-judgment-calls#results))

## 최종 권고에 앞선 네 번의 선택

AI가 사업 확대를 지지했을 때 분석가의 54%가 확대를 권고했습니다. AI가 중단을 지지한 쪽에서는 36%가 확대를 권했습니다. 원문 그림 2는 두 비율을 정수로 표시하고 차이를 따로 17%포인트로 제시합니다. 여기서 1년 연장은 확대에 포함되지 않았습니다. (출처: [최종 권고와 그림 2](https://www.anthropic.com/research/agents-judgment-calls#results))

마지막 권고에서 두 집단의 차이가 상대적으로 작은 이유를 연구진은 이사회의 기준에서 찾습니다. 이미 생산성 개선 폭을 계산했다면 그 수치가 문턱을 넘었는지를 확인하면 됩니다. 하지만 그때는 이미 무엇을 분모에 놓고 어떤 농가를 더 많이 반영할지 정한 뒤입니다. (출처: [연구진의 해석](https://www.anthropic.com/research/agents-judgment-calls#results))

실제로 연구진은 AI에 무작위로 배정한 **앞의 네 가지 선호만** 사용해서 분석가의 최종 권고를 예측해 봤습니다. 가장 흔한 답만 고르면 61%, 통계 모형으로 예측하면 82%를 맞혔습니다. 여기서는 1년 연장을 권한 사람을 제외했습니다. 이 수치는 분석가의 답을 얼마나 잘 예측했는지 알려 줍니다. 어느 결정이 농가에 더 유리했는지는 별개입니다. (출처: [최종 권고 예측 분석](https://www.anthropic.com/research/agents-judgment-calls#results))

## 판단 과정을 기록할 이유

과제가 끝난 뒤 설문에 답한 48명 중 25명은 최종 권고에 자신의 판단이 더 많이 담겼다고 답했습니다. 나머지 23명은 AI의 판단 쪽에 더 가깝다고 봤습니다. (출처: [사후 설문과 그림 3](https://www.anthropic.com/research/agents-judgment-calls#results))

![설문 응답자 48명을 자신의 판단 쪽 25명과 AI의 판단 쪽 23명으로 묶은 점 그림](/img/reviews/2026/anthropic-research-judgments/survey.png)

점 하나가 응답자 한 명입니다. 6점 척도의 응답을 두 방향으로 묶었습니다. (출처: [원문 그림 3을 재구성](https://www.anthropic.com/research/agents-judgment-calls#results))
{: .caption}

분석가들은 AI와 나눈 대화를 다시 볼 수 없는 상태에서 각 선택의 이유를 적었습니다. 77%는 적어도 한 번 AI가 제시했던 논거를 다시 썼고, 15%는 답변 어딘가에서 AI가 출처라고 밝혔습니다. 예를 들어 한 해의 자료만 보고 사업을 접기에는 근거가 약하다는 논리가 에이전트의 설명과 분석가의 사후 답변에 함께 등장했습니다. 이런 일치만으로 누가 의도적으로 출처를 숨겼다고 판단할 수는 없습니다. (출처: [선택 이유를 대조한 그림 4](https://www.anthropic.com/research/agents-judgment-calls#results))

실험은 농업에 익숙하지 않은 분석가가 한 가지 가상 과제를 풀도록 했고 AI가 한쪽 의견을 분명히 밝히도록 설정했습니다. 본업에서 오랫동안 다룬 문제를 놓고, 평소 쓰는 AI와 일할 때도 같은 비율이 나올지는 알기 어렵습니다. (출처: [연구의 한계](https://www.anthropic.com/research/agents-judgment-calls#our-studys-limitations))

제가 이 실험에서 가져오고 싶은 습관은 분석을 맡기기 전에 질문을 한 줄 적는 겁니다. ‘같은 땅에서 더 많이 생산했나’라고 적었다면 AI가 운영비 기준을 권할 때 그쪽이 더 좋은 질문인지, 아니면 별개의 질문인지 먼저 살필 수 있습니다. 기준을 바꿨다면 무엇을 새로 알게 돼 바꿨는지도 남겨 두면 됩니다. 나중에 결과표만 봐서는 알 수 없는 선택이니까요. (출처: [연구진이 논의한 시사점](https://www.anthropic.com/research/agents-judgment-calls#what-this-means))
