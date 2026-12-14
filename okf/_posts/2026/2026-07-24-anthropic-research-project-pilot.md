---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.07.24) AI의 드론 제어를 왜 별도로 평가했나"
description: "앤스로픽과 Andon Labs가 수행한 드론 평가의 목적과 물리 장비 제어에서 확인해야 할 안전 경계를 정리합니다."
date: "2026-07-24"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/project-pilot"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-9e69ef36-5ba6-486c-9a25-d2a46ba5beb3"
    resource: "https://www.anthropic.com/research/project-pilot"
    title: "Project Pilot: Can AI control a drone?"
    last_modified: "2026-10-23T20:56:26Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-project-pilot/"
---

## 화면에서 답하는 것과 실제 장비를 움직이는 것

언어 모델이 카메라 정보를 해석하거나 지시를 잘 이해한다고 해도 움직이는 장비를 안정적으로 다룬다는 보장은 없습니다. 앤스로픽과 Andon Labs는 통제된 과제를 통해 모델의 관찰과 결정이 실제 드론의 행동으로 이어질 때 어떤 성능과 위험이 나타나는지 살펴봤습니다.

## 시험 성능과 실환경의 허용 범위

제한된 평가 결과를 일반적인 위치나 날씨, 복잡한 공간에서도 같은 성능이 나온다고 읽기 어렵습니다. 특히 실제 장비는 실행 한 번이 사람과 주변 환경에 영향을 줄 수 있습니다. 작업 허용 구역, 운영자의 개입 가능성, 기록과 종료 조건을 배포 환경에서 확인해야 합니다. 이 글의 범위는 평가 목적과 안전 해석입니다.

[Anthropic Research 원문](https://www.anthropic.com/research/project-pilot)
