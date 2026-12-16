---
type: "Blog Post"
title: "[Anthropic][Economics] (26.12.15) 클로드는 어떤 일에 더 쓰일까?"
description: "클로드 대화에서 자주 보이는 업무의 비중과 직업별로 클로드를 쓰는 업무의 범위를 2026년 10월까지의 월별 데이터로 살펴본다."
date: "2026-12-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/economic-index-data-release-december-2026"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T18:21:32+09:00"
sources:
  - id: "b6c41d0e-7f25-4a83-9d1b-3e58a2c70f42"
    resource: "https://www.anthropic.com/research/economic-index-data-release-december-2026"
    title: "Anthropic Economic Index data release: December 2026"
    last_modified: "2026-12-15T10:00:13.188Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-indexdata/cover.jpg"
---

클로드에 사진을 보정해 달라고 하거나, 고객 명단을 정리하거나, 원본 서류와 입력한 숫자를 대조하는 사람이 얼마나 될까? Anthropic이 공개한 자료에는 이 일을 하는 사람 수가 나오지 않는다. 대신 세 가지 일이 클로드와 나눈 대화에서 꾸준히 눈에 띄기 시작했다는 걸 알 수 있다. 2025년 10월 이후 이렇게 드물게 보이다가 꾸준히 등장하게 된 업무가 200개를 넘었다. (출처: [업무별 대화 비중의 변화](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

## 대화 100건을 늘어놓으면

자주 등장하는 업무부터 줄을 세우자. 원문 그림 1에서 상위 1%에 해당하는 업무는 15개다. 2024년 10월에는 대화 100건 중 약 32건이 그달의 상위 15개 업무에 몰렸다. 2년 뒤 같은 방식으로 세니 26건이었다. 그동안 나머지 업무에는 무슨 일이 있었을까? (출처: [그림 1의 업무 구간과 대화 비중](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

![2024년과 2026년 10월의 대화 비중을 세 구간으로 나누면 각각 32·47·21%와 26·42·32%다]({{site.baseurl}}/img/reviews/2026/anthropic-research-indexdata/mix.png)

빈도 순으로 뒤쪽 90%에 속하는 업무 1,359개가 차지한 몫은 21%에서 32%로 늘었다. (출처: [그림 1의 두 시점을 재구성](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))
{: .caption}

오른쪽 빨간 구간을 보면 순서가 뒤집혔다. 2년 전에는 1,359개를 전부 합쳐도 맨 앞 15개에 못 미쳤는데, 이제는 이쪽의 대화가 더 많다. 그래도 앞의 두 구간을 합치면 여전히 상위 10% 업무에 대화의 68%가 몰린다. 개별 업무의 대화 건수가 줄었는지 알려면 각 달의 전체 대화 수도 필요하다. (출처: [그림 1과 본문 해설](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

## 업무가 여덟 가지인 직업을 가정해 보자

이번에는 직업 하나를 골라 미국 직업 정보 데이터베이스 O*NET에 등록된 업무 목록을 펼친다. 그중 몇 가지가 Chat이나 Cowork 대화에 등장했을까? Anthropic은 업무의 25% 이상이 등장한 직업을 세고 전체 직업 수로 나눴다. (출처: [그림 2의 집계 기준](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

가상의 직업에 업무가 여덟 가지라면 두 가지가 나와야 기준을 충족한다. 9월에 고객 명단을 정리하고 10월에 원본 서류를 대조한 기록만 있다고 하자.

| 어디까지 볼까? | 서로 다른 업무 수 | 여덟 가지 중 비율 | 25% 이상인가? |
| --- | --- | --- | --- |
| 10월 한 달 | 1 | 12.5% | 아니요 |
| 9월과 10월을 합산 | 2 | 25% | 예 |

10월에 서류를 백 번 대조해도 한 가지다. 반대로 두 달의 기록을 합치면 이 직업은 기준을 충족한다. 누적 집계에는 전에 한 번이라도 등장한 업무가 남는다. 그래서 **요즘도 그렇게 다양한 일에 쓸까** 하는 궁금증에는 한 달씩 따로 센 결과가 더 잘 맞는다.

![2026년 10월 업무의 25% 이상이 대화에 등장한 직업 비율은 누적 10.5%, 한 달 7.7%다]({{site.baseurl}}/img/reviews/2026/anthropic-research-indexdata/coverage.png)

2024년 4월에는 두 방식 모두 4.6%에서 출발했다. Cowork는 2026년 4월부터 포함됐다. (출처: [그림 2와 본문의 월별 수치로 작성](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))
{: .caption}

한 달씩 세어도 4.6%에서 7.7%로 올랐다. 누적 기간이 길어진 것만으로는 설명하기 어려운 변화다. 여기서 7.7%의 분모는 직업 수다. 영상 편집자 한 명이 일하는 시간 중 얼마나 클로드를 쓰는지, 편집자의 일자리가 얼마나 줄었는지는 알 수 없다. (출처: [직업별 업무 범위 분석](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

## 클로드 코드에서 만든 문서도 보자

클로드 코드의 세션 중 소프트웨어를 만들거나 고치고 설정하는 작업은 2026년 5월 56%에서 10월 45%로 줄었다. 같은 기간 문서와 보고서를 만들거나 분석한 세션은 19%에서 23%로 늘었다. 코드로 매출 자료를 집계해 보고서를 만드는 상황을 떠올리면 이해하기 쉽다. 어떤 도구를 썼는지와 무엇을 완성했는지는 따로 물어봐야 한다. (출처: [그림 4의 제품별 산출물](https://www.anthropic.com/research/economic-index-data-release-december-2026#how-has-claude-usage-changed-over-time))

다음 달 수치를 비교할 때는 이번에 공개한 월별 자료에서 두 달을 함께 꺼내는 편이 좋다. 과거 보고서는 대략 일주일치 대화를 표본으로 삼았다. 새 자료는 제품마다 매시간 일정한 수의 대화를 뽑아 한 달 단위로 합친다. 과거 대화까지 모두 Sonnet 4.6으로 다시 분류했고, 첫 요청을 포함해 더 긴 맥락을 참고했다. (출처: [과거 보고서와 달라진 표본 및 분류 방식](https://www.anthropic.com/research/economic-index-data-release-december-2026#a-note-on-comparing-new-and-past-reports))

공개 시점은 매달 말일에서 약 45일 뒤다. 이전 달 수치도 바뀔 수 있고 수정 내역을 함께 공개한다. 같은 달의 숫자가 달라졌다면 먼저 자료의 버전과 수정 기록을 확인해 보자. (출처: [데이터 공개 및 수정 일정](https://www.anthropic.com/research/economic-index-data-release-december-2026#whats-changing) · [Anthropic Research 원문](https://www.anthropic.com/research/economic-index-data-release-december-2026))
