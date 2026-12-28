---
type: "Guide"
title: "[Anthropic][Engineering] (26.09.23) claude.ai 팀이 2주 만에 주요 동작을 약 세 배 빠르게 만든 과정"
description: "‘앱이 느리다’는 말만으로는 다음 변경이 문제를 해결했는지 판단하기 어렵습니다."
date: "2026-09-23"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.dev/blog/how-we-made-claude-ai-faster/"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-2bccfcbede8845ca6d354094"
    resource: "https://claude.dev/blog/how-we-made-claude-ai-faster/"
    title: "How we made claude.ai 3x faster in two weeks"
    last_modified: "2026-09-24"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-how-we-made-claude-ai-faster/cover.jpg"
---

‘앱이 느리다’는 말만으로는 다음 변경이 문제를 해결했는지 판단하기 어렵습니다.

Anthropic은 느린 구간을 재현하는 벤치마크를 만들고 수정한 뒤 실제 사용자 환경의 측정값을 확인했습니다. 웹과 데스크톱의 주요 사용 경험을 2주간 약 세 배 개선했다고 보고했습니다. (출처: [Claude 원문](https://claude.dev/blog/how-we-made-claude-ai-faster/))

## 개선된 속도를 유지하려면

대화를 선택한 시점에서 첫 메시지가 보일 때까지를 재는 테스트를 둡니다. 같은 버전에서 결과가 크게 흔들리지 않는지 확인한 뒤 CI 기준으로 씁니다. 실험실 값과 실제 앱의 지연이 함께 줄어야 측정 지점도 믿을 수 있습니다.

**이어서 읽기** · [목록 화면이 느릴 때 쿼리 횟수부터 세어 보기](https://euisuk-chung.github.io/2025/10/06/anthropic-research-optimize-code-performance-quickly/)
