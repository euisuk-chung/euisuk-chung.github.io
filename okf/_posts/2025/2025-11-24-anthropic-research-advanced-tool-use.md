---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.11.24) 지출 내역 2천 건, Claude가 다 읽어야 할까?"
description: "앤트로픽의 출장비 정산 예제로 Claude가 도구를 찾고 중간 결과를 처리하는 과정과 호출 예시가 필요한 상황을 살펴본다."
date: "2025-11-24"
tags:
  - "Anthropic"
  - "Claude"
  - "MCP"
  - "AI Agent"
resource: "https://www.anthropic.com/research/advanced-tool-use"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T21:56:27+09:00"
sources:
  - id: "article-bbeaa953-2874-47ff-80d8-b35b7ac3be26"
    resource: "https://www.anthropic.com/research/advanced-tool-use"
    title: "Introducing advanced tool use on the Claude Developer Platform"
    last_modified: "2026-10-18T21:26:47Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-tooluse/cover.jpg"
---

“3분기에 출장비 한도를 넘긴 팀원이 누구죠?”

팀원이 20명이라면 사람마다 항공권, 숙박비, 식비를 더하고 직급별 한도와 비교하면 된다. 앤트로픽이 든 예시에서 확인할 지출 내역은 2천 건이 넘는다. 정작 질문에 답하려면 한도를 넘긴 두세 명의 이름과 지출액, 한도만 있으면 된다. **누군가는 지출 내역을 전부 읽어야 한다. 그게 꼭 Claude여야 할까?** (출처: [Anthropic Research 원문](https://www.anthropic.com/research/advanced-tool-use) · [출장비 예시](https://www.anthropic.com/research/advanced-tool-use#our-solution-2))

앤트로픽은 2025년 11월에 Claude 개발자 플랫폼의 도구 호출 기능 세 가지를 소개했다. 출장비를 계산하는 과정을 따라가면 이 기능들이 왜 따로 있는지 이해하기 쉽다. 계산에 쓸 도구를 찾는 일, 지출 내역을 합산하는 일, 도구에 어떤 값을 넣을지 정하는 일에서 각각 다른 문제가 생긴다. (출처: [기능별 적용 기준](https://www.anthropic.com/research/advanced-tool-use#layer-features-strategically))

## 지출 내역을 조회하기도 전에 토큰을 쓰는 이유

에이전트가 외부 도구를 쓰려면 이름과 설명, 입력 형식을 알아야 한다. 원문에 나온 MCP 서버 다섯 개를 연결했다고 해 보자. GitHub가 35개, Slack이 11개, Sentry와 Grafana가 각각 5개, Splunk가 2개다. 도구 58개의 사용법을 처음부터 전부 읽히는 데만 약 5만 5천 토큰이 든다. 출장비 정산에 쓰지 않을 도구까지 포함한 값이다. (출처: [MCP 서버별 도구 수와 토큰 수](https://www.anthropic.com/research/advanced-tool-use#the-challenge))

Tool Search Tool은 도구 정의를 **언제** 읽힐지 바꾼다. 애플리케이션이 API에 도구 목록을 넘길 때 가끔 쓰는 도구에는 `defer_loading: true`를 붙인다. Claude는 우선 검색 도구와 항상 쓰는 도구만 본다. 필요한 기능을 검색하면 일치하는 도구의 참조가 돌아오고, 그때 해당 도구의 설명과 입력 형식이 컨텍스트에 들어간다. 도구 이름과 설명이 검색 대상이니 무엇을 어디까지 조회하는지 구체적으로 적을 이유도 생긴다. (출처: [도구 검색 과정](https://www.anthropic.com/research/advanced-tool-use#how-the-tool-search-tool-works) · [검색에 쓰이는 이름과 설명](https://www.anthropic.com/research/advanced-tool-use#set-up-tool-search-tool-for-better-discovery))

![20만 토큰 중 전체 로딩 때 77,200토큰, 필요할 때 검색하면 8,700토큰을 쓰는 비교도]({{site.baseurl}}/img/reviews/2025/anthropic-research-tooluse/context.png)

원문의 별도 비교 그림에서 색을 칠한 부분이 사용량이다. 나머지는 대화와 결과에 쓸 수 있다. (출처: [컨텍스트 사용량 비교 그림](https://www.anthropic.com/research/advanced-tool-use#our-solution))
{: .caption}

이 그림은 앞의 58개 예시와 구성이 다르다. 시스템 프롬프트와 사용자 정의 도구, 메시지가 두 조건에서 똑같이 5,200토큰을 쓴다. 여기에 MCP 도구 정의 72,000토큰을 더하면 77,200이다. 검색할 때는 검색 도구 500토큰과 찾아낸 도구 3,000토큰만 더해 8,700이 된다. 두 값의 차이는 **68,500토큰**이다. 원문 본문은 약 85% 절감이라고 소개하지만 그림의 두 합계로 계산하면 약 88.7%다. 본문에는 이 차이를 설명할 다른 계산 기준이 없어 그림의 수치와 구분했다. (출처: [원문의 그림과 본문 수치](https://www.anthropic.com/research/advanced-tool-use#our-solution))

## 합계는 누가 계산할까?

출장비를 계산할 도구를 세 개로 좁혀도 여전히 문제가 남는다. 직원별 조회 결과를 매번 Claude에 돌려주면 모델이 지출 내역을 전부 읽게 된다. Programmatic Tool Calling에서는 Claude가 여러 도구를 호출하는 Python 코드를 작성하고, 실행 환경에서 조회 결과를 받아 합계를 낸다. (출처: [중간 결과가 쌓이는 과정](https://www.anthropic.com/research/advanced-tool-use#the-challenge-2) · [코드로 도구를 호출하는 방식](https://www.anthropic.com/research/advanced-tool-use#our-solution-2))

![팀원 명단에서 직급별 한도와 개인별 지출을 조회한 뒤 초과한 사람만 골라내는 흐름]({{site.baseurl}}/img/reviews/2025/anthropic-research-tooluse/budget.png)

한도는 직급별로 한 번씩, 지출은 팀원별로 한 번씩 조회한다. (출처: [출장비 예제 코드](https://www.anthropic.com/research/advanced-tool-use#our-solution-2))
{: .caption}

예제 코드에서 눈에 띄는 부분은 팀원 목록에서 직급을 뽑아 중복부터 없앤다는 점이다. 같은 직급이 다섯 명이어도 한도 조회는 한 번이면 된다. 직원별 지출은 서로 독립적이라 병렬로 조회한다. 마지막에는 지출 합계가 한도보다 **큰** 사람만 남긴다. 한도와 정확히 같으면 결과에 들어가지 않는다. (출처: [팀원별 지출과 한도를 비교하는 코드](https://www.anthropic.com/research/advanced-tool-use#our-solution-2))

| 처리 단계 | 입력 | 다음 단계로 넘기는 값 |
| --- | --- | --- |
| 팀원 조회 | 부서 | 직원별 ID와 직급 |
| 한도 조회 | 중복을 제거한 직급 | 직급별 출장비 한도 |
| 지출 조회 | 직원 ID와 분기 | 개인별 지출 항목 |
| 집계와 비교 | 개인별 지출과 직급별 한도 | 초과자의 이름, 합계, 한도 |

여기서 도구 호출 자체가 사라지지는 않는다. 코드가 애플리케이션 쪽 도구를 호출하면 실행이 잠시 멈춘다. 애플리케이션이 결과를 API로 돌려주면 코드가 그 값을 받아 실행을 이어 간다. 이 예제에서 Claude가 마지막에 받는 값은 코드가 출력한 초과자 목록이다. (출처: [Programmatic Tool Calling 실행 순서](https://www.anthropic.com/research/advanced-tool-use#how-programmatic-tool-calling-works))

![복잡한 리서치 과제에서 평균 토큰 사용량이 43,588에서 27,297토큰으로 줄어든 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-tooluse/usage.png)

복잡한 리서치 과제에서 평균 16,291토큰이 줄었다. 연구진이 별도로 보고한 수치다. (출처: [리서치 과제의 평균 토큰 사용량](https://www.anthropic.com/research/advanced-tool-use#our-solution-2))
{: .caption}

내가 출장비 앱을 만든다면 초과자 명단을 뽑는 단계는 코드에 맡길 것 같다. 다만 특정 직원이 왜 한도를 넘겼는지 설명해 달라고 하면 합계만으로는 부족하다. 그때는 해당 직원의 지출 항목을 다시 조회해 항공권과 숙박비 중 어디서 차이가 났는지 볼 수 있게 해야 한다. 원문도 중간 결과를 모델이 직접 검토해야 하는 작업에서는 코드 실행의 이득이 작다고 설명한다. (출처: [코드 호출을 선택할 조건](https://www.anthropic.com/research/advanced-tool-use#when-to-use-programmatic-tool-calling))

## 제목만 보내도 되는 도구에 예시가 필요한 이유

원문의 고객 지원 티켓 생성 도구는 `title`만 필수다. 그렇다면 로그인 장애를 접수할 때도 제목만 보내면 될까? 이 예제에서 `due_date`는 문자열로만 정의돼 있어 날짜를 어떤 형식으로 보낼지도 알기 어렵다. (출처: [티켓 생성 도구의 입력 스키마](https://www.anthropic.com/research/advanced-tool-use#the-challenge-3))

앤트로픽은 `input_examples`에 성격이 다른 요청 세 개를 넣었다. 문서 수정은 제목만, 기능 제안은 라벨과 제보자 정보까지, 긴급 장애는 연락처와 담당자에게 알리는 조건까지 채웠다. 모델은 어떤 값을 생략해도 되는지 예시끼리 비교할 수 있다. 복잡한 매개변수를 다루는 내부 평가에서 정확도는 72%에서 90%로 올랐다. 차이는 18%p다. (출처: [세 가지 호출 예시와 내부 평가](https://www.anthropic.com/research/advanced-tool-use#our-solution-3))

호출 예시도 도구 설명의 일부라서 토큰을 쓴다. 형식만 정하면 되는 값은 스키마로 제한하고, 업무에 따라 선택 항목의 조합이 달라지는 곳에 예시를 두는 편이 좋겠다. 처음 질문으로 돌아가면 출장비 초과자만 찾을 때 가장 먼저 줄이고 싶은 건 모델에 전달하는 지출 내역이다. 검색으로 도구를 세 개만 불러와도 그중 하나가 돌려준 수천 건을 모델이 그대로 읽는다면 이 문제는 남는다. (출처: [호출 예시가 유용한 조건](https://www.anthropic.com/research/advanced-tool-use#when-to-use-tool-use-examples) · [기능 선택 기준](https://www.anthropic.com/research/advanced-tool-use#best-practices))
