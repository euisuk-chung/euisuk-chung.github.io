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
    last_modified: "2026-12-18T16:30:54.684Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-proofs/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-provable-inference/"
---

도서관에 토요일 몇 시까지 문을 여느냐고 물었더니 챗봇이 “오후 5시까지 엽니다”라고 답했다. 출시 전에 평가한 모델도 똑같이 답했다. 운영 시간을 확인하려면 도서관 공지를 보면 된다. 그런데 지금 서비스 중인 모델이 평가 때 쓴 모델과 같은지는 어떻게 확인할까?

앤스로픽과 공동 연구진이 공개한 FlashProve는 이 두 번째 질문을 다룬다. 사용자가 확인하고 싶은 대목을 고르면, 서비스 제공자는 미리 정한 모델의 계산이 그 대목과 일치한다는 증명을 만든다. 여기서 **어디까지 확인했는지**가 중요하다. 연구진의 실험에서 증명 한 건으로 확인한 출력은 딱 한 토큰이었다. (출처: [앤스로픽 연구 글](https://www.anthropic.com/research/provable-inference) · [평가 단위](https://www.anthropic.com/research/provable-inference#evaluation))

## 모델 이름만으로는 부족한 이유

한 회사가 같은 이름으로 모델을 계속 서비스한다고 하자. 평가자가 두 시점의 모델을 대조하려면 이름보다 구체적인 기준이 필요하다. 모델이 학습한 수치인 가중치가 그 기준이 될 수 있다. 문제는 제공자가 가중치를 공개하기 어렵고, 평가자도 거대한 모델을 직접 실행할 장비가 없을 수 있다는 점이다. (출처: [검증이 필요한 상황](https://www.anthropic.com/research/provable-inference#introduction))

![제공자가 특정 가중치에 연결된 커밋먼트를 만들고 평가자가 이를 보관하는 과정](/img/reviews/2026/anthropic-research-proofs/commit.png)

그림 1. 모델을 정할 때 한 번 준비하는 절차를 그렸다. (출처: [FlashProve 사전 단계](https://www.anthropic.com/research/provable-inference#our-system-flashprove))
{: .caption}

제공자는 가중치를 정하고 그 가중치에만 대응하도록 만든 값인 **커밋먼트**(commitment)를 공개한다. 평가자는 이 값을 보관한다. 나중에 받은 답을 검사할 때도 평가 당시의 커밋먼트를 쓴다. 서비스 이름이 같아도 검사에 사용한 커밋먼트가 달라지면 처음 세운 비교 기준이 바뀐다. (출처: [가중치를 지정하는 방법](https://www.anthropic.com/research/provable-inference#our-system-flashprove))

## 답변에서 한 자리를 고르면

도서관 사례에서 “오후” 다음에 나온 숫자를 확인하고 싶다고 하자. 설명을 위해 숫자 5가 토큰 하나에 해당한다고 가정하자. 검증기에는 앞서 보관한 커밋먼트와 그 숫자 직전까지의 문맥, 확인할 토큰, 제공자가 만든 증명 파일이 들어간다. (출처: [검증기의 입력과 판정](https://www.anthropic.com/research/provable-inference#our-system-flashprove))

![커밋먼트와 문맥, 출력 토큰, 증명 파일을 받은 검증기가 수락 여부를 판정하는 흐름](/img/reviews/2026/anthropic-research-proofs/verify.png)

그림 2. 검증기는 가중치 원본 없이도 판정을 내린다. (출처: [요청별 검증 절차](https://www.anthropic.com/research/provable-inference#our-system-flashprove))
{: .caption}

이 연구에서는 정수로 계산한 모델이 가장 높은 점수를 준 토큰을 선택한다. 이를 **greedy decoding**이라고 부른다. 예를 들어 다음 숫자의 확률이 5에 67%, 6에 22%, 7에 11%라면 이 규칙으로는 5를 고른다. 같은 확률 분포에서 무작위로 뽑는 방식이라면 6도 나올 수 있다. 그래서 샘플링을 쓰는 서비스에서 다른 숫자가 나왔다는 사실만으로 모델이 바뀌었다고 판단하기는 어렵다. (출처: [정수 연산과 디코딩 조건](https://www.anthropic.com/research/provable-inference#limitations))

![왼쪽의 문맥 1,024토큰과 오른쪽의 검사 대상 출력 한 토큰을 구분한 그림](/img/reviews/2026/anthropic-research-proofs/window.png)

그림 3. 한 요청에서 읽은 문맥의 길이와 확인한 출력의 개수는 다르다. (출처: [실험 설계](https://www.anthropic.com/research/provable-inference#evaluation))
{: .caption}

이 예에서 검사한 자리는 숫자 5다. 뒤에 이어지는 “시까지 엽니다”나 다른 문장의 출처까지 확인하려면 어느 위치를 추가로 검사했는지 알아야 한다. FlashProve는 응답을 먼저 내보내고 일부 위치를 골라 나중에 증명을 만드는 방식이다. 그만큼 응답을 받은 시점과 판정을 얻는 시점 사이에 시간이 걸린다. (출처: [사후 검사를 선택한 이유](https://www.anthropic.com/research/provable-inference#post-hoc-versus-in-line))

## 초당 110토큰의 분자를 계산해 보면

연구진은 Llama 4 Maverick의 4비트 가중치를 사용했다. H100 한 장과 CPU 24코어를 갖춘 서버에서 사전 준비에 약 39분이 걸렸다. 이후 요청 24건을 한 묶음으로 처리해 증명을 만드는 데 약 223초가 들었다. (출처: [실험 환경과 소요 시간](https://www.anthropic.com/research/provable-inference#evaluation))

![요청 24건에 문맥 길이 1,024를 곱하고 처리 시간 223초로 나누는 과정](/img/reviews/2026/anthropic-research-proofs/batch.png)

그림 4. 문맥 24,576토큰을 223초로 나누면 초당 약 110토큰이다. (출처: [측정값으로 다시 계산](https://www.anthropic.com/research/provable-inference#evaluation))
{: .caption}

여기서 센 것은 증명을 만들기 위해 처리한 문맥이다. **같은 223초 동안 확인 대상으로 삼은 출력은 24개**다. “초당 110토큰”을 보고 매초 새 답변을 110토큰씩 생성하고 전부 검사했다고 읽으면 처리량의 의미가 달라진다. (출처: [요청별 출력 개수와 배치 크기](https://www.anthropic.com/research/provable-inference#evaluation))

일반 추론과 비용을 비교할 때도 단위를 확인해야 한다. 비교 대상인 vLLM은 같은 모델의 FP8 버전을 H100 여덟 장에서 실행했다. GPU당 시간으로 환산하면 증명을 만드는 쪽이 요청 24건을 한꺼번에 처리한 vLLM의 약 72배, 실험한 최고 부하에서의 vLLM과 비교하면 약 94배가 들었다. 장비 수와 가중치 표현도 달라서 이 배수를 사용자의 대기 시간에 그대로 곱할 수는 없다. (출처: [vLLM 비교 조건](https://www.anthropic.com/research/provable-inference#evaluation))

## 증명을 받는 사람에게 드는 비용

평가자는 처음에 약 6.5MB의 커밋먼트를 받고, 이후 요청마다 18.78MB짜리 증명 파일을 받는다. GPU 없이 CPU로 검사했을 때 24스레드에서는 17초, 한 스레드에서는 21초가 걸렸다. 두 측정값 모두 사전 단계의 검사 시간을 포함한다. (출처: [검증 환경과 파일 크기](https://www.anthropic.com/research/provable-inference#evaluation))

![검증 시간은 CPU 24스레드에서 17초, 단일 스레드에서 21초](/img/reviews/2026/anthropic-research-proofs/time.png)

그림 5. 증명 한 건을 받은 쪽에서 측정한 시간이다. (출처: [검증기 성능](https://www.anthropic.com/research/provable-inference#evaluation))
{: .caption}

검증 프로그램을 얼마나 신뢰할 수 있을까? 연구진은 Lean으로 작성한 검증기가 받아들인 증명은 수학적 명세가 정한 수락 조건도 만족함을 보였다. 일상적인 사용을 위해 만든 빠른 C++ 검증기는 연구진의 모든 테스트에서 Lean 검증기와 같은 판정을 내렸다. 두 구현에 대해 확보한 근거가 각각 수학적 증명과 테스트라는 점도 평가 기록에 남길 만하다. (출처: [형식 검증의 범위](https://www.anthropic.com/research/provable-inference#trustworthiness-from-formal-verification))

연구진은 12월 18일에 초기 시제품을 오픈소스 프로젝트 VerInf 위에서 만들었다는 설명을 덧붙였다. 이후 다른 증명 체계로 다시 구현한 FlashProve가 현재 다룰 수 있는 문맥은 최대 1,024토큰이다. 대화가 길어지면 어떤 문맥을 대상으로 검사했는지가 특히 중요해진다. (출처: [현재 한계와 12월 18일 추가 설명](https://www.anthropic.com/research/provable-inference#limitations))

도서관 사례의 평가 기록에는 두 줄이 필요하다. 첫 줄에는 평가 때 보관한 커밋먼트와 입력 문맥을 기준으로 숫자 5가 모델의 선택과 일치했는지 적는다. 두 번째 줄에는 도서관이 공지한 토요일 폐관 시간을 적는다. 모델이 줄곧 오래된 시간표를 참고했다면 첫 줄은 통과해도 두 번째 줄에서 오류가 드러난다.
