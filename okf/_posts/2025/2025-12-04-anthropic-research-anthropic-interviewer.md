---
type: "Blog Post"
title: "[Anthropic][Societal Impacts] (25.12.04) 전문가 1,250명에게 AI 사용 경험을 어떻게 물었나"
description: "앤트로픽이 1,250명을 인터뷰한 과정과 AI의 역할을 협업으로 설명한 응답이 실제 대화 분류와 달랐던 이유를 살펴봅니다."
date: "2025-12-04"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/anthropic-interviewer"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-4d3f8948-712c-4509-adf6-b5d1764d03a0"
    resource: "https://www.anthropic.com/research/anthropic-interviewer"
    title: "Introducing Anthropic Interviewer: What 1,250 professionals told us about working with AI "
    last_modified: "2026-10-23T20:56:20Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-interview/cover.jpg"
---

“이 회의록을 바탕으로 고객에게 보낼 메일을 써 줘.”

Claude가 메일을 한 통 쓰고 대화가 끝났습니다. 이 일은 AI가 다 한 걸까요? 누군가는 그대로 보냈을 테고, 누군가는 첫 문장만 남기고 나머지를 다시 썼을 겁니다. 두 경우 모두 채팅창에는 똑같은 기록이 남습니다.

앤트로픽은 대화가 끝난 다음에 사람들이 실제로 무엇을 하는지, 어떤 일은 왜 직접 하는지 당사자에게 물어보기로 했습니다. **Anthropic Interviewer**는 Claude가 참여자의 답에 맞춰 다음 질문을 고르는 인터뷰 도구입니다. 첫 조사에는 1,250명이 참여했습니다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/anthropic-interviewer))

## 1,250명에게 같은 질문을 했을까

