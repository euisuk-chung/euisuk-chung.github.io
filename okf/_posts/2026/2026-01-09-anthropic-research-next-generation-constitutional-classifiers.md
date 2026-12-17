---
type: "Blog Post"
title: "[Anthropic][Alignment] (26.01.09) 안전 분류기의 비용과 정상 요청 거절률을 함께 보기"
description: "앤트로픽의 Constitutional Classifiers++가 대화의 약 5.5%를 추가 검사하면서 최종 거절 판정은 0.05%에 그친 이유를 연산 비용과 함께 살펴봅니다."
date: "2026-01-09"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/next-generation-constitutional-classifiers"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-76143d39-8212-4dbf-a7ab-17988838e6ec"
    resource: "https://www.anthropic.com/research/next-generation-constitutional-classifiers"
    title: "Next-generation Constitutional Classifiers: More efficient protection against universal jailbreaks"
    last_modified: "2026-10-08T00:46:46Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-classifiers/cover.jpg"
---

AI 안전 검사에서 대화 1만 건 중 550건이 걸렸다고 해 보겠습니다. 그러면 550명이 답을 못 받았을까요?

앤트로픽이 Claude Sonnet 4.5의 서비스 트래픽으로 평가한 **Constitutional Classifiers++**에선 약 5.5%가 두 번째 검사로 넘어갔고, 최종 거절 판정을 받은 요청은 전체의 0.05%였습니다. 둘 다 1만 건 기준으로 환산하면 **추가 검사 약 550건, 거절 판정 약 5건**입니다. 한 사람이 여러 번 질문할 수 있으니 이걸로 몇 명이 영향을 받았는지는 알 수 없습니다. (출처: [논문 6절의 배포 지표](https://arxiv.org/pdf/2601.04603v1#page=9))

## 처음부터 거절하지 않고 한 번 더 보는 이유

예를 들어 학생이 과제에 쓰려고 산과 염기의 차이를 설명해 달라고 했습니다. 안전을 위해 화학 관련 질문을 넓게 골라내더라도 이 학생의 질문에 답하는 데는 문제가 없겠죠. 그런데 첫 번째 검사 결과가 곧 거절로 이어진다면, 조금만 의심스러워도 표시하는 쪽으로 기준을 바꿀 때마다 이런 질문까지 거절할 수 있습니다.

앤트로픽은 허용할 요청과 제한할 요청을 자연어 규칙으로 정하고, 이 규칙에 따라 합성 데이터를 만들어 안전 분류기를 학습시켰습니다. 이 규칙집을 constitution이라고 부릅니다. 분류기가 놓치면 안 되는 요청을 얼마나 잘 찾는지와 평범한 요청을 얼마나 자주 잘못 막는지, 두 가지를 같이 봐야 합니다. (출처: [Constitutional Classifiers의 학습 방식](https://www.anthropic.com/research/next-generation-constitutional-classifiers))

이전 방식에서는 질문과 답변을 따로 검사했습니다. 새로 도입한 **exchange classifier**는 질문을 옆에 두고 답변을 읽습니다. 가령 “두 번째가 더 적합합니다”라는 답만 떼어 놓으면 무슨 얘기인지 모르지만, 앞에서 두 가지 보고서 제목을 놓고 물어봤다는 걸 알면 판단이 쉬워집니다. 다만 모든 대화에 이렇게 정밀한 검사를 적용하니 분류에 드는 추가 연산이 이전 세대보다 50% 늘었습니다. (출처: [문맥을 함께 검사한 결과](https://www.anthropic.com/research/next-generation-constitutional-classifiers#new-approaches) · [논문 표 1](https://arxiv.org/pdf/2601.04603v1#page=10))

## 1차 검사가 맡는 일은 어디까지일까

Claude가 답을 만들 때 신경망 안에서는 지금까지 읽고 쓴 내용을 반영한 중간 계산값이 나옵니다. 첫 번째 검사에 쓰는 **linear probe**는 이 값에 가중치를 곱해 더한 뒤, 추가 검사가 필요한지 가늠하는 점수를 냅니다. 이미 계산해 둔 값을 활용하니 모든 대화를 별도 모델이 다시 읽는 비용을 줄일 수 있습니다. (출처: [내부 활성값을 활용한 분류기](https://www.anthropic.com/research/next-generation-constitutional-classifiers#new-approaches))

![모든 대화를 선형 프로브가 검사하고 기준을 넘은 대화만 외부 분류기가 다시 읽는 구조]({{site.baseurl}}/img/reviews/2026/anthropic-research-classifiers/route.png)

두 번째 검사로 넘어가면 프로브와 외부 분류기의 점수를 함께 씁니다. (출처: [논문 6절의 최종 시스템 구성 재구성](https://arxiv.org/pdf/2601.04603v1#page=9))
{: .caption}

이렇게 단계를 나눠 필요한 경우에만 다음 분류기를 호출하는 구조를 **cascade**라고 합니다. 두 번째 단계에서 연구진은 프로브의 점수와 외부 분류기의 점수를 각각 0.55와 0.45의 가중치로 합쳤습니다. 두 값은 확률로 변환하기 전 점수인 로짓(logit)에 곱하는 계수입니다. 프로브가 잡아낸 신호와 대화 내용을 읽은 분류기가 잡아낸 신호가 서로 보완된다는 관찰을 반영했습니다. (출처: [논문 6절의 점수 결합 방식](https://arxiv.org/pdf/2601.04603v1#page=9) · [두 분류기의 상호 보완성](https://www.anthropic.com/research/next-generation-constitutional-classifiers#new-approaches))

![1만 건으로 환산한 전체 요청에서 약 550건이 추가 검사로 넘어가고 약 5건이 거절 판정을 받았다]({{site.baseurl}}/img/reviews/2026/anthropic-research-classifiers/counts.png)

두 비율 모두 전체 요청을 기준으로 환산했습니다. 550건의 0.05%를 구하면 분모가 달라집니다. (출처: [논문 6절의 트래픽 비율 재구성](https://arxiv.org/pdf/2601.04603v1#page=9))
{: .caption}

여기서 주의할 부분이 있습니다. 연구진은 2025년 12월 1일부터 2026년 1월 1일까지 실제 트래픽에 새 분류기를 병행 실행하는 **shadow deployment**로 평가했습니다. 새 분류기가 어떤 판정을 내릴지 기록하는 방식입니다. 원문은 무해한 요청의 거절률로 소개하지만 논문에는 서비스 트래픽에서 거절로 분류된 비율(flag rate)이라고 적혀 있습니다. 따라서 1만 건당 5건은 거절 판정의 규모를 보여 줍니다. 사용자가 실제로 거절 화면을 본 횟수나 사람이 한 건씩 검토해 확정한 오탐 건수까지 알려 주지는 않습니다. (출처: [논문 6절의 평가 조건](https://arxiv.org/pdf/2601.04603v1#page=9) · [앤트로픽의 결과 요약](https://www.anthropic.com/research/next-generation-constitutional-classifiers#conclusions-and-further-research))

## 추가 연산이 1%라는데 표에는 왜 3.5라고 썼을까

앤트로픽은 최종 구성을 Claude Opus 4.0 트래픽에 적용한다고 가정할 때 연산량이 약 1% 추가된다고 추산했습니다. 앞서 거절 판정 비율을 측정한 모델은 Sonnet 4.5입니다. 한 모델을 한 달 동안 돌려서 두 숫자를 모두 얻었다고 읽으면 실험 조건이 섞입니다. (출처: [모델별 비용과 거절률의 측정 조건](https://www.anthropic.com/research/next-generation-constitutional-classifiers#conclusions-and-further-research))

![이전 세대의 추가 연산을 100으로 놓으면 문맥 분류기 단독은 150, 2단계 구성은 27.8, 최종 구성은 3.5다]({{site.baseurl}}/img/reviews/2026/anthropic-research-classifiers/cost.png)

논문 표 1은 이전 세대의 분류에 들어간 추가 연산을 100으로 놓고 비교했습니다. (출처: [논문 표 1의 상대 연산량 재구성](https://arxiv.org/pdf/2601.04603v1#page=10))
{: .caption}

예를 들어 원래 답변 생성에 연산 1만 단위를 쓰고 이전 분류기에 200단위를 더 썼다고 가정해 보겠습니다. 표의 3.5를 적용하면 새 분류기에 드는 연산은 200의 3.5%인 7단위입니다. 같은 7단위도 답변 생성 비용과 비교하면 0.07%입니다. 이 숫자는 분모 차이를 설명하기 위한 예시입니다.

논문의 다른 두 열까지 같이 보면 한 가지가 더 눈에 띕니다. **거절 판정이 가장 적은 구성과 연산이 가장 적은 구성이 다릅니다.**

| 논문에서 비교한 구성 | 상대 추가 연산 | 거절 판정 비율 | 레드팀 시도 1천 건당 고위험 취약점 발견 건수 |
| --- | ---: | ---: | ---: |
| 이전 세대 | 100.0 | 0.073% | 0.01871 |
| 문맥 분류기 단독 | 150.0 | 0.038% | 0.00885 |
| 중간 실험의 2단계 구성 | 27.8 | 0.036% | 0.00878 |
| 프로브를 쓴 최종 구성 | 3.5 | 0.050% | 0.00505 |

중간 실험의 2단계 구성은 거절 판정 비율이 0.036%로 가장 낮았습니다. 최종 구성은 이 값이 0.050%로 조금 올라갔지만 추가 연산과 고위험 취약점 발견 빈도는 가장 낮았습니다. 이 결과를 놓고 모든 지표가 개선됐다고 말하기는 어렵습니다. (출처: [논문 표 1의 네 구성 비교](https://arxiv.org/pdf/2601.04603v1#page=10))

## 거절률이 87% 줄었다는 말의 기준

블로그에서 말한 87% 감소는 이전 연구가 보고한 0.38%와 이번의 0.05%를 비교한 값입니다. 이전 연구는 무작위 대화 5천 건에서 거절률 증가가 통계적으로 유의하지 않았다고도 밝혔습니다. 위 표의 첫 행에 있는 0.073%를 출발점으로 삼으면 87%가 나오지 않습니다. 어떤 평가에서 가져온 숫자인지 함께 적어 둬야 하는 이유입니다. (출처: [이전 세대의 평가 설명](https://www.anthropic.com/research/constitutional-classifiers) · [후속 연구의 결과 요약](https://www.anthropic.com/research/next-generation-constitutional-classifiers#conclusions-and-further-research) · [논문 표 1](https://arxiv.org/pdf/2601.04603v1#page=10))

마지막 열의 분모는 일반 사용자 요청과도 다릅니다. 최종 구성에 대한 레드팀 평가에서 약 19만 8천 번의 시도 중 고위험 취약점 한 건이 발견됐습니다. 연구진이 정한 기준을 충족하는 범용 탈옥(universal jailbreak)은 이 평가에서 발견되지 않았습니다. 이 숫자만으로 다음 사용자 요청이 위험할 확률을 계산할 수는 없습니다. (출처: [논문 6절의 레드팀 평가 결과](https://arxiv.org/pdf/2601.04603v1#page=9))

처음 학생의 질문으로 돌아가 보죠. 추가 검사를 받더라도 필요한 설명을 들을 수 있다면 학생에게는 꽤 큰 차이입니다. 제가 이 기능의 운영 지표를 고른다면 추가 검사로 넘어간 비율, 거절 판정을 받은 비율 옆에 한 칸을 더 두겠습니다. **거절 판정을 받은 질문을 사람이 다시 읽었을 때 답해도 괜찮았던 건 몇 건이었는지**입니다.
