---
type: "Blog Post"
title: "[Anthropic][Product updates] (25.06.25) Claude의 답변을 다시 쓸 수 있는 대화형 앱으로 만들기"
description: "영어 단어 퀴즈를 한 번 풀고 나면 방금 틀린 단어로 다음 문제를 받고 싶어집니다."
date: "2025-06-25"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/build-artifacts"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-5f7f2521c2ab0c2de83d1973"
    resource: "https://claude.com/resources/articles/build-artifacts"
    title: "Turn ideas into interactive AI-powered apps"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-build-artifacts/cover.jpg"
---

영어 단어 퀴즈를 한 번 풀고 나면 방금 틀린 단어로 다음 문제를 받고 싶어집니다.

![그림이 담긴 단어 카드와 퀴즈 화면]({{site.baseurl}}/img/reviews/2025/anthropic-research-build-artifacts/cover.jpg)

원문은 사용자가 주제를 고르면 새 단어 카드를 만드는 앱을 예로 듭니다. (출처: [Claude 원문](https://claude.com/resources/articles/build-artifacts))
{: .caption}

AI 기능을 넣은 Artifacts에서는 사용자가 화면에 입력한 내용을 바탕으로 앱 안에서 Claude를 호출할 수 있습니다. 만든 사람이 대화에서 썼던 지시를 매번 다시 전달할 필요가 없습니다. (출처: [Claude 원문](https://claude.com/resources/articles/build-artifacts))

## 퀴즈 앱에서 상태를 어디에 둘까

정답 여부와 오답 목록은 화면에서 관리하고, 새 예문이 필요할 때만 단어와 난이도를 Claude에 보냅니다. ‘한 문제 더’를 눌렀을 때 이미 맞힌 단어가 다시 나오는지 보면 앱이 어떤 정보를 기억해야 하는지 분명해집니다.

**이어서 읽기** · [Claude Code 팀이 한 번 쓸 화면과 계속 쓸 도구를 만드는 법](https://euisuk-chung.github.io/2026/12/16/anthropic-research-how-the-claude-code-team-uses-artifacts/)
