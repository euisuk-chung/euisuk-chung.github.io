---
type: "Blog Post"
title: "[Anthropic][Economics] (25.02.10) 클로드 대화의 43%가 ‘자동화’로 분류된 이유"
description: "첫 Anthropic Economic Index가 클로드 대화에서 협업과 자동화를 구분한 기준을 살펴보고, 직종별 사용 비중과 직업별 업무 범위를 비교한다."
date: "2025-02-10"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/the-anthropic-economic-index"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T04:45:03+09:00"
sources:
  - id: "article-4778dd65-446f-4d68-b4ee-f95be5ff6f2b"
    resource: "https://www.anthropic.com/research/the-anthropic-economic-index"
    title: "The Anthropic Economic Index"
    last_modified: "2026-12-01T13:28:07.892Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-econindex/cover.jpg"
---

클로드가 짜 준 코드를 실행했더니 오류가 났다. 오류 메시지를 붙여 넣고 수정을 부탁한다. 다음 실행에서 새 오류가 나면 또 메시지를 보낸다. 사람이 매번 코드를 실행하고 대화도 여러 번 오갔다. 이건 협업일까, 자동화일까?

2025년 2월 10일 공개된 첫 **Anthropic Economic Index**의 분류 기준을 적용하면 자동화에 가깝다. 이 예시에서 무엇을 고칠지 알려 주는 건 실행 결과이고, 수정안을 만드는 일은 계속 클로드가 맡는다. 연구진은 이런 대화를 `Feedback Loop`라고 불렀다. 반면 사용자가 코드를 직접 고친 다음 “빈 배열이 들어와도 이 조건문이 맞게 동작할까?”라고 검토를 부탁하면 협업 쪽에 들어간다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/the-anthropic-economic-index) · [논문 표 1의 다섯 가지 대화 유형](https://arxiv.org/pdf/2503.04761v1#page=10))

## 사람이 여러 번 답해도 자동화일 수 있다

연구진은 대화에 드러난 역할에 따라 AI가 작업을 맡아 처리하는 **자동화(automation)**와, 사람이 AI의 도움을 받아 작업하는 **역량 보완(augmentation)**을 구분했다. 여기서는 두 번째 방식을 협업이라고 부르겠다. 아래 표는 같은 월간 보고서 업무를 다섯 가지 방식으로 진행한다고 가정한 예다. (출처: [논문 3.4절](https://arxiv.org/pdf/2503.04761v1#page=9) · [대화 유형과 분류 기준](https://arxiv.org/pdf/2503.04761v1#page=10))

| 구분 | 유형 | 월간 보고서를 준비하는 사람의 요청 |
| --- | --- | --- |
| 자동화 | Directive | “이 자료를 지난달 양식에 맞춰 표로 만들어 줘.” |
| 자동화 | Feedback Loop | “네가 만든 집계 코드를 실행하니 이런 오류가 나. 고쳐 줘.” |
| 협업 | Task Iteration | “초안에서 매출보다 반품률을 먼저 다루자. 지난달과 비교할 수 있게 다시 구성해 줘.” |
| 협업 | Learning | “반품률을 주문일 기준으로 계산할 때와 반품일 기준으로 계산할 때 어떤 차이가 생겨?” |
| 협업 | Validation | “내가 계산한 반품률에서 취소 주문을 제대로 제외했는지 검토해 줘.” |

두 번째와 세 번째는 모두 결과를 받아 다시 수정을 요청한다. 차이는 **다음 수정을 이끄는 정보가 어디서 왔느냐**에 있다. 두 번째에서는 실행 환경이 돌려준 오류가 다음 작업을 정한다. 세 번째에서는 사용자가 보고서의 독자에게 무엇을 먼저 보여 줄지 판단하고 방향을 바꾼다. (출처: [논문 표 1의 Feedback Loop와 Task Iteration](https://arxiv.org/pdf/2503.04761v1#page=10))

![협업으로 분류한 대화는 함께 수정하기 31.3%, 배우기 23.3%, 검토받기 2.8%이고 자동화는 직접 위임 27.8%, 실행 결과로 재시도 14.8%다]({{site.baseurl}}/img/reviews/2025/anthropic-research-econindex/modes.png)

원문의 다섯 유형을 전체 분류 대상 대화에서 차지하는 비중으로 표시했다. (출처: [업무 방식별 대화 비중 그래프](https://www.anthropic.com/research/the-anthropic-economic-index#results))
{: .caption}

원문 그림에서 직접 위임은 27.8%, 실행 결과를 바탕으로 다시 시도하는 대화는 14.8%다. 표시값을 더하면 42.6%다. 이 값을 정수로 반올림하면 보고서의 **자동화 43%**가 된다. 나머지 세 유형은 57.4%로, 연구진은 협업 비중을 약 57%로 요약했다. 이 숫자를 읽을 때 기준이 되는 단위는 분류한 대화 한 건이다. 보고서 작성 한 시간 중 몇 분을 절약했는지는 이 비율로 알 수 없다. (출처: [원문 결과 그래프](https://www.anthropic.com/research/the-anthropic-economic-index#results) · [논문 그림 7](https://arxiv.org/pdf/2503.04761v1#page=10))

분류가 사람의 판단과 얼마나 일치하는지도 확인했다. 연구진은 대화 예시 150건을 사람이 검토했을 때 90.7%에서 자동 분류 결과가 평가자가 보기에 가장 적합한 유형과 일치했다고 보고했다. 검토 대상은 대화에 붙인 유형이다. 클로드가 낸 결과물의 정확성이나 실제로 업무가 끝났는지를 채점한 수치는 아니다. (출처: [논문 부록 C의 대화 유형 검증](https://arxiv.org/pdf/2503.04761v1#page=21))

## 컴퓨터·수학 직종의 37.2%는 누구를 센 걸까?

이번에는 대화 방식에서 대화 주제로 옮겨 가 보자. 직업별 업무를 연결한 분석에는 Claude.ai Free와 Pro에서 나온 대화 약 100만 건을 썼다. 논문 초록의 400만 건 이상은 연구 전체에서 분석한 규모다. 업무 연결에 쓴 표본은 3.1절에 따로 나온다. API와 Team, Enterprise 고객의 사용 기록은 제외했다. (출처: [논문 초록](https://arxiv.org/pdf/2503.04761v1#page=1) · [논문 3.1절과 각주 4](https://arxiv.org/pdf/2503.04761v1#page=4))

연구진은 미국 노동부의 직업 정보 데이터베이스 O*NET에서 약 2만 개의 업무 항목을 가져왔다. 대화 분석 도구 Clio는 비슷한 업무끼리 묶은 계층 구조를 따라가면서 각 대화에서 AI가 맡은 역할에 가장 가까운 항목을 골랐다. 그런 다음 업무를 직업으로, 직업을 더 큰 직종으로 묶었다. 예를 들어 취미로 게임을 만드는 사람이 오류 수정을 부탁해도 그 대화는 소프트웨어 관련 업무로 잡힐 수 있다. (출처: [Clio의 업무 분류 도식](https://www.anthropic.com/research/the-anthropic-economic-index#using-clio-to-match-ai-use-to-tasks) · [논문의 직업별 집계 설명](https://arxiv.org/pdf/2503.04761v1#page=5))

![컴퓨터·수학, 사무·행정 지원, 운송·물류의 클로드 대화 비중과 미국 취업자 비중을 같은 축에서 비교한 그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-econindex/jobs.png)

원문 직종별 그래프에서 세 직종을 골랐다. 초록색은 대화, 남색은 미국 취업자 분포다. (출처: [직종별 클로드 사용과 미국 고용 분포](https://www.anthropic.com/research/the-anthropic-economic-index#results))
{: .caption}

컴퓨터·수학 관련 업무는 분류한 대화의 **37.2%**를 차지했다. 미국 취업자 가운데 이 직종의 비중은 **3.4%**였다. 초록색 막대는 대화 한 건씩, 남색 막대는 사람 한 명씩 세었다. 컴퓨터·수학 직종 종사자 중 몇 퍼센트가 클로드를 썼는지 알려면 그 직종에서 클로드를 쓰는 사람과 쓰지 않는 사람을 모두 조사해야 한다. (출처: [직종별 분포와 표본의 한계](https://www.anthropic.com/research/the-anthropic-economic-index#results) · [연구진이 밝힌 유의점](https://www.anthropic.com/research/the-anthropic-economic-index#caveats))

## 직업 하나에 딸린 일 중 몇 가지에 AI를 썼나?

한 직업에 업무가 여덟 가지 있고, 이 중 두 가지가 대화에서 충분히 관찰됐다고 해 보자. 이 직업에서 관찰된 업무의 비중은 `2 ÷ 8 = 25%`다. 두 업무가 각각 하루에 5분씩 걸리든 3시간씩 걸리든 값은 같다. 논문 그림 4에서는 서로 다른 계정 5개 이상에서 총 15건 이상의 대화가 나온 업무만 집계했다. (출처: [논문 그림 4와 각주 5](https://arxiv.org/pdf/2503.04761v1#page=7))

이렇게 직업마다 비중을 구하고 기준을 넘은 직업이 얼마나 되는지 세면, 업무의 25% 이상에서 AI 사용이 관찰된 직업은 약 36%다. 기준을 50%로 올리면 약 11%, 75%로 올리면 약 4%가 남는다. 마지막 4%는 앞의 11%와 36%에도 들어간다. 같은 직업을 여러 번 세게 되니 세 비율을 더하면 안 된다. (출처: [논문 그림 4의 누적 분포](https://arxiv.org/pdf/2503.04761v1#page=7))

처음의 보고서 예시로 돌아가 보자. 사용자가 클로드에 표를 통째로 만들어 달라고 한 뒤 대화를 끝냈다면 기록에는 직접 위임으로 남는다. 그 사람이 나중에 스프레드시트를 열어 반품률 공식을 전부 고쳤어도 마찬가지다. **43%는 대화창 안에서 관찰한 역할 분담**이다. 실제로 일이 얼마나 줄었는지 알려면 대화창을 닫은 뒤 검토하고 다시 작업한 시간까지 봐야 한다. (출처: [원문에서 설명한 대화 밖의 수정과 표본 한계](https://www.anthropic.com/research/the-anthropic-economic-index#caveats))
