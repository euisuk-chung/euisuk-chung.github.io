---
type: "Conference Recap"
title: "2026 LangChain Personal Agent Hackathon 사전설명회 — 언제 먼저 움직이는 에이전트를 만들까"
description: "랭체인코리아 해커톤의 최소 구현 범위, 심사와 제출 요건, 타이리의 알림 판단 구조를 사전설명회 장면과 함께 정리합니다."
date: "2026-12-07"
tags:
  - "Conference"
  - "AI Agent"
  - "LangChain"
generated:
  by: "human:euisuk-chung"
  at: "2026-12-07T22:20:00+09:00"
sources:
  - id: "youtube:YCnjo6rSJq0"
    resource: "https://www.youtube.com/watch?v=YCnjo6rSJq0"
    title: "「2026 LangChain Personal Agent Hackathon」 온라인 사전설명회"
  - id: "aifactory:9326"
    resource: "https://aifactory.space/ko/competitions/9326"
    title: "2026 LangChain Personal Agent Hackathon 공식 공고"
  - id: "aifactory:9328"
    resource: "https://aifactory.space/ko/task/9328/overview"
    title: "LangChain KR 사전설명회 안내"
  - id: "aifactory:tyri"
    resource: "https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2"
    title: "행사 소개와 타이리 퍼스널 에이전트 설계"
  - id: "langchain:deep-agents-overview"
    resource: "https://docs.langchain.com/oss/python/deepagents/overview"
    title: "Deep Agents 개요"
  - id: "luma:qh5j0yhv"
    resource: "https://luma.com/qh5j0yhv"
    title: "LangChain Korea Hackathon 참가 등록"
status: "stable"
year: "2026"
---

