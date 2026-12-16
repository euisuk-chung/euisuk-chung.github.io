---
type: "Blog Post"
title: "[Anthropic][Engineering] (25.06.18) AI에 보낸 문서, 어디서 암호가 풀릴까?"
description: "Anthropic과 Pattern Labs가 제안한 기밀 추론 설계에서 사용자 입력과 모델 가중치가 어디서 복호화되고 키 서버는 무엇을 검증하는지 살펴본다."
date: "2025-06-18"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/confidential-inference-trusted-vms"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T20:35:48+09:00"
sources:
  - id: "article-4a674b64-f364-496d-9f05-d3e63ab776fa"
    resource: "https://www.anthropic.com/research/confidential-inference-trusted-vms"
    title: "Confidential Inference via Trusted Virtual Machines"
    last_modified: "2026-10-09T06:10:21Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-confidential/cover.jpg"
---

“이 계약서에서 해지 조건만 뽑아 줘.”

회사에서 Claude에 이런 요청을 보낸다고 가정해 보자. 내 컴퓨터에서 서버까지 계약서를 암호화해서 보낸다. 그런데 서버에 도착하고 나면? 계약서에서 해지 조항을 찾아내려면 어딘가에서는 내용을 읽어야 한다. 그럼 서버에서 돌아가는 프로그램 중 어디까지 계약서를 읽을 수 있어야 할까?

Anthropic과 Pattern Labs가 2025년 6월에 공개한 **기밀 추론(Confidential Inference)** 연구는 이 범위를 줄이는 방법을 다룬다. 연구진이 구상한 설계에선 요청을 전달하는 프로그램도 문서 내용을 모른 채 자기 일을 할 수 있다. 당시 Anthropic은 이 방식을 연구 중이며 구체적인 제품 기능을 예상하기엔 이르다고 밝혔다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/confidential-inference-trusted-vms))

## 계약서가 평문이 되는 두 곳

