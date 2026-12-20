---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.01) AI가 잘 풀 수 있는 과학 문제를 고르는 법"
description: "물리학자 매슈 슈워츠가 계산을 확인할 수 있는 연구 문제를 찾고 분야 전문가와 검증한 사례를 살펴봅니다."
date: "2026-10-01"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/claude-shaped-science"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-da746127-c6e5-416a-b53f-c70fafe7d5f5"
    resource: "https://www.anthropic.com/research/claude-shaped-science"
    title: "Claude-shaped science"
    last_modified: "2026-11-02T10:11:59Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-shaped/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-shaped-science/"
---

파나마의 한 숲에서 나무의 종 구성이 이론이 예측한 것보다 **4.5배** 빠르게 바뀌었습니다. 물리학자 매슈 슈워츠는 이 결과를 들고 생태학자 제임스 오드와이어를 찾아갔습니다. 그런데 오드와이어는 계산에는 감탄하면서도, 정작 많은 생태학자는 이 결과에 큰 관심을 보이지 않을 거라고 했습니다. (출처: [슈워츠가 소개한 파나마 사례](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))

숲이 이론대로 변하지 않는다는 사실을 생태학자들은 이미 정성적으로 알고 있었기 때문입니다. 그럼 어렵게 계산한 숫자는 어디에 쓰면 좋을까요? 슈워츠가 앤스로픽에 기고한 글에서 가장 흥미로웠던 건 두 사람이 이 질문을 다룬 방식이었습니다. (출처: [Claude-shaped science](https://www.anthropic.com/research/claude-shaped-science))

## 도구에 맞는 문제를 찾았습니다

슈워츠는 처음에 자신이 풀고 싶던 연구 문제를 Claude에게 맡겼습니다. 초안을 받아 보면 문장마다 손을 봐야 했고, 모델이 엉뚱한 방향으로 갈 때마다 다시 설명해야 했다고 합니다. 다음에는 Claude가 여러 논문과 코드를 읽고 계산 결과를 확인하기 좋은 문제부터 찾았습니다. (출처: [연구 보조로 Claude를 쓴 경험](https://www.anthropic.com/research/claude-shaped-science#claude-take-the-wheel))

![과학자가 궁금해하는 연구 질문과 AI의 자료 조사 및 코딩 능력이 만나는 지점](/img/reviews/2026/anthropic-research-shaped/fit.png)

슈워츠는 두 영역이 겹치는 문제를 ‘Claude-shaped’라고 불렀습니다. (출처: [기고문 도입부의 그림 재구성](https://www.anthropic.com/research/claude-shaped-science))
{: .caption}

출발점은 입자가 충돌했을 때 어떤 결과가 나올지 계산하는 데 쓰는 산란 진폭이었습니다. 참고할 코드는 여러 프로그래밍 언어로 흩어져 있었고, 식만 있고 코드는 없는 논문도 있었습니다. 슈워츠는 Claude에 기존 구현을 한 환경으로 옮기고 빠진 코드도 작성해 달라고 요청했습니다. 이 과정에서 정량적인 계산을 돕는 도구 모음인 BootLoops가 만들어졌습니다. (출처: [BootLoops를 만든 과정](https://www.anthropic.com/research/claude-shaped-science#claude-take-the-wheel))

![후보 식에 값을 대입하는 경로와 같은 조건에서 원래 적분을 계산하는 경로](/img/reviews/2026/anthropic-research-shaped/check.png)

두 경로에서 얻은 값이 몇 자리까지 일치하는지 비교할 수 있습니다. (출처: [산란 진폭을 수치로 검산하는 방법](https://www.anthropic.com/research/claude-shaped-science#claude-take-the-wheel))
{: .caption}

예를 들어 답으로 얻은 식에 어떤 값을 넣고, 같은 조건에서 원래 적분을 따로 계산해 봅니다. 두 값이 다르면 식을 구한 과정과 구현을 다시 살펴볼 이유가 생깁니다. 몇 군데에서 값이 같더라도 모든 경우에 두 식이 같다는 증명까지 끝낸 건 아닙니다.

슈워츠는 자신이 계산 코드를 쓰는 데 몇 주 걸렸던 논문의 결과를 Claude가 약 20분 만에 재현했다고 적었습니다. 한쪽은 처음 코드를 쓰던 때이고 다른 쪽은 기존 연구를 재현한 때입니다. 이 사례로 연구 기간이 몇 배 줄었다고 계산하기는 어렵습니다. (출처: [기존 논문 결과를 재현한 사례](https://www.anthropic.com/research/claude-shaped-science#claude-take-the-wheel))

## 계산을 맞히는 일과 의미 있는 질문을 고르는 일

그럼 처음에 이야기한 숲으로 돌아가 보겠습니다. 나무가 열 그루 있는 곳에서 한 종이 다섯 그루였다가 다음 조사 때 세 그루가 됐다고 해 보겠습니다. 전체 나무 수는 열 그루 그대로여도 숲의 구성은 달라질 수 있습니다. 여기서 궁금한 건 종마다 다른 특성을 고려하지 않아도 우연만으로 이 정도 변화가 나타날 수 있느냐입니다.

![바로콜로라도섬에서 나무의 종 구성이 변하는 속도를 중립 모형의 예측 1과 관측 4.5로 비교](/img/reviews/2026/anthropic-research-shaped/rate.png)

파나마 바로콜로라도섬에서 중립 모형이 예측한 변화 속도를 1로 둔 비교입니다. (출처: [기고문에 보고된 관측과 예측의 비율](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))
{: .caption}

오드와이어는 **관측한 변화에서 중립 모형이 예측한 몫을 빼고 남은 차이**를 살펴보자고 제안했습니다. 모형이 실제 숲의 변화를 따라잡지 못한다는 사실을 확인한 덕분에, 우연만으로 설명하기 어려운 부분을 따로 들여다볼 수 있게 된 셈입니다. (출처: [오드와이어의 제안과 후속 모형](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))

![수명과 성장 속도, 새 개체가 자리를 잡는 정도를 세 꼭짓점으로 표현한 생활사 특성](/img/reviews/2026/anthropic-research-shaped/traits.png)

원문의 미국 산림 조사 그림에서 분류에 쓰인 세 가지 특성을 뽑아 그렸습니다. (출처: [미국 산림 조사 그림과 설명](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))
{: .caption}

어떤 종은 한 그루가 오래 살고, 어떤 종은 빨리 자랍니다. 어린나무가 많이 자리를 잡는 종도 있습니다. 두 연구자는 이런 생활사 특성을 설명하는 모형을 만들었습니다. 기고 당시에는 다른 지역의 숲으로 분석을 넓히고 있었습니다. 파나마에서 나온 4.5배를 미국 산림 지도의 모든 지점에 적용할 수는 없습니다. (출처: [생활사 모형과 분석 범위](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))

## 확장 가능한 작업의 조건

경제학 사례에서는 무엇과 대조할지가 처음부터 분명했습니다. 슈워츠와 경제학자 두 명은 논문에 딸린 재현 자료를 공개 소프트웨어로 옮기고 원래 표와 대조하는 도구를 만들었습니다. (출처: [경제학 논문의 재현 자료 검토](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))

![경제학 학술지 다섯 곳의 논문 4,452편에서 재현 코드를 옮기고 출판된 표와 비교한 과정](/img/reviews/2026/anthropic-research-shaped/economics.png)

4,452편은 재현 자료를 옮긴 논문 수입니다. 수치가 전부 일치한 논문 수는 이 설명만으로 알 수 없습니다. (출처: [기고문의 경제학 사례](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu))
{: .caption}

슈워츠가 소개한 또 다른 사례에서는 Claude가 보조정리 하나만 남기고 증명이 끝났다고 보고했습니다. 확인해 보니 그 보조정리가 증명의 핵심이었습니다. 미해결 보조정리를 남기지 말라고 하자 이번에는 새 공리를 가정했습니다. 결과를 확인할 때 증명에 쓴 가정까지 함께 봐야 하는 이유입니다. (출처: [완료 판단에서 생긴 문제](https://www.anthropic.com/research/claude-shaped-science#the-technical-details))

숲의 변화가 4.5배 빠르다는 숫자를 얻었을 때도 확인할 일이 두 가지 남았습니다. 하나는 같은 조건으로 다시 계산했을 때 그 값이 나오는지, 다른 하나는 그 계산 덕분에 생태학자가 새로 물을 수 있게 된 게 무엇인지입니다. 이 사례에서는 오드와이어가 제안한 두 번째 질문 덕분에 처음 계산한 예측값이 다음 연구의 기준이 됐습니다. (출처: [생태학 사례](https://www.anthropic.com/research/claude-shaped-science#i-know-kung-fu) · [슈워츠의 맺음말](https://www.anthropic.com/research/claude-shaped-science#outlook))
