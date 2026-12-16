---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.08.21) AI와 핵확산 위험, 연구 결과는 어디까지 공유할까?"
description: "앤트로픽의 핵확산 위험 연구와 프런티어 모델 포럼의 협약을 함께 읽고, 공개한 시험 결과와 회원사끼리 공유하기로 한 정보의 범위를 구분한다."
date: "2025-08-21"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/nuclear-safeguards-for-ai"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T03:42:50+09:00"
sources:
  - id: "article-frt-nuclear-safeguards"
    resource: "https://www.anthropic.com/research/nuclear-safeguards-for-ai"
    title: "Developing nuclear safeguards for AI"
    last_modified: "2026-10-23T20:56:38Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-governance/cover.jpg"
---

앤트로픽의 핵확산 위험 연구 글에는 각주가 딱 하나 있다. 아마존, 앤트로픽, 구글, 메타, 마이크로소프트, 오픈AI. 여섯 회사가 정보 공유 협약에 서명했다고 한다. 그러면 이 회사들이 클로드를 평가할 때 쓴 자료를 다 받아 봤다는 얘기일까? (출처: [Anthropic Research 원문](https://www.anthropic.com/research/nuclear-safeguards-for-ai) · [각주 1](https://www.anthropic.com/research/nuclear-safeguards-for-ai#footnote-1))

각주가 붙은 문장으로 돌아가 보자. 앤트로픽은 **프런티어 모델 포럼(Frontier Model Forum, FMF)에 이번 연구에서 쓴 접근법을 공유하겠다**고 썼다. 다른 회사가 비슷한 연구를 할 때 참고할 수 있도록 하겠다는 취지다. 이 문장에서 앞으로 공유할 대상은 포럼이고, 협약에 이미 서명한 주체는 회원사들이다. (출처: [업계와의 공유 계획](https://www.anthropic.com/research/nuclear-safeguards-for-ai#sharing-with-industry) · [포럼의 협약 발표](https://www.frontiermodelforum.org/updates/fmf-announces-first-of-its-kind-information-sharing-agreement/))

## 양쪽이 각자 지켜야 했던 정보

앤트로픽은 클로드가 핵확산 위험에 미칠 영향을 평가하려고 미국 에너지부 산하 국가핵안보청(NNSA)과 협력했다. 에너지부 국립연구소들도 공동 연구에 참여했다. 한쪽에는 원자력 분야의 전문 지식이 있었고 다른 쪽에는 클로드를 개발하고 운영한 경험이 있었다. (출처: [연구 배경과 참여 기관](https://www.anthropic.com/research/nuclear-safeguards-for-ai))

![미국 국가핵안보청의 기밀 유지와 앤트로픽의 이용자 데이터 보호를 나란히 그린 그림]({{site.baseurl}}/img/reviews/2025/anthropic-research-governance/roles.png)

국가핵안보청은 기밀을, 앤트로픽은 이용자 데이터를 보호해야 했다. (출처: [공동 연구의 제약](https://www.anthropic.com/research/nuclear-safeguards-for-ai#what-we-built))
{: .caption}

앤트로픽이 가장 어려웠다고 꼽은 대목은 두 조직이 정보를 주고받는 일이었다. 같은 결과를 검토하려면 서로 무슨 근거로 결론을 내렸는지 알아야 한다. 그렇다고 정부 기관이 가진 기밀이나 서비스 이용자가 나눈 대화를 상대방에게 그대로 건넬 수는 없다. 그래서 발표문에 나온 숫자를 읽을 때도 먼저 어떤 자료로 시험했는지 살펴볼 필요가 있다. (출처: [연구진이 설명한 정보 공유 제약](https://www.anthropic.com/research/nuclear-safeguards-for-ai#what-we-built))

## 96%와 96.2%는 같은 시험에서 나왔다

발표 첫머리에는 정확도가 96%라고 쓰여 있다. 그런데 그림 2를 설명하는 단락에는 96.2%가 나온다. 그 사이에 성능이 0.2%포인트 오른 걸까? (출처: [발표 도입부](https://www.anthropic.com/research/nuclear-safeguards-for-ai) · [그림 2와 평가 결과](https://www.anthropic.com/research/nuclear-safeguards-for-ai#why-does-this-matter))

![예비 시험의 전체 정확도 96.2%를 정수로 반올림하면 도입부의 96%와 일치한다]({{site.baseurl}}/img/reviews/2025/anthropic-research-governance/evidence.png)

본문의 96.2%를 소수점 첫째 자리에서 반올림하면 96%다. (출처: [그림 2에 관한 설명](https://www.anthropic.com/research/nuclear-safeguards-for-ai#why-does-this-matter))
{: .caption}

두 숫자 모두 연구진이 시험용으로 만든 **합성 데이터**에서 얻은 결과다. 분모는 예비 시험에 들어간 전체 항목 수이고, 분자는 그중 판정이 정답과 일치한 항목 수다. 한 사람이 시험 점수를 소수점까지 적고 다른 사람이 정수로 적은 셈이다. (출처: [예비 시험 전체 정확도](https://www.anthropic.com/research/nuclear-safeguards-for-ai#why-does-this-matter))

여기서 “실제 핵확산 위험은 얼마나 줄었나?”라고 물으면 답이 달라진다. 위험이 줄어든 정도를 알려면 현실에서 어떤 결과가 얼마나 자주 일어났는지, 무엇을 기준으로 비교했는지부터 정해야 한다. 시험 문제를 얼마나 맞혔는지로는 그 변화를 계산할 수 없다.

## 포럼 출범 때는 네 곳이었는데 왜 각주에는 여섯 곳일까?

각주에 연결된 포럼의 발표를 따라가면 2023년 출범 당시 공동 발표문까지 거슬러 올라간다. 세 문서를 발표한 순서대로 놓아 보자. (출처: [포럼 출범 발표](https://www.frontiermodelforum.org/updates/announcing-the-frontier-model-forum/) · [정보 공유 협약 발표](https://www.frontiermodelforum.org/updates/fmf-announces-first-of-its-kind-information-sharing-agreement/) · [앤트로픽 각주 1](https://www.anthropic.com/research/nuclear-safeguards-for-ai#footnote-1))

| 발표일 | 발표 주체 | 문서에서 확인할 수 있는 내용 |
| --- | --- | --- |
| 2023년 7월 26일 | 앤트로픽·구글·마이크로소프트·오픈AI | 프런티어 모델 포럼 출범 |
| 2025년 3월 28일 | 프런티어 모델 포럼 | 당시 회원사 전원이 정보 공유 협약에 서명 |
| 2025년 8월 21일 | 앤트로픽 | 공동 연구 결과와 포럼에 접근법을 공유할 계획 |

![포럼 출범을 발표한 네 곳과 앤트로픽 각주에 실린 여섯 곳을 회사별로 대조한 표]({{site.baseurl}}/img/reviews/2025/anthropic-research-governance/members.png)

2025년 8월 각주에는 출범을 발표한 네 회사에 아마존과 메타가 더해져 있다. (출처: [포럼 출범 발표](https://www.frontiermodelforum.org/updates/announcing-the-frontier-model-forum/) · [회원사를 적은 각주](https://www.anthropic.com/research/nuclear-safeguards-for-ai#footnote-1))
{: .caption}

두 명단에서 세는 대상이 다르다. 첫 문서에는 포럼을 만든 회사가, 마지막 문서에는 앤트로픽이 당시 회원사로 소개한 회사가 나온다. 출범 때부터 포럼이 내건 목표 중 하나는 업계와 정책 담당자가 AI 안전에 관한 지식을 나누는 일이었다. 그렇다면 협약에 서명한 뒤에는 구체적으로 어떤 정보를 나누기로 했을까? (출처: [출범 당시 목표](https://www.frontiermodelforum.org/updates/announcing-the-frontier-model-forum/) · [앤트로픽의 회원사 명단](https://www.anthropic.com/research/nuclear-safeguards-for-ai#footnote-1))

## 협약에 서명한 회사와 자료를 받은 회사

2025년 3월 포럼은 회원사 전문가와 법률가들이 지난 1년간 자발적으로 나눌 정보의 범위와 법적 보호 방안을 논의했다고 밝혔다. 당시 공유 대상은 회원사로 한정했다. 정보의 범주도 AI의 취약점, 위협, 우려되는 역량 세 가지로 정했다. (출처: [포럼이 밝힌 정보 공유 범위](https://www.frontiermodelforum.org/updates/fmf-announces-first-of-its-kind-information-sharing-agreement/))

가령 세 연구실이 자료를 공유할 수 있도록 협약을 맺었다고 하자. 한 곳이 발표 자료를 만들었고 다른 한 곳에서 잘 받았다는 답장이 왔다. 나머지 한 곳은 답이 없다. 협약에 서명한 연구실은 세 곳이고, 자료를 받았다고 확인해 준 곳은 한 곳이다. 답이 없는 연구실이 자료를 받았는지는 아직 모른다.

처음 질문으로 돌아가면, 여섯 회사의 이름은 앤트로픽이 어떤 약속을 근거로 업계와 연구 경험을 나누려 했는지 보여 준다. 어느 회사가 어떤 자료를 받았고 실제로 도입했는지는 이 발표에 나오지 않는다. 특히 정부 기밀이나 클로드 이용자의 대화가 회원사에 넘어갔다고 볼 근거는 없다. (출처: [정보 공유에 관한 각주](https://www.anthropic.com/research/nuclear-safeguards-for-ai#footnote-1) · [업계와의 공유 계획](https://www.anthropic.com/research/nuclear-safeguards-for-ai#sharing-with-industry))
