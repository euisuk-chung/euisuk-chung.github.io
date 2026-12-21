---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.20) 전갈 독소에 결합하는 후보를 시험한 결과"
description: "전갈 독소를 대상으로 한 결합 단백질 후보의 평가와 치료 효과를 확인하는 별도 단계의 차이를 살펴봅니다."
date: "2026-10-20"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-scorpion-toxin-binder-design"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-04226347-f67f-4ba2-8b16-c2d488b98ce7"
    resource: "https://www.anthropic.com/research/claude-scorpion-toxin-binder-design"
    title: "How Claude designed protein binders against scorpion neurotoxins"
    last_modified: "2026-11-13T22:37:05.587Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-evidencegap/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-scorpion-toxin-binder-design/"
---

‘전갈 독소에 결합하는 단백질 후보 17개를 찾았다.’ 이 문장을 ‘전갈에 쏘인 환자에게 쓸 치료제 17개를 개발했다’로 바꾸면 어디서부터 어긋날까요? 앤스로픽의 발표에서 가장 눈여겨볼 단어는 **후보**입니다. 연구진은 자신들이 확인한 결과로 해독제를 만들었다고 주장할 수 없다고 선을 그었습니다. (출처: [Anthropic Research 발표 요약](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

## 결합 여부부터 시험했습니다

앤스로픽은 전갈에 쏘인 뒤 의료 서비스를 이용하기 어려운 지역에서 특히 어린이들이 큰 피해를 입는다고 설명합니다. 치료법을 개발하려면 큰 비용이 들지만, 개발비를 회수할 전망이 뚜렷하지 않아 투자를 받기 어렵다는 사정도 덧붙입니다. 연구진이 AI를 활용한 신약 연구의 주제로 전갈 독을 고른 배경입니다. (출처: [연구의 배경](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

이 연구에서 Claude가 맡은 일은 특정 표적에 붙는 작은 단백질의 후보를 제안하는 것이었습니다. 원문에서는 이런 단백질을 *binder*라고 부릅니다. 제안한 후보가 실제로 결합하는지를 확인하는 일에는 외부 기관 두 곳이 참여했습니다. (출처: [연구 참여 기관과 역할](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

![연구진이 질문을 정하고 Claude가 후보를 제안한 뒤 외부 연구팀이 실험 결과를 보고한 과정](/img/reviews/2026/anthropic-research-evidencegap/roles.png)

실험에는 Adaptyv Bio와 Twist Bioscience가 참여했습니다. (출처: [공식 발표의 역할 분담을 재구성](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))
{: .caption}

## 8.1%의 분모는 무엇일까

아래 그림의 점 하나는 연구팀이 평가한 단백질 후보 하나입니다. 211개 중 청록색으로 표시한 17개가 연구진이 정한 결합 기준을 충족했습니다. 나머지 194개도 전체 평가 수에 들어갑니다. (출처: [전체 후보 평가 결과](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

![후보 211개를 점 하나씩으로 표시하고 결합 기준을 충족한 17개를 청록색으로 강조한 그림](/img/reviews/2026/anthropic-research-evidencegap/count.png)

청록색 점이 전체의 약 8.1%를 차지합니다. (출처: [발표 수치로 직접 계산해 그린 도표](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))
{: .caption}

‘성공률이 약 8.1%였다’라고만 적으면 두 가지가 모호해집니다. 무엇을 몇 번 세었는지, 무엇을 성공으로 보았는지입니다. 17을 211로 나눈 값에는 환자가 몇 명이었는지, 그중 몇 명이 회복했는지에 관한 정보가 전혀 없습니다. 다른 연구에서 Claude가 제안할 후보도 같은 비율로 기준을 통과한다고 예측할 근거 역시 이 집계만으로는 부족합니다. (출처: [이번 연구의 평가 대상](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

숫자 17에서 읽기 어려운 정보가 하나 더 있습니다. 여러 후보가 각각 다른 표적에 붙을 수 있다고 해서 후보 하나가 그 표적에 모두 붙는 것은 아닙니다. 원문에 따르면 기준을 충족한 후보 17개는 각각 한 종류의 독소에 대해서만 그 기준을 넘었습니다. (출처: [후보별 결과에 대한 설명](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))

![한 종류에 대해서만 결합 기준을 충족한 후보 17개와 두 종류 이상에 대해 기준을 충족한 후보 0개](/img/reviews/2026/anthropic-research-evidencegap/range.png)

두 종류 이상에서 결합 기준을 충족한 후보는 없었습니다. (출처: [원문의 결과 집계를 재구성](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))
{: .caption}

## 무엇이 확인됐고 무엇이 남았나

철문에 빨간 자석이 붙어 있는 사진을 떠올려 보세요. 자석이 붙었다는 건 사진으로 확인할 수 있지만 문이 잠겼는지는 보이지 않습니다. 단백질이 독소에 결합했을 때도 독소의 작용이 달라졌는지 따로 물어야 합니다. 독소의 작용을 막는 것을 **중화**라고 합니다. 연구진은 이번에 중화 여부를 시험하지 않았다고 밝혔습니다. (출처: [연구진이 밝힌 한계](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))

![결합이 관찰된 후보는 17개이고 중화와 환자 치료 효과를 판단할 자료는 없다는 세 가지 답](/img/reviews/2026/anthropic-research-evidencegap/evidence.png)

각 행은 서로 다른 질문에 대한 답입니다. (출처: [발표 요약](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design) · [연구의 한계](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))
{: .caption}

앞 그림의 ‘0개’와 여기서의 ‘자료 없음’은 구분해야 합니다. 두 종류 이상에 대해 결합 기준을 충족한 후보 수는 직접 세어 보니 0개였습니다. 반면 환자의 증상이 나아졌는지는 이 연구에서 조사하지 않았습니다. 그 칸에 0을 쓰면 임상 연구를 했는데 효과를 보인 사례가 없었다는 전혀 다른 이야기가 됩니다. (출처: [원문의 결과와 한계](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))

미국 식품의약국은 임상 연구를 사람을 대상으로 하는 연구라고 설명합니다. ‘환자의 증상이 나아졌다’는 기사를 읽을 때는 어떤 환자가 참여했는지, 증상의 변화를 무엇과 비교했는지, 부작용은 어땠는지 살펴볼 수 있습니다. 이번 발표에서 그 질문에 답할 환자 자료를 찾을 수는 없습니다. (출처: [FDA 임상 연구 안내](https://www.fda.gov/patients/drug-development-process/step-3-clinical-research) · [연구진의 결론](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))

## 환자가 있는 곳까지의 거리

어떤 치료제가 효과와 안전성을 입증했다고 가정해 봅시다. 전갈에 쏘인 아이를 데리고 가까운 병원에 도착했는데 병원에 그 약이 없다면, 가족에게는 약을 구하는 일이 여전히 가장 큰 문제입니다. 원문 마지막에 가격과 보관 안정성, 지역별 공급 이야기가 등장하는 이유입니다. (출처: [치료 접근성에 관한 논의](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))

![치료제의 가격을 감당할 수 있는지, 안정적으로 보관할 수 있는지, 필요한 곳에 공급되는지 묻는 세 항목](/img/reviews/2026/anthropic-research-evidencegap/reach.png)

연구진이 언급한 접근성 문제를 세 가지 질문으로 정리했습니다. (출처: [원문 결론을 바탕으로 재구성](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design#a-binder-is-only-the-first-step-to-developing-an-antivenom))
{: .caption}

처음의 문장에 이 연구가 보탠 증거를 조금 더 담으면 이렇게 쓸 수 있습니다. **Claude가 제안해 외부 연구팀이 시험한 단백질 후보 211개 가운데 17개가 전갈 독소에 대한 결합 기준을 충족했습니다.** 이렇게 쓰면 무엇을 확인했는지, 앞으로 어떤 증거를 더 기다려야 하는지가 함께 드러납니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/claude-scorpion-toxin-binder-design))
