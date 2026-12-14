---
type: "Blog Post"
title: "[Anthropic][Science] (26.09.04) 페르마의 마지막 정리를 컴퓨터가 검사하는 증명으로 옮기다"
description: "이미 알려진 정리의 증명을 Lean에서 처음부터 끝까지 검사하는 형식화 작업과 그 한계를 정리합니다."
date: "2026-09-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/formalizing-fermats-last-theorem"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:33:55+09:00"
sources:
  - id: "article-b525c5a6-ed3d-44d7-a2ce-5c114a9eef5c"
    resource: "https://www.anthropic.com/research/formalizing-fermats-last-theorem"
    title: "Formalizing Fermat's Last Theorem "
    last_modified: "2026-11-13T22:37:05.621Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-formalizing-fermats-last-theorem/"
---

## 정리를 다시 발견하는 일과 증명을 형식화하는 일

페르마의 마지막 정리는 두 양의 정수의 세제곱 이상 거듭제곱을 더해서 같은 차수의 다른 양의 정수 거듭제곱을 만들 수 없다는 내용입니다. 수학자 앤드루 와일스가 증명한 뒤에도, 그 논증을 컴퓨터가 모든 단계에서 검사하도록 표현하는 작업은 오랫동안 남아 있었습니다. Lean은 적용한 정리와 논리 규칙이 맞는지 검사하는 증명 보조 도구입니다.

## 생략된 중간 논증까지 남깁니다

사람이 쓰는 증명은 잘 알려진 정리를 인용하거나 독자가 채울 수 있는 논증을 생략합니다. 컴퓨터가 확인하려면 사용할 정의와 중간 정리를 명시해야 합니다. 앤스로픽은 Claude가 약 11일 동안 작업해 약 29,500개의 중간 정리를 포함한 끝에서 끝까지 검사 가능한 증명을 만들었다고 보고했습니다.

증명을 검사할 수 있다는 것의 의미는 형식화한 명제와 사용한 가정 아래에서 논증이 체계에 맞는다는 뜻입니다. 원래 수학 명제와 코드에 적힌 명제가 정확히 일치하는지 검토하는 일 역시 중요합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
