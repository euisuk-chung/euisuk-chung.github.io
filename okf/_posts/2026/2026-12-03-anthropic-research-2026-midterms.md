---
type: "Blog Post"
title: "[Anthropic][Uncategorized] (26.12.03) 미국 중간선거 때 Claude에는 어떤 질문이 들어왔을까"
description: "2026년 미국 중간선거 당시 Claude 대화에서 나타난 정보 수요와 앤스로픽의 선거 안전 조치를 정리합니다."
date: "2026-12-03"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/2026-midterms"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:17:15+09:00"
sources:
  - id: "7af03e4b-3803-4076-aa6a-44e7ebb9781e"
    resource: "https://www.anthropic.com/research/2026-midterms"
    title: "Looking back on the 2026 midterms"
    last_modified: "2026-12-03T19:05:01.815Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-midterms/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-2026-midterms/"
---

투표용지에 낯선 이름이 보인다. “이 사람들은 어떤 일을 해 왔어?”라고 물을 수도 있고, “두 사람의 차이를 비교해 줘”라고 할 수도 있다. 여기서 한발 더 가면 “누구를 뽑는 게 좋을까?”가 된다. 세 질문 중 어디까지를 AI에 선택을 맡긴 경우로 봐야 할까?

앤스로픽이 2026년 미국 중간선거를 돌아보며 공개한 자료에서 가장 눈에 띈 숫자는 **73%**였다. 법관 선거를 다룬 대화 중 선택을 도와 달라는 요청이 나온 비율이다. 여기에는 후보를 나란히 비교해 달라는 요청도 들어간다. 누구를 뽑거나 어떤 안을 택할지 직접 물은 경우만 따로 세면 선거 당일 미국 Claude.ai 소비자 대화 전체의 약 **0.2%**였다. 두 숫자는 집계한 질문도, 분모도, 기간도 다르다. (출처: [앤스로픽의 중간선거 분석](https://www.anthropic.com/research/2026-midterms) · [선거 종류별 요청과 집계 기준](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

## 선거일의 9.6%, 5.3%, 1.5%는 어떻게 겹칠까

11월 3일 미국 소비자 대화 중 정치와 사회 문제를 다룬 비율은 약 9.6%였다. 전체의 5.3%는 선거나 투표를 구체적으로 다뤘고, 1.5%에는 투표에 도움을 요청하는 내용이 있었다. 개표 결과를 묻는 대화는 선거 이야기다. 투표소를 찾는 대화는 그중에서도 투표 도움을 청한 경우에 해당한다. (출처: [세 범주의 정의](https://www.anthropic.com/research/2026-midterms#how-people-used-claude-during-the-midterms) · [선거일 대화 비율](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))

![전체 대화 중 정치·사회 문제 9.6%에 선거·투표 5.3%가 포함되고 그 안에 투표 도움 요청 1.5%가 포함된다](/img/reviews/2026/anthropic-research-midterms/types.png)

세 비율의 분모는 모두 선거 당일의 전체 대화다. 사각형은 범주가 겹치는 방식을 보여 준다. (출처: [분류 기준과 일별 추이 도표 재구성](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))
{: .caption}

## 한 사람이 대화창을 세 번 열었다면

한 사람이 투표소 위치를 묻고 다른 대화창에서 후보를 비교한 뒤 밤에 새 창을 열어 개표 상황을 확인했다고 하자. 대화로 세면 세 건이고, 한 번이라도 선거를 질문한 사람을 세면 한 명이다. 이 차이 때문에 앤스로픽은 대화와 계정을 별도로 표집했다. Claude가 각 대화를 분류했고 연구팀은 집계 결과만 확인했다고 밝혔다. (출처: [Anthropic Insights와 표본 설계](https://www.anthropic.com/research/2026-midterms#how-people-used-claude-during-the-midterms))

![주별 표본은 매주 약 100만 건, 일별 표본은 매일 12만 5천 건, 별도로 뽑은 활성 계정은 약 25만 개](/img/reviews/2026/anthropic-research-midterms/sample.png)

주별·일별 대화 표본과 계정 표본은 조사 기간이 다르다. (출처: [분석 방법과 각주 1을 바탕으로 재구성](https://www.anthropic.com/research/2026-midterms#how-people-used-claude-during-the-midterms))
{: .caption}

10월 29일부터 11월 5일까지 사용 기록이 있는 미국 소비자 계정 약 25만 개에서 계정당 채팅을 최대 40개씩 살펴봤다. 이 기간에 적어도 한 번 선거 이야기를 한 이용자는 약 10%로 추정했다. 투표에 도움을 청한 비율은 약 3.4%였다. 대화 표본에는 Cowork 세션도 들어가지만 계정 표본에는 미국 위치 정보가 확실한 채팅만 들어간다. (출처: [표본별 포함 범위](https://www.anthropic.com/research/2026-midterms#how-people-used-claude-during-the-midterms) · [계정 기준 추정치](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))

![정치·사회 문제를 다룬 이용자 약 21%, 선거를 다룬 이용자 약 10%, 투표 도움을 요청한 이용자 약 3.4%](/img/reviews/2026/anthropic-research-midterms/accounts.png)

각 주제로 한 번 이상 대화한 이용자의 비율이다. 미국 전체 유권자에 관한 조사는 아니다. (출처: [활성 계정 표본의 추정치 재구성](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))
{: .caption}

## 선거가 끝나고 사흘 뒤

선거일에 5.3%였던 선거 대화 비율은 11월 6일 1.6%로 내려왔다. 같은 기간 투표 도움 요청은 1.5%에서 0.1%로 줄었다. 투표가 끝난 뒤에도 결과가 어떤 의미인지 묻는 대화는 선거 대화로 잡힌다. (출처: [일별 대화 추이](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day) · [요청 유형](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

![11월 3일과 6일의 정치·사회 문제, 선거·투표, 투표 도움 요청 비중 비교](/img/reviews/2026/anthropic-research-midterms/peak.png)

두 날짜 모두 미국 태평양 시간으로 집계한 일별 표본이다. (출처: [원문 추이 그래프에 표시된 두 날짜의 값을 재구성](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))
{: .caption}

원문 그래프를 보면 10월 31일을 경계로 점선이 실선으로 바뀐다. 앞쪽은 주별 표본으로, 한 주에 대화를 며칠 이어 가더라도 협정 세계시 기준 마지막으로 활동한 날에 한 번만 센다. 뒤쪽은 일별 표본이라 태평양 시간으로 대화한 날마다 센다. 이 경계에서 작은 변화가 보인다면 집계 방식도 함께 확인해야 한다. (출처: [추이 그래프의 점선과 실선 설명](https://www.anthropic.com/research/2026-midterms#political-conversations-peaked-on-election-day))

## 결과를 묻는 질문과 선택을 돕는 질문

11월 2~8일 선거 관련 대화 중 약 70%는 정보를 찾는 요청이었다. 그 주의 요청 유형 도표에서 ‘선거 정보와 결과’라는 개별 범주가 차지한 비율은 50.8%다. 이 범주 안에서도 결과를 해석해 달라는 대화와 개표 상황을 알려 달라는 대화가 따로 집계됐다. (출처: [선거 주간의 정보 요청과 유형별 도표](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

![선거 대화 중 결과의 의미 설명 5.2%, 실시간 개표 추적 5.0%, 특정 선거 결과 확인 4.3%, 지역 투표용지와 후보 요약 4.1%](/img/reviews/2026/anthropic-research-midterms/info.png)

막대는 세부 항목 네 개를 골라 그렸다. 비율의 분모는 해당 주의 선거 대화 전체다. (출처: [요청 유형 도표에서 발췌해 재구성](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))
{: .caption}

선거 종류별로 나눠 보면 차이가 더 크다. 10월 31일부터 11월 3일까지 연방 상원 선거를 다룬 대화 중 선택을 도와 달라는 요청은 약 11%였다. 주민투표 안건은 52%, 지방 공직은 53%, 법관 선거는 73%였다. 상대적으로 보도가 적은 선거에서 이런 요청이 잦았다. 다만 대화 비율만으로 보도량이 원인이었다고 판단할 수는 없다. (출처: [선거 종류별 비교 도표](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

![선택을 도와 달라는 요청의 비중이 법관 선거에서는 73%, 연방 상원 선거에서는 11%였다](/img/reviews/2026/anthropic-research-midterms/contest.png)

한 대화에서 여러 선거를 다룰 수 있다. 법관 선거와 상원 선거 중 어느 쪽의 요청 건수가 많았는지는 이 비율로 알 수 없다. (출처: [선거 종류별 여덟 항목을 재구성](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))
{: .caption}

앞에서 예로 든 “둘을 비교해 줘”와 “누구를 뽑을까?”는 모두 선택에 도움을 청하는 질문이다. 뒤의 질문처럼 누구를 뽑거나 어떤 안을 택할지 물은 요청은 선거 직전 일주일 동안 전체 대화의 약 0.05%, 당일에는 약 0.2%였다. 이 수치만으로는 Claude가 어느 한쪽을 추천했는지조차 알 수 없다. (출처: [결정을 요청한 대화의 집계](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

![누구를 뽑거나 어떤 안을 택할지 묻는 요청은 직전 일주일 약 0.05%, 선거 당일 약 0.2%](/img/reviews/2026/anthropic-research-midterms/decide.png)

각 기간에 분석한 전체 대화 가운데 해당 요청이 등장한 비율이다. (출처: [선거 직전과 당일 수치 재구성](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))
{: .caption}

## 지역 지도에서 빗금의 의미

선거 주간에 위치 정보가 확실한 대화 중 선거·투표를 다룬 비중은 미국 전체에서 약 3.5%였다. 지역별로는 워싱턴 D.C.가 5.9%로 가장 높았다. 콜로라도와 미네소타는 각각 4.5%였다. 알래스카처럼 지도에 빗금이 그어진 곳은 대화 수가 적어 비율을 표시하지 않은 지역이다. (출처: [지역별 지도와 집계 조건](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))

![11월 2일부터 8일까지 워싱턴 D.C., 콜로라도, 미네소타와 미국 전체의 선거 대화 비중](/img/reviews/2026/anthropic-research-midterms/region.png)

각 지역의 전체 대화 중 선거 대화가 차지한 비율이다. 지역별 투표율과는 별개다. (출처: [지역 지도와 전국 수치를 바탕으로 재구성](https://www.anthropic.com/research/2026-midterms#most-election-conversations-sought-information))
{: .caption}

## 질문에 연결한 출처와 위반으로 표시된 대화

앤스로픽은 3월부터 등록이나 투표소, 선거일을 물으면 비당파적 안내 서비스인 TurboVote로 연결하는 배너를 띄웠다. 10월부터는 Democracy Works가 제공하는 주별 투표소와 신분증 요건도 답변에 활용했다. 선거일 밤부터 며칠 동안은 AP 통신의 실시간 개표 결과를 보여 줬다. 어느 자료를 연결했는지에 관한 설명으로, 개별 답변의 정확도를 측정한 결과는 아니다. (출처: [앤스로픽의 선거 정보 제공 방식](https://www.anthropic.com/research/2026-midterms#our-safeguards-pointed-people-to-reliable-sources-and-misuse-remained-rare))

![투표 안내 배너는 TurboVote, 주별 요건은 Democracy Works, 개표 결과는 AP 통신 자료를 사용했다](/img/reviews/2026/anthropic-research-midterms/sources.png)

질문 유형에 따라 정보 제공 방식과 시점이 달랐다. (출처: [선거 기간에 적용한 조치를 재구성](https://www.anthropic.com/research/2026-midterms#our-safeguards-pointed-people-to-reliable-sources-and-misuse-remained-rare))
{: .caption}

선거 직전 일주일간 분석한 전체 대화 중 약 0.002%가 선거 무결성 정책 위반으로 표시됐다. 대화 10만 건당 약 두 건에 해당하는 비율이다. Claude가 거부한 시도도 포함하므로 이 수치에서 실제로 만들어진 허위 콘텐츠의 수나 이를 본 사람의 수를 계산할 수는 없다. (출처: [정책 위반 집계의 범위](https://www.anthropic.com/research/2026-midterms#our-safeguards-pointed-people-to-reliable-sources-and-misuse-remained-rare))

![정책 위반으로 표시된 대화 비율 0.002%에 거절된 요청도 포함되며 게시 여부와 도달 범위는 알 수 없다](/img/reviews/2026/anthropic-research-midterms/flags.png)

분석 단위는 대화다. 같은 기간의 계정 수나 게시물 수를 세지 않았다. (출처: [정책 위반 대화 비율 재구성](https://www.anthropic.com/research/2026-midterms#our-safeguards-pointed-people-to-reliable-sources-and-misuse-remained-rare))
{: .caption}

앤스로픽은 선거 기간에 정책 위반을 시도한 계정 수백 개를 정지했다고도 밝혔다. 지역 언론을 사칭하거나 유료 홍보 사실을 감추는 등의 사례가 있었다. 처음 질문으로 돌아가면 이 조사에서 가장 분명하게 드러난 건 **어떤 선거에서 선택지를 비교해 달라는 요청이 많았는가**다. 모델이 무엇을 답했는지, 그 답을 읽은 사람이 실제로 어떻게 투표했는지는 별도로 확인해야 한다. (출처: [안전팀이 보고한 사례](https://www.anthropic.com/research/2026-midterms#our-safeguards-pointed-people-to-reliable-sources-and-misuse-remained-rare) · [원문의 결론](https://www.anthropic.com/research/2026-midterms#looking-ahead))
