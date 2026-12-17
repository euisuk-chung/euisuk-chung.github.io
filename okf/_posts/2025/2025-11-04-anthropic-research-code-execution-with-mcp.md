---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.11.04) MCP로 일할 때 토큰을 어디서 아낄 수 있을까?"
description: "앤트로픽의 회의 녹취록과 주문 시트 예제로 MCP 도구 설명을 필요할 때 읽고 중간 데이터를 코드에서 처리하면 모델이 읽고 쓰는 양이 어떻게 달라지는지 살펴본다."
date: "2025-11-04"
tags:
  - "Anthropic"
  - "AI Agent"
  - "MCP"
resource: "https://www.anthropic.com/research/code-execution-with-mcp"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T18:22:33+09:00"
sources:
  - id: "article-15da8878-5f83-4cc7-85cb-c1a3c5cea708"
    resource: "https://www.anthropic.com/research/code-execution-with-mcp"
    title: "Code execution with MCP: Building more efficient agents"
    last_modified: "2026-10-18T21:26:15Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-mcp/cover.jpg"
---

구글 드라이브에 있는 두 시간짜리 영업 미팅 녹취록을 Salesforce의 고객 기록에 붙여 달라고 했다. 요약도 번역도 필요 없다. 그런데 에이전트가 녹취록을 처음부터 끝까지 읽고, 다음 도구를 호출하면서 한 번 더 받아쓴다면 어떨까?

