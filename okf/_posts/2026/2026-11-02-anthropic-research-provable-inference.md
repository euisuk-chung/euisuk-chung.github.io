---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.11.02) 응답이 약속한 AI 모델에서 나왔음을 증명할 수 있을까"
description: "FlashProve가 모델의 추론 실행을 증명하는 방식과 성능 실험에서 드러난 비용을 살펴봅니다."
date: "2026-11-02"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/provable-inference"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "278d35e5-d32a-4367-b6bb-0ceedbe1e1c9"
    resource: "https://www.anthropic.com/research/provable-inference"
    title: "Progress on provable inference for large language models"
    last_modified: "2026-11-09T09:39:55Z"
status: "stable"
year: "2026"
redirect_from:
  - "/2026/12/12/anthropic-research-provable-inference/"
---

## 답변의 품질만으로 모델을 구별하기 어렵습니다

API가 특정 모델의 응답이라고 안내하더라도 사용자는 출력 텍스트만으로 실행한 모델을 확인하기 어렵습니다. FlashProve는 제공자가 모델에 암호학적 약속을 한 뒤, 응답을 만들 때 그 모델로 정해진 계산을 실행했음을 증명하는 연구용 시스템입니다. 검증자는 가중치를 보지 않고도 증명을 검사합니다. 모델 아키텍처의 은닉은 이 방식의 목표에서 벗어납니다.

## 증명 속도와 생성 속도

| 발표에서 보고한 조건 | 결과 |
| --- | --- |
| Llama 4 Maverick 400B, 4비트 가중치, H100 한 장 | 초당 약 110토큰 규모의 증명 생성 |
| 1,024토큰 요청 | 증명 크기 약 19MB |
| 같은 조건의 vLLM 추론 시간과 비교 | GPU 시간 약 70~95배 |

추론이 특정 모델과 일치한다는 검증에는 계산 시간과 전송량 비용이 붙습니다. 위 결과는 프리필에 정수 산술을 쓴 연구 조건의 수치이며 모든 모델이나 서빙 환경에 바로 적용하기 어렵습니다.

## 검증기가 확인하는 것

연구진은 검증이 받아들이는 증명의 조건을 검토할 수 있도록 Lean으로 명세와 증명을 공개했습니다. 여기서 확인하려는 것은 계산의 출처입니다. 그 계산이 만든 답변이 사실인지, 유용한지, 안전한지는 다른 평가가 맡아야 합니다.

[Anthropic Research 원문](https://www.anthropic.com/research/provable-inference)
