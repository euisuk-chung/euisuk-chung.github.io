---
type: "Guide"
title: "[Anthropic][Playbooks] (26.12.16) Claude Code의 권장 설정이 프롬프트 밖으로 옮겨간 이유"
description: "폴더를 옮겼는데 프로젝트 지침에 이전 경로가 남아 있다면 파일을 찾는 데 오히려 시간이 걸립니다."
date: "2026-12-16"
tags:
  - "Anthropic"
  - "Claude"
  - "Prompt Engineering"
resource: "https://claude.dev/blog/rethinking-claude-code-best-practices/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-8a87dc44398f8e832463305f"
    resource: "https://claude.dev/blog/rethinking-claude-code-best-practices/"
    title: "Rethinking Claude Code best practices"
    last_modified: "2026-12-16"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-rethinking-claude-code-best-practices/cover.jpg"
---

폴더를 옮겼는데 프로젝트 지침에 이전 경로가 남아 있다면 파일을 찾는 데 오히려 시간이 걸립니다.

Claude Code 팀은 코드에서 직접 확인할 수 있는 설명을 줄이고 긴 세션이 목표를 유지하도록 실행 환경과 검증 방법을 정비하라고 제안합니다. (출처: [Claude 원문](https://claude.dev/blog/rethinking-claude-code-best-practices/))

## 삭제 전에 남겨야 할 정보

자동으로 찾을 수 있는 디렉터리 목록과 팀만 아는 배포 예외를 구분합니다. 전자는 실제 저장소를 읽게 하고 후자는 적용 이유와 함께 남깁니다. 새 세션이 같은 테스트를 찾아 실행하는지 확인한 뒤 정리합니다.

**이어서 읽기** · [Claude 5 세대에서 시스템 프롬프트를 80% 넘게 덜어낸 이유](https://euisuk-chung.github.io/2026/07/24/anthropic-research-the-new-rules-of-context-engineering-for-claude-5-generation-models/)
