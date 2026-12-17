---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.11.26) 코딩 에이전트가 어제 하던 일을 이어 가려면?"
description: "앤트로픽의 채팅 앱 개발 사례를 따라 코딩 에이전트가 세션이 바뀌어도 작업을 이어 가도록 기능 목록과 진행 기록, 브라우저 테스트를 구성하는 방법을 살펴본다."
date: "2025-11-26"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "Git"
resource: "https://www.anthropic.com/research/effective-harnesses-for-long-running-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-18T01:01:40+09:00"
sources:
  - id: "article-53177101-07d5-4bb1-b00e-30940f786f72"
    resource: "https://www.anthropic.com/research/effective-harnesses-for-long-running-agents"
    title: "Effective harnesses for long-running agents"
    last_modified: "2026-10-18T21:26:39Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-harness/cover.jpg"
---

어제 코딩 에이전트가 남긴 마지막 문장은 “새 대화 기능 구현 완료”였다. 오늘 앱을 열어 보니 버튼도 있다. 눌러 보니 채팅창이 깨끗이 비워진다. 그런데 왼쪽 대화 목록에는 새 항목이 안 생긴다. 지금은 다음 기능을 만들 차례일까, 어제 하던 일을 마저 할 차례일까?

앤트로픽의 Justin Young이 소개한 채팅 앱의 테스트 항목으로 만들어 본 상황이다. 원문의 기준대로라면 아직 어제 일부터 마쳐야 한다. 새 대화가 사이드바에 나타나는 것까지 확인해야 이 기능을 통과로 표시할 수 있다. **다음 세션에 넘길 가장 중요한 정보는 ‘완료’라는 말을 뒷받침하는 조건이다.** (출처: [Anthropic Research 원문](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) · [새 대화 버튼의 확인 절차](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

## 요약에 남지 않은 일

앤트로픽은 Claude Agent SDK에서 Opus 4.5에 채팅 웹 앱을 만들어 달라는 큰 목표를 주고 여러 세션에 걸쳐 작업을 맡겼다. 초반에는 기능을 한꺼번에 너무 많이 건드리다가 컨텍스트가 다 찼다. 반쯤 고친 코드를 받은 다음 세션은 기본 기능부터 복구하느라 시간을 썼다. 반대로 화면이 제법 갖춰진 후반에는 남은 일을 놓치고 프로젝트 전체가 끝났다고 판단하기도 했다. (출처: [개발 초반과 후반의 두 실패 유형](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#the-long-running-agent-problem))

컨텍스트를 압축하는 compaction을 써도 이런 문제가 남았다. 대화를 짧게 줄여서 전달할 수는 있지만, 처음에 약속한 동작 중 무엇을 아직 확인하지 않았는지는 요약만 읽고 알아내기 어렵다. 여기서 말하는 하네스(harness)는 모델이 작업할 때 쓰는 도구와 지시, 실행 환경을 아우른다. 앤트로픽은 첫 세션에서 다음 에이전트가 참고할 자료를 미리 만들게 했다. (출처: [컨텍스트 압축과 작업 환경](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#the-long-running-agent-problem))

![첫 세션에서 기능 목록과 실행 방법을 준비하고 이후 세션에서 기능을 하나씩 검증해 기록하는 흐름]({{site.baseurl}}/img/reviews/2025/anthropic-research-harness/handoff.png)

첫 세션이 준비한 파일과 Git 이력을 이후 세션이 읽고 갱신한다. (출처: [초기화 역할과 코딩 역할](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#the-long-running-agent-problem))
{: .caption}

## 첫 세션의 산출물은 다음 세션의 출발점이다

글에는 initializer agent와 coding agent가 등장한다. 둘의 차이를 가장 정확히 설명하는 부분은 각주다. 시스템 프롬프트와 도구, 하네스는 같았고, 처음 건넨 사용자 프롬프트가 달랐다. 첫 세션은 개발 환경을 준비하고 이후 세션은 그 환경에서 한 번에 한 기능씩 구현했다. (출처: [역할을 구분한 기준](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#footnote-1) · [점진적으로 기능 추가하기](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

| 다음 세션이 알고 싶은 것 | 확인할 곳 | 여기서 얻는 정보 |
| --- | --- | --- |
| 앱은 어떻게 띄우나? | `init.sh` | 개발 서버를 실행하는 방법 |
| 어디까지 작업했나? | `claude-progress.txt` | 앞선 세션의 진행 요약 |
| 실제로 무엇이 바뀌었나? | Git 커밋 이력 | 변경 내용과 복구할 수 있는 지점 |
| 어떤 기능을 더 만들어야 하나? | `feature_list.json` | 사용자 행동, 기대 결과, 통과 여부 |

진행 기록과 Git 이력은 같이 읽을 때 쓸모가 있다. 진행 기록에 “새 대화 화면 작업”이라고 적혀 있으면 어떤 변경을 찾을지 감이 온다. 실제로 어느 파일을 고쳤는지는 커밋에서 확인할 수 있다. 두 곳에 새 대화 얘기가 나와도 사이드바까지 검사했는지는 기능 목록과 실행 결과를 봐야 한다. (출처: [세션 시작 순서와 실패 유형별 대응표](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#getting-up-to-speed))

## 기능 목록에서 바꿔도 되는 값은 하나다

첫 세션은 사용자의 요청을 기능별로 풀어 썼다. 원문에서 Claude.ai와 비슷한 앱을 구현할 때 나온 목록은 200개가 넘었다. 앱의 범위에 따라 나온 숫자다. 이 목록에서 특히 눈에 들어온 건 새 대화 버튼 하나에도 확인 절차가 다섯 단계나 붙는다는 점이다. (출처: [기능 목록과 JSON 예제](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

![처음 화면 열기부터 새 대화 생성과 환영 화면, 사이드바 항목까지 확인하는 다섯 단계]({{site.baseurl}}/img/reviews/2025/anthropic-research-harness/feature.png)

새 대화가 생기고 환영 화면과 사이드바에 그 결과가 반영돼야 한다. (출처: [새 대화 기능의 테스트 항목 재구성](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))
{: .caption}

목록의 모든 항목은 `passes: false`에서 출발한다. 아직 만들지 않은 기능도, 만들어 놓고 확인을 덜 한 기능도 이 상태에 있을 수 있다. 코딩 에이전트는 목록에서 `passes` 값만 바꾸도록 지시받는다. 처음의 가상 사례에서는 사이드바를 고치고 다시 확인할 때까지 `false`를 유지한다. 실패한 단계를 목록에서 지워 버리면 다음 세션은 빠진 요구사항을 발견하기 어려워진다. (출처: [통과 여부를 갱신하는 규칙](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

연구팀은 이 목록을 Markdown과 JSON으로 각각 써 봤고, JSON을 썼을 때 모델이 내용을 잘못 바꾸거나 덮어쓰는 일이 더 적었다고 설명한다. 글에는 두 형식의 오류율이 따로 나오지 않는다. 내 프로젝트에 적용한다면 목록을 수정한 전후를 비교해 판정 외에 달라진 필드가 있는지도 확인하겠다. (출처: [기능 목록의 형식 선택](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

## 새 기능을 만들기 전에 메시지부터 보내는 이유

이후 세션에서는 작업 위치, 최근 커밋, 진행 기록, 기능 목록을 확인하고 우선순위가 높은 미완료 항목 하나를 고른다. 바로 코드를 고치기 전에 개발 서버를 띄운다. 채팅 앱에서는 Puppeteer MCP를 통해 브라우저에서 새 대화를 열고 메시지를 보낸 뒤 답변이 오는지 봤다. 시작부터 답변이 안 온다면 적어도 이번 변경 때문에 생긴 문제일 가능성은 배제할 수 있다. (출처: [세션 시작 예시와 기본 동작 검사](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#getting-up-to-speed))

![브라우저에서 새 채팅을 열고 메시지를 전송한 뒤 답변이 화면에 나타나는지 확인하는 세 장면]({{site.baseurl}}/img/reviews/2025/anthropic-research-harness/check.png)

코드 변경 전 기본 동작을 검사하는 흐름이다. 새 대화 버튼의 다섯 가지 통과 조건과 목적이 다르다. (출처: [Puppeteer 화면 기록](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-) · [기본 동작 확인 절차](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#getting-up-to-speed))
{: .caption}

서버가 정상 응답을 보내도 브라우저가 대화 목록을 갱신하지 못할 수 있다. 원문에서도 단위 테스트와 서버 요청만으로는 놓치던 문제를 사용자처럼 화면을 조작해 발견했다. 이 방법에도 사각지대가 있었다. 당시 Puppeteer MCP를 통해서는 Claude가 브라우저 기본 알림창을 볼 수 없어 그 창에 의존하는 기능에 버그가 더 자주 남았다. (출처: [브라우저 테스트와 기본 알림창의 한계](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#environment-management-))

## 다음 세션에 남길 한 줄

처음 사례에서 오늘 작업을 멈춰야 한다면 이렇게 적겠다. “새 대화를 누르면 환영 화면은 뜬다. 사이드바에는 항목이 생기지 않아 통과 표시를 보류했다. 다음에는 새 대화 직후 목록이 갱신되는지 확인할 것.” 이 문장과 관련 커밋을 함께 남기면 다음 세션은 어떤 동작부터 재현할지 안다.

이 실험은 풀스택 웹 앱 개발에 맞춰 진행됐다. 테스트와 코드 정리를 전담하는 에이전트를 따로 두는 편이 더 좋은지는 열린 질문으로 남았다. 그 결론을 기다리지 않아도 해 볼 만한 검사가 하나 있다. 새 세션을 열고 어제의 대화를 보여 주지 않은 채, 프로젝트에 남긴 기록만으로 실패한 동작을 다시 찾아낼 수 있는지 보는 것이다. (출처: [원문에서 남긴 질문](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents#future-work))
