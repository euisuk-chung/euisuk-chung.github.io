---
type: "Guide"
title: "[Anthropic][Product updates] (24.05.30) 클로드가 도구를 호출하면 실제로 누가 실행할까"
description: "회의 시간 조회와 예약을 구분해 도구를 선택하는 모델과 실행을 맡는 애플리케이션의 역할을 살펴봅니다."
date: "2024-05-30"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/tool-use-ga"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T22:30:54+09:00"
sources:
  - id: "claude-0456cc50e653e620998ea10e"
    resource: "https://claude.com/resources/articles/tool-use-ga"
    title: "Claude can now use tools"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-tool-use-ga/cover.jpg"
---

“내일 세 명이 모두 비는 시간 좀 찾아줘.” 이 말을 들은 비서가 회의 초대장까지 발송했다면 일을 너무 멀리 진행한 셈입니다. 도구를 쓰는 모델을 설계할 때도 **조회 요청이 어느 시점에 실제 변경으로 넘어가는지** 먼저 정해야 합니다.

Anthropic은 2024년 5월 Claude 3 제품군의 도구 사용 기능을 공개하면서 청구서에서 필드를 추출하는 작업, 외부 데이터 조회, 회의 시간 찾기 등을 예로 들었습니다. 여기서는 개발자가 직접 구현한 클라이언트 도구로 한정해 그 과정을 따라가겠습니다. (출처: [Claude 원문](https://claude.com/resources/articles/tool-use-ga) · [도구 사용 공식 문서](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))

## 모델이 요청을 만들고 앱이 실행합니다

아래는 설명을 위해 구성한 회의 일정 예시입니다. 실제 API 메시지의 전체 필드는 생략했습니다.

| 순서 | 담당 | 주고받는 내용 |
|---|---|---|
| 1 | 앱 | 참석자의 빈 시간만 조회하는 도구와 입력 규격을 제공 |
| 2 | Claude | 날짜와 참석자를 담은 `tool_use` 요청 생성 |
| 3 | 앱 | 조회 권한과 입력값을 확인한 뒤 일정 서비스 호출 |
| 4 | 앱 | 같은 요청 ID를 붙여 `tool_result`로 빈 시간 전달 |
| 5 | Claude | 세 사람이 함께 가능한 시간대를 설명 |

클라이언트 도구에서는 모델이 반환한 호출 요청과 외부 서비스의 결과가 서로 다른 메시지입니다. 동시에 여러 참석자를 조회했다면 응답 순서가 뒤바뀌어도 요청 ID를 기준으로 결과를 연결합니다. (출처: [Claude 도구 실행 방식](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview))

## 인자로 받은 값은 어디까지 믿을까

세 사람 중 두 사람은 오후 3시에 비어 있고 나머지 한 명은 조회에 실패했다고 합시다. 실패를 빈 일정으로 바꾸면 앱은 세 사람 모두 가능한 시간으로 안내하게 됩니다. 빈 시간의 교집합을 계산하기 전에 우선 조회가 성공했는지 확인해야 합니다.

```text
일정 조회가 하나라도 실패하면 → 확인하지 못한 참석자를 표시
모두 성공하고 겹치는 구간이 없으면 → 다른 날짜를 제안
공통 구간이 있으면 → 후보 시간만 제시
```

실제로 예약하기로 했다면 그때 별도의 예약 도구를 제공합니다. 예약 직전에는 그사이 일정이 바뀌지 않았는지 확인하고, 이미 처리한 요청을 다시 받아도 초대장을 중복 발송하지 않도록 처리 기록을 남깁니다.

## 도구를 지정해도 남는 일

원문에는 개발자가 특정 도구를 선택하게 하는 옵션과 스트리밍도 소개됩니다. 전자는 어떤 도구를 요청할지, 후자는 사용자에게 언제부터 보여 줄지에 관한 기능입니다. 예약 완료를 표시할 시점은 일정 서비스가 성공을 반환한 뒤로 두는 편이 맞습니다. (출처: [도구 선택과 스트리밍](https://claude.com/resources/articles/tool-use-ga))