행사 운영방에 발표 장소가 바뀌었다는 공지가 올라왔습니다. 퍼스널 에이전트 타이리는 이전 공지와 캘린더를 대조해 **장소만 바뀌었고 시간은 그대로**라고 알려줍니다. 같은 공지가 다른 채널에 다시 올라오면 조용히 넘어갑니다. 12월 7일 온라인 사전설명회에서 소개한 이 사례가 이번 해커톤의 과제를 잘 보여줍니다. **사용자가 매번 묻기 전에 변화를 알아채고, 필요한 순간에만 다음 행동을 준비하는 에이전트**를 만드는 대회입니다. [AIFactory 사전설명회 다시보기](https://www.youtube.com/watch?v=YCnjo6rSJq0) · [타이리 예시 34:31](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2071s)

이번 해커톤은 LangChain KR이 주최하고 AIFactory가 주관하며 한빛앤과 Braincrew가 후원합니다. 업무·학습·생활 중에서 한 사람이 반복해서 겪는 문제를 고르고, 핵심 작업에 **LangChain Deep Agents**를 사용합니다. 채널과 화면 형태는 참가팀이 정할 수 있습니다. 공식 설명회는 12월 7일 20시에 열렸고, 작품 제출 마감은 **12월 21일 20시(KST)**입니다. [대회 공고](https://aifactory.space/ko/competitions/9326) · [사전설명회 안내](https://aifactory.space/ko/task/9328/overview)

![사전설명회에서 공유한 대회 페이지의 제목, 기간과 참가 신청 버튼]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/event.jpg' | relative_url }})

대회 페이지를 열어 참가 신청 위치를 소개하는 장면. [AIFactory, 온라인 사전설명회 07:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=420s)
{: .caption}

다시보기는 대회 안내와 참가 질문을 먼저 다룬 뒤, 타이리의 구조도와 사례 화면으로 넘어갑니다. 후반에는 모델 비용, 제출 증빙, 개인정보를 놓고 질문을 받았습니다. [대회 안내 07:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=420s) · [타이리 소개 29:27](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1767s) · [후반 질의응답 51:07](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3067s)

## 무엇을 구현해야 하나

Deep Agents는 LangChain과 LangGraph 위에서 여러 단계의 작업을 수행하도록 계획, 도구 호출, 작업 맥락 관리를 묶은 에이전트 하네스입니다. 이번 대회에서는 사용자가 정한 문제를 처리하는 핵심 흐름에 이 하네스를 씁니다. [LangChain Deep Agents 문서](https://docs.langchain.com/oss/python/deepagents/overview)

공고의 최소 범위는 사용자, 입력, 판단, 결과, 통제, 기록으로 나뉩니다. 대상 사용자와 목표, 선호를 정한 뒤 일정 변경이나 파일 도착 같은 이벤트를 하나 이상 받습니다. 실시간 서비스 연동과 로컬 예제 이벤트 재생 모두 허용됩니다. 에이전트는 읽기 도구를 하나 이상 써서 원문이나 직전 상태를 확인하고, Deep Agents를 통해 사용자가 바로 쓸 수 있는 결과를 준비합니다. 외부에 영향을 주는 작업은 사용자 승인 뒤 실행하고, 입력·근거·도구 호출·최종 행동 또는 보류 이유를 기록합니다. [공식 최소 구현 범위](https://aifactory.space/ko/competitions/9326)

![사용자, 입력, 판단, 결과, 통제, 기록을 나열한 최소 구현 범위]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/requirements.jpg' | relative_url }})

실시간 연동과 로컬 이벤트 재생을 모두 인정하고, 외부 행동에는 승인을 요구합니다. [AIFactory, 온라인 사전설명회 16:01](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=961s)
{: .caption}

일정 비서를 만든다고 하면 입력은 장소 변경 이벤트 하나로 시작할 수 있습니다. 에이전트는 기존 일정과 공지를 읽고, 사용자가 정해 둔 출발지와 이동 여유 시간을 반영해 새 출발 시각을 적은 일정표를 만듭니다. 같은 변경이 다시 들어오면 알림을 보류하고, 실제 일정 수정 기능을 붙였다면 사용자가 받아들인 뒤에만 변경합니다. 같은 예제 데이터로 정상 작동과 침묵, 승인 거절을 각각 재현할 수 있습니다.

## 심사에서 보는 것과 제출물

제출본을 평가한 뒤 수상 후보의 핵심 장면을 재현해 검증합니다. 실제 유용성과 판단 정확성이 합쳐서 **55점**입니다. 도움이 되는 상황에서 결과물을 내는지와, 이미 처리했거나 앞서 알린 사건을 걸러내는지를 함께 봅니다. [대회 심사 기준](https://aifactory.space/ko/competitions/9326)

| 평가 항목 | 배점 | 제출본에서 보여줄 내용 |
| --- | ---: | --- |
| 실제 유용성 | 30 | 사용자의 반복 작업 하나를 줄이고 바로 쓸 결과를 남긴다. |
| 판단 정확성 | 25 | 중요한 변경에는 반응하고 중복·해결 건은 걸러낸다. |
| 작업 완수 | 20 | Deep Agents가 조회부터 산출물까지 처리하며, 핵심 장면을 다시 실행할 수 있다. |
| 개인화 | 15 | 목표·선호·이력 중 하나를 바꿨을 때 판단이나 결과가 달라진다. |
| 통제·추적 | 10 | 판단 근거와 실제 실행을 확인할 수 있고 거절·취소가 반영된다. |

![유용성 30점부터 통제·추적 10점까지 다섯 항목이 보이는 심사표]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/judging.jpg' | relative_url }})

사전설명회 화면에 나온 100점 심사표. [AIFactory, 온라인 사전설명회 16:41](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1001s)
{: .caption}

제출물은 **10쪽 설명서**, **3분 이내 데모 영상**, **고정 커밋 또는 ZIP**, **핵심 실행 기록 5건 이상**입니다. 영상에서는 사용자의 문제와 정상 작동을 보여주고, 중복·정정·거절 중 한 장면과 그 결과를 담습니다. 재현에 필요한 README·예제 데이터·실행 방법을 제공하고, Deep Agents를 쓴 범위, 재사용한 자산과 새로 만든 부분, 알려진 한계를 명시합니다. [공식 제출물 안내](https://aifactory.space/ko/competitions/9326)

![설명서, 영상, 소스와 실행 기록 요건을 보여주는 제출 안내]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/submission.jpg' | relative_url }})

제출물 목록과 작품 준비 일정. [AIFactory, 온라인 사전설명회 17:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1079s)
{: .caption}

## 타이리는 어떤 사건을 알림으로 보내나

타이리(Tyri) 설계 화면은 수집기에서 들어온 사건이 사용자에게 알림으로 도착하기까지의 경로를 보여줍니다. Gmail, Slack, Google 캘린더, 카카오톡, 요청함을 확인하고, 변화가 생기면 SQLite 장부를 거쳐 작업 큐로 보냅니다. 스케줄러는 판단에 필요한 최근 대화와 업무 맥락을 모읍니다. 판단 직전에는 원문을 다시 읽어 이미 해결되었거나 뒤집힌 상태인지 확인합니다. 광고나 인사, 요청이 없는 공유처럼 먼저 걸러낼 수 있는 입력도 있습니다. [타이리 공식 설계 소개](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2)

![타이리에서 외부 채널 다섯 개의 사건이 수집기와 SQLite 장부, 작업 큐, 스케줄러로 이어지는 그림]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-architecture.jpg' | relative_url }})

외부 채널에서 사건을 수집해 장부와 작업 큐에 넣는 타이리 구조도. [AIFactory, 온라인 사전설명회 31:01](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1861s)
{: .caption}

모델은 알릴 만한 일인지와 중요도, 추가 검토가 필요한지 제안합니다. 애매하거나 더 깊이 검토해야 하는 건은 상위 모델로 넘깁니다. 서버는 모델이 제시한 인용이 실제로 원문·첨부·읽은 웹페이지에 있는지 확인하고, 이전 알림과 내용이 같은지도 검사합니다. 근거가 부족하거나 중복이면 침묵을 기록합니다. 평상시 알림은 하루 세 번 브리핑으로 묶고, 가까운 마감이나 중요한 변화는 바로 보냅니다. [타이리 공식 판단 규칙](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2)

![근거와 중복 여부를 검사한 뒤 침묵, 묶음 브리핑 또는 즉시 알림으로 나누는 타이리 흐름도]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-decision.jpg' | relative_url }})

모델의 판단 뒤에 근거·중복·마감 검사를 거쳐 알림 시점을 정합니다. [AIFactory, 온라인 사전설명회 32:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1979s)
{: .caption}

## 예시 화면에서 본 알림, 브리핑, 침묵

발표자는 업무 데이터를 보호하기 위해 별도 설명 화면을 준비했습니다. 실제 운영 사례를 바탕으로 이름과 금액 등을 바꾼 예시입니다. 제안서 검토 요청을 받은 경우, 첨부와 이전 메일을 함께 읽어 기존 합의와 달라진 페이지를 짚고 회신 초안을 준비합니다. 일정이 바뀐 경우에는 이전 공지·캘린더와 비교해 바뀐 장소를 알려주고, 관련 지도 링크를 붙입니다. 화면에서 어떤 근거를 읽었고 사용자에게 어떤 결과를 내놓는지 확인할 수 있습니다. [예시 화면 소개 44:39](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2679s)

![문서의 우선 검토 페이지를 알려주는 예시와 행사장 변경 알림 예시]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-examples.jpg' | relative_url }})

왼쪽은 첨부 제안서 검토, 오른쪽은 캘린더와 운영방 공지를 대조한 결과입니다. [AIFactory, 온라인 사전설명회 34:31](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2071s)
{: .caption}

예시 화면의 일정 섹션에는 다음 날 개발자 면접 전에 이력서와 초대 메일에서 질문 후보를 뽑는 장면과, 외부 미팅 장소까지 걸리는 시간에 여유 시간을 더해 출발 시각을 제시하는 장면이 나옵니다. 사용자가 직접 물으면 서명이나 자료 제출을 기다리는 요청을 모아 보여주기도 합니다. 같은 공지를 다시 보거나 회신을 이미 마친 건에는 먼저 말하지 않습니다. 메일·카카오톡은 초안을 준비하는 범위로 두고, 결재나 캘린더 수정은 타이리의 자동 실행에서 제외했습니다. [일정 예시 37:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2220s) · [타이리 안전장치](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2)

![타이리가 알리지 않는 사건과 수행하지 않는 외부 작업을 보여주는 패널]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-silence.jpg' | relative_url }})

중복, 이미 완료되거나 취소된 건은 침묵합니다. 외부로 나가는 메일과 카카오톡은 초안까지 준비합니다. [AIFactory, 온라인 사전설명회 39:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2399s)
{: .caption}

발표자는 타이리가 멋대로 메일을 보냈던 경험을 이야기하며 발송 전에 확인을 받도록 바꿨다고 설명했습니다. Slack에서 담당자에게 문의하는 경우에도 추가 작업을 지시하기보다 확인을 부탁하는 식으로 범위를 좁혔습니다. [운영 경험 39:16](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2356s)

## 질의응답에서 나온 모델 비용과 참가 조건

- **LLM 선택**. 핵심 작업에는 Deep Agents를 사용합니다. 설명회에서는 로컬 LLM과 상위 모델 모두 활용할 수 있다고 답했습니다. [모델 선택 21:14](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1274s)
- **API 키와 소스 제출**. 제출본에서 유효한 API 키를 빼고 운영진이 키를 넣어 재현할 수 있게 준비합니다. 배포 링크를 함께 낼 수 있고, 소스 공개가 어렵다면 검증용 ZIP으로 제출할 수 있다고 안내했습니다. [API 키 22:46](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1366s) · [배포와 ZIP 24:23](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1463s)
- **팀 구성**. 팀을 꾸려 참가할 수 있고 AIFactory에서 팀원을 찾을 수 있다고 안내했습니다. 기존 제품과 역할이 비슷한 아이디어는 특정 사용자의 상황에서 어디까지 도와줄 수 있는지 보여달라는 답변이 나왔습니다. [기존 제품과 비슷한 아이디어 24:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1499s) · [팀 구성 26:57](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1617s)
- **토큰 사용량**. 타이리 화면에서는 최근 24시간 호출과 추정 비용을 함께 보여줬습니다. 질의응답에서 운영진은 제출한 토큰 사용량을 참고하며 수치 자체로 탈락을 가르지 않는다고 답했습니다. 운영 사례에서는 가벼운 판단에 낮은 비용의 모델을 먼저 쓰고, 더 깊이 확인할 일이 있을 때 상위 모델을 호출했습니다. [사용량 화면 46:02](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2762s) · [비용 질의응답 51:07](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3067s)
- **개인 데이터와 외부 사이트**. 운영진은 개인용 에이전트에서도 자기 데이터를 보호할 정책을 세우는 게 중요하다고 했습니다. 웹 수집은 대상 사이트 정책을 따르고 필요한 경우 사이트 운영자에게 먼저 문의하는 방향을 제시했습니다. [개인정보 질문 55:49](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3349s) · [웹 수집 질문 59:07](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3547s)
- **최종 제출과 팀 등록**. 한 팀에서 여러 번 제출하면 마지막 제출본을 평가한다고 안내했습니다. 팀은 AIFactory의 팀 구성 기능에서 등록하며 여러 팀에 중복 가입할 수 없습니다. [최종 제출 62:45](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3765s) · [팀 등록 68:15](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=4095s)

## 참가 일정과 등록

| 한국 시간 | 일정 |
| --- | --- |
| 12월 7일 20:00 | 온라인 개회 및 사전설명회 |
| 12월 8일~20일 | 구현과 제출물 준비 |
| 12월 14일 20:00 | 팀 병합 및 팀명 변경 마감 |
| 12월 21일 20:00 | 참가 접수 및 작품 제출 마감 |
| 12월 24일 | 심사 결과와 선정 이유 발표 예정 |
| 12월 마지막 주 | 수상팀 기술 세미나 예정 |

참가 신청은 **AIFactory와 Luma 양쪽**에서 완료해야 합니다. 대상·최우수상·우수상 각 1팀을 시상합니다. 설명회에서 크레딧을 확보했을 때의 배분안과 대체 상금안을 언급했고, 공식 공고의 상금·크레딧은 설명회 당일 기준 미확정입니다. [시상 질의응답 23:37](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1417s) · [AIFactory 대회 페이지](https://aifactory.space/ko/competitions/9326) · [Luma 등록](https://luma.com/qh5j0yhv)

## 데모에서 남겨야 할 두 장면

운영진은 마무리에서 참가자가 각자 무엇을 만들고 어디까지 구현했는지 서로 공유하는 기술 교류를 대회 취지로 꼽았습니다. [마무리 69:27](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=4167s)

이번 설명회를 보고 데모를 준비한다면, 같은 사건을 두 번 넣어볼 것 같습니다. 처음에는 이전 상태와 달라진 사실을 찾아 사용자에게 도움이 되는 결과를 만듭니다. 두 번째에는 같은 사실임을 확인한 뒤 침묵하고 그 이유를 실행 기록에 남깁니다. 여기에 사용자가 외부 작업을 거절한 기록까지 있으면, 에이전트가 언제 움직이고 언제 멈추는지 데모만으로도 확인할 수 있습니다.
