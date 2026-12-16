---
type: "Blog Post"
title: "[Anthropic][Economics] (25.03.27) AI에 맡길까, 함께 고칠까"
description: "Anthropic이 Claude.ai 대화 100만 건을 분석한 두 번째 경제 지수 보고서에서 광고 문구 수정과 번역, 학습에 AI를 쓰는 방식이 어떻게 달랐는지 살펴본다."
date: "2025-03-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T10:27:51+09:00"
sources:
  - id: "article-89cfc8c2-965a-4550-a1b5-93e5fb7ddd55"
    resource: "https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7"
    title: "Anthropic Economic Index: Insights from Claude 3.7 Sonnet"
    last_modified: "2026-12-01T13:28:23.563Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-sonnetindex/cover.jpg"
---

“이 문구를 영어로 번역해 줘.”

“첫 문장은 좋은데 마지막이 너무 딱딱해. 동네 서점 입구에 붙일 거라서, 지나가다 한번 들어와 보라는 느낌이면 좋겠어.”

서점의 행사 안내문을 영어로 옮긴다고 해 보자. 첫 답을 받고 바로 인쇄할 수도 있고, 두 번째 요청처럼 마음에 걸리는 부분을 짚어 가며 여러 번 다듬을 수도 있다. 완성된 안내문만 보면 두 경우 모두 번역이다. 그런데 사람이 어디까지 관여했는지 알려면 대화가 어떻게 이어졌는지도 봐야 한다.

Anthropic이 2025년 3월에 발표한 두 번째 경제 지수 보고서에서 특히 재미있었던 부분이다. 사람이 AI의 도움을 받아 일하는 대화는 지난번과 비슷하게 약 57%였다. 그런데 그 안에서 **함께 결과물을 고치는 대화는 줄고, 설명을 들으며 배우는 대화는 늘었다.** 두 변화가 서로 상쇄되니 합계만으로는 알아채기 어렵다. (출처: [두 표본의 대화 유형 비교](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation))

## 대화 100만 건에서 직업을 어떻게 알았을까

