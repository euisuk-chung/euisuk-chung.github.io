---
type: "Blog Post"
title: "[Anthropic][Science] (26.11.06) 데이터를 설명하는 과학 모형을 AI와 어떻게 만들까"
description: "신경세포 모형을 예로 과학 모형의 구조 선택, 매개변수 추정, 결과 해석에 AI를 쓰는 차이를 살펴봅니다."
date: "2026-11-06"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/teaching-ai-to-build-scientific-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "f054fe5d-6c88-4d05-8742-94921ebef9f3"
    resource: "https://www.anthropic.com/research/teaching-ai-to-build-scientific-models"
    title: "Teaching AI to build scientific models"
    last_modified: "2026-11-07T23:12:43Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-scimodel/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-teaching-ai-to-build-scientific-models/"
---

1951년 케임브리지 대학교의 컴퓨터가 반년 동안 멈췄다. 앤드루 헉슬리는 앨런 호지킨과 함께 만든 신경 신호 방정식을 기계식 계산기로 풀어야 했다. 손으로 손잡이를 돌려 가며 3주 넘게 계산한 끝에 신경세포에서 측정한 전압 변화를 재현했다. 그런데 계산이 끝나고도 풀리지 않은 문제가 있었다. **어째서 식에 네제곱이 들어가야 했을까?** (출처: [앤스로픽 기고문 도입부](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models))

튀빙겐의 연구자 Jakob Macke, Daniel Gedon, Stefan Wahl은 이 일화로 과학 모형을 만드는 과정에서 AI가 맡을 수 있는 일을 설명한다. 컴퓨터가 훨씬 빨라진 지금도 남는 질문은 같다. 관측값에 꼭 맞는 식을 찾았다면, 그 식에서 현실에 관해 무엇을 읽어 낼 수 있을까? (출처: [기고자 소개와 글의 문제의식](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models))

## 한 모형 안에서 바꿀 수 있는 것

