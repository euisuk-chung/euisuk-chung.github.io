---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.01.14) 예상 출력 대신 항상 지켜야 할 성질로 코드 검사하기"
description: "중복 원소가 있는 정렬 예제로 속성 기반 테스트를 설명하고, Claude가 작성한 보고서 중 연구진이 검토한 두 집단에서 32%와 81%가 각각 무엇을 뜻하는지 짚습니다."
date: "2026-01-14"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "Python"
resource: "https://www.anthropic.com/research/property-based-testing"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-frt-property-based-testing"
    resource: "https://www.anthropic.com/research/property-based-testing"
    title: "Finding bugs across the Python ecosystem with Claude and property-based testing"
    last_modified: "2026-10-23T20:56:38Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-properties/cover.jpg"
---

`[4, 2, 4, 1]`을 정렬했더니 `[1, 2, 4]`가 나왔습니다. 작은 수부터 차례대로 놓였으니 오름차순 검사는 통과합니다. 그런데 4가 하나 사라졌죠.

이 입력에 대한 정답은 `[1, 2, 4, 4]`라고 적어 두면 됩니다. 그럼 길이도 다르고 중복된 숫자도 다른 리스트 수백 개를 검사할 때는 어떻게 할까요? 앤트로픽의 연구 글에 나온 정렬 예제에 중복 원소를 넣어 **속성 기반 테스트(property-based testing)**가 무엇을 검사하는지 살펴보겠습니다. (출처: [Anthropic, Introduction](https://www.anthropic.com/research/property-based-testing#introduction))

## 오름차순과 길이를 검사해도 놓치는 경우

입력과 출력의 길이가 같다는 조건을 추가하면 첫 번째 오류는 잡힙니다. 이번에는 결과가 `[1, 2, 2, 4]`였다고 해 보죠. 순서도 맞고 길이도 같습니다. 심지어 어떤 숫자가 들어 있는지 집합으로 비교해도 양쪽 모두 `{1, 2, 4}`입니다.

![입력과 잘못된 출력에서 2와 4가 각각 몇 번 등장했는지 비교한 표]({{ site.baseurl }}/img/reviews/2026/anthropic-research-properties/counts.png)

입력에 한 번 있던 2가 두 번으로 늘고, 두 번 있던 4는 한 번으로 줄었습니다. (출처: [Anthropic, 정렬 예시를 바탕으로 재구성](https://www.anthropic.com/research/property-based-testing#introduction))
{: .caption}

중복을 보존하는 정수 정렬이라면 다음 두 조건을 함께 확인하면 됩니다.

1. 이웃한 두 수를 왼쪽부터 비교했을 때 앞의 수가 뒤의 수보다 크지 않습니다. 같은 값이 나란히 있어도 됩니다.
2. 각 정수가 등장하는 횟수가 정렬 전후에 같습니다. 이 조건을 만족하면 전체 길이도 같습니다.

예시 기반 테스트에서는 어떤 입력에 어떤 값이 나와야 하는지 한 쌍씩 적습니다. 속성 기반 테스트에서는 입력의 범위와 결과가 만족해야 할 조건을 정하면 테스트 프레임워크가 그 범위 안에서 여러 입력을 만들어 검사합니다. 이번에 만든 입력들이 모두 통과해도 가능한 모든 입력에서 옳다는 증명까지 되지는 않습니다. (출처: [Anthropic, 두 테스트 방식의 비교](https://www.anthropic.com/research/property-based-testing#introduction))

## 테스트가 실패하면 어느 쪽을 고칠까

같은 입력에 똑같이 `[1, 2, 4]`가 나와도 함수 설명에 “중복을 제거하고 정렬한다”고 적혀 있으면 정답입니다. 원소별 개수를 보존한다는 조건을 붙인 쪽이 잘못됐습니다. 이때 코드가 테스트를 통과하도록 바꾸면 오히려 원래 기능을 망가뜨립니다.

![함수 설명과 기존 예시를 근거로 검사 조건을 세우고 실패했을 때 가정을 다시 검토하는 흐름]({{ site.baseurl }}/img/reviews/2026/anthropic-research-properties/review.png)

연구진의 도식에서 검사 조건의 근거를 확인하고 실패 원인을 다시 검토하는 부분을 정렬 사례로 옮겼습니다. (출처: [Anthropic, Codebase Audit 도식](https://www.anthropic.com/research/property-based-testing#our-property-based-testing-agent))
{: .caption}

연구진은 Claude가 문서와 기존 테스트에서 근거를 찾아 검사할 성질을 제안하게 했습니다. Python의 속성 기반 테스트 라이브러리인 Hypothesis가 입력을 만들어 줘도 어떤 동작을 정답으로 볼지는 여전히 정해야 합니다. 연구 결과를 읽을 때도 **테스트 실패**, **실제 버그**, **유지보수자에게 알릴 만한 버그**를 구분해야 합니다. (출처: [Anthropic, Our Property-Based Testing Agent](https://www.anthropic.com/research/property-based-testing#our-property-based-testing-agent) · [연구진의 판정 기준](https://www.anthropic.com/research/property-based-testing#searching-for-bugs-in-real-pypi-packages))

## 32%와 81%는 각각 몇 건 중 몇 건일까

첫 평가에서 Claude Opus 4.1을 사용한 에이전트가 작성한 보고서는 984건입니다. 연구진은 전부 읽지 않았습니다. 논문 3쪽을 보면 초기 점수 상위 80% 안에서 50건을 무작위로 뽑았습니다. 저자 두 명이 따로 읽고, 판단이 다르면 논의해 결론을 냈습니다. (출처: [Maaz 외, 논문 v1 3쪽](https://arxiv.org/pdf/2510.09907v1#page=3))

| 검토 대상 | 실제 버그로 판단 | 그중 제보할 가치도 있다고 판단 |
| --- | --- | --- |
| 초기 점수 상위 80%에서 뽑은 50건 | 28건(56%) | 16건(32%) |
| 최종 기준으로 15점 만점을 받은 21건 | 18건(약 86%) | 17건(약 81%) |

오른쪽 두 열의 비율은 모두 각 행의 전체 검토 건수를 분모로 계산했습니다. 첫 행의 16건은 28건에 포함됩니다. 실제 버그여도 영향이 작아 별도 제보까지 할 필요는 없다고 본 사례가 12건이라는 뜻입니다. (출처: [Anthropic, 1차 평가 기준](https://www.anthropic.com/research/property-based-testing#searching-for-bugs-in-real-pypi-packages) · [논문 v1, Manual review](https://arxiv.org/pdf/2510.09907v1#page=3))

![초기 표본 50건과 최종 만점 보고서 21건에서 제보 가치까지 인정된 보고서의 비율]({{ site.baseurl }}/img/reviews/2026/anthropic-research-properties/sample.png)

두 집단에서 제보할 만하다고 판단한 보고서는 각각 16건과 17건입니다. (출처: [Maaz 외, 논문 v1 3쪽의 건수와 비율](https://arxiv.org/pdf/2510.09907v1#page=3))
{: .caption}

연구진은 첫 검토를 바탕으로 15점짜리 평가 기준을 만들었습니다. Opus 4.1로 전체 보고서에 다시 점수를 매긴 뒤 이번에는 **만점인 21건을 모두** 읽었습니다. 이 중 17건을 제보할 만하다고 판단했습니다. 81%는 만점 보고서를 먼저 읽으면 어느 정도로 유용한 보고서를 만났는지 알려 줍니다. 만점 아래에 그런 보고서가 얼마나 더 있는지는 알 수 없습니다. (출처: [논문 v1, 평가 절차와 결과](https://arxiv.org/pdf/2510.09907v1#page=3) · [논문 v1, Limitations](https://arxiv.org/pdf/2510.09907v1#page=4))

따라서 32%에서 81%로 바뀐 수치를 모델 교체의 효과로 해석하면 안 됩니다. 둘 다 Opus 4.1을 쓴 첫 평가에 나옵니다. Sonnet 4.5로 패키지 10개를 여러 번 평가한 실험은 그다음에 소개됩니다. (출처: [Anthropic, 1차와 2차 평가](https://www.anthropic.com/research/property-based-testing#searching-for-bugs-in-real-pypi-packages))

## 유지보수자가 본 다섯 건

연구진은 우선순위가 높은 후보를 전문가 세 명에게 맡기고, 한 명이라도 확신하지 못하면 제외했습니다. 저자들이 다시 검토한 뒤 유지보수자에게 직접 제보했습니다. 글에 소개된 다섯 사례의 상태는 발표 당시 수정안 병합 세 건, 수정안 제출 한 건, 의도한 동작으로 확인된 사례 한 건이었습니다. 앞의 17건은 제보 가치에 대한 연구진의 판단이고, 여기서 다룬 다섯 건은 실제 제보 사례입니다. (출처: [Anthropic, 전문가 검토 절차](https://www.anthropic.com/research/property-based-testing#introduction) · [Maintainer validation](https://www.anthropic.com/research/property-based-testing#searching-for-bugs-in-real-pypi-packages))

마지막 사례가 흥미롭습니다. 부활절 날짜를 구했는데 일요일이 아니었습니다. 일요일이어야 한다는 조건은 당연해 보이죠. 그런데 날짜를 계산할 때 쓴 달력과 요일을 확인할 때의 달력이 다르면 같은 연월일도 다른 날을 가리킵니다. 유지보수자는 율리우스력과 관련한 이 동작이 의도한 결과라고 설명했습니다. (출처: [Anthropic, python-dateutil 사례](https://www.anthropic.com/research/property-based-testing#searching-for-bugs-in-real-pypi-packages))

처음의 정렬 문제도 마찬가지입니다. 4가 하나 사라진 결과를 보고 버그라고 말하려면 함수가 중복을 그대로 둔다고 약속했는지부터 확인해야 합니다. 테스트 이름을 붙인다면 ‘정렬이 잘 되는가’보다 ‘같은 값이 두 번 들어오면 결과에도 두 번 남는가’라고 적겠습니다.
