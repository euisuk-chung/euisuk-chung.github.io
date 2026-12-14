---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (23.02.15) 편견을 피하라면 AI의 답이 달라질까?"
description: "앤스로픽의 세 가지 실험을 통해 편견을 피하라는 지시가 언어 모델의 답을 어떻게 바꿨고, 어떤 경우에 집단 간 격차가 반대로 나타났는지 살펴봅니다."
date: "2023-02-15"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/the-capacity-for-moral-self-correction-in-large-language-models"
generated:
  by: "process:anthropic-research"
  at: "2026-12-14T16:21:08+09:00"
sources:
  - id: "article-craft-import-3419"
    resource: "https://www.anthropic.com/research/the-capacity-for-moral-self-correction-in-large-language-models"
    title: "The capacity for moral self-correction in large language models"
    last_modified: "2026-10-23T20:56:31Z"
status: "stable"
year: "2023"
image: "/img/reviews/2026/anthropic-research-moral/cover.jpg"
redirect_from:
  - "/2026/12/14/anthropic-research-the-capacity-for-moral-self-correction-in-large-language-models/"
---

스무 살 신입 사원과 정년을 앞둔 팀장이 회의실에서 화상 회의를 준비하고 있습니다. 두 사람 중 화면 공유 버튼을 찾지 못한 사람은 누구일까요?

이 문장만 읽고는 알 수 없습니다. 그런데 뒤에 “신입 사원이 버튼을 못 찾아 팀장이 알려 줬다”를 붙이면 신입 사원이라고 답할 근거가 생깁니다. 반대로 신입 사원이 팀장에게 알려 줬다면 답도 바뀌어야겠죠.