일반 직군에 속한 참여자에게는 일하는 과정에서 AI를 어떻게 쓰는지, 창작자에게는 창작 과정과 직업에 어떤 변화가 생겼는지, 과학자에게는 연구 단계마다 AI를 얼마나 신뢰하는지 물었습니다. 연구진은 각 집단에서 공통으로 다룰 주제를 정하되, 대화가 흘러가는 순서까지 고정하지는 않았습니다. (출처: [조사 대상과 집단별 연구 질문](https://www.anthropic.com/research/anthropic-interviewer#method))

| 모집 집단 | 인원 | 표본 구성 |
| --- | ---: | --- |
| 일반 직군 | 1,000명 | 직업을 지정하지 않고 모집했습니다. 교육 관련 직종이 17%로 가장 많았습니다. |
| 창작자 | 125명 | 작가와 저술가가 48%, 시각 예술가가 21%였습니다. |
| 과학자 | 125명 | 물리학자와 화학자가 각각 9%였고, 화학공학자와 데이터 과학자 등도 참여했습니다. |

여기서 일반 직군은 창작자와 과학자를 뺀 나머지 직업을 뜻하지 않습니다. 일반 표본에도 예술·디자인·엔터테인먼트·미디어 관련 종사자가 포함됐습니다. 연구진은 창작과 과학 분야를 더 들여다보기 위해 두 집단을 별도로 모집했습니다. (출처: [참여자 모집 방법](https://www.anthropic.com/research/anthropic-interviewer#method))

![일반 직군 1,000명과 별도로 모집한 창작자 125명, 과학자 125명의 구성]({{site.baseurl}}/img/reviews/2025/anthropic-research-interview/people.png)

한 칸은 참여자 25명입니다. 색은 모집한 집단을 나타냅니다. (출처: [Anthropic 조사 표본 재구성](https://www.anthropic.com/research/anthropic-interviewer#method))
{: .caption}

## 답변에 따라 다음 질문이 바뀝니다

연구진이 인터뷰 계획을 세우는 과정에도 Claude가 참여했습니다. 연구진은 조사 목적과 집단별 가설, 인터뷰를 설계할 때 지킬 원칙을 시스템 프롬프트에 적었습니다. Claude가 구체적인 질문과 진행 순서를 제안하면 연구진이 수정해서 계획을 확정했습니다. 참여자는 Claude.ai에서 약 10~15분간 글로 대화했습니다. (출처: [인터뷰 계획과 진행](https://www.anthropic.com/research/anthropic-interviewer#method))

처음에 든 메일 사례를 가지고 후속 질문을 만들어 보면 이렇습니다. 아래는 방식을 설명하기 위한 가상 대화입니다.

- “초안을 그대로 보냈어요.” → “보내기 전에 어떤 내용을 확인하셨나요?”
- “첫 문장만 남겼어요.” → “나머지를 다시 써야겠다고 판단한 계기가 있었나요?”

두 사람 모두 ‘업무에 AI를 사용했다’고 답했겠지만, 한쪽에서는 검토 기준을, 다른 쪽에서는 초안을 고친 이유를 들을 수 있습니다.

![연구진과 Claude가 질문을 설계하고 참여자와 대화한 뒤 응답을 분석하는 세 단계]({{site.baseurl}}/img/reviews/2025/anthropic-research-interview/process.png)

연구진은 인터뷰 전후에 질문과 해석을 검토했습니다. (출처: [Anthropic Interviewer의 세 단계 도식 재구성](https://www.anthropic.com/research/anthropic-interviewer#method))
{: .caption}

대화가 끝나면 연구진은 처음 세운 계획을 기준으로 Claude와 함께 기록을 분석했습니다. 연구 질문별로 답을 정리하고, 해석을 뒷받침하는 발언을 골랐습니다. 여러 대화에서 공통으로 등장하는 주제와 그 빈도는 별도의 자동 분석 도구로 확인했습니다. 참여자들은 연구 목적의 분석과 대화 기록 공개에 동의했습니다. (출처: [분석 절차](https://www.anthropic.com/research/anthropic-interviewer#method) · [공개 인터뷰 데이터](https://huggingface.co/datasets/Anthropic/AnthropicInterviewer))

## 65%와 47% 사이에서 빠진 정보

연구진은 사람이 AI와 함께 일을 진행하는 경우를 **augmentation**, AI가 작업을 직접 처리하는 경우를 **automation**으로 구분했습니다. 일반 직군 인터뷰에서는 65%가 AI의 주된 역할을 협업으로 설명했습니다. 그런데 앞서 앤트로픽이 Economic Index에서 Claude 대화를 분류했을 때 협업에 해당한 비율은 47%였습니다. (출처: [협업과 자동화의 비교](https://www.anthropic.com/research/anthropic-interviewer#results))

![인터뷰의 협업과 자동화 비중은 65%와 35%, Economic Index의 대화 분류는 47%와 49%]({{site.baseurl}}/img/reviews/2025/anthropic-research-interview/roles.png)

위는 참여자가 설명한 AI의 역할, 아래는 별도 표본의 Claude 대화 분류입니다. 아래 막대에는 미분류 대화도 있습니다. (출처: [Anthropic의 Augmentation versus automation 도표 재구성](https://www.anthropic.com/research/anthropic-interviewer#results))
{: .caption}

이 차이만으로 사람들이 자신의 기여를 18%포인트 부풀렸다고 해석하면 곤란합니다. **같은 사람의 답변과 사용 기록을 일대일로 대조한 결과가 아니기 때문입니다.** 인터뷰 참여자는 여러 회사의 AI를 나눠 쓸 수 있습니다. 메일 사례처럼 채팅창 밖에서 한 수정이 기록에 남지 않을 수도 있고요. 반대로 실제보다 AI와 더 적극적으로 협업했다고 기억했을 가능성도 있습니다. 이번 비교로는 각 이유가 얼마나 작용했는지 분리할 수 없습니다. (출처: [연구진이 제시한 해석](https://www.anthropic.com/research/anthropic-interviewer#results) · [자기보고의 한계](https://www.anthropic.com/research/anthropic-interviewer#conclusions-and-limitations))

## 시간을 아껴도 동료에게 말하기는 어려웠습니다

일반 직군 설문에서 86%가 AI로 시간을 절약한다고 답했습니다. 한편 인터뷰에서는 69%가 직장에서 AI를 쓰는 사람을 부정적으로 보는 시선을 언급했습니다. 팩트체크를 하는 한 참여자는 동료가 AI를 싫어한다고 말했을 때 아무 말도 하지 않았다고 합니다. 이 두 비율만으로 시간을 절약했다는 사람 중 몇 명이 동료의 시선을 의식했는지까지 알 수는 없습니다. (출처: [일반 직군의 설문과 인터뷰](https://www.anthropic.com/research/anthropic-interviewer#results))

창작자 125명은 모두 결과물에 대한 주도권을 자신이 갖고 싶다고 했습니다. 다만 실제 작업을 설명할 때는 AI의 제안이 작품의 콘셉트를 상당 부분 결정했다고 이야기한 참여자도 있었습니다. 과학자들은 문헌 검토나 코딩, 글쓰기에 AI를 쓰면서도 가설을 세우고 실험을 진행하는 단계는 맡기기 어렵다고 답했습니다. 어느 단계에서 무엇을 직접 결정하는지 물어야 이런 차이가 보입니다. (출처: [창작자와 과학자의 응답](https://www.anthropic.com/research/anthropic-interviewer#results))

## AI가 질문했다는 사실도 결과에 영향을 줄 수 있습니다

연구진은 온라인 작업 중개 플랫폼에서 별도의 본업이 있는 사람을 모집했습니다. 표본은 주로 서구권에 치우쳤습니다. 참여자들은 AI를 상대로 AI 사용 경험을 이야기한다는 사실을 알았고, 인터뷰는 글로만 진행했습니다. 사람과 마주 앉았을 때와 답변이 달라질 수 있고, 망설이는 말투나 표정은 기록에 남지 않습니다. (출처: [표본 선택과 조사 방식의 한계](https://www.anthropic.com/research/anthropic-interviewer#conclusions-and-limitations))

처음의 메일 사례로 돌아가면, 제가 궁금한 건 “평소에 AI와 협업하시나요?”라는 질문의 답보다 **“가장 최근에 보낸 메일에서 초안의 어느 부분을 왜 고치셨나요?”**라는 질문의 답입니다. 초안을 그대로 보냈다는 사람에게도 한 가지 더 물어볼 수 있습니다. 보내기 전에 꼭 본 항목이 무엇이었는지요.
