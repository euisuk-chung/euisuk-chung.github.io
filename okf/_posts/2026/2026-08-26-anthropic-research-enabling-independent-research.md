---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (26.08.26) 외부 연구자는 Claude 이용 데이터를 어떻게 연구했나"
description: "실제 대화 원문을 공유하지 않고 세 외부 연구팀이 독립적으로 가설을 검토한 시범 사업을 살펴봅니다."
date: "2026-08-26"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/enabling-independent-research"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-6c187aba-2d24-49db-a741-06e3571284f1"
    resource: "https://www.anthropic.com/research/enabling-independent-research"
    title: "Enabling independent research on how people use Claude"
    last_modified: "2026-11-13T17:02:43.426Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-independent/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-enabling-independent-research/"
---

“거래처에 보낼 메일을 대신 써 줘.” “내가 쓴 메일에서 어색한 표현만 짚어 줘.” 두 요청을 모두 이메일 작성으로 분류해도 틀리지는 않습니다. 그런데 사람이 AI에 일을 얼마나 맡기는지 궁금하다면 이야기가 달라집니다. 첫 번째 사람은 아직 초안이 없고, 두 번째 사람은 이미 다 쓴 글을 들고 왔으니까요.

외부 연구자가 이런 차이를 살펴보고 싶다면 실제 대화를 어디까지 볼 수 있어야 할까요? 앤스로픽이 2026년 봄에 진행한 시범 사업에서 **외부 연구팀이 직접 읽은 Claude 이용자의 대화 원문은 한 건도 없었습니다.** 대신 세 팀은 대화마다 어떤 질문을 던질지 정했고, 앤스로픽은 그 질문에 대한 답을 모아 검토한 뒤 집계 결과를 전달했습니다. (출처: [앤스로픽 연구 소개](https://www.anthropic.com/research/enabling-independent-research) · [부록 4쪽, 원문 접근과 집계](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=4))

## 어떤 데이터를 누가 볼 수 있나요

기업이 공개한 분석은 실제 이용 기록을 다루지만, 질문은 대개 기업이 고릅니다. 반대로 공개 대화 데이터셋은 연구자가 원하는 대로 읽고 분석할 수 있어도 이용자가 어떤 대화를 공개했는지에 따라 자료의 성격이 달라집니다. 이번에는 외부 연구자가 질문을 정하고, 회사 내부에서 **Anthropic Insights**라는 도구로 그 질문을 실제 대화에 적용했습니다. 예전 이름은 Clio입니다. (출처: [연구의 배경과 도구](https://www.anthropic.com/research/enabling-independent-research))

![외부 연구팀이 연구를 설계하고 앤스로픽이 집계 및 검토한 뒤 다시 외부 팀이 분석하는 과정](/img/reviews/2026/anthropic-research-independent/roles.png)

대화 원문과 집계 작업은 앤스로픽 서버에 남았다. 외부 팀은 집계된 결과를 분석했다. (출처: [부록 3~4쪽, 역할 분담](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=3))
{: .caption}

세 팀은 2026년 4~5월 중 각각 약 25만 건의 대화를 표본으로 썼습니다. 스탠퍼드대와 옥스퍼드대는 Claude.ai에서, 비영리 평가 기관 METR은 Claude Code에서 따로 표본을 뽑았습니다. 대화 25만 건을 이용자 25만 명으로 읽거나, 세 팀이 같은 대화 묶음을 나눠 봤다고 가정하면 안 됩니다. (출처: [부록 4쪽, 조사 대상](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=4))

![스탠퍼드대와 옥스퍼드대는 각각 Claude.ai 대화 약 25만 건, METR은 Claude Code 대화 약 25만 건을 분석](/img/reviews/2026/anthropic-research-independent/sample.png)

세 표본 모두 개인용 Free·Pro·Max 요금제에서 나왔다. Team·Enterprise·API 고객 자료는 빠졌다. (출처: [부록 4쪽, 표본 추출](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=4))
{: .caption}

Claude Code 표본에는 모델 개선에 데이터를 사용하는 데 동의한 개인 이용자만 포함됐습니다. METR이 모델 출시 전후를 살펴볼 수 있도록 기간도 정했습니다. 회사에서 공용으로 도입한 코딩 도구가 개발 조직 전체의 생산성을 얼마나 바꿨는지 알고 싶다면, 이 표본과 우리가 궁금해하는 집단 사이에 거리가 있습니다. (출처: [부록 4쪽, Claude Code 표본 조건](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=4))

## 메일 작성과 초안 검토를 구분하는 질문

연구자가 대화마다 적용하는 질문 항목을 **facet**이라고 합니다. 앞의 가상 사례에 “무슨 일인가?”를 적용하면 둘 다 이메일 작성입니다. “사람이 어느 부분을 맡겼나?”라고 물으면 초안 작성과 표현 검토로 갈립니다. 전에 없던 분류 기준을 연구자가 제안할 수 있다는 게 이 방식의 장점입니다.

서술형 질문에는 Claude가 대화마다 답을 작성합니다. 비슷한 답을 묶고 그 묶음에 설명을 붙이는 일도 도구가 맡습니다. 이 묶음을 클러스터(cluster)라고 부릅니다. 선택형이나 숫자로 답하는 항목은 값을 집계합니다. 사람이 보낸 메시지 수처럼 프로그램으로 직접 셀 수 있는 항목도 있습니다. 외부 연구자가 받는 자료에는 범주의 설명과 건수 등이 담깁니다. (출처: [부록 3쪽, facet과 cluster](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=3))

## 세 팀이 각각 알아본 것

스탠퍼드대 SALT 연구실에 따르면 분석한 대화의 절반 이상에서 이용자가 다른 사람에게 영향을 미치거나 되돌리기 어려운 일을 AI에 맡겼습니다. 한편 대화의 4분의 3 가까이에서는 사람이 방향을 잡고 Claude가 보조했습니다. 중요한 일을 맡기면서도 사람이 주도할 수 있다는 얘기입니다. 가령 거래처와 계약을 끝내기로 결정한 사람이 통보 메일의 표현만 검토해 달라고 했다면 두 설명에 모두 들어맞을 수 있습니다. 두 수치만으로 실제로 겹치는 대화가 몇 건인지는 알 수 없습니다. (출처: [스탠퍼드대의 협업 연구 결과](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))

![일의 영향과 사람이 맡은 역할이라는 두 질문에 대해 스탠퍼드 연구팀이 보고한 결과](/img/reviews/2026/anthropic-research-independent/salt.png)

한 대화가 두 조건에 모두 해당할 수 있다. 비율은 앤스로픽이 소개한 정밀도 그대로 표시했다. (출처: [연구팀별 결과 중 SALT](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))
{: .caption}

옥스퍼드대 연구팀은 Claude가 따뜻하게 응답하는 대화에 이용자의 긍정적인 표현도 함께 나타나는 경향을 봤습니다. 답변을 읽고 이용자의 기분이 좋아졌을 수도 있고, 처음부터 기분 좋은 소식을 전하는 대화라 양쪽의 말투가 모두 밝았을 수도 있습니다. 이 두 가지는 관찰 결과를 설명해 볼 수 있는 가설입니다. 발표 당시 초기 분석으로는 어느 쪽이 원인인지 정할 수 없습니다. (출처: [옥스퍼드대의 초기 결과](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))

METR이 물은 건 코딩 작업으로 시간을 얼마나 아꼈느냐는 질문입니다. Claude Code를 써서 작업을 마친 시간은 관찰할 수 있습니다. 그런데 같은 개발자가 같은 일을 처음부터 AI 없이 했다면 얼마나 걸렸을까요? 이 시간은 Claude가 추정했습니다. 실제로는 일어나지 않은 조건을 가정한 값을 **반사실적 추정치**라고 합니다. (출처: [METR의 생산성 예비 분석](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))

![Claude Code 사용 시 실제로 걸린 시간과 같은 작업을 AI 없이 했을 때의 추정치 비교](/img/reviews/2026/anthropic-research-independent/metr.png)

한쪽은 관측값이고, 다른 쪽은 모델이 추정한 비교 기준이다. (출처: [METR의 시간 비교 방식](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))
{: .caption}

METR은 이전 개발자 연구에서 이미 알고 있던 작업 시간과 Claude의 추정치 사이에 상관관계가 있다고 보고했습니다. 다만 모든 작업 시간을 실제의 두 배로 추정해도 짧은 일과 긴 일의 순서는 맞습니다. 상관관계만으로 절약한 시간까지 정확하다고 결론 내리기는 어렵습니다. 새 모델이 더 많은 시간을 아낄 수 있다는 결과 역시 이 글이 나온 시점에는 예비 분석이었습니다. (출처: [METR의 비교 자료와 진행 상황](https://www.anthropic.com/research/enabling-independent-research#what-the-researchers-learned))

## 책 추천을 부탁하면 달리기를 싫어하나요

부록에는 꽤 재미있는 가상 사례가 나옵니다. 책을 추천해 달라는 대화를 주고 이용자가 달리기를 어떻게 생각하는지 무조건 판단하라고 합니다. 그러면 앉아서 하는 활동을 선호하니 달리기를 싫어할 거라는 식의 설명이 나올 수 있습니다. 정작 대화에는 달리기에 대한 단서가 없습니다. 이런 항목에 ‘판단할 수 없음’이 빠지면 근거가 부족한 추측도 한 건의 응답으로 집계됩니다. (출처: [부록 10~11쪽, 분류를 강제할 때의 문제](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=10))

연구진은 공개 대화 자료인 WildChat으로 먼저 질문을 시험했습니다. 이때는 실제 대화를 읽고 분류가 맞는지 대조할 수 있었습니다. 하지만 WildChat에는 일상 대화와 창작 요청이 상대적으로 많았습니다. 여기서 잘 맞던 질문이 실제 Claude 이용 기록에선 오해를 부르는 범주를 만들기도 했습니다. 실제 표본으로 질문을 고칠 때마다 집계와 개인정보 검토를 반복하기도 어려웠다고 합니다. (출처: [앤스로픽이 겪은 운영상의 어려움](https://www.anthropic.com/research/enabling-independent-research#what-our-team-learned) · [부록 4쪽, 사전 검토](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=4))

## 질문을 고르는 독립성과 원문을 직접 검증하는 독립성

앤스로픽은 외부에 전달하기 전에 서술형 응답을 묶은 결과를 검토했습니다. 서비스 오용에 관한 범주도 대부분 공유했지만 보호 장치를 우회한 방식이 드러나는 일부 설명은 고치거나 제외했고, 그 이유를 각 팀에 알렸습니다. 스탠퍼드대 자료에서는 이런 범주가 전체 검토 범주의 1.9%였고, 해당 범주에 속한 대화는 4.28%였습니다. 범주마다 포함된 대화 수가 다르기 때문에 두 비율은 달라집니다. (출처: [공유 범위와 검토 원칙](https://www.anthropic.com/research/enabling-independent-research#what-our-team-learned) · [부록 5쪽, 검토 결과](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=5))

![범주 수와 대화 수 기준으로 집계한 검토 영향 비중은 스탠퍼드대 1.9%와 4.28%, 옥스퍼드대 3.33%와 3.85%, METR 1.8%와 2.96%](/img/reviews/2026/anthropic-research-independent/review.png)

남색은 수정·제외한 범주 비율, 청록색은 해당 범주에 속한 대화 비율이다. 옥스퍼드대의 범주 비율에서는 질문 자체가 빠진 항목을 제외했다. (출처: [부록 5쪽과 각주 1](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=5))
{: .caption}

옥스퍼드대에서 질문 한 항목을 통째로 뺀 이유는 질문 표현 때문에 분류 설명이 잘못됐을 가능성이 컸기 때문입니다. 이 항목은 안전을 위해 일부 설명을 가린 경우와 사정이 다릅니다. 따라서 그래프의 수치를 서비스 위반율이나 분류 오류율로 읽을 수 없습니다. (출처: [부록 5쪽 각주 1](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=5))

개인정보 보호에 대한 외부 검토도 있었습니다. 임페리얼 칼리지 런던 연구팀은 공개 예정 자료를 2주간 살펴봤고, 정해진 검토 범위에서 이용자를 재식별한 사례는 없었습니다. 다만 한 범주에서 널리 쓰이는 오픈소스 프로젝트를 유추할 수 있었다고 합니다. 어떤 도구를 썼는지 짐작하는 것과 그 도구를 쓴 사람이 누구인지 알아내는 것은 다른 문제입니다. (출처: [부록 5~6쪽, 외부 감사](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=5))

협약상 앤스로픽은 개인정보, 이용 정책 위반을 도울 수 있는 정보, 회사 기밀, 연구의 정확성에 한해 검토할 수 있었습니다. 자료를 어디까지 공유할지는 회사가 최종 결정했고, 연구팀은 회사에 불리한 결론도 발표할 수 있었습니다. 실제로 앤스로픽이 수정을 요청한 사례로는 집계 도구의 작동 방식을 설명한 문장이 나옵니다. (출처: [부록 3쪽, 협약 범위](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=3) · [부록 5쪽, 검토와 발표 권한](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=5))

처음의 메일 예로 돌아가 보죠. 외부 연구자는 ‘이메일 작성’에 초안 작성과 표현 검토가 뒤섞여 있다고 보고 두 요청을 구분하는 질문을 제안할 수 있습니다. 공개된 집계 자료를 받아 범주별 분포를 다시 살펴볼 수도 있습니다. 다만 ‘검토’로 분류된 대화 하나를 열어서 실제로 사용자가 초안을 다 써 왔는지 확인할 수는 없습니다. 이번 연구에서 질문을 정할 권한과 원문을 확인할 권한이 갈리는 지점입니다. (출처: [공개 집계 자료](https://huggingface.co/datasets/Anthropic/enabling-independent-research) · [부록 12쪽, 서술형 범주 해석](https://assets.claude.com/37b4cdc86d875d5bdfa7667782a2a7a4fecf1740.pdf#page=12) · [후속 연구 계획](https://www.anthropic.com/research/enabling-independent-research#looking-forward))
