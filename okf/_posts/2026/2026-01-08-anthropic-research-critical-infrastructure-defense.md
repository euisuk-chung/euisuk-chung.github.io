---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.01.08) 상수도 모의 환경의 보안 검증은 어떤 질문에 답하나"
description: "앤트로픽과 미국 퍼시픽 노스웨스트 국립연구소의 정수장 모의실험에서 3시간이 가리키는 작업과 방어 조치의 효과를 확인하는 과정을 살펴봅니다."
date: "2026-01-08"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/critical-infrastructure-defense"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-frt-critical-infrastructure-defense"
    resource: "https://www.anthropic.com/research/critical-infrastructure-defense"
    title: "Experimenting with AI to defend critical infrastructure"
    last_modified: "2026-10-23T20:56:36Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-infra/cover.jpg"
---

정수장 보안팀이 지난번 훈련에서 놓친 경보가 하나 있다고 해 보겠습니다. 담당자가 경보 설정을 바꿨습니다. 그럼 다음 회의에서 이 문제를 해결했다고 보고해도 될까요?

저라면 지난번과 같은 상황을 다시 만들었을 때 이번에는 담당자에게 알림이 왔는지부터 물어볼 것 같습니다. 그런데 그 상황을 한 번 재현하는 데 몇 주가 걸린다면 설정을 바꾸는 일보다 바꾼 결과를 확인하는 일이 더 오래 걸릴 수 있습니다.

앤트로픽과 미국 퍼시픽 노스웨스트 국립연구소(PNNL)가 정수장 모의 환경에서 시간을 줄인 작업이 바로 이 **재현**입니다. PNNL은 통상 여러 주가 걸릴 만한 사례를 AI의 도움으로 **3시간**에 재구성했다고 추산했습니다. 이 숫자를 읽을 때는 연구진이 어디서 시계를 멈췄는지가 중요합니다. (출처: [Anthropic Research의 모의실험 설명](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation) · [PNNL의 정수장 사례](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses))

## 보고서를 받은 뒤에 남은 일

다른 곳에서 이런 사고가 났다는 보고서만으로 우리 쪽에서 같은 상황을 알아차릴 수 있을지 판단하기는 어렵습니다. 방어팀은 알려진 사건이나 특정 위협 행위자의 행동을 시험 환경에서 재현해 보고, 기존 방어 체계가 어디까지 알아차리는지 확인합니다. 원문에서는 이 작업을 **adversary emulation**이라고 부릅니다. (출처: [연구진이 설명한 평가 목적](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation))

![보고서 접수, 상황 재현, 방어 검증, 필요할 때 설정 변경으로 이어지는 과정에서 두 번째 단계가 강조돼 있다]({{site.baseurl}}/img/reviews/2026/anthropic-research-infra/flow.png)

PNNL의 설명 그림에서 AI를 썼을 때 짧아지는 부분은 상황을 재현하는 구간입니다. (출처: [Sara Levine이 제작한 PNNL 시간 비교 그림 재구성](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses))
{: .caption}

PNNL의 그림을 보면 보고서를 받는 지점에서 시작해 기존 방어 체계를 시험하고 필요하면 방어 조치를 바꾸는 데까지 이어집니다. 여기서 AI를 쓴 쪽도 방어 체계를 확인하는 단계와 수정하는 단계가 남아 있습니다. 그림에는 단계마다 몇 시간이 걸렸는지 알 수 있는 눈금이 없습니다. 그래서 막대 길이를 재서 전체 업무 시간이 몇 퍼센트 줄었다고 계산할 수는 없습니다. (출처: [PNNL 연구 소개와 그림 설명](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses))

## 정수장을 어떻게 실험실에 옮겼을까