연구진은 Claude 3.7 Sonnet 출시 직후 11일 동안 Claude.ai 무료·프로 요금제에서 나온 익명화된 대화 100만 건을 분석했다. 당시 기본 모델이었던 3.7 Sonnet이 표본의 대부분을 차지했다. 한 사람이 여러 번 질문할 수 있으니 100만 명을 조사했다는 뜻은 아니다. (출처: [표본과 분석 기간](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#whats-changed-since-the-launch-of-claude-37-sonnet))

보고서에 등장하는 ‘카피라이터’나 ‘통번역가’라는 이름은 어디서 왔을까? 연구진은 대화 분석 도구 Clio로 각 대화를 미국 노동부의 직업 정보망 O*NET에 등록된 약 1만 7천 개 업무 중 하나에 연결했다. 그런 다음 그 업무가 어느 직업과 관련 있는지 찾아갔다. 서점 주인이 홍보 문구를 써도 대화는 카피라이터 업무에 잡힐 수 있다. 이 분석에서 확인할 수 있는 건 사용자가 무슨 일을 부탁했는지까지다. (출처: [Clio와 O*NET을 이용한 분류](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#whats-changed-since-the-launch-of-claude-37-sonnet))

## 초안을 같이 고치는 일과 오류를 고치는 일

둘 다 몇 번씩 고쳐 달라고 하는데 왜 한쪽은 업무 보완(Augmentation), 다른 쪽은 자동화(Automation)로 분류할까? 아래는 연구진의 다섯 가지 구분을 서점 행사 준비에 적용해 본 예시다. (출처: [첫 보고서의 상호작용 유형 정의](https://www.anthropic.com/news/the-anthropic-economic-index#results))

| 구분 | 대화 유형 | 서점 행사에 적용한 예시 |
| --- | --- | --- |
| 보완 | 함께 수정(Task Iteration) | 첫 문장은 그대로 두고 마지막 문장의 말투만 바꿔 가며 고른다. |
| 보완 | 학습(Learning) | 두 영어 표현이 독자에게 어떻게 다르게 들릴지 묻는다. |
| 보완 | 검토(Validation) | 직접 쓴 영문 안내문에서 빠진 정보가 있는지 확인한다. |
| 자동화 | 직접 위임(Directive) | 안내문 전체를 번역해 달라고 하고 결과를 받는다. |
| 자동화 | 피드백 루프(Feedback Loop) | 행사 신청 페이지를 고치도록 맡기고 테스트에서 나온 오류를 돌려준다. |

마지막 예시에서 다음에 무엇을 고쳐야 할지는 테스트 실패 메시지가 알려 준다. 반면 첫 번째 예시의 “동네 서점에 어울리게”라는 기준은 사람이 정한다. 대화를 몇 번 주고받았느냐만 세면 이 차이가 사라진다. (출처: [연구진의 유형별 분류 기준](https://www.anthropic.com/news/the-anthropic-economic-index#results))

![첫 표본과 두 번째 표본에서 함께 수정은 31.3%에서 24.8%로 줄고 학습은 23.3%에서 28.0%로 늘어난 표]({{site.baseurl}}/img/reviews/2025/anthropic-research-sonnetindex/mode.png)

두 번째 보고서의 비교 그림에 표시된 비율과 두 표본의 차이. (출처: [업무 보완과 자동화 비교 그림](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation))
{: .caption}

함께 수정한 비중은 6.5%포인트 줄었다. 대신 학습이 4.7%포인트, 검토가 1.2%포인트 늘었다. 셋을 합하면 그림에 적힌 값 기준으로 57.5%에서 56.9%로 겨우 0.6%포인트 줄었다. 표의 수치는 소수점 첫째 자리까지 반올림해 표시한 값이라 합계가 정확히 100%가 되지는 않는다. (출처: [대화 유형별 비율](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation))

### 공개 CSV에는 왜 28%가 없을까

두 번째 표본의 CSV에서 학습을 뜻하는 `learning` 행을 찾으면 약 27.08이 나온다. 그래프에는 28.0%라고 쓰여 있다. 여기서 한 줄 더 봐야 한다. 다섯 유형 외에 `none`이라는 행이 약 3.24를 차지한다. 이 행을 빼고 나머지 다섯 행을 더하면 약 96.76이다. 이 합계를 분모로 놓고 `27.08 ÷ 96.76 × 100`을 계산하면 약 28.0%가 된다. 같은 방식으로 두 번째 표본의 다섯 값을 모두 소수점 첫째 자리까지 재현할 수 있다. (출처: [3월 공개 자료의 2차 표본 CSV](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/release_2025_03_27/automation_vs_augmentation_v2.csv) · [보고서의 비교 그림](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation))

## 카피라이터 57.7%와 통번역가 58.6%의 차이

![카피라이터 관련 업무의 함께 수정은 57.7%, 편집자는 54.8%, 통번역가의 직접 위임은 58.6%, 사서의 학습은 55.9%]({{site.baseurl}}/img/reviews/2025/anthropic-research-sonnetindex/jobs.png)

직업별 대화에서 높은 비중을 차지한 유형을 네 가지 사례로 추렸다. (출처: [본문의 함께 수정 패널](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation) · [부록의 직접 위임과 학습 패널](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#appendix))
{: .caption}

카피라이터 업무와 연결된 대화 안에서는 57.7%가 결과물을 함께 다듬는 방식이었다. 편집자 업무에서도 같은 유형이 54.8%였다. 통번역가 업무에서 58.6%를 차지한 건 번역을 직접 맡기는 방식이었다. 세 수치는 각각 다른 대화 묶음에서 계산했다. 통번역가 열 명 중 여섯 명이 일자리를 잃었다거나 번역 작업 시간의 58.6%를 아꼈다는 해석은 이 자료로 뒷받침할 수 없다. (출처: [직업별 상호작용](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation) · [직접 위임 사례](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#appendix))

사서 관련 업무도 흥미롭다. 여기서는 학습이 55.9%였다. 보고서가 든 대표 업무는 이용자가 어떤 자료를 원하는지 파악하고 필요한 정보를 찾도록 돕는 일이다. 사서 업무에 해당하는 대화가 많았는지 궁금하다면 별도로 전체 표본에서 그 업무가 차지하는 비중을 찾아야 한다. 이 그림은 전체의 0.5% 이상을 차지한 직업만 보여 준다. (출처: [학습 유형과 대표 업무](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#appendix))

## 확장 사고를 켠 사람은 어떤 일을 했을까

Claude 3.7 Sonnet에는 사용자가 답변에 더 긴 추론 시간을 허용하는 확장 사고(Extended Thinking) 모드가 있었다. 컴퓨터·정보 연구원 업무와 연결된 대화의 9.7%에서 이 기능을 켰다. 응용 소프트웨어 개발은 8.4%, 시스템 소프트웨어 개발은 8.0%였다. 멀티미디어 아티스트와 애니메이터 업무도 6.9%, 비디오 게임 디자인도 6.2%로 상위권에 들었다. 이 역시 각 업무에서 기능을 선택한 비율이다. 기능을 켰을 때 결과물이 얼마나 좋아졌는지는 따로 비교해야 한다. (출처: [확장 사고 사용 비율 그래프](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-are-people-using-extended-thinking-mode))

두 표본 사이에는 코딩과 교육, 과학 관련 대화의 비중도 늘었다. 다만 연구진은 이번에 직업과의 관련성을 따져 대화를 거르던 절차를 바꿨다. 안전 분류기가 표시한 대화만 제외했고, 분류에 쓰던 모델도 3.5 Sonnet에서 3.7 Sonnet으로 교체했다. 연구진은 필터를 바꿔도 결과가 비슷했다고 설명한다. 그래도 두 시점의 표본을 비교한 것만으로는 같은 사람이 새 모델 덕분에 사용 습관을 바꿨는지 알기 어렵다. (출처: [직업군별 비중 변화](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#whats-changed-since-the-launch-of-claude-37-sonnet) · [분류 절차의 변경 사항](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#additional-methodological-details))

## 서점 주인이 글꼴을 묻는다면

서점 주인이 이번에는 포스터에 어울리는 글꼴을 고르다가 한글이 깨지는 이유를 물었다고 하자. 이 질문은 디자인 업무로도, 프로그램 설정 문제로도 읽힌다. 어떤 직업에 속하는지 먼저 정해야 한다면 ‘글꼴을 고르고 적용하다가 생긴 문제’라는 맥락을 놓치기 쉽다.

연구진도 같은 표본을 다른 방향에서 한 번 더 읽었다. 비슷한 요청을 모아 세 단계로 분류했고, 가장 세밀한 단계에서 630개 묶음을 얻었다. 실제 목록에는 글꼴 선택과 적용, 오류 해결을 함께 다루는 항목이 있다. 코드와 데이터베이스에서 시간대를 다루는 일이나 입사 지원 자료를 고치는 일도 보인다. (출처: [대화에서 출발해 만든 분류](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#a-bottom-up-taxonomy-of-usage-on-claudeai))

처음의 행사 안내문으로 돌아가 보자. 번역을 통째로 맡겼는지, 표현을 두고 함께 고민했는지, 글꼴 문제까지 해결했는지에 따라 서점 주인에게 필요한 도구도 달라진다. 한번 맡기고 끝낸다면 번역문을 바로 내보낼 수 있으면 좋겠다. 여러 번 고친다면 마음에 든 첫 문장은 남겨 두고 마지막 문장만 비교하는 기능이 더 반가울 것이다. 같은 ‘번역’ 아래에서 이 차이를 찾아낼 수 있다는 점이 대화 방식을 따로 볼 만한 이유다. (출처: [업무별 대화 방식 분석](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7#how-does-augmentation-vs-automation-vary-by-task-and-occupation) · [Anthropic Research 원문](https://www.anthropic.com/research/anthropic-economic-index-insights-from-claude-sonnet-3-7))
