---
type: "Blog Post"
title: "[Anthropic][Science] (26.11.09) Claude가 설계한 전자 기기 세 가지는 어떻게 만들어졌나"
description: "회로와 기구, 펌웨어를 함께 설계해 시제품을 만든 실험과 실제 제조에서 남은 검증을 살펴봅니다."
date: "2026-11-09"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/claude-electronics-design"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "b951c42c-3d78-4e6f-b93c-b733125395f9"
    resource: "https://www.anthropic.com/research/claude-electronics-design"
    title: "Testing Claude on real-world electronics design"
    last_modified: "2026-11-09T18:51:01Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-electronics-design/"
---

## 부품 목록으로는 조립할 수 없습니다

앤스로픽과 전자기기 제조사 Diode Computers는 Claude Fable 5.2에 스피커폰, 음성 비서 허브, 휴대용 가상 반려동물 기기 세 가지의 설계를 맡겼습니다. 회로도 외에 기판에서 부품을 놓고 배선하는 일, 외장과 펌웨어, 조립 방식까지 연결된 프로젝트였습니다. 회로에서 가능한 설계도 외장에 들어가지 않거나 제조사의 공정과 맞지 않으면 다시 고쳐야 합니다.

## 설계가 조립 순서까지 바꾼 사례

스피커폰의 음소거 스위치 돌출부는 기판을 수직으로 내릴 때 외장과 부딪혔습니다. Claude는 기판을 약 25도 기울여 넣고 평평하게 돌리는 조립 경로를 제안해 설명서에 반영했습니다. 음성 비서 허브에서는 고속 신호가 흐르는 배선과 가까운 곳에 신호가 돌아갈 경로를 마련하는 배치를 제안했습니다. 이런 판단은 전기적 요구와 물리적 배치를 함께 봐야 합니다.

## 시제품에서 양산까지 남은 확인

Diode의 엔지니어가 기기를 실제 제작하고 시험했습니다. 보고 시점에 세 기기는 시제품 단계였으며, 전기 검증과 안테나 조정, 열 시험, 인증과 양산 설계가 남아 있었습니다. 이번 비교는 짧은 요청에서 제조 가능한 시제품을 만드는 과정에 관한 것이며 세 개의 실험 사례에 기반합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/claude-electronics-design)
