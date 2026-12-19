---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.04.09) 신뢰할 수 있는 에이전트를 제품에서는 어떻게 구현할까"
description: "앤스로픽의 에이전트 원칙이 사람의 통제, 도구 보안, 투명성과 개인정보 보호로 이어지는 이유를 정리합니다."
date: "2026-04-09"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/trustworthy-agents"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:50:56+09:00"
sources:
  - id: "article-3eee47ac-2998-4bb5-9be8-52b17670af76"
    resource: "https://www.anthropic.com/research/trustworthy-agents"
    title: "Trustworthy agents in practice"
    last_modified: "2026-11-13T22:37:05.604Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-trust/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-trustworthy-agents/"
---

출장 영수증을 정산해 달라고 했더니 호텔 숙박비가 한도를 넘었다며 반려됐습니다. 에이전트는 이때 무엇을 물어야 할까요? 앤스로픽이 예로 든 Claude Cowork는 사내 공유 드라이브에서 출장비 규정을 찾아봐도 되는지 먼저 묻습니다. 허락을 받으면 규정을 읽고 다음 계획을 세웁니다. (출처: [출장비 정산 예시](https://www.anthropic.com/research/trustworthy-agents#how-agents-work))

규정에 적힌 한도는 문서를 읽으면 알 수 있습니다. 반면 출장비를 정리해 달라는 말에 예외 승인 신청까지 포함됐는지는 사용자가 정할 일입니다. 같은 ‘정보 부족’이라도 누구에게 답이 있는지에 따라 다음 행동이 달라집니다.

## 캘린더를 읽는 일과 초대장을 보내는 일

앤스로픽이 제시한 원칙은 사람의 통제, 인간의 가치에 맞는 행동, 안전한 상호작용, 투명성, 개인정보 보호입니다. 이번 글에서는 앞의 세 가지를 제품에서 어떻게 구현하는지 설명하고, 그 과정에서 사용자가 무엇을 볼 수 있고 어떤 데이터가 필요한지도 함께 다룹니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/trustworthy-agents))

예를 들어 캘린더에서 빈 시간은 자유롭게 찾도록 하되, 다른 사람에게 초대장을 보내기 직전에는 확인을 받도록 설정할 수 있습니다. 확인 창이 너무 자주 뜨면 사용자는 내용을 읽지 않고 지나치기 쉽습니다. Claude Code의 Plan Mode에서는 실행에 앞서 계획을 검토하고 수정할 수 있고, 작업을 시작한 뒤에도 중간에 개입할 수 있습니다. (출처: [작업별 권한과 Plan Mode](https://www.anthropic.com/research/trustworthy-agents#designing-for-human-control))

## 복잡한 작업일수록 누가 먼저 멈출까

에이전트가 먼저 질문할 때와 사람이 작업을 중단시킬 때를 나눠 보면 차이가 보입니다. 앤스로픽은 Claude가 스스로 확인할 수 있는 사실과 사용자에게 물어야 하는 선택을 구분하도록 모호한 상황을 훈련에 포함했다고 설명합니다. (출처: [목표가 불분명할 때의 판단](https://www.anthropic.com/research/trustworthy-agents#helping-agents-understand-their-goals))

| 목표 복잡도 | Claude가 확인 질문을 한 턴 | 사용자가 중단한 턴 |
| --- | ---: | ---: |
| 최소 | 6.6% | 5.5% |
| 낮음 | 9.5% | 5.8% |
| 중간 | 13.1% | 5.6% |
| 높음 | 16.4% | 7.1% |

원문이 인용한 연구는 Claude Code의 대화형 세션 50만 건을 분석했습니다. 표의 비율은 각 집단에서 전체 턴 중 해당 행동이 나타난 비율입니다. 복잡도가 가장 낮은 집단과 가장 높은 집단 사이에서 Claude가 질문한 비율은 9.8%포인트, 사용자가 중단한 비율은 1.6%포인트 차이가 났습니다. 이 기록만으로는 질문이 꼭 필요한 순간에 나왔는지 알 수 없습니다. Plan Mode처럼 제품이 제공하는 기능도 질문 빈도에 영향을 줄 수 있습니다. (출처: [에이전트 자율성 연구 그림 4와 해석](https://www.anthropic.com/research/measuring-agent-autonomy#claude-code-pauses-for-clarification-more-often-than-humans-interrupt-it))

## 문서에서 읽은 말은 누가 썼을까

출장비 규정을 읽을 권한이 생겨도, 읽은 문서 속 문장이 곧바로 사용자의 지시가 되지는 않습니다. 앤스로픽은 외부 콘텐츠에 숨은 지시로 에이전트의 행동을 바꾸려는 프롬프트 인젝션에 대비해 모델 훈련과 실제 서비스 모니터링, 외부 전문가의 점검을 병행한다고 설명합니다. 이 방법들을 함께 써도 위험이 남기 때문에 도구와 데이터에 대한 접근 범위를 정하는 일도 중요합니다. (출처: [프롬프트 인젝션 방어](https://www.anthropic.com/research/trustworthy-agents#defending-against-attacks))

정산 업무를 설계한다면 영수증 읽기, 회사 규정 조회, 예외 신청을 각각 구분해 보겠습니다. 마지막 단계에서 “계속할까요?”라고만 물으면 사용자는 무엇을 승인하는지 알기 어렵습니다. “숙박비가 한도를 넘었습니다. 예외 신청서를 작성해 초안으로 보여 드릴까요?”라고 물으면 아직 제출하지 않았다는 사실까지 분명해집니다.
