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
image: "/img/reviews/2026/anthropic-research-fermat/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-formalizing-fermats-last-theorem/"
---

8월 17일 밤, 페르마의 마지막 정리를 적어 둔 카드에 **Proved**라는 표시가 떴습니다. Claude 에이전트들이 작업을 시작한 지 11일째였습니다. 그런데 앤스로픽 연구진은 다음 날 아침에 카드 29,511장을 다시 검사했고, 그다음 날에는 전체를 하나로 묶어 또 검사했습니다. 마지막 카드에 이미 증명됐다고 적혀 있는데 왜 두 번이나 더 확인했을까요? (출처: [기술 보고서 3~4절, 미국 동부 시간 기준](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=14))

## 정리를 다시 발견하는 일과 증명을 형식화하는 일

3과 4를 각각 제곱해서 더하면 9와 16을 더한 25, 즉 5의 제곱이 됩니다. 세제곱으로 바꾸면 27과 64를 더한 91이므로 5의 세제곱인 125와 달라집니다. 그렇다면 다른 양의 정수 세 개를 잘 고르면 세제곱에서도 등식이 성립할까요? 페르마의 마지막 정리에 따르면 그런 세 수는 없습니다. 같은 결론이 지수가 3 이상인 모든 정수에 대해 성립합니다. (출처: [앤스로픽의 문제 소개](https://www.anthropic.com/research/formalizing-fermats-last-theorem))

이번 작업에서 Claude는 앤드루 와일스와 리처드 테일러의 연구를 토대로 다르몽, 다이아몬드, 테일러가 정리한 논증을 따라갔습니다. 그 논증을 증명 보조 도구 **Lean**이 한 단계씩 검사할 수 있게 작성하는 일을 형식화라고 합니다. 수학자들이 구축한 라이브러리 Mathlib을 사용했고, 임페리얼 칼리지 런던의 FLT 프로젝트와 flt-regular에서 파일 106개를 가져와 수정했습니다. 사람이 가끔 작업의 우선순위 등을 조언했고, 여러 에이전트가 명제를 쓰고 서로 검토하며 증명했습니다. (출처: [보고서 1~2절, 작업 분담과 기존 프로젝트](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=2) · [연구 소개, 형식화 과정](https://www.anthropic.com/research/formalizing-fermats-last-theorem#formalizing-fermats-last-theorem))

## 생략된 중간 논증까지 남깁니다

짝수 세 개를 더하면 짝수라는 문장을 보겠습니다. 두 짝수의 합이 짝수라는 걸 알고 있으면 첫 두 수를 더한 뒤 남은 수를 더하면 됩니다. 짧은 문장 안에서 같은 정리를 두 번 쓴 셈입니다. 이때 ‘세 짝수의 합’이라는 결론에서 출발해 거꾸로 따라가면 ‘두 짝수의 합’이라는 중간 정리가 보입니다.

![짝수의 정의에서 두 짝수의 합을 거쳐 세 짝수의 합으로 이어지는 예시](/img/reviews/2026/anthropic-research-fermat/card.png)

한 정리의 결론을 다음 정리에서 쓰는 과정을 짝수로 설명한 예시입니다. (출처: [보고서 2쪽, 카드의 정의](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=2))
{: .caption}

처음에는 에이전트들이 각자 진도를 나가다가 전체 작업이 어디까지 왔는지 놓쳤습니다. 연구진은 컬럼비아대의 톈이 펑 연구팀이 개발한 협업 플랫폼 Prove2Me를 도입했습니다. 여기서는 명제 하나가 카드 한 장입니다. 증명이 통과하면 해당 카드에 붙고, 다른 카드와의 의존 관계도 함께 남습니다. 자연어로 정리를 검색할 수 있고, 명제와 증명을 별도 파일로 관리해 컴파일 시간도 줄였습니다. (출처: [앤스로픽의 초기 시도와 Prove2Me 도입 과정](https://www.anthropic.com/research/formalizing-fermats-last-theorem#formalizing-fermats-last-theorem))

![마주르의 기약성, 리베의 레벨 내리기, 와일스의 모듈러성 결과가 다른 보조 결과와 함께 반례를 배제하는 구조](/img/reviews/2026/anthropic-research-fermat/map.png)

원문 의존 관계 그림에서 세 갈래의 주요 결과를 추렸습니다. 실제 작업은 각 정리에서 이번 논증에 필요한 경우를 다뤘습니다. (출처: [원문의 Prove2Me 주요 단계 그림](https://www.anthropic.com/research/formalizing-fermats-last-theorem#formalizing-fermats-last-theorem) · [보고서 2절](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=2))
{: .caption}

그림을 아래에서 위로 읽어 보면 왜 여러 에이전트가 함께 일할 수 있었는지 이해하기 쉽습니다. 목표에서 출발해 어떤 결과가 필요한지 짚고, 그중 당장 증명할 수 있는 명제를 골라 나눠 맡는 겁니다. 선으로 연결된 두 정리 사이에 다른 보조 정리가 여럿 끼어 있을 수 있습니다. 색깔 세 개를 세 팀이나 세 번의 작업으로 읽으면 실제 과정과 달라집니다. (출처: [원문의 주요 단계 그림과 설명](https://www.anthropic.com/research/formalizing-fermats-last-theorem#formalizing-fermats-last-theorem))

## 7일째에 정리 수가 줄어든 이유

기술 보고서 그림 1은 증명한 정리의 누적 개수를 보여 줍니다. 그 선이 7일째에 한 번 아래로 꺾입니다. 연구진은 최종 정리에서 거슬러 올라갈 수 있는 카드만 세었고, 도중에 카드 간의 연결이 달라졌다고 설명합니다. (출처: [보고서 그림 1과 캡션](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=1))

![처음엔 A와 B와 C를 썼지만 나중에는 A와 C만 연결된 가상 사례](/img/reviews/2026/anthropic-research-fermat/dip.png)

연결이 바뀌면 B의 증명을 지우지 않아도 집계가 3개에서 2개로 줄어듭니다. 원리를 설명하기 위해 만든 예시입니다. (출처: [보고서 그림 1](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=1))
{: .caption}

![플랫폼에서 증명한 정리 약 30,300개 중 재검사한 정리 29,511개의 포함 관계](/img/reviews/2026/anthropic-research-fermat/count.png)

발표문에서 약 29,500개라고 한 수치는 8월에 재검사한 29,511개를 반올림한 값입니다. (출처: [연구 소개의 집계](https://www.anthropic.com/research/formalizing-fermats-last-theorem) · [보고서 그림 1](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=1))
{: .caption}

플랫폼에서 증명을 마친 정리는 약 30,300개입니다. 여기에는 마지막 증명에서 쓰지 않은 정리도 들어 있습니다. 한편 보고서에 나오는 약 53만 3천 개의 보조 정리는 개별 증명 파일 안에서 쓰는 단위입니다. 이 숫자를 카드 수와 더하면 서로 다른 기준을 섞게 됩니다. (출처: [보고서 그림 1](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=1) · [보고서 2절, 8월 검증본](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=2))

## 마지막 카드가 통과한 뒤에 확인한 것

앞의 짝수 예시로 돌아가 보겠습니다. 두 짝수의 합이 짝수라는 명제를 일단 받아들이면, 그걸 두 번 써서 세 짝수의 합을 증명할 수 있습니다. 이 단계에서는 앞 명제의 증명 파일을 열어 볼 필요가 없습니다. Prove2Me도 각 카드를 검사할 때 그 카드가 의존하는 다른 카드의 **명제**를 가져다 씁니다. 따라서 마지막 카드가 통과했을 때도 앞선 증명들을 모두 연결해 확인하는 일이 남습니다. (출처: [보고서 4절, 카드별 컴파일](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=14))

![11일째 밤 최종 카드 통과, 다음 날 아침 소스 재컴파일, 그다음 날 단일 Lean 프로젝트 빌드](/img/reviews/2026/anthropic-research-fermat/whole.png)

플랫폼 밖에서 각 카드를 소스부터 다시 컴파일한 뒤, 전체를 한 프로젝트로 묶었습니다. (출처: [보고서 4절, 전체 재검사](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=14))
{: .caption}

전체 빌드가 통과하려면 미완성 증명을 표시하는 `sorry`가 한 군데도 남아 있지 않아야 했습니다. 최종 정리는 Lean의 표준 공리 세 개에만 의존했고, 연구팀은 자신들이 증명한 명제로부터 Mathlib에 적힌 페르마의 마지막 정리도 이끌어 냈습니다. (출처: [보고서 4절, 빌드 조건과 목표 명제](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=14))

공개한 파일은 두 도구로 한 번 더 검사했습니다. `comparator`는 기준 파일과 명제가 일치하는지, 다른 공리를 썼는지 확인한 뒤 Lean의 커널로 증명을 처음부터 다시 검사했습니다. 커널은 각 단계가 논리 규칙에 맞는지 판단하는 부분입니다. 이 부분을 Rust로 별도 구현한 `nanoda`도 모든 선언을 받아들였습니다. (출처: [보고서 4절, 외부 검사 도구](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=14))

이제 11일이라는 기간에 맥락을 붙일 수 있습니다. 수십 개의 에이전트가 병렬로 일하며 출력 토큰 약 60억 개를 썼습니다. 8월에 검사한 Lean 코드는 Mathlib을 빼고도 약 1,300만 줄이었고, 자동으로 붙는 상용구까지 빼면 약 1,050만 줄이었습니다. 보고서는 이 코드가 아직 Mathlib에 그대로 받아들여질 형태는 아니라고 설명합니다. 컴퓨터가 논증을 검사하는 데 성공한 뒤에도, 다른 사람이 필요한 정리를 찾아 읽고 고쳐 쓸 수 있도록 다듬는 일은 남아 있습니다. (출처: [앤스로픽의 작업 규모 설명](https://www.anthropic.com/research/formalizing-fermats-last-theorem#formalizing-fermats-last-theorem) · [보고서 2절, 코드 규모와 재사용](https://assets.claude.com/9e431dff043da6538d99d6c2d231b670aa3da263.pdf#page=2))
