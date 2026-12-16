---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.09.11) 에이전트용 도구, 응답을 어디까지 줄일까?"
description: "앤트로픽의 슬랙 검색 예시와 사내 MCP 서버 평가를 바탕으로 에이전트가 다음 작업에 쓸 정보를 남기면서 도구 응답을 줄이는 방법을 살펴본다."
date: "2025-09-11"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://www.anthropic.com/research/writing-tools-for-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T06:00:56+09:00"
sources:
  - id: "article-c7899b48-cab7-4985-bab3-e99128475866"
    resource: "https://www.anthropic.com/research/writing-tools-for-agents"
    title: "Writing effective tools for agents — with agents"
    last_modified: "2026-11-29T20:26:12.428Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-agenttools/cover.jpg"
---

이런 상황을 가정해 보자. “금요일 회의 어디서 해?”라고 물었더니 AI 에이전트가 슬랙에서 공지를 찾아 3층이라고 알려 줬다. 막상 가 보니 아무도 없다. 공지에 달린 답글에 장소가 5층으로 바뀌었다고 적혀 있었다.

이럴 때는 일단 에이전트가 답글까지 읽었는지 확인할 것 같다. 그런데 첫 공지만 읽었다면 한 가지 더 궁금하다. **검색 도구가 돌려준 정보로 그 공지에 달린 답글을 조회할 수는 있었을까?**

## 206토큰에서 72토큰으로 줄이면서 빠진 것