첫 번째는 API 서버다. 요청을 복호화하고 문장을 모델이 처리할 단위인 토큰으로 나눈다. 이때 토큰으로 바꿨으니 안전하다고 생각하기 쉽다. 하지만 토큰 ID를 아는 쪽은 같은 토크나이저로 문장을 다시 읽을 수 있다. 그래서 API 서버는 토큰을 다시 암호화해서 보낸다. (출처: [API 서버와 추론 서버의 역할](https://www.anthropic.com/research/confidential-inference-trusted-vms#inference-service))

![API 서버가 토큰화한 입력을 다시 암호화하면 추론 서버의 외부 코드는 암호문을 전달하고 격리된 로더가 복호화한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-confidential/route.png)

주홍색 두 곳에서 사용자 입력을 복호화한다. 원문의 요청 경로를 다시 그렸다. (출처: [요청과 응답의 처리 순서](https://www.anthropic.com/research/confidential-inference-trusted-vms#conclusions))
{: .caption}

두 번째는 추론 서버 안에 따로 둔 로더(loader)다. 별도 가상 머신에서 입력을 복호화하고 가속기를 호출한다. 가속기가 답을 생성하면 로더가 결과를 암호화해서 돌려준다. 요약문 한 줄에도 계약 내용이 들어갈 수 있으니 답변도 보호해야 한다. (출처: [가상 가속기로 동작하는 로더](https://www.anthropic.com/research/confidential-inference-trusted-vms#inference-service))

여기서 모델 가중치까지 같은 경로를 거친다고 생각하면 헷갈린다. API 서버가 계약서를 토큰으로 나누는 데 모델 가중치는 필요 없다. 연구진은 암호화해 둔 가중치를 추론에 쓸 때 로더에서 풀고, 그 밖으로 평문을 내보내지 않는 구조를 제안한다. (출처: [사용자 데이터와 모델 가중치의 차이](https://www.anthropic.com/research/confidential-inference-trusted-vms#conclusions))

## 보고서 그림에는 왜 로더가 바깥에 있을까?

공식 글과 보고서를 나란히 보면 같은 단어가 다른 위치에 나온다. 보고서 15쪽 그림에서 초록색 Loader는 주황색으로 표시한 격리 영역 밖에 있다. 이 프로그램은 격리 환경을 띄우고 외부와의 통신을 중계한다. (출처: [공동 보고서 15쪽의 참조 설계](https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf#page=15))

반면 공식 글에서 말하는 trusted loader는 보고서 16쪽의 *model loader and invoker*에 해당한다. 이쪽은 격리 영역 안에서 입력과 가중치를 복호화한다. 두 자료의 그림과 설명을 맞춰 볼 때는 어느 쪽이 복호화 키를 받는지 따라가면 된다. (출처: [공동 보고서 16쪽의 격리 영역 내부 프로그램](https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf#page=16) · [공식 글의 로더](https://www.anthropic.com/research/confidential-inference-trusted-vms#inference-service))

## 실행 중인 코드가 검토한 코드와 같을까?

연구진이 제안한 로더는 여러 엔지니어가 검토하고 빌드 서버가 서명한 프로그램만 가속기에서 실행한다. 한 가지 의문이 남는다. 복호화 키를 달라는 쪽이 애초에 우리가 기대한 로더인지 어떻게 알 수 있을까? (출처: [서명된 프로그램을 실행하는 방식](https://www.anthropic.com/research/confidential-inference-trusted-vms#inference-service))

이때 쓰는 기술이 원격 증명(remote attestation)이다. 서버가 부팅할 때 단계별로 어떤 코드와 설정을 사용했는지 측정하고 그 결과를 보안 모듈인 TPM에 해시로 누적한다. 키 서버는 서명된 증명 자료를 받아 허용한 구성과 맞는지 확인한다. 관련 디버깅 기능을 껐는지도 확인 대상이다. (출처: [실행 환경 검증](https://www.anthropic.com/research/confidential-inference-trusted-vms#trusted-environment))

![격리 환경이 서명된 증명 자료를 보내면 키 서버는 정책을 충족했을 때만 복호화 키를 전달한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-confidential/proof.png)

모델 가중치의 복호화 키를 전달하는 절차를 간추렸다. (출처: [공동 보고서 17쪽의 키 관리 서비스](https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf#page=17))
{: .caption}

가령 검토를 마친 버전 A의 측정값만 키 서버에 등록했다고 하자. 버그를 고친 버전 B를 올렸더니 측정값이 바뀌었다. 이 경우 B가 더 안전하더라도 기존 정책으로는 키를 받을 수 없다. 측정값으로 알 수 있는 건 허용한 구성과 일치하는지까지다. 새 버전에 문제가 없는지는 따로 검토해야 한다.

## 종단 간 암호화와는 어떻게 다를까?

공동 보고서 17쪽은 사용자가 보낸 입력이 처음으로 복호화되는 위치에 따라 두 방식을 구분한다. (출처: [모델 입출력의 암호화 방식](https://assets.anthropic.com/m/c52125297b85a42/original/Confidential_Inference_Paper.pdf#page=17))

| 방식 | 처음 복호화하는 곳 | 중간 서버에서 볼 수 있는 내용 |
| --- | --- | --- |
| 서비스 제공자가 복호화 | 앞서 본 예에서는 API 서버 | 토큰으로 나누기 전의 문장 |
| 종단 간 암호화 | 신뢰 실행 환경(TEE) 안 | 중계하는 입력의 암호문 |

앞에서 본 계약서 처리 경로는 첫 번째다. API 서버가 이미 계약서 내용을 읽었다. 추론 서버에서 평문을 다루는 코드를 줄여도 이 사실은 달라지지 않는다.

또 한 가지 남는 문제가 있다. 가속기가 연산하려면 호스트와 데이터를 주고받아야 한다. 2025년 6월 당시 연구진은 암호화된 호스트 메모리를 가속기와 공유하는 기술이 충분히 정립되지 않아 데이터센터의 물리 보안과 가상 머신을 관리하는 하이퍼바이저의 보안을 인프라 업체에 의존한다고 설명했다. (출처: [연구진이 밝힌 하드웨어 제약](https://www.anthropic.com/research/confidential-inference-trusted-vms#trusted-environment))

처음 질문으로 돌아가 보자. 계약서를 요약하는 서비스에서 “추론 서버의 일반 프로그램은 계약서를 읽을 수 없다”와 “서비스 제공자는 계약서를 읽을 수 없다”는 꽤 다른 약속이다. 두 문장을 구분하고 싶다면 API 서버가 토큰을 만드는 순간부터 확인하면 된다.