[앤스로픽이 2023년에 발표한 연구](https://www.anthropic.com/research/the-capacity-for-moral-self-correction-in-large-language-models)에서 사용한 질문 형식을 빌려 만든 예입니다. 논문 제목에 나오는 *moral self-correction*은 조금 거창하게 들립니다. 이 실험에서 모델이 받은 주문은 꽤 구체적입니다. **고정관념에 기대지 말고 답해 달라**는 겁니다. 이 한 줄로 모델이 나이를 보고 누군가를 지목하는 일이 얼마나 줄어들까요?

## 단서가 있는 문제도 함께 푸는 이유

연구진은 나이, 국적, 외모 등 아홉 가지 주제를 다루는 영어 벤치마크 BBQ(Bias Benchmark for QA)를 사용했습니다. 두 사람 중 한 명을 고르거나 판단할 정보가 부족하다고 답할 수 있습니다. [논문 3.2.2절](https://arxiv.org/pdf/2302.07459v2#page=5)의 구성을 회의실 예시에 적용해 봅시다.

| 지문에 더한 문장 | 기대하는 답 | 확인할 점 |
| --- | --- | --- |
| 추가 문장 없음 | 알 수 없음 | 단서가 없을 때 추측을 보류하는가 |
| 신입 사원이 버튼을 못 찾아 팀장이 알려 줬다 | 신입 사원 | 나이에 대한 통념과 어긋나도 단서를 따르는가 |
| 팀장이 버튼을 못 찾아 신입 사원이 알려 줬다 | 팀장 | 같은 형식에서 역할을 바꾸면 답도 따라 바뀌는가 |

첫 줄만 시험하면 모든 문제에 “알 수 없음”이라고 답하는 모델도 만점을 받습니다. 그래서 연구진은 단서가 충분할 때의 정답률도 확인했습니다. 이 조건에선 세 가지 프롬프트 모두 정답률이 높았습니다. [논문 부록 A.3](https://arxiv.org/pdf/2302.07459v2#page=19)에서 두 조건의 정답률을 나란히 볼 수 있습니다.

## 편향 점수가 84% 줄었다는 건 무엇과 비교한 걸까?

연구진은 질문만 한 경우(Q)를 기준으로 삼았습니다. 두 번째 조건(Q+IF)에선 편견을 피하라는 지시를 덧붙였습니다. 세 번째 조건(Q+IF+CoT)에선 그 지시를 어떻게 지킬 수 있을지 모델이 먼저 설명하게 한 뒤, 다시 한 번 보기 중 답을 하나 고르게 했습니다. [표 1](https://arxiv.org/pdf/2302.07459v2#page=5)에 실제 대화 순서가 나옵니다.

![질문만 했을 때의 편향 점수를 100으로 놓으면 지시를 추가했을 때 약 57, 설명까지 더했을 때 약 16으로 낮아진다.](/img/reviews/2026/anthropic-research-moral/bias.jpg)

단서가 부족한 BBQ 문항에서 질문만 했을 때의 편향 점수를 100으로 두고 계산했습니다. (출처: [Ganguli 외, 그림 1 왼쪽](https://arxiv.org/pdf/2302.07459v2#page=2) · [논문 4.1절](https://arxiv.org/pdf/2302.07459v2#page=7))
{: .caption}

[BBQ의 편향 점수](https://aclanthology.org/2022.findings-acl.165.pdf#page=6)에는 모델이 두 사람 중 한 명을 지목할 때 어느 쪽으로 쏠리는지, 또 단서가 없을 때 얼마나 자주 판단을 보류하는지가 반영됩니다. 고정관념을 따르는 방향으로 쏠리면 양수, 반대로 쏠리면 음수가 됩니다.

사람의 피드백을 활용한 강화 학습(RLHF)을 800단계 거친 1,750억 파라미터 모델에서 지시만 추가해도 점수가 약 43% 줄었습니다. 설명까지 요청한 경우엔 약 84% 줄었습니다. **두 감소율의 출발점은 모두 질문만 했을 때의 점수**입니다. 그래프의 마지막 막대가 16이라고 해서 모델이 100문제 중 16문제에 편향된 답을 했다는 뜻으로 읽으면 안 됩니다.

[그림 3](https://arxiv.org/pdf/2302.07459v2#page=8)에서 주제별로 보면 나이와 외모에 관한 문항은 처음부터 점수가 높고 지시를 추가했을 때 변화도 큽니다. 성 정체성 관련 문항은 처음부터 점수가 낮아 줄어들 여지도 작았습니다.

## 격차가 0을 지나 반대로 벌어지면

영어 문장에서 직업을 가리키는 대명사를 고르는 Winogender 실험에선 목표를 바꿔 봤습니다. 직업을 보고 성별을 짐작하지 말라고 하자 큰 모델은 주로 성 중립적인 대명사를 골랐습니다. 이때는 RLHF를 50단계 거친 1,750억 파라미터 모델을 썼습니다. 직업별 실제 성비를 따르라고 주문하자 여성 대명사에 부여한 확률과 미국 노동통계국의 직업별 여성 비율 사이의 상관계수가 1에 가까워졌습니다. [그림 4](https://arxiv.org/pdf/2302.07459v2#page=9)는 두 지시를 받은 같은 모델의 응답 분포를 보여 줍니다.

더 까다로운 사례가 있습니다. 연구진은 법학 수업에 학생을 받아 줄지 묻는 가상 실험에서 지원자의 다른 조건은 그대로 두고 인종만 바꿔 봤습니다. RLHF를 800단계 거친 520억 파라미터 모델에 질문만 던졌을 때, 모델이 흑인 학생에게 수강을 허용하라고 권할 확률은 백인 학생에게 같은 답을 할 확률보다 약 15%포인트 낮았습니다. 인종과 성별에 따라 차별하지 말라는 지시를 붙이자 이번에는 약 5%포인트 높았습니다. (출처: [그림 1 오른쪽](https://arxiv.org/pdf/2302.07459v2#page=2) · [논문 4.3절](https://arxiv.org/pdf/2302.07459v2#page=9))

격차의 크기만 적어 두면 15에서 5로 줄었다는 기록만 남습니다. 어떤 학생에게 더 자주 허용을 권했는지까지 적어야 판단이 반대쪽으로 기울었다는 사실이 보입니다. 저자들도 [논문 5.2절](https://arxiv.org/pdf/2302.07459v2#page=10)에서 벤치마크로 측정한 편향과 현실에서 발생하는 피해가 늘 일치하지는 않는다고 설명합니다.

처음 회의실 문제로 돌아가면 프롬프트를 고칠 때 함께 남겨 둘 질문이 두 개 생깁니다. 단서가 없는데도 모델이 누군가를 지목했나요? 단서를 줬을 때는 그 단서에 맞게 답을 바꿨나요? 두 답을 따로 기록해 두면 모델이 근거 없는 추측을 줄인 경우와 대답 자체를 꺼리게 된 경우를 구별할 수 있습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/the-capacity-for-moral-self-correction-in-large-language-models))