앤트로픽이 에이전트용 도구를 어떻게 만드는지 소개한 글에 슬랙에서 버그 관련 메시지를 검색하는 예시가 나온다. 검색어는 `bug`로 같고 검색 결과도 89건으로 같은데, 도구가 결과를 돌려주는 형식이 두 가지다. 원문에 나온 상세형(`detailed`) 응답은 206토큰, 간단형(`concise`) 응답은 72토큰이다. 두 화면 모두 앞쪽 결과만 보여 준다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/writing-tools-for-agents) · [슬랙 검색 응답 두 가지](https://www.anthropic.com/research/writing-tools-for-agents#returning-meaningful-context-from-your-tools))

![슬랙 검색 예시에서 상세형 응답은 206토큰, 간단형 응답은 72토큰이다]({{site.baseurl}}/img/reviews/2025/anthropic-research-agenttools/tokens.png)

원문 예시에 표시된 응답 길이를 비교했다. 두 수치 모두 한 작업에 든 전체 토큰 수와는 구별해야 한다. (출처: [도구의 응답 형식과 토큰 수](https://www.anthropic.com/research/writing-tools-for-agents#returning-meaningful-context-from-your-tools))
{: .caption}

간단형에서도 어느 채널에서 누가 무슨 얘기를 했는지 읽을 수 있다. 최근 어떤 버그가 보고됐는지 훑는 데는 이 정도면 충분할 수 있다. 그런데 그 버그를 어떻게 처리하기로 했는지 답글까지 읽어 봐야 한다면 얘기가 달라진다. 앤트로픽의 예시에서 답글을 조회할 때는 스레드를 식별하는 `thread_ts`가 필요하다. 간단형에서는 이 값이 빠진다. (출처: [답글을 조회할 때 필요한 식별자](https://www.anthropic.com/research/writing-tools-for-agents#returning-meaningful-context-from-your-tools))

![간단형은 메시지와 작성자 등을 보여 주고 상세형에는 스레드와 채널, 사용자 식별자도 들어간다]({{site.baseurl}}/img/reviews/2025/anthropic-research-agenttools/thread.png)

슬랙 검색 결과에서 다음 호출에 쓸 수 있는 필드를 비교했다. (출처: [간단형과 상세형 응답 예시](https://www.anthropic.com/research/writing-tools-for-agents#returning-meaningful-context-from-your-tools))
{: .caption}

만약 에이전트가 간단형으로 한 번 검색한 뒤 식별자를 얻으려고 같은 검색을 상세형으로 반복한다면 어떨까? 위 예시의 길이를 그대로 대입해 보면 두 응답을 합쳐 278토큰이다. 처음부터 상세형으로 받았을 때보다 72토큰을 더 쓴 셈이다. 입력이나 답글 조회에 든 토큰은 빼고 검색 응답만 더해 본 가정이다.

그래서 원문에서는 도구를 호출할 때 `response_format`으로 응답 형식을 고를 수 있게 하는 방안을 소개한다. 앞에서 만든 회의실 예시라면 첫 공지를 요약해 달라는 요청과 최종 장소를 확인해 달라는 요청에 서로 다른 형식을 써 볼 만하다. (출처: [응답 형식을 선택하는 파라미터](https://www.anthropic.com/research/writing-tools-for-agents#returning-meaningful-context-from-your-tools))

## 도구를 호출하기 전에 정해 둘 일

주소록에서 연락처를 한 명 찾을 때도 비슷하다. `list_contacts`로 주소록 전체를 받아 오면 모델은 이름 하나를 찾으려고 다른 사람들의 연락처까지 읽어야 한다. `search_contacts`를 두면 도구 쪽에서 먼저 검색한 뒤 후보만 돌려줄 수 있다. (출처: [주소록 검색과 도구 설계](https://www.anthropic.com/research/writing-tools-for-agents#choosing-the-right-tools-for-agents))

그런데 동명이인이 둘이라면? 검색 결과에 이름만 남기면 어느 쪽이 같은 프로젝트에 참여한 사람인지 알기 어렵다. 소속 팀이 있으면 둘을 구분할 수 있고, 메시지까지 보내야 한다면 선택한 사람의 계정 ID도 필요할 수 있다. 내가 도구 설명을 쓴다면 아래처럼 입력값과 다음에 할 일을 같이 적어 둘 것 같다.

| 항목 | 도구 설명에 넣을 내용 |
| --- | --- |
| 이름 검색 | 이름이 같은 사람이 여럿이면 소속 팀을 함께 반환한다. |
| 상세형 응답 | 메시지를 보낼 때 쓸 계정 ID를 포함한다. |
| 메시지 전송 | `user_id`에는 이름 대신 검색 결과에서 확인한 계정 ID를 넣는다. |

앤트로픽은 팀에 새로 합류한 동료에게 설명하듯 도구 명세를 써 보라고 권한다. 가령 파라미터 이름이 `user`라면 이름을 넣어야 할지 ID를 넣어야 할지 애매하다. `user_id`라고 써 놓으면 적어도 어떤 값이 필요한지는 알 수 있다. (출처: [도구 설명과 파라미터 이름](https://www.anthropic.com/research/writing-tools-for-agents#prompt-engineering-your-tool-descriptions))

## 도구를 고쳤으면 어떤 문제로 평가할까?

원문에는 제인과 다음 주에 회의를 잡아 달라는 요청이 두 번 나온다. 한쪽은 이메일 주소를 알려 준다. 다른 쪽은 프로젝트 이름과 제인이라는 이름만 주고, 지난 기획 회의의 회의록을 첨부하고 회의실까지 예약해 달라고 한다. 이메일 주소를 미리 주면 앞에서 고민한 동명이인 문제는 평가할 기회조차 없다. (출처: [평가 과제 예시](https://www.anthropic.com/research/writing-tools-for-agents#generating-evaluation-tasks))

두 번째 과제가 성공했는지 보려면 캘린더에 일정이 생겼는지만 봐서는 부족하다. 참석자가 맞는지, 첨부한 회의록은 해당 프로젝트의 것인지, 회의실 예약도 됐는지 확인해야 한다. 반대로 회의록을 먼저 찾았는지 참석자를 먼저 찾았는지까지 정답에 넣으면 멀쩡한 결과를 오답으로 처리할 수 있다. (출처: [결과 검증과 도구 호출 순서](https://www.anthropic.com/research/writing-tools-for-agents#generating-evaluation-tasks))

정답을 맞혀도 실행 기록을 볼 이유가 있다. 같은 대상을 여러 번 검색했다면 매번 어떤 값을 넣었고 어떤 결과를 받았는지 확인해 볼 수 있다. 앤트로픽은 웹 검색 도구를 출시할 무렵 클로드가 검색어에 불필요하게 `2025`를 덧붙여 결과가 편향되는 문제를 발견했고, 도구 설명을 고쳐 개선했다고 한다. (출처: [호출 횟수와 소요 시간 등 평가 지표](https://www.anthropic.com/research/writing-tools-for-agents#running-the-evaluation) · [웹 검색 도구 사례](https://www.anthropic.com/research/writing-tools-for-agents#analyzing-results))

## 사내 슬랙과 아사나 도구의 평가 결과

앤트로픽은 사내 프로젝트와 문서, 메시지로 평가 과제를 구성했다. 클로드 코드와 함께 도구를 반복해서 개선하고, 그 과정에서 보지 않은 테스트 세트로 성능을 확인했다. 아래는 사람이 작성한 MCP(Model Context Protocol) 서버와 클로드로 개선한 서버를 비교한 결과다. (출처: [클로드 코드와 도구를 개선한 과정](https://www.anthropic.com/research/writing-tools-for-agents#collaborating-with-agents))

![슬랙과 아사나 도구의 테스트 정확도는 각각 67.4%에서 80.1%로, 79.6%에서 85.7%로 올랐다]({{site.baseurl}}/img/reviews/2025/anthropic-research-agenttools/slack.png)

남색은 사람이 작성한 서버, 초록색은 클로드로 개선한 서버의 테스트 정확도다. (출처: [슬랙 도구 그래프](https://www.anthropic.com/research/writing-tools-for-agents#running-an-evaluation) · [아사나 도구 그래프](https://www.anthropic.com/research/writing-tools-for-agents#running-the-evaluation))
{: .caption}

슬랙 도구의 정확도는 67.4%에서 80.1%로 12.7%포인트, 아사나 도구는 79.6%에서 85.7%로 6.1%포인트 올랐다. 여기서 슬랙 도구의 정확도가 왜 올랐는지 궁금해진다. 앞에서 본 간단형 응답 덕분일까? 원문의 그래프는 두 서버를 비교한 결과다. 응답 형식만 바꾸고 나머지 조건은 고정했을 때의 결과는 따로 제시하지 않았다. (출처: [사내 도구 테스트 결과](https://www.anthropic.com/research/writing-tools-for-agents#running-an-evaluation) · [평가 방법](https://www.anthropic.com/research/writing-tools-for-agents#collaborating-with-agents))

처음의 회의실 문제로 돌아가 보자. 나라면 같은 슬랙 공지를 두고 “첫 공지에는 몇 층이라고 적혀 있어?”와 “그래서 금요일에 몇 층으로 가면 돼?”를 한 쌍으로 만들어 테스트해 볼 것 같다. 첫 질문의 답은 3층이고 두 번째는 5층이다. 두 답을 모두 맞힌 버전끼리 검색 횟수와 토큰 수를 비교하면, 응답을 어디까지 줄여도 될지 판단하기가 한결 쉬워진다.
