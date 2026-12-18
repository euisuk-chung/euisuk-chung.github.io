---
type: "Blog Post"
title: "[Anthropic][Science] (26.12.17) 상어의 코에서 찾은 단서로 읽는 Claude Conjectures"
description: "상어의 후각 수용체 후보를 사례로 Claude와 연구진이 공개한 추정의 근거와 검증 범위를 살펴본다."
date: "2026-12-17"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/conjectures"
generated:
  by: "process:anthropic-research"
  at: "2026-12-18T18:44:20+09:00"
sources:
  - id: "c6712e45-dcf9-4688-bf53-ae121f0f6278"
    resource: "https://www.anthropic.com/conjectures"
    title: "Introducing Claude Conjectures"
    last_modified: "2026-12-17T17:10:35.897Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-conjectures/cover.jpg"
---

상어의 코에서 유독 활발한 유전자 집단을 찾았다면, 상어가 냄새를 잘 맡는 이유까지 알아낸 걸까요? 앤트로픽이 공개한 그림을 보면 중간에 선이 한 번 바뀝니다. 코에서 관찰한 RNA까지는 실선인데, 냄새를 감지하는 수용체로 이어지는 부분은 점선입니다. 이 점선에 Claude Conjectures라는 이름을 이해할 실마리가 있습니다. (출처: [시카고대 연구진이 소개한 상어 후각 도표](https://www.anthropic.com/conjectures#working-with-the-scientific-community))

## 상어의 코에서 관찰한 두 가지

처음부터 상어의 후각을 연구하던 에이전트가 찾은 단서는 아니었습니다. 상어의 염분 배출 기관과 관련된 유전자를 조사하던 Claude 에이전트가 작업을 마칠 무렵, 코에서 활발한 다른 유전자 집단을 발견했습니다. (출처: [단서를 발견한 경위](https://www.anthropic.com/conjectures#making-conjectures-with-claude))

앤트로픽이 소개한 시카고대 사례에서는 기존에 알려진 후각 수용체 유전자들과 GPR139를 닮은 유전자들을 비교합니다. 후각 수용체는 냄새 분자를 감지하는 단백질입니다. 그림을 읽을 때는 유전자가 몇 개나 있는지와 그 유전자로부터 만들어진 RNA가 코에서 얼마나 관찰됐는지를 나눠 보면 좋습니다.

![기존 후각 수용체군의 유전자는 최대 약 138개이고 GPR139 유사군은 보통 수백에서 수천 개이며 코에서 관찰한 RNA도 후자에서 더 풍부하다.](/img/reviews/2026/anthropic-research-conjectures/genes.png)

상어 후각 도표의 유전자 수와 코의 RNA 관찰 결과를 표로 다시 그렸습니다. (출처: [Anthropic Science의 시카고대 사례](https://www.anthropic.com/conjectures#working-with-the-scientific-community))
{: .caption}

두 항목 모두 오른쪽이 눈에 띕니다. 코에서 이 집단의 RNA가 풍부하다는 관찰은 유전자 수만 셌을 때보다 후각과의 관련성을 의심할 이유를 하나 더 줍니다. 여기서 연구진은 이 집단이 상어의 후각 수용체 대부분을 만드는 데 관여할 가능성을 제안합니다. 이게 점선에 해당합니다. 실제로 그 단백질이 냄새 분자를 감지하는지, 상어의 후각이 얼마나 예민한지는 표의 두 행만으로 알 수 없습니다. 원문도 그림 속 기호 개수가 실제 수량을 뜻하지 않는다고 명시했습니다. (출처: [상어 후각 그림과 범례](https://www.anthropic.com/conjectures#working-with-the-scientific-community))

## 수만 건의 후보 중 수백 건을 공개한 기준

앤트로픽은 2026년 12월 17일, 두 달 동안 공개 데이터에서 찾은 수만 건의 후보 가운데 수백 건을 추려 공개했습니다. 여기서 conjecture는 근거가 있어 실험으로 확인해 볼 가치가 있다고 연구진이 판단한 추정을 뜻합니다. 각 항목에는 주장과 근거, 그 주장이 맞을 때의 의미, 더 확인할 질문이 함께 들어 있습니다. (출처: [Claude Conjectures 소개](https://www.anthropic.com/conjectures#introduction))

하나의 에이전트가 단서를 내놓으면 다른 에이전트들이 공개 문헌을 읽고 이미 알려진 내용인지, 근거가 주장을 얼마나 뒷받침하는지 살펴봅니다. 분석 결과가 다시 나오는지도 확인해 봅니다. 별도의 에이전트들은 주장이 맞을 경우 얼마나 중요한지 평가합니다. 이 과정을 거친 후보가 내부 포럼에 올라오면 연구자들이 설명을 요구하거나 반론을 제기합니다. 팀의 과학자 중 적어도 한 명이 근거가 충분하고 검증할 가치가 있다고 판단해야 한다는 게 앤트로픽의 설명입니다. (출처: [에이전트와 연구자의 검토 과정](https://www.anthropic.com/conjectures#making-conjectures-with-claude))

상어 사례로 돌아가 보면 같은 데이터에서 RNA가 풍부하다는 결과를 다시 얻어도 점선은 그대로 남습니다. 분석이 재현되는지와 그 분석에 붙인 설명이 맞는지는 서로 다른 질문이기 때문입니다.

## 예비 근거를 얻은 네 건을 성공률로 읽기 어려운 이유

앤트로픽은 일부 후보를 자체 연구실에서 살펴본 결과 네 건에서 주장을 뒷받침하는 예비 근거를 얻었다고 밝혔습니다. 공개한 수백 건을 모두 같은 기준으로 검증했다는 뜻은 아닙니다. 따라서 네 건을 공개 목록의 크기로 나누면 검증에 성공한 비율이 나오지 않습니다. 연구진은 일부 추정이 틀리거나 다른 연구자가 이미 아는 내용일 수도 있다고 설명합니다. (출처: [자체 연구의 예비 결과](https://www.anthropic.com/conjectures#introduction) · [공개 목록의 한계](https://www.anthropic.com/conjectures#conjectures-across-the-tree-of-life))

후속 연구를 위해 발표한 지원 한도는 총 1억 달러입니다. 선정된 과제당 초기 현금 지원은 간접비 최대 2만 달러를 포함해 12만 달러이고, Claude 크레딧 10만 달러가 별도로 제공됩니다. 연구실이 결과를 소유하고 발표할 내용을 결정합니다. 앤트로픽은 기대한 효과를 확인하지 못한 결과까지 6개월 안에 공개해 달라고 요청했습니다. (출처: [발표 당시 연구 지원 계획](https://www.anthropic.com/conjectures#how-to-apply))

상어의 코에서 찾은 단서가 이후 어떻게 바뀌는지 궁금하다면 다음 연구에서 어떤 문장에 새 근거가 붙었는지 보면 됩니다. 코에서 RNA가 풍부했다는 관찰을 다시 확인한 건지, 한발 더 나아가 냄새를 감지하는 기능을 확인한 건지에 따라 바꿔 그릴 선이 달라집니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/conjectures))
