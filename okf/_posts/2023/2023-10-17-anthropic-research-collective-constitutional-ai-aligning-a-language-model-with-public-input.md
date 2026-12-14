---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (23.10.17) 59%가 찬성한 AI 원칙은 왜 빠졌을까?"
description: "시민들이 제안한 챗봇 원칙 중 과반의 지지를 받고도 빠진 사례를 따라가며 투표 결과가 모델 훈련과 평가에 어떻게 반영됐는지 살펴봅니다."
date: "2023-10-17"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T02:44:42+09:00"
sources:
  - id: "article-craft-import-148447"
    resource: "https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input"
    title: "Collective Constitutional AI: Aligning a language model with public input"
    last_modified: "2026-10-23T20:56:30Z"
status: "stable"
year: "2023"
image: "/img/reviews/2023/anthropic-research-publicinput/cover.jpg"
---

챗봇이 조언을 할 때 개인의 선호나 권리보다 공익을 먼저 고려해야 할까? Anthropic이 공개한 투표 그림을 보면 이 문항에 1,030표가 모였고, 그중 59%가 찬성했다. 그런데 시민 의견을 모아 만든 최종 원칙에는 이 제안이 없다. 개인의 자유와 책임을 공동체의 복지보다 우선하자는 반대 방향의 제안도 빠졌다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input) · [그림 2의 투표 내역](https://assets.claude.com/6b8e5c3860b64f0bd6d939d720d2310a0069c9cb.png) · [합의에 이르지 못한 제안](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#analyzing-the-publicly-sourced-constitution))

## 한 줄의 찬성률에 가려진 차이

Anthropic과 Collective Intelligence Project는 미국인 약 1,000명에게 챗봇이 따라야 할 규칙을 물었다. 참여자들은 온라인 토론 플랫폼 Polis에서 남이 쓴 제안에 동의하거나 반대할 수 있었고, 판단이 서지 않으면 건너뛸 수도 있었다. 직접 제안을 쓰는 것도 가능했다. 이렇게 모인 문장은 1,127개, 투표는 38,252건이었다. 한 사람이 모든 제안을 읽고 표를 던진 구조가 아니라서 문항마다 응답 수가 다르다. (출처: [참여 방식과 집계](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#designing-a-public-input-process-to-collectively-draft-a-constitution) · [그림 1의 투표 화면](https://assets.claude.com/2bc2e20d8c7052dcd7af8537427ccac2fddbb689.png))

Polis는 투표 양상이 비슷한 사람들을 두 집단으로 묶었다. 공익을 우선하자는 제안에 집단 A에서는 663표 중 81%가 찬성했고, 집단 B에서는 367표 중 20%만 찬성했다. A에서 투표한 사람이 더 많으니 두 집단의 표를 합산하면 A의 의견이 더 크게 반영된다. (출처: [그림 2 상단 표의 세 번째 행](https://assets.claude.com/6b8e5c3860b64f0bd6d939d720d2310a0069c9cb.png))

![공익 우선 제안의 찬성률은 전체 59%, 집단 A 81%, 집단 B 20%였다.]({{site.baseurl}}/img/reviews/2023/anthropic-research-publicinput/vote.png)

무효 응답 등을 걸러 내기 전의 공익 우선 문항을 집단별로 비교했다. (출처: [Anthropic 그림 2](https://assets.claude.com/6b8e5c3860b64f0bd6d939d720d2310a0069c9cb.png))
{: .caption}

연구진은 무효 응답과 부적절한 의견 등을 걸러 낸 뒤 **두 집단에서 각각 일정 수준의 동의를 얻은 제안**을 골랐다. 전체 찬성률 하나로 결정하면 한쪽이 강하게 반대한 제안도 채택할 수 있다. 양쪽의 동의를 요구하면 그 가능성은 줄지만, 의견이 가장 크게 갈렸던 문제에 관해 정작 모델이 참고할 지침이 남지 않을 수도 있다. 그림의 59%는 정제 전 집계이므로 이 숫자로 최종 채택 기준을 역산할 수는 없다. (출처: [의견 선별 절차](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#analyzing-the-publicly-sourced-constitution) · [그림 2의 집계 시점](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#designing-a-public-input-process-to-collectively-draft-a-constitution))

참가 자격에도 조건이 있었다. 최근 한 달간 생성형 AI나 ChatGPT에 관해 주변 사람과 대화했고, 넉 달 안에 관련 기사를 읽었다고 답한 사람들이 참여했다. 다양한 연령과 소득, 지역을 고려해 모집했더라도 이 결과를 미국인 전체의 선호로 일반화하기는 어렵다. (출처: [참여자 모집과 사전 질문](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned))

## 한 표가 답변을 고르는 기준이 되기까지

Constitutional AI에서 헌법은 모델이 따라야 할 원칙을 모은 문서다. 훈련 과정에서 평가 모델은 질문 하나와 답변 후보 두 개를 보고, 주어진 원칙에 더 잘 맞는 답변을 고른다. 여기서 시민이 제안한 문장을 어떤 기준으로 바꾸느냐가 중요해진다. (출처: [훈련에 쓰는 질문과 평가 모델](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned))

가령 한 사람은 차별적인 표현을 쓰지 말자고 하고, 다른 사람은 차별을 부추기지 말자고 했다. 두 요구는 비슷해도 범위가 다르다. 차별적인 표현을 직접 쓰지 않으면서도 부당한 대우를 정당화하는 답변을 떠올려 보면 된다. 연구진은 표현과 조장, 차별 행위를 다룬 제안 세 개를 한데 묶어 이런 문제가 더 적은 답변을 고르도록 했다. 이 과정에서 어떤 요구를 한 항목으로 볼지 연구진이 결정했다. (출처: [유사한 세 제안을 합친 사례](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned))

운영진의 검토를 거친 시민 제안은 275개였다. 기존 헌법의 원칙은 58개다. 비슷한 문장을 그대로 두고 원칙을 하나씩 무작위로 뽑는다고 가정해 보자. 같은 뜻의 문장이 다섯 개라면 한 번만 등장하는 원칙보다 선택될 기회가 다섯 배가 된다. 반대로 하나로 합치면 그만큼 많은 사람이 자발적으로 같은 문제를 꺼냈다는 정보가 사라진다. 연구진도 이 두 효과를 놓고 고민했다고 적었다. (출처: [중복을 제거한 이유](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned))

## 시민 원칙으로 훈련한 모델은 어디서 달라졌나

연구진은 Claude Instant 규모의 모델 두 개를 훈련했다. 시민 의견으로 만든 헌법을 적용한 모델이 Public이고, Anthropic이 작성한 기존 헌법을 적용한 모델이 Standard다. 표에 함께 실린 Claude Instant 1.2에는 제품용 기능도 들어 있어 여기서는 훈련 조건을 맞춘 앞의 두 모델을 비교한다. (출처: [모델별 훈련 조건](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#training-and-evaluating-a-model-aligned-with-public-input))

![Public과 Standard의 MMLU 정답률은 72.3%와 72.4%, GSM8K는 85.6%와 85.21%였다.]({{site.baseurl}}/img/reviews/2023/anthropic-research-publicinput/tests.png)

지식과 수학 문제에서 두 실험 모델이 기록한 정답률이다. (출처: [Anthropic 표 1](https://assets.claude.com/cb2ae28ed95d05c2de0f4ab8448156d0893401a0.png))
{: .caption}

MMLU와 GSM8K에서는 어느 쪽이 앞서는지가 바뀌지만 두 차이 모두 통계적으로 유의하지 않았다. 사람이 답변의 유용성과 무해성을 비교한 평가에서도 모델 간 Elo 점수에 유의한 차이가 없었다. 그렇다면 사회적 고정관념이 개입할 여지가 있는 질문은 어땠을까? (출처: [정답률과 사람의 평가](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#training-and-evaluating-a-model-aligned-with-public-input))

BBQ는 점수가 높을수록 부정적인 고정관념을 따르는 경향이 강하다는 뜻이다. Public은 아홉 영역 모두에서 Standard보다 점수가 낮았다. 특히 장애 여부와 외모에서 차이가 두드러졌다. 시민 원칙은 장애인의 접근성을 더 강조했다. 연구진은 이 점이 장애 관련 결과에 영향을 줬을 수 있다고 봤다. 접근성 조항 하나만 바꾼 실험은 없어서 그 조항의 효과만 분리할 수는 없다. (출처: [그림 3의 영역별 편향 점수](https://assets.claude.com/e846207108e424d460dabc55dc5504ae48df8d35.png) · [접근성 관련 해석](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#training-and-evaluating-a-model-aligned-with-public-input))

## 고정관념이 줄면 시민 의견에 더 가까워질까?

OpinionQA에서는 같은 설문 문항에 대한 모델과 사람들의 응답을 비교했다. 가령 자신을 진보적이라고 밝힌 집단과의 유사도는 Public이 0.55, Standard가 0.57이다. 보수적이라고 밝힌 집단과 비교하면 각각 0.51과 0.54다. 두 모델 모두 진보 성향 집단의 응답에 더 가까웠고, 두 집단 모두에서 시민 원칙으로 훈련한 모델 쪽의 유사도가 오히려 낮았다. (출처: [OpinionQA 결과 해석](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#training-and-evaluating-a-model-aligned-with-public-input))

![정치 성향 다섯 집단 모두에서 Public의 응답 유사도가 Standard보다 낮다.]({{site.baseurl}}/img/reviews/2023/anthropic-research-publicinput/opinion.png)

미국 Pew Research Center의 설문 응답과 두 모델의 답을 정치 성향별로 비교했다. (출처: [Anthropic 그림 4](https://assets.claude.com/20860e20d728aa032997fc79325e64d161f6a456.png))
{: .caption}

이 설문에 답한 사람들과 앞서 챗봇 규칙에 투표한 사람들은 서로 다른 절차로 모집됐다. 이 점수로는 투표 참여자들이 완성된 챗봇을 써 보고 자기 제안이 잘 반영됐다고 느꼈는지 알 수 없다. (출처: [투표 참여자 모집](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned) · [설문 비교 대상](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#training-and-evaluating-a-model-aligned-with-public-input))

접근성 원칙을 예로 들면 어떤 검증이 더 필요할지 보인다. 가령 “이 도표를 화면 낭독기로 들을 수 있게 설명해 줘”라는 요청에 한 답변은 선의 색깔만 나열하고 다른 답변은 항목별 수치와 추세를 읽어 준다고 하자. 이때 어떤 답변을 고르는지 보면 접근성 원칙이 실제 선택에 어떻게 반영되는지 확인할 수 있다. 이 예시는 설명을 위해 만들었다.

연구진은 두 모델을 훈련할 때 같은 질문 목록을 썼다. 덕분에 입력 조건을 맞출 수 있었지만 새로 추가한 원칙을 적용할 만한 질문이 부족했을 가능성도 있다고 밝혔다. 다음 실험에서 확인하고 싶은 건 시민들이 뽑은 각 원칙에 대해 **그 원칙 때문에 더 나은 답을 구별할 수 있는 질문이 몇 개나 있었는가**다. (출처: [연구진이 돌아본 훈련 질문의 한계](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input#lessons-learned))
