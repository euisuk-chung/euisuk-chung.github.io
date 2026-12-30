---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.06.18) Claude Code에서 원격 MCP로 Linear 이슈 읽기"
description: "이슈 본문을 터미널에 옮겨도 이후에 추가된 댓글은 복사한 내용에 들어 있지 않습니다."
date: "2025-06-18"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "MCP"
resource: "https://claude.com/resources/articles/claude-code-remote-mcp"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-d2bb0a3693b901b6db494a2f"
    resource: "https://claude.com/resources/articles/claude-code-remote-mcp"
    title: "Remote MCP support in Claude Code"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-claude-code-remote-mcp/cover.jpg"
---

이슈 본문을 터미널에 옮겨도 이후에 추가된 댓글은 복사한 내용에 들어 있지 않습니다.

![터미널에서 케이블을 따라 연결된 업무 카드 세 장]({{site.baseurl}}/img/reviews/2025/anthropic-research-claude-code-remote-mcp/cover.jpg)

원격 MCP 서버를 연결하면 Claude Code에서 Linear의 이슈와 프로젝트 상태를 조회할 수 있습니다. (출처: [Claude 원문](https://claude.com/resources/articles/claude-code-remote-mcp))
{: .caption}

Claude Code의 원격 MCP 지원으로 Linear 같은 서비스의 서버에 직접 연결할 수 있게 됐습니다. 각 개발자가 도구 서버를 로컬에서 따로 실행할 필요가 줄어듭니다. (출처: [Claude 원문](https://claude.com/resources/articles/claude-code-remote-mcp))

## 구현을 시작하기 전에 확인할 항목

이슈 번호를 주고 본문에 적힌 요구 사항과 마지막 댓글에서 바뀐 조건을 나눠 달라고 해보세요. 서로 다른 마감일이 나오면 어느 댓글을 근거로 삼았는지 확인하면 됩니다. 이 단계에는 조회 권한만 필요합니다.

**이어서 읽기** · [MCP가 연결하는 두 쪽은 각각 무엇을 맡을까](https://euisuk-chung.github.io/2025/10/31/anthropic-research-what-is-model-context-protocol/)
