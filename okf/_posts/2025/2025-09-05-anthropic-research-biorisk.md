---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.09.05) AI와 생물학적 위험, 왜 결론 전에 대응했을까?"
description: "클로드 오퍼스 4 출시 발표와 앤트로픽의 생물학적 위험 연구 글을 함께 읽고, 모델의 평가 점수와 회사가 예방적 조치를 결정한 근거를 구분한다."
date: "2025-09-05"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/biorisk"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T05:09:27+09:00"
sources:
  - id: "article-frt-biorisk"
    resource: "https://www.anthropic.com/research/biorisk"
    title: "Why do we take LLMs seriously as a potential source of biorisk?"
    last_modified: "2026-11-13T22:37:05.643Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-biopolicy/cover.jpg"
---

아침에 집을 나서며 가방에 우산을 넣었다고 해 보자. 오늘 꼭 비가 올 거라고 생각해서일까? 종일 밖에 있어야 하는 날엔 비가 올 확률이 낮아도 일단 챙기게 된다. 집 앞에 커피 한 잔 사러 가는 길이었다면 같은 예보를 보고도 그냥 나갔을 거다.

앤트로픽이 클로드 오퍼스 4를 출시할 때 내린 결정에도 비슷한 구석이 있다. 2025년 5월 22일, 앤트로픽은 오퍼스 4에 자사의 AI 안전 기준인 **ASL-3**를 적용했다고 밝혔다. 그런데 같은 글에서 모델의 역량이 그 기준을 적용해야 하는 수준에 도달했는지 아직 결론을 내리지 못했다고 썼다. (출처: [오퍼스 4 출시 당시 발표](https://www.anthropic.com/news/activating-asl3-protections))

![오퍼스 4에 ASL-3를 적용하기로 한 결정과 모델의 역량이 기준을 넘었는지 유보한 판단]({{site.baseurl}}/img/reviews/2025/anthropic-research-biopolicy/decision.png)

앤트로픽은 출시 당시의 조치를 예방적이고 잠정적인 결정이라고 설명했다. (출처: [2025년 5월 22일 발표문](https://www.anthropic.com/news/activating-asl3-protections))
{: .caption}

그해 9월 5일 앤트로픽의 프런티어 레드팀은 여러 위험 중 생물학적 위험에 주목한 이유를 설명했다. 두 글을 나란히 놓고 보면 회사가 결정한 일과 여전히 답을 찾고 있던 질문이 보인다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/biorisk) · [5월 발표에서 설명한 결정 이유](https://www.anthropic.com/news/activating-asl3-protections#rationale))

## 어떤 상황을 가정하고 내린 결정일까?

연구진은 AI가 과학자의 데이터 정리와 연구 질문 구성을 돕는 사례를 먼저 소개한다. 그런데 이런 능력이 연구를 돕는 만큼 오용될 여지도 있다. 연구진이 생물학적 위험에 특히 주목한 이유 중 하나는 발생 가능성이 낮더라도 일단 일이 벌어지면 피해가 클 수 있다는 점이었다. (출처: [연구진의 문제의식](https://www.anthropic.com/research/biorisk) · [생물학적 위험을 우선해서 살핀 이유](https://www.anthropic.com/research/biorisk#why-focus-on-biorisk))

여기서 원문의 두 번째 각주가 눈에 띈다. 위험이 얼마나 큰지는 물론이고, 그 크기를 의미 있게 추정할 수 있는지에 대해서도 앤트로픽 안에서 의견이 갈렸다고 한다. 같은 회사 안에서도 “미리 대비할 필요가 있다”는 판단과 “위험을 어느 정도로 봐야 하나”라는 질문에 대한 답은 달랐던 셈이다. (출처: [위험 추정에 관한 각주 2](https://www.anthropic.com/research/biorisk#footnote-2))

가령 비가 올 수도 있는 날 공원에서 야외 책방을 연다고 해 보자. 산책하던 사람은 빗방울이 떨어질 때 집으로 돌아가면 되지만 책을 수백 권 펼쳐 놓은 사람은 그때 천막을 구하러 가면 늦는다. 예보를 보고 내린 결정이 다른 이유를 알고 싶다면 각자 비가 올 확률을 몇 퍼센트로 봤는지에 더해, **결정을 미뤘을 때 무슨 일이 생기는지**도 물어봐야 한다.

## 그래프의 점선은 누가 그은 기준일까?

원문 그림 1에는 모델별 점수를 나타내는 막대 일곱 개와 가로로 길게 뻗은 점선 하나가 있다. 왼쪽 끝 소네트 3.0의 막대는 점선 아래에 있고 오른쪽 끝 오퍼스 4.0은 위에 있다. 가운데 막대들은 모델이 바뀔 때마다 차례로 높아지지는 않는다. (출처: [원문 그림 1과 전문가 비교 설명](https://www.anthropic.com/research/biorisk#dont-experts-know-more-about-biology-than-ai-models))

![원문 그림 1의 일곱 모델 중 소네트 3.0은 전문가 기준선 아래, 오퍼스 4.0은 위에 위치한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-biopolicy/chart.png)

두 모델의 점수가 전문가 기준선 어느 쪽에 있는지만 옮겼다. 점수 차이와 오차 막대는 원문에서 확인할 수 있다. (출처: [원문 그림 1](https://www.anthropic.com/research/biorisk#dont-experts-know-more-about-biology-than-ai-models))
{: .caption}

이 점선은 과학자들이 자기 전공에 해당하는 문항에 답해서 얻은 점수다. 오퍼스 4.0이 이 평가에서 전문가 기준선을 넘었다고 해서 앤트로픽이 출시를 앞두고 검토한 정책상의 역량 기준까지 넘었다고 해석하면 곤란하다. 같은 ‘기준’이라는 단어를 쓰지만 두 문서에서 각각 묻는 게 다르다. (출처: [전문가 기준선의 의미](https://www.anthropic.com/research/biorisk#dont-experts-know-more-about-biology-than-ai-models) · [출시 당시 판단](https://www.anthropic.com/news/activating-asl3-protections))

| 묻고 싶은 것 | 비교에 필요한 자료 |
| --- | --- |
| 이 평가에서 모델은 전문가보다 점수가 높았나? | 같은 평가에서 나온 모델 점수와 전문가 점수 |
| AI를 쓰면 사람이 일을 더 잘하나? | AI를 쓴 사람과 비교 대상의 수행 결과 |
| 실제로 위험이 얼마나 달라졌나? | 현실에서 관찰한 결과와 변화의 원인을 가릴 근거 |

가령 외국어 기사 한 편을 읽을 때 번역기가 얼마나 도움이 되는지 알아본다고 해 보자. 번역기가 기사를 정확히 옮겼을까? 그 번역을 읽은 사람은 기사의 논지를 더 잘 이해했을까? 번역문을 채점하면 첫 번째 문제는 확인할 수 있지만, 두 번째 질문에는 독자가 어떻게 답했는지도 봐야 한다. 애초에 원문을 잘 읽던 사람이라면 번역이 훌륭해도 이해도는 별로 달라지지 않을 수 있다.

원문에서도 연구진은 모델의 시험 성적과 AI를 사용한 사람의 수행 결과를 따로 다룬다. 글 마지막에는 실제 위험을 판단할 때 여전히 불확실한 부분을 짚는다. (출처: [모델 평가와 사람의 수행을 구분한 대목](https://www.anthropic.com/research/biorisk#is-an-llms-knowledge-useful-in-an-applied-scenario) · [연구진이 남긴 질문](https://www.anthropic.com/research/biorisk#national-action))

![위험 추정에서 불확실한 세 가지로 사용자의 의도, 모델 역량, 현실에 미치는 영향을 나란히 정리한 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-biopolicy/uncertain.png)

누가 어떤 의도로 쓰는지, 모델은 무엇을 할 수 있는지, 그 역량이 현실에 어떤 영향을 주는지가 각각 남는다. (출처: [원문 결론](https://www.anthropic.com/research/biorisk#national-action) · [각주 2](https://www.anthropic.com/research/biorisk#footnote-2))
{: .caption}

## 같은 날 발표한 두 모델의 차이

다시 5월 발표문을 보면 오퍼스 4와 소네트 4가 한 문단에 나란히 등장한다. 앤트로픽은 당시 소네트 4에는 ASL-3가 필요하지 않다고 판단했다. 반면 오퍼스 4에 대해서는 그 필요성을 자신 있게 배제하기 어려워, 평가를 더 진행하는 동안에도 기준을 적용하기로 했다. 모델 이름을 빼고 “클로드가 기준을 넘었다”라고만 전하면 이 차이가 사라진다. (출처: [두 모델을 비교한 5월 발표문](https://www.anthropic.com/news/activating-asl3-protections))

9월 글에서 연구진은 미국의 AI 표준·혁신센터(CAISI), 영국의 AI Security Institute와 출시 전 평가에 협력한 경험도 소개한다. 모델 개발사와 정부 기관이 각각 파악할 수 있는 정보가 다르다는 이유에서다. 또 첫 번째 각주를 보면 연구진이 검토한 자료의 범위가 나온다. METR이 모아 둔 공개 안전 정책을 2025년 7월 기준으로 살펴봤고, 검토한 문서마다 생물학적 위험에 관한 언급이 있었다고 한다. 정책에 같은 주제가 등장한다는 사실만으로 각 기관이 위험의 크기까지 똑같이 추정했다고 볼 수는 없다. (출처: [정부 기관과의 협력](https://www.anthropic.com/research/biorisk#information-sharing) · [검토 자료의 범위를 밝힌 각주 1](https://www.anthropic.com/research/biorisk#footnote-1))

결국 5월에 앤트로픽이 확정한 건 **오퍼스 4를 어떤 조건에서 출시할지**였다. 9월 글을 읽고도 실제 피해의 발생 확률이나 회사의 결정으로 위험이 얼마나 줄었는지까지 숫자로 답하기는 어렵다. 다음에 이런 발표를 읽게 되면 발표 당일에 무엇을 결정했고, 어떤 판단을 나중으로 미뤘는지부터 따로 적어 두려고 한다. (출처: [출시 당시의 판단 근거](https://www.anthropic.com/news/activating-asl3-protections#rationale) · [9월 글의 결론](https://www.anthropic.com/research/biorisk#national-action))
