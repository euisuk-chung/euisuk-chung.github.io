---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.17) FlashProve는 AI 답변에서 무엇을 검증할까"
description: "앤스로픽의 FlashProve가 모델과 답변의 일관성을 어떻게 확인하는지 살펴보고, 긴 대화에서 증명 비용이 늘어나는 이유를 분석한다."
date: "2026-12-17"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/progress-on-flashprove"
generated:
  by: "process:anthropic-research"
  at: "2026-12-19T18:46:35+09:00"
sources:
  - id: "73490670-25c8-46e0-a7cd-a634316d483f"
    resource: "https://www.anthropic.com/research/progress-on-flashprove"
    title: "Progress on FlashProve: New features and improved efficiency"
    last_modified: "2026-12-18T16:08:01.450Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-flashprove/cover.jpg"
---

계약서 검토를 특정 AI 모델에 맡겼다. 서비스 화면에는 계약한 모델 이름이 뜨고, 답변 옆에는 ‘검증 완료’ 표시까지 붙어 있다. 그런데 원문을 다시 보니 AI가 해지 통보 기한을 잘못 읽었다. 검증은 어떻게 통과한 걸까?

앤스로픽과 공동 연구진이 공개한 **FlashProve**를 이 상황에 적용해 보자. 계약한 모델도 기한을 잘못 읽을 수 있다. FlashProve가 확인하는 건 서비스가 미리 지정한 모델의 계산과 실제로 받은 답변이 얼마나 잘 맞는지다. 기한이 정확한지는 여전히 계약서 조항과 대조해야 한다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/progress-on-flashprove))

## 답변을 다 받은 뒤에 다시 계산하는 이유

