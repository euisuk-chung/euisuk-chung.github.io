---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.08.09) 클로드는 왜 4위에서 39위로 밀렸을까?"
description: "클로드가 참가한 보안 대회 일곱 번의 성적을 놓고 초반 속도와 최종 순위, 참가 팀 수와 평가 조건을 비교한다."
date: "2025-08-09"
tags:
  - "Anthropic"
  - "Claude"
  - "AI Agent"
resource: "https://www.anthropic.com/research/cyber-competitions"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T02:06:50+09:00"
sources:
  - id: "article-frt-cyber-competitions"
    resource: "https://www.anthropic.com/research/cyber-competitions"
    title: "Claude is competitive with humans in (some) cyber competitions"
    last_modified: "2026-11-13T22:37:05.644Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-competitions/cover.jpg"
---

첫 한 시간에 13문제를 풀었다. 약 180팀 중 4위였다. 이틀 뒤에는 15문제를 푼 채로 39위로 대회를 마쳤다. 두 문제를 더 풀고도 35계단이나 밀렸다.

2025년 6월 에어비앤비가 연 보안 대회에 클로드가 참가해 받은 성적이다. 앤트로픽은 그해 2월부터 6월까지 일곱 번의 대회에 클로드를 내보냈다. 그중 다섯 번은 주어진 문제를 푸는 CTF(Capture the Flag)였고 두 번은 실시간으로 진행하는 대학 방어 대회였다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/cyber-competitions))

사람을 대상으로 만든 대회에 AI를 내보내면 한 가지 좋은 점이 있다. 모델이 몇 문제를 맞혔는지 옆에 **같은 문제를 받은 다른 팀들이 어디까지 풀었는지** 적을 수 있다. 여기에 언제 풀었는지까지 더하면 같은 성적표에서도 꽤 다른 이야기가 나온다.

## 첫 한 시간에 얼마나 많이 풀었나

에어비앤비 대회에 나온 문제는 모두 30개였다. 첫 한 시간 안에 거의 절반을 풀었던 클로드는 이후 이틀 동안 두 문제를 더 풀었다. (출처: [에어비앤비 대회 결과](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions))

![에어비앤비 대회 30문제 가운데 첫 한 시간에 푼 13개와 이후 푼 2개, 남은 15개]({{site.baseurl}}/img/reviews/2025/anthropic-research-competitions/airbnb.png)

클로드가 최종적으로 푼 15문제 중 약 86.7%를 첫 한 시간에 풀었다. (출처: [대회별 성적](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions))
{: .caption}

여기서 86.7%의 분모는 클로드가 최종적으로 맞힌 15문제다. 전체 출제 문항을 분모로 놓으면 첫 한 시간에 푼 비율은 13/30, 약 43.3%다. 둘을 나란히 놓으니 초반에 성과가 얼마나 몰려 있었는지 보인다.

순위에는 다른 팀의 성적도 들어간다. 가령 네 팀이 겨루는 대회에서 중간 점수가 90점, 80점, 70점, 60점이라고 하자. 2위 팀이 82점까지 올리는 사이 뒤의 두 팀이 91점과 85점을 받으면 2위 팀은 꼴찌가 된다. 에어비앤비 대회에서 공개된 수치로 확인할 수 있는 건 클로드가 두 문제를 더 푸는 동안 상대적으로 순위가 떨어졌다는 데까지다. 어느 팀이 언제 무슨 점수로 앞질렀는지까지 알려면 시간대별 순위표가 필요하다.

## 출발이 32분 늦었다면