앤트로픽의 Adam Jones와 Conor Kelly는 이런 방식으로 녹취록을 옮기면 **약 5만 토큰이 추가로 들 수 있다**고 설명한다. 모델이 문서 내용을 판단할 필요가 없는 작업에도 문서 길이에 따라 비용이 붙는 셈이다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/code-execution-with-mcp) · [두 시간 분량의 녹취록 예시](https://www.anthropic.com/research/code-execution-with-mcp#2-intermediate-tool-results-consume-additional-tokens))

## 도구를 쓰기 전과 쓴 뒤에 토큰이 든다

MCP(Model Context Protocol)는 에이전트가 외부 도구와 데이터를 이용할 때 쓰는 표준이다. 아래 그림은 원문에 나온 MCP 클라이언트가 모델에 정보를 건네는 과정이다. 첫 번째로 볼 곳은 도구를 하나도 호출하지 않은 시점이다. 클라이언트가 서버에서 가져온 도구 설명과 인자 형식을 모두 모델의 컨텍스트에 넣으면, 이번 요청에서 쓰지 않을 도구까지 입력에 포함된다. (출처: [도구 정의가 차지하는 공간](https://www.anthropic.com/research/code-execution-with-mcp#1-tool-definitions-overload-the-context-window))

![MCP 클라이언트가 받은 도구 정의와 실행 결과가 모델의 컨텍스트로 들어가는 경로]({{site.baseurl}}/img/reviews/2025/anthropic-research-mcp/flow.png)

목록을 받을 때는 도구 정의가, 호출을 마치면 그 결과가 컨텍스트에 들어간다. (출처: [원문의 MCP 클라이언트 도식을 바탕으로 재구성](https://www.anthropic.com/research/code-execution-with-mcp#2-intermediate-tool-results-consume-additional-tokens))
{: .caption}

두 번째는 도구를 호출한 다음이다. 드라이브에서 문서를 읽어 온 결과에 녹취록 전문이 있다. 이제 모델이 Salesforce의 레코드를 갱신하려면 `Notes` 필드에 들어갈 문자열을 생성해야 한다. 앞서 읽은 전문이 이번에는 모델의 출력으로 다시 등장한다. 이때 긴 문장을 복사하다가 일부를 빠뜨릴 가능성도 생긴다. (출처: [드라이브와 Salesforce의 연속 호출](https://www.anthropic.com/research/code-execution-with-mcp#2-intermediate-tool-results-consume-additional-tokens))

## 모델이 작성할 내용을 바꾸면 데이터 경로가 바뀐다

같은 두 도구를 코드에서 부를 수 있게 해 보자. 모델은 문서 본문을 변수에 받아 다음 함수에 넘기는 코드를 작성한다. 실행 환경에서 변수의 값은 녹취록 전체다. 모델이 생성하는 코드에는 그 값을 가리키는 변수 이름만 있으면 된다. (출처: [TypeScript로 도구를 연결한 예제](https://www.anthropic.com/research/code-execution-with-mcp#code-execution-with-mcp-improves-context-efficiency))

원문의 호출 순서와 데이터 전달을 간추린 의사 코드다. 문서 ID와 대상 레코드 ID가 이미 정해진 상황을 가정한다.

```text
document = drive.getDocument(documentId)
transcript = document.content
salesforce.updateRecord("SalesMeeting", recordId, {Notes: transcript})
```

| 확인할 지점 | 원문의 직접 호출 예시 | 실행 환경에서 함수를 연결한 예시 |
| --- | --- | --- |
| 모델이 읽는 도구 정보 | 연결된 도구 정의 전체 | 이번 작업에 필요한 함수 정의 |
| 문서 조회 결과 | 모델이 전문을 입력으로 받음 | 실행 환경의 변수에 전문을 저장 |
| 저장 요청을 만들 때 | 모델이 전문을 다시 생성 | 코드가 변수 값을 넘김 |

어느 쪽이든 Salesforce까지 녹취록이 전달된다. 달라진 것은 두 서비스 사이에서 모델이 본문을 읽고 쓰는 과정이다. 코드가 디버깅용으로 녹취록 전체를 출력하고 그 로그를 모델에 돌려주면, 아껴 둔 컨텍스트를 다시 쓰게 된다. (출처: [실행 환경과 모델 사이의 데이터 전달](https://www.anthropic.com/research/code-execution-with-mcp#privacy-preserving-operations))

## 15만 토큰이 2천 토큰으로 줄어든 예시

도구 정의를 읽는 양도 줄일 수 있다. 원문에서는 서버마다 디렉터리를 만들고 도구마다 파일을 하나씩 둔다. 에이전트가 드라이브와 Salesforce 디렉터리를 찾으면 문서 조회와 레코드 수정에 필요한 두 파일을 열어 인자와 반환 형식을 살펴본다. 파일 구조 대신 `search_tools`로 관련 도구를 검색한 뒤 필요한 설명을 더 요청하는 방법도 있다. (출처: [파일 트리 구현](https://www.anthropic.com/research/code-execution-with-mcp#code-execution-with-mcp-improves-context-efficiency) · [필요한 만큼만 설명을 읽는 방법](https://www.anthropic.com/research/code-execution-with-mcp#progressive-disclosure))

![전체 정의를 미리 읽을 때 15만 토큰과 필요한 정의를 골라 읽을 때 2천 토큰을 같은 축에서 비교한 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-mcp/tokens.png)

원문 예시의 토큰 수를 같은 눈금에 표시했다. (출처: [두 방식의 토큰 사용량으로 직접 작성](https://www.anthropic.com/research/code-execution-with-mcp#code-execution-with-mcp-improves-context-efficiency))
{: .caption}

차이는 14만 8천 토큰이다. 처음의 15만 토큰으로 나누면 약 **98.7%**가 나온다. 이 수치는 필요한 도구 정의만 읽는 방식을 설명하면서 저자들이 제시한 예시다. 앞의 녹취록에서 추가로 들 수 있다는 5만 토큰과 합산할 근거는 없다. 서비스 응답 시간이나 실제 청구액이 얼마나 줄었는지 알려면 호출 횟수와 실행 시간, 입출력 비용을 따로 측정해야 한다. (출처: [원문 수치와 적용 조건](https://www.anthropic.com/research/code-execution-with-mcp#code-execution-with-mcp-improves-context-efficiency))

## 주문 1만 건을 조회해도 모델은 다섯 건만 볼 수 있다

주문 시트에서 처리 대기 중인 주문의 수와 예시를 보고 싶다고 하자. 원문 코드는 시트의 1만 행을 실행 환경으로 가져와 `Status`가 `pending`인 행을 고른다. 여기서 결과를 두 번 사용한다. 전체 일치 건수를 먼저 세고, 화면에 보여 줄 때만 앞에서 다섯 행을 잘라 낸다. (출처: [주문 시트의 필터와 출력 범위](https://www.anthropic.com/research/code-execution-with-mcp#context-efficient-tool-results))

![주문 시트 전체를 필터링한 결과에서 전체 건수와 미리보기 최대 다섯 행을 따로 구하는 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-mcp/rows.png)

다섯 행은 미리보기의 상한이다. 대기 주문 수는 필터를 통과한 전체 행에서 구한다. (출처: [원문 시트 예제를 바탕으로 재구성](https://www.anthropic.com/research/code-execution-with-mcp#context-efficient-tool-results))
{: .caption}

가령 대기 주문이 37건이라면 모델은 ‘37건’이라는 숫자와 처음 다섯 건을 받는다. 이때 ‘가장 오래 기다린 주문은 무엇인가’라는 질문까지 답하려면 날짜순으로 정렬했는지부터 확인해야 한다. 시트가 날짜순이라는 보장이 없다면 전체 대기 주문을 대상으로 가장 이른 날짜를 찾는 계산을 더 해야 한다. 37건은 순서의 차이를 설명하려고 가정한 값이다.

## 실행 환경을 둘 만한 작업인가

새 배포가 끝났는지 확인하는 원문 예제에서는 코드가 Slack 메시지를 조회하고 완료 문구가 없으면 5초 뒤에 다시 확인한다. 모델은 확인할 때마다 같은 판단을 반복할 필요가 없다. 다만 이 예시를 서비스에 적용한다면 완료 문구가 끝내 오지 않는 경우에 대비해 대기 시간의 상한도 정해 둘 만하다. (출처: [반복 조회와 조건문](https://www.anthropic.com/research/code-execution-with-mcp#more-powerful-and-context-efficient-control-flow))

코드를 실행하려면 샌드박스와 자원 제한, 모니터링이 필요하다. 도구 한두 개에서 짧은 결과를 받아 바로 답을 내는 작업이라면 이 운영 부담이 더 클 수도 있다. (출처: [코드 실행 환경을 운영할 때의 고려 사항](https://www.anthropic.com/research/code-execution-with-mcp#state-persistence-and-skills))

나는 먼저 도구 사이를 오가는 데이터에서 모델의 판단이 필요한 부분에 표시해 볼 것 같다. 녹취록을 그대로 옮길 때는 본문을 읽을 이유가 없다. 반대로 고객이 계약을 망설인 이유를 찾아 달라면 그 판단에 필요한 발언이 모델에 도달해야 한다. 두 요청은 똑같은 문서에서 출발하지만, 모델에 건네야 할 정보는 달라진다.
