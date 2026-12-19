---
type: "Blog Post"
title: "[Anthropic][Engineering] (26.04.08) Managed Agents는 모델 세션과 실행 환경을 어떻게 분리했나"
description: "장시간 에이전트에 필요한 세션 기록과 도구 실행 환경을 분리한 설계와 지연 시간의 변화를 설명합니다."
date: "2026-04-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/managed-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-fd0a9c33-8c7b-493e-ba72-af53b29b576d"
    resource: "https://www.anthropic.com/research/managed-agents"
    title: "Scaling Managed Agents: Decoupling the brain from the hands"
    last_modified: "2026-10-30T15:51:07Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-managed/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-managed-agents/"
---

에이전트에게 테스트를 돌리고 실패 원인을 정리해 달라고 했다고 가정해 보겠습니다. 결과가 나왔는데 설명을 쓰기 직전에 프로세스가 멈췄습니다. 테스트를 다시 돌려야 할까요? 결과를 어디에 남겼느냐에 따라 답이 달라집니다.

앤스로픽은 장시간 돌아가는 에이전트를 대신 운영하는 서비스인 Claude Managed Agents를 만들면서 이 문제를 겪었습니다. 초기에는 작업 기록과 도구 실행을 한 컨테이너에 모았습니다. 파일을 바로 편집하기엔 편했지만 컨테이너를 잃으면 세션도 함께 사라졌습니다. 이벤트가 오지 않을 때는 통신이 끊겼는지, 프로그램이 멈췄는지조차 구분하기 어려웠습니다. (출처: [초기 설계에서 겪은 문제](https://www.anthropic.com/research/managed-agents#dont-adopt-a-pet))

## 어디가 멈췄느냐에 따라 복구 방식이 달라집니다

새 구조에서는 작업 이력을 보관하는 **세션**, Claude를 호출하고 도구 요청을 전달하는 **하네스**, 코드를 실행하고 파일을 편집하는 **샌드박스**를 따로 둡니다. 하네스가 진행 상황을 이벤트로 남기면 세션은 기존 기록 뒤에 새 이벤트를 덧붙입니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/managed-agents))

| 멈춘 곳 | 남아 있는 정보 | 다음 동작 |
| --- | --- | --- |
| 샌드박스 | 하네스가 받은 도구 호출 오류와 세션 기록 | 하네스가 오류를 Claude에 전달하고, Claude가 재시도를 선택하면 새 환경을 준비합니다. |
| 하네스 | 프로세스 외부에 저장한 세션 기록 | 새 하네스가 세션 ID로 기록을 읽어 마지막 이벤트부터 작업을 이어갑니다. |

처음 예시에서 테스트 결과가 세션에 기록됐다면 새 하네스가 결과를 다시 읽어 Claude에 건네고, Claude는 그 내용을 보고 원인을 설명할 수 있습니다. 반면 마지막 기록이 ‘테스트 실행 요청’이라면 실행이 끝났는지부터 확인해야 합니다. 세션에서 되찾을 수 있는 범위는 기록으로 남긴 이벤트까지입니다. (출처: [장애 복구와 인터페이스 표](https://www.anthropic.com/research/managed-agents#decouple-the-brain-from-the-hands))

인증 정보도 실행 환경 밖에 둡니다. 예를 들어 MCP 도구를 호출할 때 외부 서비스에 필요한 OAuth 토큰은 별도 보관소에 저장합니다. 전용 프록시가 세션에 맞는 인증 정보를 꺼내 호출을 대신하므로, 샌드박스에서 실행하는 코드에 그 토큰을 넘길 필요가 없습니다. (출처: [도구 호출과 인증 정보의 분리](https://www.anthropic.com/research/managed-agents#decouple-the-brain-from-the-hands))

## 요약에서 빠진 에러 메시지는 어디서 찾을까

테스트 출력이 길면 요약에 실패 건수만 남기고 에러 메시지는 뺄 수 있습니다. 나중에 사용자가 첫 번째 에러의 원문을 물으면 어떻게 할까요? 하네스는 `getEvents()`로 해당 구간의 이벤트를 다시 조회해 필요한 내용을 모델에 건넬 수 있습니다. 세션 로그에 원래 기록이 남아 있으니, 지금 Claude가 읽는 컨텍스트 윈도에 무엇을 넣을지는 그때그때 정할 수 있습니다. (출처: [세션 로그와 컨텍스트 윈도](https://www.anthropic.com/research/managed-agents#the-session-is-not-claudes-context-window))

## 첫 응답이 빨라진 이유

예전에는 테스트 결과만 읽으면 되는 요청도 저장소를 복제하고 컨테이너 안에서 프로세스를 띄울 때까지 기다렸습니다. 하네스를 밖으로 옮긴 뒤에는 세션에서 대기 중인 이벤트를 가져오는 대로 추론을 시작하고, 코드 실행이 필요할 때 컨테이너를 준비합니다.

앤스로픽에 따르면 요청을 받은 뒤 첫 응답 토큰이 나오기까지 걸린 시간(TTFT)은 중앙값(p50) 기준 약 60%, 95번째 백분위수(p95) 기준 90% 넘게 줄었습니다. 실제 테스트 실행이나 결과 정리까지 얼마나 빨라졌는지는 이 지표만으로 알 수 없습니다. (출처: [실행 환경을 준비하는 시점과 TTFT](https://www.anthropic.com/research/managed-agents#many-brains-many-hands))