호지킨과 헉슬리는 신경세포의 막을 전기회로로 표현했다. 어떤 통로를 회로에 넣을지는 모형의 구조를 정하는 일이다. 전압에 따라 통로가 얼마나 잘 열리는지를 나타내는 수치를 관측과 대조하는 건 매개변수의 범위를 좁히는 일이다. 마지막으로 식에 등장하는 변수가 실제 세포에서 어떤 움직임에 해당할지 묻는 단계가 해석이다. (출처: [모형을 만드는 세 단계](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#a-three-step-program))

![구조를 선택하고 관측으로 값의 범위를 좁힌 다음 현실에서 뜻하는 바를 해석하는 과정](/img/reviews/2026/anthropic-research-scimodel/steps.png)

그림 1. 해석에 모순이 생기면 앞서 세운 가정을 다시 살핀다. (출처: [원문의 세 단계 설명](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#a-three-step-program))
{: .caption}

두 번째 단계가 왜 까다로운지 식사비로 생각해 보자. 두 사람이 먹은 음식값을 합해 12만 원을 냈다. 한 사람이 4만 원, 다른 사람이 8만 원을 썼다면 합계는 바로 구할 수 있다. 반대 방향은 어떨까? 카드에 찍힌 금액만 보고 각자 얼마짜리 음식을 골랐는지 알아내기는 어렵다. (출처: [원문의 식사비 비유](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))

![두 사람의 식사비가 6만 원과 6만 원, 4만 원과 8만 원, 3만 원과 9만 원인 세 가지 예](/img/reviews/2026/anthropic-research-scimodel/bill.png)

그림 2. 두 색은 두 사람을 뜻한다. 금액은 원문의 예를 원화로 바꿔 임의로 정했다. (출처: [합계에서 주문을 추정하는 문제](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))
{: .caption}

이제 한 사람이 이 식당에서 대개 4만 원짜리 메뉴를 고른다는 단서를 더해 보자. 다른 조건이 같다면 두 번째 조합에 더 무게가 실린다. 그래도 그날은 다른 메뉴를 골랐을 수 있다. **베이즈 추론**에서는 관측하기 전에 각 조합을 얼마나 그럴듯하게 봤는지, 그 조합에서 실제로 관측한 결과가 얼마나 잘 나오는지를 함께 고려한다. 이렇게 관측을 반영한 뒤의 확률분포를 사후분포라고 한다. (출처: [베이즈 추론으로 여러 설명을 남기는 이유](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))

## 시뮬레이션을 미리 해 두는 이유

신경세포 모형에서도 나트륨 통로와 칼륨 통로에 관한 매개변수를 서로 다르게 잡고도 비슷한 전압 곡선을 얻을 수 있다. 곡선 하나와 잘 맞는 설정만 남기면 다른 조합이 가능하다는 사실이 가려진다. 두 설정이 지금 본 곡선에서는 거의 구별되지 않아도 다른 조건에서 내놓을 예측은 다를 수 있다. (출처: [호지킨·헉슬리 모형의 매개변수 그림과 해설](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))

문제는 후보마다 주어진 관측값이 나올 가능도를 계산하기가 어렵다는 점이다. 반대로 설정을 넣어 결과를 만들어 내는 시뮬레이터는 이미 있을 수 있다. 기고문이 소개한 **시뮬레이션 기반 추론**(simulation-based inference, SBI)은 계산하기 쉬운 방향에서 얻은 사례를 활용한다. (출처: [순방향 계산과 역추론의 차이](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))

![시뮬레이터가 만든 매개변수와 결과의 쌍으로 신경망을 학습하고 새 관측에서 가능한 값의 분포를 추정하는 흐름](/img/reviews/2026/anthropic-research-scimodel/sbi.png)

그림 3. 원문에서 다룬 신경망 기반 SBI의 입력과 출력을 정리했다. (출처: [시뮬레이션 기반 추론 설명](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))
{: .caption}

여러 설정으로 만든 모의 자료와 그때 사용한 매개변수를 짝지어 신경망을 학습한다. 학습을 마치면 새 관측이 들어왔을 때 그 관측과 양립할 수 있는 매개변수의 분포를 추정한다. 기고문은 처음 시뮬레이션에 몇 주가 걸리더라도 학습한 신경망으로 새 자료를 해석하는 데는 몇 초면 되는 경우를 소개한다. 같은 모형을 반복해서 쓸 때 이점이 크다. 다만 처음부터 시뮬레이터에 빠져 있던 현상까지 이 분포가 설명해 주지는 않는다. (출처: [초기 계산과 새로운 관측을 처리하는 비용](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#splitting-the-bill-or-how-to-constrain-models))

## 식 자체가 다른 후보들

식사비 예에서 카페 대관료가 따로 있었다면 어떨까? 음식값만 합해 12만 원일 수도 있고, 음식값 10만 원에 대관료 2만 원을 더했을 수도 있다. 여기서는 금액뿐 아니라 **합계에 들어가는 항목**이 바뀐다. 과학 모형에서도 같은 식 안에서 값을 조정하는 일과 어떤 항을 식에 넣을지 결정하는 일을 구분해야 한다. (출처: [모형 구조의 선택으로 확장한 식사비 비유](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#the-bill-one-level-up-or-how-to-build-models))

연구진이 소개한 언어 모델 기반 에이전트는 현상에 대한 설명과 자료를 받아 여러 구조의 모형을 코드로 제안한다. 후보를 비교할 때는 관측값과 잘 맞는지, 그러려면 얼마나 많은 자유도가 필요한지도 본다. 그 결과를 바탕으로 다른 후보를 제안하고 다시 비교한다. (출처: [후보 모형을 제안하고 평가하는 과정](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#the-bill-one-level-up-or-how-to-build-models))

![원문 그림의 후보군별 구성 비중은 Na·K·L 41%, Na·K·L·M 39%, Na·K·M 11%, Na·K 9%](/img/reviews/2026/anthropic-research-scimodel/clusters.png)

그림 4. 원문의 모형 탐색 그림에서 각 후보군이 차지하는 비중을 다시 그렸다. (출처: [모형 후보 지도와 전압 그래프](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#the-bill-one-level-up-or-how-to-build-models))
{: .caption}

여기서 41%를 첫 번째 모형이 정답일 확률로 읽으면 곤란하다. 그림에서 더 흥미로운 대목은 네 묶음의 이름이다. 나트륨과 칼륨을 뜻하는 Na와 K는 네 군에 모두 보인다. 반면 M이 있는 묶음과 없는 묶음이 각각 둘이다. 이 목록에서 보이는 공통점이 자료의 제약 때문인지, 애초에 후보를 제안하는 방식 때문인지도 따져야 한다. 저자들은 지금까지 이 방식이 주로 이미 알려진 모형을 다시 찾는 문제에서 평가됐다고 덧붙인다. (출처: [후보군의 공통점과 현재 평가의 범위](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#the-bill-one-level-up-or-how-to-build-models))

## 네제곱이 해석의 단서가 되려면

호지킨과 헉슬리는 더 단순한 식으로 측정값을 설명하기 어려웠고 세제곱과 네제곱을 함께 고려했다. 더 높은 차수에서는 곡선이 조금 더 잘 맞을 가능성도 있었지만 그만큼 식을 복잡하게 만들 이유는 약하다고 봤다. 어느 식을 골랐는지와 함께 어떤 식을 왜 제외했는지가 남아 있어야 네제곱의 의미를 해석할 수 있다. (출처: [차수 선택과 해석의 근거](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#lost-in-translation-or-how-to-interpret-models))

![단순한 식부터 더 높은 차수의 식까지 호지킨과 헉슬리가 후보를 비교하며 고려한 점](/img/reviews/2026/anthropic-research-scimodel/power.png)

그림 5. 관측과 맞는 정도와 식의 복잡성을 함께 따진 사례다. (출처: [원문의 대안 비교](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#lost-in-translation-or-how-to-interpret-models))
{: .caption}

여러 부분이 각각 움직여야 통로가 열린다면 식에 거듭제곱이 나타날 수 있다. 두 연구자는 그런 움직임이 실제로 있을 가능성을 제안했다. 수십 년 뒤 다른 연구진이 관련 칼륨 통로의 구조를 살펴보니 같은 모양의 네 부분이 가운데 구멍을 둘러싸고 있었다. 방정식을 세울 당시에는 볼 수 없었던 구조에서 가설과 통하는 단서가 나온 셈이다. 지수 하나만으로 단백질 구조를 확정했다는 뜻은 아니다. (출처: [초기의 가설과 이후의 구조 관찰](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models) · [정확한 차수에 남았던 불확실성](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#lost-in-translation-or-how-to-interpret-models))

초파리 뇌의 연결 지도처럼 관측하는 규모가 커지면 모든 식을 눈으로 읽고 이해하기는 더 어려워진다. 이때 저자들이 권하는 질문은 두 가지다. 관측과 맞는 후보들이 공통으로 예측하는 것은 무엇인가? 후보들의 예측이 가장 크게 갈리는 곳은 어디인가? 첫 번째 답은 지금 자료로 어디까지 주장할 수 있는지 알려 주고, 두 번째 답은 다음에 어떤 관측을 하면 설명을 더 잘 가려낼지 알려 준다. (출처: [세포 하나에서 전체 연결로 확장할 때](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models#cells-and-scales))
