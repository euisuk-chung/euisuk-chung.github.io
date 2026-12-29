---
type: "Guide"
title: "[Anthropic][Product updates] (24.10.14) 프롬프트 개선으로 정확도가 30% 올랐다는 실험의 조건"
description: "문장 하나만 보고 어느 위키백과 문서에서 나온 문장인지 찾아낼 수 있을까요?"
date: "2024-10-14"
tags:
  - "Anthropic"
  - "Claude"
  - "Prompt Engineering"
resource: "https://claude.com/resources/articles/prompt-improver"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-a37c1769c99c03e8b55a3a10"
    resource: "https://claude.com/resources/articles/prompt-improver"
    title: "Improve your prompts in the developer console"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-prompt-improver/cover.jpg"
---

문장 하나만 보고 어느 위키백과 문서에서 나온 문장인지 찾아낼 수 있을까요?

![프롬프트 예시에 돋보기를 대고 연필로 체크한 그림]({{site.baseurl}}/img/reviews/2024/anthropic-research-prompt-improver/cover.jpg)

제목을 맞히는 정확도와 요약 길이를 지키는 비율은 서로 다른 시험에서 측정했습니다. (출처: [Claude 원문](https://claude.com/resources/articles/prompt-improver))
{: .caption}

Anthropic은 문서와 제목 500쌍에서 문장을 뽑아 Claude 3 Haiku가 제목을 맞히도록 했습니다. 콘솔의 프롬프트 개선 도구를 적용하자 기존 지시 대비 정확도가 30% 올랐습니다. (출처: [Claude 원문](https://claude.com/resources/articles/prompt-improver))

## 요약 길이를 지킨 비율은 왜 따로 볼까

같은 글에 나오는 100%는 위키백과 글 열 편을 요약할 때 지정한 단어 수 범위를 지킨 비율입니다. 내용을 빠짐없이 담았는지는 이 수치로 알 수 없습니다. 업무에 적용한다면 길이 검사와 핵심 사실 누락 검사를 서로 다른 칸에 기록하는 편이 좋습니다. (출처: [평가 조건과 결과](https://claude.com/resources/articles/prompt-improver))

**이어서 읽기** · [스킬을 고친 뒤 이전보다 나아졌는지 재는 법](https://euisuk-chung.github.io/2026/03/03/anthropic-research-improving-skill-creator-test-measure-and-refine-agent-skills/)
