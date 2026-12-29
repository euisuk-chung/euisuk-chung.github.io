---
type: "Blog Post"
title: "[Anthropic][Product updates] (24.12.03) Claude 3.5 Haiku의 응답 속도와 모델 증류를 구분해서 보기"
description: "같은 질문을 더 빨리 처리하고 싶을 때 모델을 어디서 실행할지와 어떤 모델에 맡길지는 별개의 선택입니다."
date: "2024-12-03"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://claude.com/resources/articles/trainium2-and-distillation"
generated:
  by: "process:anthropic-research"
  at: "2026-12-28T23:11:16+09:00"
sources:
  - id: "claude-c7cc472341a455c49ea1a091"
    resource: "https://claude.com/resources/articles/trainium2-and-distillation"
    title: "Claude 3.5 Haiku on AWS Trainium2 and model distillation in Amazon Bedrock"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-trainium2-and-distillation/cover.jpg"
---

같은 질문을 더 빨리 처리하고 싶을 때 모델을 어디서 실행할지와 어떤 모델에 맡길지는 별개의 선택입니다.

![달리는 추론 칩과 큰 모델에서 작은 모델로 지식을 옮기는 그림]({{site.baseurl}}/img/reviews/2024/anthropic-research-trainium2-and-distillation/cover.jpg)

추론 최적화에는 Claude 3.5 Haiku를, 증류의 학생 모델로는 Claude 3 Haiku를 썼습니다. (출처: [Claude 원문](https://claude.com/resources/articles/trainium2-and-distillation))
{: .caption}

Anthropic은 AWS Trainium2에서 Claude 3.5 Haiku를 제공하면서 Amazon Bedrock의 모델 증류도 소개했습니다. 증류에서는 큰 모델이 특정 과제에 답한 사례를 작은 모델의 훈련에 활용합니다. (출처: [Claude 원문](https://claude.com/resources/articles/trainium2-and-distillation))

## 상담 라우팅을 바꾼다면

먼저 같은 Haiku에 같은 문의를 넣고 실행 환경별 응답 시간을 잽니다. 이어서 증류한 모델에는 훈련에 넣지 않은 복합 문의를 줍니다. ‘배송 중 파손으로 환불 요청’처럼 두 부서가 걸친 사례에서 어느 쪽으로 보내는지까지 비교해야 합니다.

**이어서 읽기** · [서비스에 쓸 Claude 모델을 고를 때 작업을 나누는 법](https://euisuk-chung.github.io/2026/07/24/anthropic-research-claude-models-explained-choosing-the-best-model-for-your-use-case/)