수돗물을 공급하는 설비는 연구자가 시험하고 싶을 때마다 잠깐씩 멈춰 둘 수가 없습니다. PNNL은 미국 사이버보안·인프라보안국(CISA)과 함께 **Control Environment Laboratory Resource(CELR)**라는 시험 환경을 운영합니다. 실제 산업 현장에서 쓰는 제어 장치와 소프트웨어를 축소한 물리 공정에 연결해 연구와 훈련에 씁니다. 정수 처리 설비는 이곳에서 다루는 여러 모형 중 하나입니다. (출처: [PNNL의 CELR 시설 소개](https://www.pnnl.gov/projects/control-environment-laboratory-resource))

![PNNL이 제공한 공정 모형과 제어 시스템, 앤트로픽이 제공한 Claude Sonnet 4를 연구진이 함께 활용했다]({{site.baseurl}}/img/reviews/2026/anthropic-research-infra/lab.png)

연구진은 2025년 여름 CELR의 정수장 모형에서 Claude Sonnet 4를 사용했습니다. (출처: [실험 환경과 사용 모델](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation) · [공동 연구의 역할 분담](https://www.anthropic.com/research/critical-infrastructure-defense#expanding-public-private-partnerships-for-ai-and-security))
{: .caption}

PNNL 연구진은 Claude가 시험 환경에서 일할 수 있도록 실행 도구를 미리 갖췄습니다. 연구소가 소개한 에이전트의 이름은 **ALOHA**입니다. 앤트로픽은 모델을 제공했고, PNNL은 모형과 도구에 더해 실제 공정이 어떻게 움직이는지 판단할 전문성을 제공했습니다. 다른 기관이 이 결과와 비교하려면 이미 준비돼 있던 설비와 도구부터 살펴봐야 합니다. (출처: [PNNL의 ALOHA 소개](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses) · [앤트로픽이 설명한 협업 방식](https://www.anthropic.com/research/critical-infrastructure-defense#expanding-public-private-partnerships-for-ai-and-security))

## 여러 주와 3시간은 어떻게 비교했을까

PNNL이 소개한 사례는 100단계가 넘는 복잡한 상황을 다뤘습니다. 여기서 100은 한 사례에 포함된 단계 수입니다. 실험을 100번 반복해 평균을 냈다는 의미로 읽으면 표본 크기부터 달라집니다. (출처: [PNNL 발표의 Defense in hours, not weeks 절](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses))

![통상 예상한 여러 주와 AI를 활용한 3시간은 같은 상황을 재구성하는 작업에 대한 PNNL의 비교다]({{site.baseurl}}/img/reviews/2026/anthropic-research-infra/time.png)

여러 주는 통상 걸렸을 것으로 본 기간이고, 3시간은 이 모의실험에서 보고한 재구성 시간입니다. (출처: [앤트로픽이 인용한 PNNL 추정치](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation))
{: .caption}

두 기관의 공개 글에는 같은 과제를 여러 전문가에게 각각 맡겨 잰 시간이나 반복별 편차가 나오지 않습니다. ‘여러 주’가 몇 주인지, 한 주에 실제로 몇 시간을 투입했는지도 알 수 없습니다. 이 자료로는 사람이 들인 총 작업 시간이나 인건비를 얼마나 줄였는지까지 계산하기 어렵습니다. 실제 정수장에서 사고를 발견하고 복구하기까지 걸린 시간도 따로 측정해야 합니다. (출처: [앤트로픽의 시간 비교 범위](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation) · [PNNL 발표](https://www.pnnl.gov/news-media/generative-ai-speeds-cybersecurity-defenses))

## 경보가 울렸는지 다시 확인한다면

연구진이 재현 시간을 줄이려 한 이유 중 하나는 방어 조치를 바꾼 뒤 같은 상황을 다시 시험하기 위해서였습니다. 이때 한 가지 주의할 점이 있습니다. 원문에는 한 번의 실행에서 도구가 예상대로 작동하지 않자 모델이 다른 방법을 택했다는 관찰이 나옵니다. 같은 요청을 했더라도 두 차례에 실제로 일어난 일은 달라질 수 있습니다. (출처: [재시험의 목적과 실행 중 관찰](https://www.anthropic.com/research/critical-infrastructure-defense#using-ai-to-speed-up-adversary-emulation))

처음의 경보 사례로 돌아가 보겠습니다. 제가 방어팀에서 전후 기록을 비교한다면 다음처럼 정리할 것 같습니다. 아래 표는 비교 방법을 설명하기 위한 **가상 기록**입니다.

| 확인할 항목 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 같은 시험 사건이 기록됐나 | 기록됨 | 기록됨 |
| 관제 화면에 경보가 나타났나 | 나타나지 않음 | 나타남 |
| 당직자가 알림을 받았나 | 받지 못함 | 확인 전 |

여기서 확인한 건 관제 화면에 경보가 떴다는 데까지입니다. 당직자에게도 알림이 왔다고 쓰려면 수신 기록이 더 필요합니다. 만약 두 번째 시험에서 첫 줄의 사건 자체가 달랐다면 설정을 바꾼 덕분에 경보가 떴다고 말하기도 어렵겠죠.

그래서 이 사례에서 제가 궁금한 다음 숫자는 **방어 설정을 바꾼 뒤, 같은 조건으로 결과를 다시 확인하기까지 걸린 시간**입니다. 재현이 빨라진 덕분에 그날 바로 경보를 다시 확인할 수 있었는지, 아니면 검토를 기다리느라 며칠이 더 걸렸는지에 따라 보안팀이 다음에 손볼 일도 달라질 테니까요.
