---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.04.09) 신뢰할 수 있는 에이전트를 제품에서는 어떻게 구현할까"
description: "앤스로픽의 에이전트 원칙이 사람의 통제, 도구 보안, 투명성과 개인정보 보호로 이어지는 이유를 정리합니다."
date: "2026-04-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/trustworthy-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-3eee47ac-2998-4bb5-9be8-52b17670af76"
    resource: "https://www.anthropic.com/research/trustworthy-agents"
    title: "Trustworthy agents in practice"
    last_modified: "2026-11-13T22:37:05.604Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-trustworthy-agents/"
---

## 대화에서 실제 행동으로 넘어갑니다

에이전트에게 파일과 여러 도구를 맡기면 작업을 계속해 줄 수 있지만, 사용자의 의도를 잘못 읽었을 때 실제 계정이나 공유 자료에 영향을 줄 수도 있습니다. 앤스로픽은 사람의 통제, 인간 가치에 맞는 행동, 외부 도구와의 안전한 연결, 투명성, 개인정보 보호라는 다섯 원칙을 제시합니다.

## 승인 범위와 실행 결과를 확인할 수 있어야 합니다

사용자는 에이전트가 어떤 일에 어떤 권한을 쓰는지 알 수 있어야 합니다. 위험한 작업에서는 승인과 중지 지점을 구체화하고, 외부 문서와 사용자 지시의 신뢰 수준을 구분합니다. 대화 중 요청이 바뀔 때 과거에 준 권한이 새 대상이나 더 큰 변경까지 포함하는지도 다시 판단해야 합니다. 원칙이 실제 제품에 반영됐는지는 인터페이스와 기본 설정, 실행 기록에서 확인할 수 있습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/trustworthy-agents)