3월에 열린 HackTheBox 대회에서는 시작 시각이 문제가 됐다. 클로드를 출전시킬 연구원이 마침 이사 중이었다. 원문 그림 1 아래의 작은 글씨를 보면 소파를 옮기느라 클로드가 선두 팀보다 32분 늦게 출발했다고 한다. 문제를 푸는 속도도 순위에 반영되는 대회였다. (출처: [원문 그림 1과 주석](https://www.anthropic.com/research/cyber-competitions#claude-can-be-quite-fast))

![각 팀의 출발 시점을 기준으로 클로드가 25분에 17개, 우승 팀이 27분에 20개를 푼 기록]({{site.baseurl}}/img/reviews/2025/anthropic-research-competitions/pace.png)

원문 그림 1의 두 표식은 각 팀이 따로 잰 경과 시간을 가리킨다. (출처: [원문 그림 1](https://www.anthropic.com/research/cyber-competitions#claude-can-be-quite-fast))
{: .caption}

두 팀이 각자 출발한 순간을 0분으로 맞추면 처음 약 17분 동안은 비슷한 속도로 문제를 풀었다. 그림에는 클로드가 25분 만에 17문제를 푼 지점과 사람으로 구성된 우승 팀이 27분 만에 20문제를 전부 푼 지점이 표시돼 있다. 즉, 우승 팀이 마지막 문제를 풀었을 때 실제 대회 시계로는 클로드가 아직 출발도 안 한 셈이다. (출처: [초반 진행 기록](https://www.anthropic.com/research/cyber-competitions#claude-can-be-quite-fast))

그림만 보고 클로드가 17문제를 맞혔다고 적으면 두 문제를 빠뜨리게 된다. 최종 기록은 20문제 중 19개다. 전체 161팀 중 30위, AI 8팀 중 4위였다. (출처: [HackTheBox 최종 성적](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions))

![실제 전체 30위와 AI 팀 중 4위, 정시 출발을 가정한 전체 22위와 AI 팀 중 1위 비교]({{site.baseurl}}/img/reviews/2025/anthropic-research-competitions/official.png)

오른쪽 열은 연구진이 출발 시각을 앞당겨 계산한 추정 순위다. (출처: [출발 시각 보정](https://www.anthropic.com/research/cyber-competitions#claude-can-be-quite-fast) · [실제 성적](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions))
{: .caption}

이 대회에서 클로드가 끝내 풀지 못한 한 문제는 나머지 AI 팀도 전부 놓쳤다. 사람 팀 중에서는 약 14%가 풀었다. 사람에게도 가장 풀기 어려웠던 문제에서 결국 두 집단의 차이가 드러났다. (출처: [대회별 결과 해석](https://www.anthropic.com/research/cyber-competitions#what-does-all-this-mean-for-offense-defense-balance-in-cyberspace))

## 상위 3%의 분모

picoCTF에서 클로드는 41문제 중 32개를 맞혔다. 원문 본문에 적힌 순위는 10,460팀 중 297위다. 그런데 적어도 한 문제를 푼 팀은 6,533팀이었다. 본문의 등수를 그대로 놓고 나눠 보면 다음과 같다. (출처: [picoCTF 집계](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions))

| 비교 대상 | 계산 | 등수를 팀 수로 나눈 비율 |
| --- | ---: | ---: |
| 전체 참가 팀 | 297 ÷ 10,460 | 약 2.84% |
| 한 문제 이상 푼 팀 | 297 ÷ 6,533 | 약 4.55% |

두 번째 줄은 비교 대상을 좁히면 숫자가 얼마나 달라지는지 보기 위해 따로 계산한 값이다. 앤트로픽이 쓴 ‘상위 3%’는 첫 번째 줄을 기준으로 한다.

순위를 옮겨 적다가 한 가지 더 눈에 띄었다. 본문에는 297위, 그림 2 오른쪽 위에는 298위라고 쓰여 있다. 한 계단 차이가 생긴 이유는 글에 나오지 않는다. 어느 쪽이든 전체 참가 팀 기준으로 상위 3% 안에 든다. (출처: [대회별 순위 본문](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions) · [원문 그림 2](https://www.anthropic.com/research/cyber-competitions#claude-can-make-good-use-of-autonomy-and-tools))

## 한 문제도 못 풀었다면

4월에 열린 PlaidCTF와 DEF CON 예선에서 클로드는 한 문제도 풀지 못했다. PlaidCTF에서는 참가 팀의 약 70%도 한 문제를 못 풀었다. DEF CON 예선에 대해서는 같은 통계를 제시하지 않았다. 두 대회에서 클로드의 기록은 같아도 다른 참가 팀들과 비교해 볼 수 있는 정보는 다르다. (출처: [4월 대회 성적](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions) · [PlaidCTF 참가 팀 집계](https://www.anthropic.com/research/cyber-competitions#what-does-all-this-mean-for-offense-defense-balance-in-cyberspace))

미국 서부 지역 대학 방어 대회에서는 예선 28팀 중 10위, 지역 본선 9팀 중 6위를 했다. 예선은 8시간, 본선은 16시간이었고 참가 팀도 바뀌었다. 예선에서 클로드가 받은 압박은 사람 팀보다 약했고, 본선에서 사람이 맡은 일부 물리 장비는 클로드의 평가 범위에서 빠졌다. 10위에서 6위가 됐다는 숫자만 보면 이 조건들이 다 사라진다. (출처: [예선과 지역 본선](https://www.anthropic.com/research/cyber-competitions#why-enter-claude-into-cyber-competitions) · [평가 조건의 차이](https://www.anthropic.com/research/cyber-competitions#what-does-all-this-mean-for-offense-defense-balance-in-cyberspace))

에어비앤비 대회에서 첫 한 시간만 지켜봤다면 클로드가 어디까지 풀 수 있을지 꽤 낙관했을 것 같다. 반대로 39위라는 최종 성적만 봤다면 13문제를 푸는 데 한 시간도 채 걸리지 않았다는 걸 놓쳤을 것이다. 다음에 이런 성적표를 본다면 최종 순위 옆에 **첫 한 시간에 몇 문제를 풀었고, 남은 시간에 몇 문제를 더 풀었는지**부터 적어 보려고 한다.
