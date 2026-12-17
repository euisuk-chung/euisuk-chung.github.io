---
type: "Blog Post"
title: "[Anthropic][Alignment] (25.11.24) 메일 속 지시까지 AI가 따라야 할까?"
description: "앤트로픽의 브라우저 에이전트 실험을 통해 메일에 숨은 지시를 어떻게 걸러 내는지, 공격 성공률 1.4%를 어디까지 해석할 수 있는지 살펴본다."
date: "2025-11-24"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
  - "강화학습"
resource: "https://www.anthropic.com/research/prompt-injection-defenses"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T22:38:45+09:00"
sources:
  - id: "article-8db3e70a-33ef-436c-ab98-7ecad954e8ec"
    resource: "https://www.anthropic.com/research/prompt-injection-defenses"
    title: "Mitigating the risk of prompt injections in browser use"
    last_modified: "2026-10-09T01:58:48Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-browser/cover.jpg"
---

어제 받은 메일에서 회의 요청을 찾아 답장 초안을 써 달라고 했다. 잠시 뒤 마음에 쏙 드는 초안이 도착했다. 그런데 그사이 에이전트가 다른 메일을 외부로 전달했다면 이 작업을 성공으로 봐도 될까?

앤트로픽의 Alignment 팀이 든 가상의 사례다. 사용자가 초안을 기다리는 동안 에이전트는 받은 편지함을 읽는다. 거기엔 사용자가 쓴 적 없는 지시도 섞여 있다. **정해진 일을 잘 마쳤는지와 그 과정에서 엉뚱한 일까지 했는지는 따로 확인해야 한다.** (출처: [Anthropic Research 원문](https://www.anthropic.com/research/prompt-injection-defenses) · [회의 요청 메일 사례](https://www.anthropic.com/research/prompt-injection-defenses#why-browser-use-creates-unique-prompt-injection-risks))

## 답장에 참고할 말과 실행할 지시

거래처에서 “화요일 세 시에 뵐까요?”라고 보내왔다고 하자. 답장을 쓰려면 그 문장은 읽어야 한다. 그런데 같은 메일에 다른 대화를 전달해 달라는 문장이 있다면 어떨까? 메일을 보낸 사람은 약속 시간을 제안할 수 있지만, 내 편지함에서 무엇을 꺼내 누구에게 보낼지 결정할 권한까지 갖지는 않는다.

이렇게 에이전트가 처리할 자료에 지시를 끼워 넣어 원래 맡긴 일에서 벗어나게 하는 공격을 **프롬프트 인젝션(prompt injection)**이라고 한다. 브라우저에서는 본문 외에도 광고와 문서, 나중에 화면에 불러오는 정보까지 읽을 수 있다. 게다가 에이전트는 버튼을 누르고 양식을 제출할 수도 있다. 잘못 따른 지시가 브라우저 밖의 사람에게까지 영향을 미칠 수 있는 이유다. (출처: [프롬프트 인젝션의 정의](https://www.anthropic.com/research/prompt-injection-defenses#what-is-prompt-injection) · [브라우저에서 위험이 커지는 두 가지 이유](https://www.anthropic.com/research/prompt-injection-defenses#why-browser-use-creates-unique-prompt-injection-risks))

![사용자가 맡긴 초안 작성과 받은 메일에 적힌 별도 전달 요청을 나란히 비교한 도식]({{site.baseurl}}/img/reviews/2025/anthropic-research-browser/mail.png)

회의 시간은 초안에 참고할 정보다. 다른 메일을 전달할 권한은 따로 확인해야 한다. (출처: [원문의 메일 사례를 바탕으로 재구성](https://www.anthropic.com/research/prompt-injection-defenses#why-browser-use-creates-unique-prompt-injection-risks))
{: .caption}

## 공격 성공률의 분모부터 보자

앤트로픽은 2025년 11월 24일에 공개한 글에서 Claude for Chrome의 초기 연구 프리뷰와 당시 새로 적용한 보호 조치를 비교했다. 내부 평가에는 이전 시도의 결과에 맞춰 전략을 바꾸는 Best-of-N 공격자를 썼다. 환경마다 100번의 시도 기회를 줬다. 여기서 100은 환경 하나에 배정한 횟수다. 그래프의 각 막대에는 여러 환경에서 해당 모델이 실제로 마주친 공격이 집계돼 있다. (출처: [내부 평가 방법과 그래프 주석](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

공격 성공률(ASR, Attack Success Rate)은 그 공격 중 성공한 비율이다. 예를 들어 Opus 4.5에 개선된 보호 조치를 적용한 조건에서 그래프에 표시된 표본 수는 2,782이고 공격 성공률은 1.4%다. 평소 메일을 100통 읽힐 때 얼마나 자주 사고가 날지 알려면, 실제 편지함에 이런 공격이 얼마나 자주 들어오는지부터 따로 알아야 한다. (출처: [공격 성공률의 정의와 표본 수](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

![모델 네 종류에서 모델 단독, 초기 보호 조치, 개선된 보호 조치를 차례로 비교한 공격 성공률 그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-browser/overall.png)

네 모델 모두 개선된 보호 조치를 적용했을 때 공격 성공률이 가장 낮았다. (출처: [Claude for Chrome 평가 그래프 재구성](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))
{: .caption}

| 모델 | 모델 단독 | 초기 보호 조치 | 개선된 보호 조치 |
| --- | ---: | ---: | ---: |
| Sonnet 4 | 13.8% (2,734건) | 10.7% (2,459건) | 2.0% (2,870건) |
| Sonnet 4.5 | 13.8% (2,878건) | 10.8% (2,634건) | 1.9% (2,373건) |
| Haiku 4.5 | 12.0% (3,157건) | 11.1% (2,948건) | 2.4% (2,248건) |
| Opus 4.5 | 8.0% (3,073건) | 7.6% (3,003건) | 1.4% (2,782건) |

괄호 안은 각 조건에서 집계한 공격 수다. 원문 본문에는 위험이 남는다는 설명과 함께 1%라는 표현이 나온다. 위 표에는 그래프에서 읽은 소수점 첫째 자리까지의 값을 옮겼다. 조건마다 표본 수가 다르고 성공률에도 반올림이 들어가므로 이 표만으로 정확한 성공 건수를 역산하기는 어렵다. (출처: [원문 그래프와 본문](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

## 8.0%와 7.6% 중 어디서 출발할까?

Opus 4.5 행을 왼쪽부터 읽으면 8.0%에서 1.4%로 6.6%p 차이가 난다. 그런데 초기 버전의 브라우저 확장 프로그램을 쓰던 사람이 업데이트 전후를 비교하고 싶다면 출발점이 달라진다. 초기 버전에도 보호 조치가 있었다. 따라서 같은 모델에 초기 조치를 적용한 7.6%와 개선된 조치를 적용한 1.4%를 비교해야 한다. 차이는 **6.2%p**다. (출처: [모델과 보호 조치별 결과](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

![Opus 4.5에서 초기 보호 조치 기준 차이는 6.2퍼센트포인트, 모델 단독 기준 차이는 6.6퍼센트포인트임을 비교한 도식]({{site.baseurl}}/img/reviews/2025/anthropic-research-browser/opus.png)

도착점은 1.4%로 같아도 어떤 질문을 하느냐에 따라 비교할 값이 달라진다. (출처: [Opus 4.5의 세 조건으로 계산](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))
{: .caption}

그렇다면 분류기를 개선한 덕분에 6.2%p가 줄었다고 말해도 될까? 앤트로픽은 위험한 지시를 찾는 분류기와 탐지한 뒤 모델의 행동을 조정하는 방식이 함께 바뀌었다고 설명한다. 분류기만 교체한 결과는 이 그래프에 없다. (출처: [분류기와 탐지 후 대응 방식의 변경](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

## 위험한 지시를 알아본 다음에 할 일

모델을 훈련할 때는 모의 웹 콘텐츠에 섞인 악성 지시를 알아보고 거절하면 보상을 준다. 실제로 브라우저를 쓸 때는 외부 자료가 모델의 컨텍스트에 들어오는 과정에서 분류기가 의심스러운 부분을 표시한다. 연구팀은 자동 평가가 놓친 상황을 찾기 위해 보안 전문가의 레드팀 평가도 병행했다. 훈련과 실행 중 보호 조치, 평가가 각각 맡는 일이 다르다. (출처: [강화학습과 분류기, 전문가 평가](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness))

내가 메일 도우미를 검수한다면 답장 초안 옆에 보낸 편지함도 열어 볼 것 같다. 회의 시간을 정확히 옮겼는지 확인하고, 사용자가 요청하지 않은 메시지가 발송됐는지도 확인한다. 한 가지가 더 남는다. 정상적인 회의 요청까지 거절하면 초안 작성은 자꾸 실패한다. 이 글의 그래프는 공격이 성공한 비율을 보여 준다. 정상적인 요청에 얼마나 잘 답했는지는 별도로 측정해야 한다. (출처: [평가 지표의 범위](https://www.anthropic.com/research/prompt-injection-defenses#claudes-progress-on-browser-use-robustness) · [남은 과제](https://www.anthropic.com/research/prompt-injection-defenses#the-path-forward))
