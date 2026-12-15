---
type: "Blog Post"
title: "[Anthropic][Interpretability] (24.09.06) 장미에 반응한 피처는 튤립에도 반응할까?"
description: "Anthropic의 2024년 8월 Circuits 연구 노트에서 피처의 반응을 예측하는 두 가지 평가와 모델에 직접 피처의 뜻을 묻는 실험을 살펴본다."
date: "2024-09-06"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/circuits-updates-august-2024"
generated:
  by: "process:anthropic-research"
  at: "2026-12-15T19:08:32+09:00"
sources:
  - id: "article-a0576cb7-1dec-4657-a650-3ec731a83234"
    resource: "https://www.anthropic.com/research/circuits-updates-august-2024"
    title: "Circuits Updates – August 2024"
    last_modified: "2026-10-20T15:26:19Z"
status: "stable"
year: "2024"
image: "/img/reviews/2024/anthropic-research-august/cover.jpg"
---

“꽃병에 장미를 꽂았다.” 이 문장을 읽을 때마다 모델 안에서 유독 강하게 잡히는 신호가 있다고 하자. 장미를 튤립으로 바꾸면 어떻게 될까? 그 신호에 ‘꽃’이라는 이름을 붙였다면 튤립에서도 같은 반응을 기대할 만하다. 그런데 ‘꽃병에 연필을 꽂았다’에서도 신호가 잡힌다면? 처음에 뭘 보고 꽃이라고 생각했는지 다시 따져 봐야 한다.

