---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.04) 사전학습 손실로 AI 개발 속도를 조절할 수 있을까"
description: "사전학습 손실과 종합 역량 지표가 각각 무엇을 측정하며, 개발 속도 기준으로 쓸 때 어디에서 한계가 생기는지 살펴봅니다."
date: "2026-12-04"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "da681d56-5568-4496-b3a3-f00c518dc34d"
    resource: "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"
    title: "Measuring model capabilities for pacing the frontier"
    last_modified: "2026-12-05T19:46:51.669Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-measuring-capabilities-pacing-frontier/"
---

## 다음 토큰을 맞히는 데 드는 손실

재러드 캐플런은 앤스로픽의 사전학습 손실 추이를 공개하며 이 수치가 AI 개발 속도를 조절하는 기준에 쓰일 수 있는지 검토했습니다. 사전학습 손실은 모델이 평가 텍스트의 다음 토큰에 얼마나 높은 확률을 부여하는지 요약합니다. 실험 설정을 맞추면 사전학습 단계에서 모델 간 차이를 비교하기에 좋고, 후처리까지 끝내야 얻는 역량 점수보다 일찍 볼 수 있습니다.

## 측정 지표가 정책 기준이 되는 순간

사전학습 이후에도 강화학습 등 후속 훈련으로 모델의 실제 역량이 달라집니다. 또 손실은 평가 텍스트의 분포와 훈련 목표에 영향을 받습니다. 같은 손실 값에서 서로 다른 모델 행동이 나올 수 있고, 손실이 높은 모델도 특정 작업을 잘할 수 있습니다. 여러 과제의 벤치마크 점수를 묶는 ECI 계열 지표는 실제 작업 수행을 더 직접 확인하지만, 포함한 벤치마크와 난이도, 시험 데이터 노출 등에 따라 해석이 달라집니다.

## 두 측정을 함께 읽어야 하는 이유

손실이 작아진 시점은 사전학습 실험을 조사할 이유를 제공하고, 작업 평가 결과는 후속 훈련까지 마친 모델이 어떤 능력을 보이는지 보여 줍니다. 어떤 지표가 기준이 되느냐에 따라 개발팀이 최적화하는 과정도 바뀔 수 있습니다. 저자의 논의는 하나의 수치가 안전을 보장한다는 주장보다, 무엇을 측정하고 어떤 행동을 별도로 점검할지 정하는 문제에 가깝습니다.

[Anthropic Research 원문](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
