---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.01.29) AI와 짠 코드를 직접 설명할 수 있을까"
description: "Python Trio 학습 실험에서 AI 지원 여부와 사용 방식에 따른 과제 수행과 이해도 차이를 살펴봅니다."
date: "2026-01-29"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/AI-assistance-coding-skills"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:01:26+09:00"
sources:
  - id: "article-f789307a-ab7a-4b03-830b-0c022d04213a"
    resource: "https://www.anthropic.com/research/AI-assistance-coding-skills"
    title: "How AI assistance impacts the formation of coding skills"
    last_modified: "2026-11-18T17:12:33.285Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-codingskills/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-ai-assistance-coding-skills/"
---

개발자가 새 라이브러리를 익힐 때 AI가 코드 작성은 도와줄 수 있습니다. 앤스로픽은 지원을 받은 개발자가 방금 사용한 개념도 더 잘 설명하는지를 별도로 평가했습니다. Python을 꾸준히 사용해 왔지만 비동기 라이브러리 Trio에는 익숙하지 않은 개발자 52명을 모집해 무작위로 두 집단에 배정했습니다.

## 구현 뒤에 바로 본 퀴즈

두 집단은 Trio를 사용해 기능 두 개를 구현한 뒤 퀴즈를 풀었습니다. 연구진은 코드 읽기, 디버깅, 개념 이해에 비중을 뒀습니다. 앤스로픽 블로그 본문에 나온 퀴즈 평균 점수는 AI를 쓴 그룹이 50%, 직접 코드를 작성한 그룹이 67%로 17%포인트 차이입니다. 다만 논문에서는 27점 만점에 평균 4.15점 차이로 보고했습니다. 백분율로 환산하면 약 15.4%포인트입니다. 두 자료 모두 AI를 쓴 그룹의 점수가 통계적으로 유의하게 낮았고, 디버깅 문항에서 차이가 가장 컸습니다. 과제는 AI 지원 그룹이 조금 더 빨리 마쳤으나, 완료 시간 차이는 통계적으로 유의하지 않았습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/AI-assistance-coding-skills) · [논문 5.2.2절](https://arxiv.org/pdf/2601.20245v3#page=9))

## AI에 무엇을 요청했는가

AI 그룹 안에서도 코드 생성을 많이 맡긴 방식과 개념을 질문하거나 후속 설명을 요청한 방식의 결과가 달랐습니다. 이해도 점수가 높았던 참가자 중에는 자신이 작성한 코드를 확인하기 위해 AI를 사용한 경우가 있었습니다. 이 하위 패턴은 참가자의 실제 행동을 비교한 관찰 결과입니다. 실험이 무작위로 배정한 조건은 AI에 접근할 수 있는지 여부였습니다.
