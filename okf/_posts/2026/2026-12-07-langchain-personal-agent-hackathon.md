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

행사 운영방에 발표 장소가 바뀌었다는 공지가 올라왔습니다. 퍼스널 에이전트 타이리는 이전 공지와 캘린더를 대조해 **장소만 바뀌었고 시간은 그대로**라고 알려줍니다. 같은 공지가 다른 채널에 다시 올라오면 조용히 넘어갑니다. 12월 7일 온라인 사전설명회에서 소개한 이 사례가 이번 해커톤의 과제를 잘 보여줍니다. **사용자가 매번 묻기 전에 변화를 알아채고, 필요한 순간에만 다음 행동을 준비하는 에이전트**를 만드는 대회입니다. (출처: [AIFactory 사전설명회 다시보기](https://www.youtube.com/watch?v=YCnjo6rSJq0) · [타이리 예시 34:31](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2071s))

이번 해커톤은 LangChain KR이 주최하고 AIFactory가 주관하며 한빛앤과 Braincrew가 후원합니다. 업무·학습·생활 중에서 한 사람이 반복해서 겪는 문제를 고르고, 핵심 작업에 **LangChain Deep Agents**를 사용합니다. 채널과 화면 형태는 참가팀이 정할 수 있습니다. 공식 설명회는 12월 7일 20시에 열렸고, 작품 제출 마감은 **12월 21일 20시(KST)**입니다. (출처: [대회 공고](https://aifactory.space/ko/competitions/9326) · [사전설명회 안내](https://aifactory.space/ko/task/9328/overview))

![사전설명회에서 공유한 대회 페이지의 제목, 기간과 참가 신청 버튼]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/event.jpg' | relative_url }})

대회 페이지를 열어 참가 신청 위치를 소개하는 장면. [AIFactory, 온라인 사전설명회 07:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=420s)
{: .caption}

다시보기는 대회 규칙과 사전 질문, 타이리 사례와 후속 질의응답 순서로 이어집니다. 이 글은 Apple Speech와 Qwen3-ASR로 전사한 내용을 대조해 장표와 공고에서 이름·숫자를 확인하고, 질의응답은 해당 영상 구간으로 돌아갈 수 있게 정리했습니다. (출처: [규칙 안내 07:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=420s) · [첫 질의응답 20:24](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1224s) · [타이리 소개 29:27](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1767s) · [후반 질의응답 40:35](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2435s))

## 참가 신청부터 작품 제출까지

**AIFactory의 대회 페이지에서 참가 신청을 하고 Luma에서도 등록**해야 합니다. AIFactory는 팀 구성과 작품 제출이 이뤄지는 곳입니다. 두 사람 이상이 함께 만든다면 AIFactory의 팀 기능에 팀원을 등록하고, 병합이나 팀명 변경이 필요하면 **12월 14일 20:00** 전에 마칩니다. 한 팀에서 여러 버전을 제출하면 설명회 안내상 마지막 제출본이 평가 대상입니다. [AIFactory 참가 신청](https://aifactory.space/ko/competitions/9326) · [Luma 등록](https://luma.com/qh5j0yhv) (출처: [최종 제출본 62:45](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3765s))

| 한국 시간 | 일정 |
| --- | --- |
| 12월 7일 14:00 | 커뮤니티 행사 안내에 기재된 개회 |
| 12월 7일 20:00 | 온라인 사전설명회와 AIFactory 플랫폼 대회 기간 시작 |
| 12월 8일~20일 | 구현과 제출물 준비 |
| **12월 14일 20:00** | 팀 병합 및 팀명 변경 마감 |
| **12월 21일 20:00** | 참가 접수 및 작품 제출 마감 |
| 12월 24일 | 심사 결과와 작품별 선정 이유 발표 예정 |
| 12월 마지막 주 | 수상팀 기술 세미나 예정 |

개회 시각은 커뮤니티 행사 안내를, 등록·팀 변경·제출에 적용되는 시각은 AIFactory 플랫폼을 참고했습니다. (출처: [커뮤니티 행사 일정](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2) · [대회 접수 일정](https://aifactory.space/ko/competitions/9326))

사전설명회에서는 기술 세미나를 **12월 30일, 모두의연구소 강남캠퍼스**에서 열 계획이라고 안내했습니다. 확인 시점의 대회 공고와 Luma에는 여전히 12월 마지막 주로 표시돼 있어, 참석 일정은 후속 공지로 확인할 사항입니다. (출처: [세미나 예고 12:05](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=725s) · [AIFactory 일정](https://aifactory.space/ko/competitions/9326) · [Luma 일정](https://luma.com/qh5j0yhv))

## 무엇을 구현해야 하나

Deep Agents는 LangChain과 LangGraph 위에서 여러 단계의 작업을 수행하도록 계획, 도구 호출, 작업 맥락 관리를 묶은 에이전트 하네스입니다. 이번 대회에서는 사용자가 정한 문제를 처리하는 핵심 흐름에 이 하네스를 씁니다. (출처: [LangChain Deep Agents 문서](https://docs.langchain.com/oss/python/deepagents/overview))

공고의 최소 범위는 사용자, 입력, 판단, 결과, 통제, 기록으로 나뉩니다. 대상 사용자와 목표, 선호를 정한 뒤 일정 변경이나 파일 도착 같은 이벤트를 하나 이상 받습니다. 실시간 서비스 연동과 로컬 예제 이벤트 재생 모두 허용됩니다. 에이전트는 읽기 도구를 하나 이상 써서 원문이나 직전 상태를 확인하고, Deep Agents를 통해 사용자가 바로 쓸 수 있는 결과를 준비합니다. 외부에 영향을 주는 작업은 사용자 승인 뒤 실행하고, 입력·근거·도구 호출·최종 행동 또는 보류 이유를 기록합니다. (출처: [공식 최소 구현 범위](https://aifactory.space/ko/competitions/9326))

![사용자, 입력, 판단, 결과, 통제, 기록을 나열한 최소 구현 범위]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/requirements.jpg' | relative_url }})

실시간 연동과 로컬 이벤트 재생을 모두 인정하고, 외부 행동에는 승인을 요구합니다. [AIFactory, 온라인 사전설명회 16:01](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=961s)
{: .caption}

일정 비서를 만든다고 하면 입력은 장소 변경 이벤트 하나로 시작할 수 있습니다. 에이전트는 기존 일정과 공지를 읽고, 사용자가 정해 둔 출발지와 이동 여유 시간을 반영해 새 출발 시각을 적은 일정표를 만듭니다. 같은 변경이 다시 들어오면 알림을 보류하고, 실제 일정 수정 기능을 붙였다면 사용자가 받아들인 뒤에만 변경합니다. 같은 예제 데이터로 정상 작동과 침묵, 승인 거절을 각각 재현할 수 있습니다.

대회 안내에서 든 예는 네 가지입니다. 업무 비서는 수정 견적의 금액이 사용자의 결재 한도를 넘었을 때 승인 요청을 준비합니다. 학습 코치는 같은 개념을 다시 틀렸을 때 설명 방식을 바꿉니다. 기회 탐색 비서는 마감이 가까워도 사용자 자격과 맞지 않으면 추천을 건너뜁니다. 생활 일정 비서는 장소가 바뀌어 기존 동선으로 도착하기 어려워졌을 때 대안을 준비합니다. 주제마다 **무슨 변화가 생겼고, 그 변화가 이 사용자에게 왜 중요한지**를 보여주는 구조는 같습니다. (출처: [공식 주제 예시](https://aifactory.space/ko/competitions/9326))

## 심사에서 보는 것과 제출물

별도 본선 발표 없이 제출본을 평가한 뒤 수상 후보의 핵심 장면을 재현해 검증합니다. 실제 유용성과 판단 정확성이 합쳐서 **55점**입니다. 도움이 되는 상황에서 결과물을 내는지와, 이미 처리했거나 앞서 알린 사건을 걸러내는지를 함께 봅니다. 서브에이전트 수, 연동 채널 수, 화면의 화려함에 별도 가점을 두지 않습니다. (출처: [대회 심사 기준](https://aifactory.space/ko/competitions/9326))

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

| 제출물 | 챙길 내용 |
| --- | --- |
| **설명서 10쪽 이내** | 작품명과 팀명, 대상 사용자가 겪는 문제, 사용 전후의 차이, Deep Agents가 맡은 단계, 기존 자산과 새로 구현한 범위, 알려진 한계 |
| **데모 영상 3분 이내** | 사용자와 문제 → 정상 작동 → 중복·정정·거절 중 한 장면 → 사용자에게 돌아온 결과 |
| **고정 커밋 또는 ZIP** | README, 예제 데이터, 실행 방법. 운영진이 같은 버전과 입력으로 주요 장면을 재현할 수 있게 준비 |
| **핵심 실행 기록 5건 이상** | 정상 처리와 함께 침묵·보류·승인 거절 등을 기록. 입력, 참조 근거, 도구 호출, 최종 행동이나 보류 사유를 확인할 수 있게 남김 |

운영진은 설명서 분량을 10쪽 이내로 안내했고, 저장소의 공개 여부는 참가팀이 선택할 수 있다고 설명했습니다. 재현에 로그인이나 모델 키가 필요하다면 README에 필요한 환경 변수와 설정법을 적습니다. (출처: [공식 제출물 안내](https://aifactory.space/ko/competitions/9326) · [분량과 소스 공개 16:50](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1010s))

![설명서, 영상, 소스와 실행 기록 요건을 보여주는 제출 안내]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/submission.jpg' | relative_url }})

제출물 목록과 작품 준비 일정. [AIFactory, 온라인 사전설명회 17:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1079s)
{: .caption}

## 타이리는 어떤 사건을 알림으로 보내나

타이리(Tyri) 설계 화면은 수집기에서 들어온 사건이 사용자에게 알림으로 도착하기까지의 경로를 보여줍니다. Gmail, Slack, Google 캘린더, 카카오톡, 요청함을 확인하고, 변화가 생기면 SQLite 장부를 거쳐 작업 큐로 보냅니다. 스케줄러는 판단에 필요한 최근 대화와 업무 맥락을 모읍니다. 판단 직전에는 원문을 다시 읽어 이미 해결되었거나 뒤집힌 상태인지 확인합니다. 광고나 인사, 요청이 없는 공유처럼 먼저 걸러낼 수 있는 입력도 있습니다. (출처: [타이리 공식 설계 소개](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2))

![타이리에서 외부 채널 다섯 개의 사건이 수집기와 SQLite 장부, 작업 큐, 스케줄러로 이어지는 그림]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-architecture.jpg' | relative_url }})

외부 채널에서 사건을 수집해 장부와 작업 큐에 넣는 타이리 구조도. [AIFactory, 온라인 사전설명회 31:01](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1861s)
{: .caption}

타이리는 수집한 사건을 세 단계에 걸쳐 판단합니다.

1. **변경 수집과 재확인.** 원문을 버전 정보와 함께 저장합니다. 최초 동기화로 들어온 이전 기록은 알리지 않습니다. 판단 직전에 원문을 다시 조회해 이미 처리됐거나 상태가 바뀌었는지 확인합니다. 인사, 단순 공유, 이미 알린 건은 모델 호출 전에 걸러냅니다.
2. **대화 맥락과 모델 선택.** 같은 대화의 최근 **72시간** 내용과 이미 보낸 알림을 함께 봅니다. 그래야 후속 요청을 원래 사안에 합치거나 앞선 알림을 정정할 수 있습니다. 일상적인 변경은 가벼운 모델이 맡고, 첨부·링크·이미지를 검토하거나 첫 판단이 모호한 건은 상위 모델에 맡깁니다.
3. **근거 확인과 발송.** 서버가 인용 근거가 원문·첨부·조회한 페이지에 있는지, 같은 사실을 이미 알렸는지 검사합니다. 중요한 요청과 변경·취소는 바로 알리고, 일상 항목은 하루 세 번 묶습니다. **3일 안의 마감**은 브리핑까지 미루지 않으며 **일정 30분 전**에도 알려줍니다.

이 정책은 타이리 운영 사례입니다. 해커톤에서는 테스트 메일함 하나와 일정 파일 하나로도 같은 사실을 두 번 받아 놓고 중복 여부를 판단하는 장면을 시연할 수 있습니다. 어느 모델을 골랐고 무슨 근거로 알림을 보내거나 보류했는지 남기면, 심사 때 판단을 다시 확인할 수 있습니다. (출처: [타이리 공식 판단 규칙](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2))

![근거와 중복 여부를 검사한 뒤 침묵, 묶음 브리핑 또는 즉시 알림으로 나누는 타이리 흐름도]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-decision.jpg' | relative_url }})

모델의 판단 뒤에 근거·중복·마감 검사를 거쳐 알림 시점을 정합니다. [AIFactory, 온라인 사전설명회 32:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1979s)
{: .caption}

## 예시 화면에서 본 알림, 브리핑, 침묵

발표자는 업무 데이터를 보호하기 위해 별도 설명 화면을 준비했습니다. 실제 운영 사례를 바탕으로 이름과 금액 등을 바꾼 예시입니다. 제안서 검토 요청을 받은 경우, 첨부와 이전 메일을 함께 읽어 기존 합의와 달라진 페이지를 짚고 회신 초안을 준비합니다. 일정이 바뀐 경우에는 이전 공지·캘린더와 비교해 바뀐 장소를 알려주고, 관련 지도 링크를 붙입니다. 화면에서 어떤 근거를 읽었고 사용자에게 어떤 결과를 내놓는지 확인할 수 있습니다. (출처: [예시 화면 소개 44:39](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2679s))

![문서의 우선 검토 페이지를 알려주는 예시와 행사장 변경 알림 예시]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-examples.jpg' | relative_url }})

왼쪽은 첨부 제안서 검토, 오른쪽은 캘린더와 운영방 공지를 대조한 결과입니다. [AIFactory, 온라인 사전설명회 34:31](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2071s)
{: .caption}

예시 화면의 일정 섹션에는 다음 날 개발자 면접 전에 이력서와 초대 메일에서 질문 후보를 뽑는 장면과, 외부 미팅 장소까지 걸리는 시간에 여유 시간을 더해 출발 시각을 제시하는 장면이 나옵니다. 사용자가 직접 물으면 서명이나 자료 제출을 기다리는 요청을 모아 보여주기도 합니다. 같은 공지를 다시 보거나 회신을 이미 마친 건에는 먼저 말하지 않습니다. 메일·카카오톡은 초안을 준비하는 범위로 두고, 결재나 캘린더 수정은 타이리의 자동 실행에서 제외했습니다. (출처: [일정 예시 37:00](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2220s) · [타이리 안전장치](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2))

![타이리가 알리지 않는 사건과 수행하지 않는 외부 작업을 보여주는 패널]({{ '/img/reviews/2026/langchain-personal-agent-hackathon/tyri-silence.jpg' | relative_url }})

중복, 이미 완료되거나 취소된 건은 침묵합니다. 외부로 나가는 메일과 카카오톡은 초안까지 준비합니다. [AIFactory, 온라인 사전설명회 39:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2399s)
{: .caption}

타이리는 메일과 채팅, 첨부 속 문구를 읽을 자료로 취급합니다. 모델이 원문을 찾거나 일정을 확인할 때 쓰는 도구는 읽기 전용입니다. 수집에 실패하거나 정보가 오래되면 확인 가능한 범위를 알리고, 모델 호출 횟수와 입력 크기에는 한도를 둡니다. (출처: [타이리 운영 안전장치](https://aifactory.page/community?event=langchain-personal-agent-hackathon-26h2))

발표자는 타이리가 멋대로 메일을 보냈던 경험을 이야기하며 발송 전에 확인을 받도록 바꿨다고 설명했습니다. Slack에서 담당자에게 문의하는 경우에도 추가 작업을 지시하기보다 확인을 부탁하는 식으로 범위를 좁혔습니다. (출처: [운영 경험 39:16](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2356s))

## 사전설명회 질의응답

운영진 답변은 질문을 찾기 쉽도록 주제별로 묶었습니다. 모델 사용량 기재, 타이리 자료 공개, 세미나 장소처럼 후속 안내가 필요한 내용은 설명회 당시 답변을 기준으로 적었습니다. (출처: [공식 공고](https://aifactory.space/ko/competitions/9326) · [질의응답 시작 20:24](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1224s))

### 참가 신청과 팀 등록

| 질문 | 설명회 답변 |
| --- | --- |
| 다시보기를 볼 수 있나요? | 녹화본을 공개한다고 안내했습니다. [다시보기 안내 20:24](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1224s) |
| Luma에서 신청했는데 AIFactory에도 신청해야 하나요? | 두 곳 모두 등록합니다. Luma는 행사 등록용이고 AIFactory가 대회 운영과 작품 제출의 기준 페이지입니다. [등록 안내 8:53](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=533s) · [Luma 질문 53:32](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3212s) |
| 혼자 나가도 되나요? 팀원은 어디서 구하나요? | 1인 참가와 팀 참가가 모두 가능합니다. AIFactory의 팀 구성 기능을 이용할 수 있습니다. 설명회 당시 별도 Discord 팀 빌딩 채널은 마련돼 있지 않았습니다. [개인·팀 참가 26:58](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1618s) · [Discord 질문 28:22](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1702s) |
| 제출물에 이름을 적으면 팀 등록이 되나요? 여러 팀에 들어갈 수 있나요? | AIFactory에서 팀으로 등록합니다. 다른 팀에 중복 가입할 수 없고, 상금이 지급되면 팀장에게 지급된다고 안내했습니다. [팀 등록·중복 가입 67:20](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=4040s) |
| 비개발자도 혼자 참가할 수 있나요? 코딩 에이전트를 써도 되나요? | 운영진은 가능하다고 답했습니다. 코딩 에이전트의 도움을 받아도 작품의 핵심 흐름에서 Deep Agents를 사용하는 조건은 적용됩니다. [비개발자 참가 62:59](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3779s) |
| 문의 게시판이 안 열리면 어디서 확인하나요? | 운영진은 AIFactory의 문의·토론을 안내했고, 방송 중 참가자에게도 탭이 보이지 않는 경우를 확인해 점검과 후속 안내를 예고했습니다. [문의처 55:25](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3325s) · [접근 상태 점검 65:17](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3917s) |

### 구현과 데이터

| 질문 | 설명회 답변 |
| --- | --- |
| Deep Agents 외에 LLM 선택에 제한이 있나요? | 핵심 작업에는 Deep Agents를 사용합니다. 모델 호출에는 별도 제한을 두지 않으며, 로컬 모델과 상위 모델을 모두 사용할 수 있다고 답했습니다. [모델 제한 20:36](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1236s) |
| 오픈소스나 상용 도구를 써도 되나요? | 사용할 수 있다고 안내했습니다. 제출물에는 기존 자산과 직접 구현한 범위를 표시하고, 사용하는 자산의 라이선스 조건을 따릅니다. [라이선스 질문 22:29](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1349s) · [공식 제출 요건](https://aifactory.space/ko/competitions/9326) |
| 이미 출시된 에이전트와 역할이 비슷하면 불리한가요? | 특정 사용자의 맥락에서 어디까지 도울 수 있는지를 보여달라는 답변이 나왔습니다. 후반에도 한 사람에게 꼭 필요한 일을 제대로 해결하는 데 가치를 뒀습니다. 운영진은 흩어진 영양성분을 모아 노령묘에게 맞는 사료를 찾는 도구를 예로 들었습니다. [기존 서비스와 유사한 아이디어 24:58](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1498s) · [한 사용자에 집중한 사례 40:52](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2452s) |
| 저가 모델로 여러 작업을 맡겨도 될까요? | 운영 사례에서 가벼운 판단에는 낮은 비용의 모델을 쓰고, 깊은 검토가 필요한 건은 상위 모델에 넘겼습니다. 발표자는 운영 비용을 줄이는 방법으로 이런 라우팅과 도구 범위 설정을 설명했습니다. [모델 비용 47:13](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2833s) · [저가 모델 질문 51:27](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3087s) |
| 타이리의 설계 자료가 공유되나요? | 설계와 동작 예시 자료는 기술 세미나에서 공유하겠다고 답했습니다. [자료 공유 46:25](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2785s) |
| 타이리를 만드는 데 얼마나 걸렸나요? | 발표자는 초기 형태를 만드는 일과 사용자의 업무에 맞춰 다듬는 일을 구분했습니다. 기본 형태는 하루 만에도 만들 수 있지만 타이리의 동작은 실제로 쓰면서 계속 수정 중이라고 설명했습니다. [구축 기간 48:46](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2926s) |
| 내 계정과 개인정보를 연결하는 비서는 보안도 평가하나요? | 자기 계정으로 쓰는 비서도 사용자 데이터를 어떻게 보호할지 고민해야 한다고 답했습니다. 공식 채점에서는 근거 추적과 거절·취소 반영을 통제·추적 항목에서 봅니다. [개인정보 질문 55:49](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3349s) · [심사표](https://aifactory.space/ko/competitions/9326) |
| 개인용으로 외부 사이트의 데이터를 수집해도 되나요? | 대상 사이트의 정책을 확인하고 필요한 경우 운영자에게 수집 허용 범위를 문의하는 방향을 제시했습니다. [웹 수집 질문 59:07](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3547s) |

### 제출, 평가와 시상

| 질문 | 설명회 답변 |
| --- | --- |
| API 키를 같이 제출해야 하나요? 운영진이 실행해 보나요? | 유효한 키를 제출본에서 빼고, 운영진이 검증할 때 자기 키를 넣어 구동할 수 있게 합니다. 영상과 제출본을 평가하고, 필요하면 핵심 장면을 다시 실행한다고 설명했습니다. 공식 공고는 수상 후보를 대상으로 재현 검증을 한다고 적고 있습니다. [API 키와 재현 22:43](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1363s) · [공식 심사 방식](https://aifactory.space/ko/competitions/9326) |
| 배포 링크를 함께 내도 되나요? 저장소는 공개해야 하나요? | 배포 링크를 함께 제출할 수 있습니다. 공개 저장소의 고정 커밋이나 검증용 ZIP을 준비하고, README와 재현용 예제 데이터도 같이 냅니다. [배포 링크·비공개 소스 24:23](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1463s) |
| GUI가 없고 터미널에서만 동작하면 데모는 어떻게 하나요? | 공고는 화면 형태를 자유로 두고 있습니다. 설명회에서는 터미널 수준의 화면으로 보여줄 경우를 함께 논의했고, 기술 스택과 동작 범위를 적을 설명 자료 예시를 추가로 안내하겠다고 답했습니다. [데모 화면 질문 27:33](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1653s) · [공식 대회 주제](https://aifactory.space/ko/competitions/9326) |
| 토큰이나 비용도 심사하나요? 사용량을 누가 확인하나요? | 운영진은 참가자가 자신의 실행 비용과 토큰 사용량을 직접 재서 알려 달라고 했습니다. 제출한 수치는 참고할 계획이라고 답했고, 공개된 100점 심사표는 그대로 적용합니다. 상세 기재 방식은 후속 제출 양식에서 확인할 사항입니다. [사용량 논의 44:10](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2650s) · [참가자 측정 49:21](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=2961s) · [심사 반영 51:07](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3067s) |
| 개인용 비서의 차별성은 어떤 기준으로 보나요? | 운영진은 특정 사용자의 필요를 얼마나 깊게 해결했는지 보겠다고 설명했습니다. 평가에는 공개된 심사표를 전달해 심사위원이 그 기준으로 판단합니다. [차별성 질문 52:20](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3140s) |
| 한 팀이 여러 번 제출하면 어떤 작품을 평가하나요? | 한 팀에 한 작품을 평가하며, 여러 번 제출했으면 마지막 제출 번호를 기준으로 본다고 답했습니다. [마지막 제출본 62:45](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=3765s) |
| 상금과 크레딧은 확정됐나요? | 대상·최우수상·우수상 각 1팀을 시상합니다. 설명회에서 LangChain 크레딧 2,000달러 상당을 확보할 경우 5:3:2로 나누는 안과, 확보하지 못할 경우 AIFactory가 현금 약 100만 원을 같은 비율로 나누는 안을 언급했습니다. 공고의 총상금은 확인 시점에 미정입니다. [시상 질문 23:37](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=1417s) · [공식 시상 안내](https://aifactory.space/ko/competitions/9326) |

## 참가 전에 준비해 볼 실행 기록 다섯 건

제가 일정 비서로 참가한다면, 행사 장소 변경을 담은 공지 하나와 변경 전 캘린더부터 준비할 것 같습니다. 가상의 일정과 출발지로 재현용 데이터를 만들고, 같은 변경을 다시 넣거나 사용자 선호를 바꿔 결과가 달라지는 장면까지 보여주는 식입니다. 아래는 대회 제출 요건을 작품에 적용한 예시입니다. (출처: [최소 구현·제출 요건](https://aifactory.space/ko/competitions/9326))

| 재현할 상황 | 기대 결과와 남길 기록 |
| --- | --- |
| 장소가 실제로 바뀐다 | 변경 전 일정과 새 공지를 조회합니다. 바뀐 장소와 출발 시각을 제시하고, 어떤 문서에서 확인했는지 남깁니다. |
| 같은 사실이 다른 채널에 다시 올라온다 | 기존 알림과 같은 변경으로 판단해 조용히 넘어갑니다. 동일하다고 본 근거를 기록합니다. |
| 후속 공지에서 장소가 다시 정정된다 | 최신 원문을 확인하고 앞선 제안을 갱신합니다. 어느 공지를 대신했는지 보여줍니다. |
| 외부 일정 수정 요청을 사용자가 거절한다 | 일정은 바뀌지 않습니다. 거절과 변경 전후 상태를 기록합니다. |
| 사용자의 이동 여유 시간을 바꾼다 | 같은 공지를 사용해도 새 선호에 맞춰 출발 시각이 달라집니다. 사용한 선호 값을 기록합니다. |

3분 영상에는 첫 번째 장면과 중복 또는 거절 장면을 넣고, 나머지는 실행 기록으로 보여줄 수 있습니다. README에서 새 환경으로 실행한 뒤 같은 데이터로 재현되는지 먼저 확인하면 고정 커밋이나 ZIP을 준비할 때 빠진 파일을 찾기 쉽습니다.

설명회 마무리에서 운영진은 참가자가 각자 무엇을 만들고 어디까지 구현했는지 서로 공유하는 기술 교류를 대회 취지로 꼽았습니다. 제출물이 보여줘야 할 것도 결국 한 사람이 반복해서 겪던 일과, 그 일을 에이전트에 맡겼을 때 달라진 결과입니다. (출처: [마무리 69:27](https://www.youtube.com/watch?v=YCnjo6rSJq0&t=4167s))
