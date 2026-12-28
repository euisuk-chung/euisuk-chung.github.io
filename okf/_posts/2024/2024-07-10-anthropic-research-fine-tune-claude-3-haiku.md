---
type: "Guide"
title: "[Anthropic][Product updates] (24.07.10) 하이쿠 파인튜닝으로 댓글 분류 정확도가 99.6%가 된 조건"
description: "Claude 3 Haiku의 댓글 분류 실험에서 정확도와 토큰 사용량이 어떻게 달라졌는지 살펴봅니다."
date: "2024-07-10"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/fine-tune-claude-3-haiku"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T22:30:54+09:00"
sources:
  - id: "claude-407abd8bb8107854d6c2390f"
    resource: "https://claude.com/resources/articles/fine-tune-claude-3-haiku"
    title: "Fine-tune Claude 3 Haiku in Amazon Bedrock"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-fine-tune-claude-3-haiku/cover.jpg"
---

긴 분류 정책과 예시를 댓글마다 반복해서 보내다 보면 한 줄짜리 댓글보다 지시문 쪽이 훨씬 길어집니다. 규칙이 자주 바뀌지 않는다면 자주 쓰는 판단을 학습 예시로 옮겼을 때 어떤 변화가 생길까요?

Anthropic은 2024년 7월 10일 Amazon Bedrock에서 Claude 3 Haiku를 파인튜닝하는 방법을 소개했습니다. 11월 1일에는 일반 제공 소식을 같은 글에 덧붙였습니다. 여기서 살펴볼 대상은 게시 당시 공개한 **온라인 포럼 댓글 분류 실험**입니다. (출처: [Claude 원문](https://claude.com/resources/articles/fine-tune-claude-3-haiku))

## 정확도와 토큰 사용량을 따로 읽기

| 지표 | 파인튜닝 전 | 파인튜닝 후 |
|---|---:|---:|
| 댓글 분류 정확도 | 81.5% | 99.6% |
| 요청당 토큰 사용량을 지수로 환산 | 100 | 15 |

첫 행은 모욕, 위협, 노골적인 내용 등을 판별하는 과제에서 보고한 수치입니다. 차이는 18.1%포인트입니다. 둘째 행은 요청당 토큰이 85% 줄었다는 발표를 비교하기 쉽게 환산한 값입니다. 실제로 15토큰을 사용했다는 뜻은 아닙니다. (출처: [Claude 3 Haiku 댓글 분류 실험](https://claude.com/resources/articles/fine-tune-claude-3-haiku))

토큰 감소율을 그대로 비용 감소율로 옮기기는 어렵습니다. 예컨대 모델을 학습하는 데 든 고정 비용이 있고, 실제 요청 길이와 처리량도 서비스마다 다릅니다. 도입 여부를 판단할 때는 같은 양의 댓글을 처리하는 데 드는 전체 비용을 각각 계산해야 합니다.

## 어떤 예시를 학습시킬까

원문이 제시한 출발점은 입력과 바람직한 응답을 짝지은 데이터입니다. 댓글을 분류한다면 정답을 붙이기 어려운 사례부터 모아 보는 편이 유용합니다. 아래는 직접 만든 예시입니다. (출처: [파인튜닝 준비 과정](https://claude.com/resources/articles/fine-tune-claude-3-haiku))

| 입력 상황 | 검토자가 먼저 정할 것 |
|---|---|
| 상대가 한 말을 인용해 신고 | 인용한 표현과 작성자의 의도를 구분하는 기준 |
| 이전 댓글이 있어야 뜻이 통함 | 앞선 대화를 입력에 얼마나 포함할지 |
| 규칙이 개정되기 전에 달린 댓글 | 적용할 정책 버전과 정답을 갱신하는 절차 |

같은 대화에서 나온 댓글을 무작위로 학습용과 평가용에 나누면 거의 같은 문장이 양쪽에 들어갈 수 있습니다. 대화 단위로 묶어서 분리한 뒤, 경계 사례에서 두 검토자가 같은 결론을 내리는지 확인해 보겠습니다.

## 99.6%에서 읽을 수 없는 정보

전체 정확도만으로는 위협을 놓친 비율도, 정상 댓글을 잘못 차단한 비율도 알기 어렵습니다. 같은 정확도라도 오류가 어느 쪽에 몰렸는지에 따라 운영 방식이 달라집니다. 실제 도입을 검토한다면 범주별 누락과 오탐을 확인하고 사람이 다시 읽어야 하는 댓글의 양까지 비교하겠습니다.