원문 그림 1에서 서비스 제공자는 모델 가중치를 먼저 고정하고, 나중에 그 값과 대조할 수 있는 정보인 커밋먼트(commitment)를 공개한다. 고객은 가중치 파일을 내려받을 필요가 없다. 이후 두 서버가 일을 나눠 맡는다. 둘 다 제공자가 운영한다. (출처: [그림 1과 서버 구성](https://www.anthropic.com/research/progress-on-flashprove#setup))

1. **추론 서버**가 계약서와 질문을 읽고 답변을 생성한다. 먼저 쓴 단어에 따라 다음 표현이 달라지므로 한 번에 한 토큰씩 이어 쓴다. 이 단계가 디코드(decode)다.
2. **재계산 서버**에는 이미 질문과 완성된 답변이 있다. 각 위치에서 앞에 어떤 토큰이 있었는지 다 안다. 따라서 여러 위치의 계산을 한 번의 순전파로 병렬 처리할 수 있다. 이를 프리필(prefill)이라고 한다.
3. **고객의 검증 프로그램**은 재계산 서버가 보낸 증명을 확인한다. 추론 서버는 이 절차가 끝나기 전에 답변을 전달할 수 있다. (출처: [재계산과 응답 생성의 분리](https://www.anthropic.com/research/progress-on-flashprove#setup))

여기서 ‘다시 계산한다’는 말은 같은 질문을 새 대화창에 붙여 넣는 것과 다르다. 예를 들어 받은 답변이 “해지하려면 30일 전에”로 시작한다면, ‘30’을 평가할 때는 실제 답변의 ‘해지하려면’까지를 문맥으로 쓴다. 그다음 위치에서는 ‘30’도 문맥에 들어간다. 연구진은 이렇게 각 위치에서 나타난 차이를 답변 전체에 걸쳐 추정하는 지표로 DiFR(Divergence-From-Reference)을 쓴다. 증명이 보장하는 건 이 점수가 제시된 상한 이내라는 사실이다. (출처: [검증이 보장하는 범위](https://www.anthropic.com/research/progress-on-flashprove#guarantees))

서로 다른 모델도 짧은 질문에 똑같이 답할 수 있다. 한 번의 증명으로 실제 응답에 쓰인 모델을 특정하기 어려운 이유다. 다양한 질문에 걸쳐 많은 토큰을 확인할수록 서비스의 행동이 약속한 모델과 일치하는지 판단할 통계적 근거가 쌓인다. (출처: [여러 응답을 함께 보는 이유](https://www.anthropic.com/research/progress-on-flashprove#guarantees))

## 초당 3,680토큰과 0.3초는 각각 누구의 시간일까

연구진은 Llama 4 Maverick에 길이 1k인 요청을 넣었다. H100 8대로 증명을 만들고, 여러 요청을 한 묶음으로 처리했다. 표에서 처리량은 GPU 한 대 기준으로 환산한 값이다. 맨 오른쪽은 고객이 CPU 코어 하나로 이미 만들어진 증명을 검사한 시간이다. (출처: [2절 성능 표](https://www.anthropic.com/research/progress-on-flashprove#efficiency))

| 방식 | H100 한 대당 증명 처리량 | 증명 하나에 묶인 요청 | 증명 크기 | 검사 시간 |
| --- | ---: | ---: | ---: | ---: |
| 고속, 10비트 정수 | 초당 3,680토큰 | 344건 | 23 MB | 0.3초 |
| 구조 비공개, 12비트 정수 | 초당 2,900토큰 | 288건 | 24 MB | 0.3초 |
| bf16 부동소수점 | 초당 852토큰 | 104건 | 24 MB | 0.6초 |

고속 방식에서는 모델 구조와 일부 가중치 요약 통계가 공개된다. 구조를 숨기는 방식에서는 제공자가 가능한 구조의 범위만 밝힌다. 이때 처리량은 줄어도 고객의 검사 시간은 0.3초로 같다. 세 번째 방식은 가중치를 bf16으로 유지하지만 반올림 규칙이 실제 GPU와 다른 실험용 구현이다. (출처: [세 방식의 차이](https://www.anthropic.com/research/progress-on-flashprove#protocol-variants) · [구조 공개 범위](https://www.anthropic.com/research/progress-on-flashprove#4-architecture-hiding))

## 계약서가 길어지고 질문이 이어지면

![10비트 방식의 요청 길이별 증명 처리량이 1k에서 초당 3,680토큰, 256k에서 247토큰으로 줄어드는 막대그래프](/img/reviews/2026/anthropic-research-flashprove/length.png)

요청 길이별 증명 처리량. 원문 그림 2에서 고속 방식의 다섯 지점을 골라 다시 그렸다. (출처: [원문 그림 2](https://www.anthropic.com/research/progress-on-flashprove#context-windows))
{: .caption}

짧은 요청은 GPU 한 대에 들어가고 여러 건이 증명 하나를 공유한다. 8k를 넘는 긴 요청은 여러 GPU에 나눠 처리한다. 128k에서는 증명 하나에 요청 한 건만 들어가고, 한 대당 처리량은 초당 430토큰까지 떨어진다. 문맥이 길수록 어텐션에서 앞선 토큰과 비교할 양도 늘어난다. (출처: [문맥 길이별 실험](https://www.anthropic.com/research/progress-on-flashprove#context-windows) · [128k 측정값](https://www.anthropic.com/research/progress-on-flashprove#efficiency))

여기에 “갱신 조항도 찾아줘”라는 후속 질문을 붙이면 어떻게 될까? 새로 입력한 문장은 짧아도 앞서 읽은 계약서와 대화 기록을 다시 증명해야 한다. 길이가 다른 요청을 묶으면서 빈 구간을 채우는 패딩 비용도 생긴다. 연구진이 트래픽을 모사한 실험에서 고속 방식으로 증명을 만드는 데 걸린 시간은 vLLM이 응답을 제공하는 데 걸린 시간의 6∼16배였다. 긴 에이전트 세션에서는 160∼190배였다. 이 배수를 사용자가 답변을 기다리는 시간에 그대로 곱할 수는 없다. 두 서버가 따로 일하기 때문이다. (출처: [합성 트래픽 실험](https://www.anthropic.com/research/progress-on-flashprove#context-windows))

결국 계약서 검토 서비스를 설계할 때는 **어떤 요청에 증명을 붙이고 언제 확인할지** 정해야 한다. 초안을 읽으면서 증명을 기다릴 수도 있고, 최종 보고서를 내보내기 전에 검사를 끝내도록 할 수도 있다. 어느 쪽이든 해지 통보 기한을 원문과 대조하는 절차는 따로 남는다. 연구진은 FlashProve가 독립적인 보안 감사를 아직 받지 않은 연구용 프로토타입이라고 밝힌다. (출처: [배포 전에 남은 문제](https://www.anthropic.com/research/progress-on-flashprove#9-limitations-and-open-problems) · [연구 개요](https://www.anthropic.com/research/progress-on-flashprove))