[지난 글](/2024/07/31/anthropic-research-circuits-updates-july-2024/)에서는 뇌과학 글을 놓치는 뇌과학 피처를 살펴봤다. 이번엔 반대로 피처가 반응한 예문부터 몇 개 받아 보자. **처음 보는 문장에서도 이 피처가 켜질지 맞힐 수 있을까?** 앞의 장미와 튤립은 원문에 나오는 꽃 이야기를 각색한 예다. Anthropic이 9월 6일에 공개한 8월 연구 노트는 이 질문을 채점할 수 있는 두 가지 문제로 바꿨다. 연구팀은 아직 예비 실험 단계라고 밝힌다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/circuits-updates-august-2024) · [꽃 예시와 평가 설계](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

## 문장 두 개를 줄까, 피처 두 개를 줄까

언어 모델이 문장을 읽을 때 내부에 남기는 신호를 여러 패턴의 조합으로 풀어내는 방법 중 하나가 희소 오토인코더(Sparse Autoencoder, SAE)다. 패턴 하나를 피처라고 부른다. 예문에서 특정 단어를 읽는 순간 어떤 피처가 얼마나 강하게 반응했는지 알 수 있다. 연구팀은 Claude에게 단어별 활성값과 주변 문맥을 보여 주고, 새 사례에서 실제로 관측한 반응을 정답으로 삼았다. (출처: [피처의 반응을 예측하는 평가](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

![피처 하나에 문장 둘을 주는 평가와 문장 하나에 피처 둘을 주는 평가]({{site.baseurl}}/img/reviews/2024/anthropic-research-august/choice.png)

두 평가에서 Claude가 고르는 대상이 다르다. (출처: [Contrastive Eval과 Sort Eval](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))
{: .caption}

**Contrastive Eval**은 문장을 고른다. 예를 들어 “벽을 파란색으로 칠했다”와 “벽을 빨간색으로 칠했다”를 짝지어 보자. 실제 실험에서는 연구팀이 준비한 개념 목록을 바탕으로 Claude가 문장 쌍을 만든다. 두 문장을 모델에 넣어 보고 **한쪽에서만 켜진 피처**를 추린다. 둘 다 켜지거나 둘 다 조용하면 그 피처로는 이 문제를 내지 않는다. (출처: [문장 쌍 생성과 피처 선택](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

다음엔 새 대화에서 두 문장과 해당 피처가 과거에 반응한 예문을 보여 준다. 출제할 때 ‘파란색’을 염두에 뒀다고 해서 파란 벽 문장이 무조건 정답일까? 빨간색에서만 켜진 피처도 방금 조건을 통과했다. 그 피처로 문제를 냈다면 빨간 벽을 골라야 맞는다. (출처: [평가에 쓰인 질문과 정답 기준](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

**Sort Eval**은 피처를 고른다. 피처 두 개가 각각 가장 강하게 반응한 예문을 10개씩 보여 준다. 그런 다음 새 예문 하나를 주고 어느 피처가 반응했을지 묻는다. 한쪽 예문이 온통 꽃 이야기이고 다른 쪽이 전부 야구 이야기라면 꽤 쉬울 것 같다. 둘 다 꽃 이야기라면 어떤 차이를 찾아야 할까? (출처: [Sort Eval의 예문 구성](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

연구팀은 두 피처를 무작위로 뽑는 조건과, 첫 피처를 뽑고 나서 그 피처와 가장 가까운 피처를 짝짓는 조건을 따로 뒀다. 거리의 기준은 SAE가 각 피처로 원래 신호를 복원할 때 쓰는 **디코더 벡터 간 코사인 유사도**다. 비슷한 피처끼리도 구분할 수 있는지 보려는 설정이다. 뒤에서 SAE 여섯 종류를 비교할 때 쓴 Sort Eval 점수는 무작위로 짝지은 쪽이다. (출처: [피처를 고르는 두 방식](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals) · [비교에 채택한 지표](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

## 두 문제 중 하나를 맞혔는데 정답률이 90%라면

문장을 고르는 평가로 돌아가 보자. 가령 두 문제 중 하나는 맞히고 하나는 틀렸다. 두 문제에 같은 비중을 두면 정답률은 50%다. 그런데 맞힌 문제에서는 피처가 평소에 보기 힘들 만큼 강하게 켜졌고, 틀린 문제에서는 겨우 반응했다. 강한 반응을 얼마나 잘 설명하는지 궁금하다면 두 문제를 똑같이 세는 게 좋을까?

연구진은 정답 문장에서 관측한 활성값을 **그 피처가 SAE 학습 데이터에서 보인 최댓값**으로 나눴다. 이 값을 각 문제의 가중치로 쓴다. 맞힌 문제의 가중치가 0.9이고 틀린 문제는 0.1이라면, 정답에 해당하는 0.9를 전체 가중치의 합 1로 나눠 90%가 된다. 여기까지는 계산을 보여 주기 위해 넣은 숫자다. (출처: [활성값으로 가중한 평균](https://transformer-circuits.pub/2024/august-update/index.html#interp-evals))

![평가 손실 약 418 부근에서 문장 선택 정답률이 동일 가중 약 56%, 활성값 가중 약 65%인 막대그래프]({{site.baseurl}}/img/reviews/2024/anthropic-research-august/scores.png)

기본 SAE로 얻은 두 그래프에서 평가 손실이 비슷한 점을 하나씩 읽어 다시 그렸다. (출처: [Evaluating Our Evaluations의 Contrastive Eval 그래프](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))
{: .caption}

원문 그래프의 가로축은 복원 손실과 희소성 손실을 더한 평가 손실이다. 418 부근에서 세로축을 읽어 보면 단순 평균은 약 56%, 활성값에 따라 가중한 평균은 약 65%다. 그래프 두 장에서 읽은 근삿값이라서 두 점이 정확히 같은 실행에서 나왔는지까지는 알 수 없다. 두 막대의 차이를 학습 전후의 성능 향상으로 읽으면 곤란하다. (출처: [기본 SAE의 평가 손실과 정답률](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

## SAE를 고를 때는 무엇을 비교했을까

복원 오차가 비슷하다면 토큰 하나를 표현하는 데 피처를 적게 쓰는 SAE가 매력적이다. 켜진 피처의 개수를 세는 지표가 L0다. 다만 작은 활성값들을 잘라내기만 해도 이 수는 줄어든다. 남은 피처가 어떤 문장에서 켜질지 더 잘 맞힐 수 있게 됐는지는 따로 확인해야 한다. (출처: [SAE 변형을 비교한 이유](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

연구팀은 중간 규모의 언어 모델을 사용했다. 기준이 되는 SAE는 피처 약 26만 개에 4억 토큰으로 학습했고, 평가 문제는 Claude 3 Haiku가 풀었다. 먼저 기본 SAE의 피처 수나 학습 토큰 수를 바꿔 가며 평가 손실과 함께 움직이는 지표를 추렸다. 무작위 피처 쌍을 고르는 정답률, 문장 선택의 단순 평균과 가중 평균까지 세 가지다. (출처: [학습 조건과 지표 선택](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

그다음에는 피처 수와 학습 토큰 수를 고정하고 희소성을 조절하는 설정을 바꿨다. 이번 그래프의 가로축은 **평균제곱오차(MSE)**다. 같은 복원 오차에서 L0는 아래쪽, 세 가지 정답률은 위쪽에 점이 찍힐수록 좋다. 앞에서 본 평가 손실과 가로축의 뜻이 달라진다. (출처: [Evaluating SAE Variants의 네 그래프](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

연구진은 전반적으로 기본형보다 변형들이 낫다고 봤다. 다만 TopK, TopK_fixed, Gated, Tanh, JumpReLU 중 하나를 고를 만큼 정답률 차이가 뚜렷하진 않았다. 특히 이 실험에서는 TopK에 보조 손실을 쓰지 않았고 JumpReLU도 원 논문과 다른 방식으로 학습했다. 원 논문끼리의 순위를 매기기 어려운 이유다. (출처: [구현 차이와 연구팀의 해석](https://transformer-circuits.pub/2024/august-update/index.html#evals-case-study))

## 모델에게 피처가 무슨 뜻인지 직접 묻는다면

마지막 실험에서는 예문을 읽고 뜻을 짐작하는 단계를 건너뛴다. 모델에 ‘단어 X의 뜻은’에 해당하는 영어 문장을 넣고, X 위치의 잔차 스트림에 피처의 디코더 벡터를 더한다. 그러고 나서 모델이 문장을 어떻게 이어 쓰는지 본다. 18층 모델의 초반부에서 ‘크다’에 반응한 피처를 100배로 키워 넣자 실제로 크다는 뜻의 단어가 나왔다. (출처: [Self-explaining SAE features의 주입 실험](https://transformer-circuits.pub/2024/august-update/index.html#self-explaining-sae))

![마이클 조던 관련 피처를 10배, 60배, 410배로 주입했을 때 달라진 설명]({{site.baseurl}}/img/reviews/2024/anthropic-research-august/jordan.png)

첫 번째 조던 피처의 주입 배율별 응답을 한국어로 요약했다. (출처: [첫 번째 Jordan 피처의 응답 표](https://transformer-circuits.pub/2024/august-update/index.html#self-explaining-sae))
{: .caption}

410배에서 나온 ‘역대 최고의 인물’은 마이클 조던을 떠올리고 읽으면 제법 그럴듯하다. 그런데 이 말만 듣고 조던을 맞힐 수 있을까? 같은 노트에서 **4층의 다른 피처**를 260배로 주입했을 때는 답변에 조던이라는 이름이 직접 등장했다. 피처도 배율도 다르니 깊은 층이 더 낫다는 결론을 내리기는 이르다. (출처: [두 Jordan 피처의 응답 비교](https://transformer-circuits.pub/2024/august-update/index.html#self-explaining-sae))

처음에 든 장미 예시로 돌아가 보자. 나라면 꽃병은 그대로 두고 장미를 튤립으로, 이번에는 장미를 그대로 두고 꽃병을 정원으로 바꿔 볼 것 같다. 어느 쪽에서 피처의 반응이 사라질지 먼저 적어 두면 ‘꽃’이라는 이름에 내가 어디까지 기대를 걸었는지도 드러난다. 이때 두 문장 모두에서 피처가 켜지는 경우도 꼭 남겨 두고 싶다. 문장 하나를 고르는 시험에서는 빠졌지만, 장미와 튤립에 함께 반응하는지가 바로 처음에 궁금했던 점이니까.
