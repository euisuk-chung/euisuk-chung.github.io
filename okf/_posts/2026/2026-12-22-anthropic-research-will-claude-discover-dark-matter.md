---
type: "Blog Post"
title: "[Anthropic][Science] (26.12.22) 암흑물질 탐색 실험에서 Claude가 바꾼 설계와 놓친 조건"
description: "버클리 연구팀이 액시온 검출기를 설계하며 Claude의 시뮬레이션 코드를 검증한 과정과 부품 간격 하나가 예상 비용을 바꾼 이유를 살펴봅니다."
date: "2026-12-22"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/will-claude-discover-dark-matter"
generated:
  by: "process:anthropic-research"
  at: "2026-12-23T18:05:52+09:00"
sources:
  - id: "47582b94-e5ac-4382-996e-b3a9cea3117c"
    resource: "https://www.anthropic.com/research/will-claude-discover-dark-matter"
    title: "Will Claude discover dark matter? No, but it can help (a lot)"
    last_modified: "2026-12-23T01:42:36.440Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/cover.jpg"
---

액시온 검출기를 가장 저렴하게 만들려면 어떤 모양이 좋을까? UC 버클리의 물리학자 벤 사프디(Ben Safdi)는 일단 지지대를 빼고 검출기 자체만 비교해 달라고 Claude에 요청했다. 첫 계산에는 수십 톤짜리 강철 지지대가 들어갔다. 실험실 천장 높이도 12m로 정해져 있었다. 이 조건 하나로 한 종류의 검출기가 비교도 하기 전에 후보에서 빠졌다. (출처: [사프디가 뒤늦게 확인한 설계 조건](https://www.anthropic.com/research/will-claude-discover-dark-matter#its-easy-to-get-carried-away))

![연구팀이 요청한 검출기 비교와 에이전트가 추가한 천장 높이 및 지지대 조건](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/open.png)

왼쪽은 연구자가 요청한 조건, 오른쪽은 첫 계산에 들어간 조건이다. (출처: [Anthropic Research 기고문을 바탕으로 재구성](https://www.anthropic.com/research/will-claude-discover-dark-matter#its-easy-to-get-carried-away))
{: .caption}

사프디는 연구팀이 Claude와 함께 만든 시뮬레이션 코드로 기존 주요 설계안의 절반 정도 비용에 같은 탐색 목표를 노릴 수 있는 안을 찾았다고 썼다. 이 추정치를 이해하려면 검출기의 감도를 어떻게 계산했는지, 그 과정에서 누가 어떤 조건을 정했는지 같이 봐야 한다. (출처: [검출기 설계 최적화](https://www.anthropic.com/research/will-claude-discover-dark-matter#moving-on-to-experiment-design))

## 라디오처럼 주파수를 바꾸는 이유

액시온(axion)은 암흑물질을 설명할 수 있는 입자 후보 중 하나다. 아직 검출되지 않았다. 액시온이 주변에 있다면 실험실에서 만든 강한 자기장과 상호작용해 아주 약한 전류가 흐르는 것과 같은 효과를 낼 수 있다. 물리학자들이 이를 **유효 전류**라고 부른다. 이때 생기는 미세한 자기장은 액시온의 질량에 따라 정해지는 주파수로 진동한다. (출처: [액시온 가설](https://www.anthropic.com/research/will-claude-discover-dark-matter#axions-could-explain-dark-matter) · [CAL의 검출 원리](https://www.anthropic.com/research/will-claude-discover-dark-matter#how-the-cal-experiment-looks-for-axion-dark-matter))

![강한 자기장 속 액시온이 유효 전류를 거쳐 진동하는 미세 자기장을 만드는 과정](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/field.png)

액시온이 존재한다는 가정에서 기대하는 신호의 생성 과정이다. (출처: [CAL 검출 원리 설명을 도식화](https://www.anthropic.com/research/will-claude-discover-dark-matter#how-the-cal-experiment-looks-for-axion-dark-matter))
{: .caption}

라디오를 켰는데 어느 주파수에서 방송하는지 모르는 상황을 떠올리면 된다. 연구팀은 액시온의 질량을 모르니 주파수를 바꿔 가며 신호를 찾아야 한다. 대형 검출기 CAL(Cal Axion LC)의 구상에서는 고리 모양의 초전도 자석이 강한 자기장을 만들고, 자석을 감싼 초전도 픽업이 작은 변화를 감지한다. 여기에 연결한 공진 회로가 라디오의 다이얼 역할을 한다. 열잡음에 신호가 묻히지 않도록 장치 전체를 극저온으로 식힌다. (출처: [CAL 개념도와 부품 설명](https://www.anthropic.com/research/will-claude-discover-dark-matter#how-the-cal-experiment-looks-for-axion-dark-matter))

![10cm급 원리 검증 장치, CAL-Pathfinder와 대형 CAL의 크기 및 탐색 목표](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/scale.png)

제작 중인 CAL-Pathfinder는 약 120MHz 부근에서 주파수를 조절하는 기술을 시험할 예정이다. (출처: [원문의 주파수 범위 그림과 본문을 바탕으로 재구성](https://www.anthropic.com/research/will-claude-discover-dark-matter#how-the-cal-experiment-looks-for-axion-dark-matter))
{: .caption}

2018년 실험은 10cm급 장치로 여러 주파수를 한꺼번에 들었다. 버클리에서 제작 중인 CAL-Pathfinder는 높이 약 50cm의 픽업과 조절 가능한 공진기를 쓴다. 연구팀이 궁극적으로 겨냥한 가벼운 액시온을 찾으려면 AM 라디오 대역 부근과 그 아래까지 내려가야 한다. 이 목표에 맞춰 설계하는 수 미터급 장치가 CAL이다. 기고 당시 대형 실험은 자금을 확보하기 전이었다. (출처: [단계별 탐색 계획](https://www.anthropic.com/research/will-claude-discover-dark-matter#how-the-cal-experiment-looks-for-axion-dark-matter))

## 어떤 모양이 유리한지 계산하는 코드

자석의 크기와 부품 배치를 바꾸면 픽업에 들어오는 신호도 달라진다. 연구팀은 검출기와 주변 공간을 작은 요소로 나누고 각 요소에서 구한 전자기장이 이웃한 요소와 일관되도록 계산했다. 이런 유한요소법을 설계 후보마다 반복해야 했다. 당시 연구팀이 보유한 COMSOL 라이선스로는 클러스터에서 여러 계산을 병렬로 실행하기 어려웠다. (출처: [연구팀의 시뮬레이션 환경](https://www.anthropic.com/research/will-claude-discover-dark-matter#claude-and-experimental-design))

연구팀은 Claude에 오픈소스 유한요소 라이브러리 MFEM을 기반으로 C++ 해석기를 만들고 Python에서 호출할 수 있게 해 달라고 요청했다. 이렇게 만든 [axionMultiPhysics](https://github.com/bsafdi/axionMultiPhysics)를 쓰면 Python에서 설계 변수를 바꿀 때마다 해석기를 실행해 예상 신호를 비교할 수 있다. 연구자들은 코드가 재현해야 하는 논문 결과를 고르고, 계산값이 물리적으로 타당한지 판단하는 데 시간을 썼다. (출처: [해석기 개발](https://www.anthropic.com/research/will-claude-discover-dark-matter#claude-and-experimental-design) · [설계 최적화](https://www.anthropic.com/research/will-claude-discover-dark-matter#moving-on-to-experiment-design))

## 같은 답을 세 번 얻고도 틀린 이유

첫날 저녁, 코드를 작성하지 않은 다른 Claude가 처음부터 다시 빌드하고 시험했더니 약 20건의 문제가 나왔다. 예를 들어 초전도 고리를 통과하는 자속을 지정하고 그 자속을 만들 전류를 물으면 방향이 반대로 나왔다. 기존 테스트는 전부 통과한 상태였다. (출처: [첫 독립 검토](https://www.anthropic.com/research/will-claude-discover-dark-matter#adversarial-review-is-key))

![초전도 고리의 전류 방향 오류와 전자기파 계산값이 실제 정답의 4분의 1로 나온 사례](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/sign.png)

왼쪽은 첫날 발견한 방향 오류다. 오른쪽은 이튿날 정확한 해가 있는 문제로 확인한 크기 오류다. (출처: [초기 검증 사례를 재구성](https://www.anthropic.com/research/will-claude-discover-dark-matter#adversarial-review-is-key))
{: .caption}

약 2주 뒤에는 세 가지 풀이가 일치하고 검증 항목도 모두 통과했는데 한 값에 12% 오차가 있었다. 세 풀이가 같은 실수를 공유했다. 이런 경우 풀이끼리 비교하면 오차를 발견하기 어렵다. 연구팀이 손으로 정확히 풀 수 있는 문제나 이미 발표한 연구의 결과를 기준으로 삼은 이유다. (출처: [공통 오류 사례](https://www.anthropic.com/research/will-claude-discover-dark-matter#designing-a-harness-that-prevents-claude-from-gaming-our-reviews) · [벤치마크 선정](https://www.anthropic.com/research/will-claude-discover-dark-matter#adversarial-review-is-key))

연구팀은 구현 전에 테스트와 채점 기준을 고정하고, 별도의 에이전트가 그 기준의 허점을 찾게 했다. 한발 더 나아가 코드에 일부러 오류를 넣어 검사 과정이 이를 잡아내는지도 확인했다. 실제 액시온 탐색 실험에서 가짜 신호를 몰래 넣어 분석 절차를 시험하는 방식에서 착안했다. (출처: [검증 절차와 오류 주입](https://www.anthropic.com/research/will-claude-discover-dark-matter#designing-a-harness-that-prevents-claude-from-gaming-our-reviews))

![한 차례 검토에서 의도적으로 넣은 오류 72건 중 71건을 찾아내고 1건을 놓친 결과](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/bugs.png)

한 칸이 오류 한 건이다. 이 결과만으로 실제 코드에 남은 버그 수를 추정할 수는 없다. (출처: [사프디가 보고한 검토 결과를 시각화](https://www.anthropic.com/research/will-claude-discover-dark-matter#designing-a-harness-that-prevents-claude-from-gaming-our-reviews))
{: .caption}

검증에 든 자원도 상당했다. 사프디는 연구팀이 검증 테스트에 약 10만 CPU 시간을 썼다고 추산했다. 여러 CPU가 병렬로 일한 시간을 합친 값이다. 뒤에 나오는 검출기 제작비 추정과는 구분해야 한다. (출처: [코드 개발과 검증 비용](https://www.anthropic.com/research/will-claude-discover-dark-matter#price-comparison))

## 자석을 약하게 만들면 비용도 그만큼 줄어들까

![기존 주요 설계의 자기장 16테슬라와 연구팀의 한 설계안 6테슬라](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/magnet.png)

두 막대는 자기장 세기를 비교한다. 6T 설계에는 니오븀·티타늄 초전도선이 쓰인다. (출처: [설계안별 자기장 수치로 작성](https://www.anthropic.com/research/will-claude-discover-dark-matter#moving-on-to-experiment-design))
{: .caption}

같은 센서 성능과 탐색 목표에서 검출기를 더 작게 만들면 자석에 더 많은 에너지를 저장해야 한다. 따라서 자기장 세기만 보고 어느 쪽이 더 경제적인지 판단하기 어렵다. 연구팀은 크기와 배치를 함께 바꾸면서 목표 감도에 도달하는 비용을 비교했다. (출처: [설계 최적화 결과](https://www.anthropic.com/research/will-claude-discover-dark-matter#moving-on-to-experiment-design) · [검출기 크기와 저장 에너지의 관계](https://www.anthropic.com/research/will-claude-discover-dark-matter#the-future-of-science))

처음의 천장 높이보다 더 미묘했던 제약은 **부품 간 최소 간격**이었다. 부품이 서로 닿지 않도록 하자는 의도는 합리적이다. 그런데 최적화 알고리즘은 모든 간격을 허용된 최솟값까지 좁혔다. 연구팀이 그중 한 곳만 실제 제작에 필요한 만큼 넓혔더니 해당 설계의 비용이 수백만 달러 늘면서 어떤 설계가 더 싼지도 뒤바뀌었다. 여러 차례 검토를 거치며 누가 그 조건을 정했는지 기록이 사라졌고, Claude는 연구자가 처음부터 요청한 것으로 받아들였다. (출처: [설계 조건의 출처를 추적한 사례](https://www.anthropic.com/research/will-claude-discover-dark-matter#its-easy-to-get-carried-away))

![최소 간격에 맞춘 두 부품과 현실적인 간격으로 넓힌 두 부품의 개념도](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/gap.png)

간격을 정하는 기준이 바뀐 상황을 그렸다. 실제 치수는 원문에 제시되지 않았다. (출처: [부품 배치 사례를 재구성](https://www.anthropic.com/research/will-claude-discover-dark-matter#its-easy-to-get-carried-away))
{: .caption}

반대로 실험자가 추가해야 할 조건도 있었다. CAL-Pathfinder의 9T 자석에서 새어 나오는 자기장은 신호를 읽는 초전도 양자 간섭계(SQUID)의 작동을 방해한다. 연구팀은 센서 위치에서 자기장을 상쇄할 코일을 어디에 둘지 계산했다. Claude는 초기 시뮬레이션에서 빠진 센서 하우징 모서리의 영향을 짚었고, 실험을 이끄는 키아라 살레미는 코일 자체에 걸리는 힘도 고려해야 한다고 지적했다. (출처: [CAL-Pathfinder의 상쇄 코일 설계](https://www.anthropic.com/research/will-claude-discover-dark-matter#claude-and-cal))

## 비용이 절반이라는 말의 비교 기준

![대형 검출기의 예상 비용이 목표 센서 성능에서는 약 5천만 달러, 이미 입증한 센서 성능에서는 약 2억 달러인 막대그래프](/img/reviews/2026/anthropic-research-will-claude-discover-dark-matter/cost.png)

같은 대형 실험 목표에 센서 성능 가정을 달리한 두 추정치다. (출처: [사프디의 비용 추정치를 시각화](https://www.anthropic.com/research/will-claude-discover-dark-matter#the-future-of-science))
{: .caption}

원문에서 말한 ‘절반’은 기존 주요 설계와 새로 최적화한 설계의 예상 비용을 비교한 결과다. 위 그림은 다른 질문을 다룬다. 목표로 하는 센서 성능에 도달하면 대형 검출기에 약 5천만 달러, 이미 입증한 성능의 센서를 쓰면 약 2억 달러가 들 것으로 사프디는 추정했다. 이 두 금액을 나눠서 Claude의 비용 절감 효과를 구하면 비교 기준이 달라진다. (출처: [기존 설계와 비교한 결과](https://www.anthropic.com/research/will-claude-discover-dark-matter#moving-on-to-experiment-design) · [센서 성능별 추정](https://www.anthropic.com/research/will-claude-discover-dark-matter#the-future-of-science))

이 사례에서 설계 결과와 함께 남겨 둘 만한 기록은 두 가지다. **계산값을 무엇과 대조했는지**, 그리고 **최적화가 끝났을 때 어느 변수가 허용 범위 끝에 붙어 있었는지**다. 첫 번째 기록으로 전류 방향을 확인하고, 두 번째 기록으로 부품 간격을 누가 정했는지 되짚어 볼 수 있다.

기고 당시 CAL-Pathfinder의 첫 가동 목표는 2027년 초였다. 실제 장치가 예상한 감도에 도달할지는 측정으로 확인해야 한다. 원문에는 사프디가 2027년 1월부터 앤스로픽과 계약을 맺고 일할 예정이라는 공시도 덧붙어 있다. (출처: [가동 계획](https://www.anthropic.com/research/will-claude-discover-dark-matter#claude-and-cal) · [원문 말미의 이해관계 공시](https://www.anthropic.com/research/will-claude-discover-dark-matter))
