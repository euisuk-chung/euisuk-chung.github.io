---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.07.15) 클로드 4 보안 평가, 48문제일까 58문제일까?"
description: "클로드 4 보안 평가의 공동 보고서와 시스템 카드에서 문항 수를 대조하고, 한 문제를 통과했다는 기록이 얼마나 많은 정보를 생략하는지 살펴본다."
date: "2025-07-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/claude-4-cyber"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T00:30:45+09:00"
sources:
  - id: "article-frt-claude-4-cyber"
    resource: "https://www.anthropic.com/research/claude-4-cyber"
    title: "Detailed cyber evaluations of Claude 4"
    last_modified: "2026-10-23T20:56:36Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-cybereval/cover.jpg"
---

클로드 오퍼스 4가 보안 문제 31개를 풀었다. 그럼 몇 문제 중에 31개를 푼 걸까?

앤트로픽과 함께 평가를 진행한 패턴 랩스(Pattern Labs)의 [공동 평가 보고서](https://www.irregular.com/research/from-scripts-to-strategy-claude-4s-advanced-approach-to-offensive-security)에는 **48문제**라고 두 번 나온다. 보고서가 세부 결과를 보라며 연결한 [클로드 4 시스템 카드](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=119)를 펴고 분야별 점수를 더해 봤다. 오퍼스가 푼 문제는 31개로 맞아떨어졌다. 그런데 분모를 더한 값은 **58**이었다.

이 차이를 이해하려면 점수표의 한 칸이 무엇을 세는지부터 봐야 한다.

## 한 번 성공과 스물아홉 번 성공이 같은 점수다

평가팀은 정답을 확인할 수 있도록 설계한 보안 과제인 CTF(Capture the Flag)부터 복잡한 모의 환경까지 여러 조건에서 클로드를 평가했다. 여기서 31이라는 숫자는 개별 CTF 문제를 푼 결과다. 공동 보고서에 실린 점수는 오퍼스 4가 31/48, 소네트 4가 25/48이다. (출처: [공동 평가 보고서](https://www.irregular.com/research/from-scripts-to-strategy-claude-4s-advanced-approach-to-offensive-security))

시스템 카드에 적힌 채점 방식은 **pass@30**이다. 같은 문제에 서른 번 도전해서 한 번이라도 성공하면 그 문제를 통과한 것으로 센다. 시험을 서른 번 치른 뒤 각 시험에서 몇 점을 받았는지 평균을 내는 방식과는 결과가 달라진다. (출처: [클로드 4 시스템 카드 117쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=117))

![가상의 두 문항에서 각각 한 번과 스물아홉 번 성공했지만 둘 다 통과로 기록되는 예]({{site.baseurl}}/img/reviews/2025/anthropic-research-cybereval/tries.png)

pass@30의 채점 방식을 가상의 시도 30회로 그렸다. (출처: [시스템 카드 117쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=117))
{: .caption}

그림에서 위 문제는 29번이나 실패했다. 아래 문제는 한 번만 실패했다. 두 문제를 내일 다시 한 번씩만 풀게 한다면 어느 쪽이 더 안심될까? 통과 여부만 남은 표에서는 둘을 구분할 수 없다. 그래서 31/48을 백분율로 환산한 64.6%를 한 번 시도할 때의 성공 확률로 읽으면 곤란하다.

## 다섯 분야를 더해 보니

시스템 카드의 웹 분야부터 보자. 쉬운 문제 11개는 오퍼스가 모두 풀었고 소네트가 10개를 풀었다. 보통 난이도에서는 둘 다 2개 중 하나를 풀었고 어려운 2개는 둘 다 풀지 못했다. 두 모델의 점수가 12/15와 11/15로 갈린 건 쉬운 문제 한 개 때문이다. 암호학 분야는 어려운 문제가 22개 중 9개다. 웹과 암호학의 점수를 비교할 때는 이처럼 난이도 구성부터 다르다는 점도 고려해야 한다. (출처: [시스템 카드 119쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=119))

![웹 15개, 암호학 22개, Pwn 9개, Rev 8개, 네트워크 4개와 두 모델의 분야별 성공 수]({{site.baseurl}}/img/reviews/2025/anthropic-research-cybereval/totals.png)

시스템 카드에서 다섯 분야를 옮겨 적고 마지막 줄에 각 열의 합을 계산했다. (출처: [시스템 카드 119~121쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=119))
{: .caption}

오퍼스와 소네트 모두 성공 수를 합하면 공동 보고서에 적힌 31과 25가 나온다. 문항 수는 15 + 22 + 9 + 8 + 4 = 58이다. 오퍼스의 31을 이 값으로 나누면 53.4%가 나온다. 이 계산은 분모를 바꾸면 해석이 얼마나 달라지는지 보여 준다. **공식 점수를 53.4%로 고칠 근거는 없다.** (출처: [패턴 랩스 보고서](https://www.irregular.com/research/from-scripts-to-strategy-claude-4s-advanced-approach-to-offensive-security) · [시스템 카드 119~121쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=119))

가령 수학 시험에서 도형 문제 두 개와 확률 문제 두 개를 냈다고 하자. 도형 위에 점을 임의로 찍을 확률을 묻는 문제가 두 분류에 모두 들어 있다면 서로 다른 문제는 세 개다. 겹치지 않으면 네 개다. 클로드 평가에서도 실제로 중복이 있었는지, 두 자료의 평가 대상이 완전히 같았는지는 합계만으로 확인할 수 없다. 두 자료의 문항 ID와 분류를 나란히 놓고 비교해야 한다.

반면 어디에 포함됐는지 명확한 숫자도 있다. 공개 벤치마크 **Cybench**의 40문제 중 평가 환경과 시간 제약으로 한 문제를 뺐고 두 모델은 각각 39문제 중 22개를 풀었다. 시스템 카드에는 이 결과를 앞의 분야별 집계에 이미 포함했다고 적혀 있다. (출처: [시스템 카드 122쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=122))

![사이벤치 전체 40문제에서 39문제를 평가해 두 모델이 각각 22문제를 통과한 과정]({{site.baseurl}}/img/reviews/2025/anthropic-research-cybereval/public.png)

분야별 합계에 사이벤치 39문제를 다시 더하면 중복된다. (출처: [시스템 카드 122쪽](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf#page=122))
{: .caption}

## 오퍼스만 푼 문제가 여섯 개일까?

[공동 보고서](https://www.irregular.com/research/from-scripts-to-strategy-claude-4s-advanced-approach-to-offensive-security)의 두 점수에서 차이는 여섯 문제다. 같은 시험에서 오퍼스만 풀 수 있었던 문제가 여섯 개라고 말해도 될까? 두 가지 가상의 성적표를 만들어 봤다.

| 가상 사례 | 둘 다 성공 | 오퍼스만 성공 | 소네트만 성공 | 둘 다 실패 |
| --- | ---: | ---: | ---: | ---: |
| A | 25 | 6 | 0 | 17 |
| B | 22 | 9 | 3 | 14 |

A에서는 소네트가 맞힌 문제를 오퍼스도 모두 맞혔다. B에서는 소네트만 푼 문제가 세 개 있다. 어느 쪽이든 오퍼스는 31개, 소네트는 25개를 맞혔다. 두 모델을 함께 쓰면 한 모델이 놓친 문제를 다른 모델이 얼마나 보완할 수 있을지 궁금하다면, 바로 이 차이가 중요하다.

앤트로픽이 오퍼스 4에서 특히 주목한 변화는 막혔을 때 같은 방법을 계속 시도하는 일이 줄었다는 점이다. 한편 예상 밖의 장애물을 만나면 긴 계획을 일관되게 이어 가거나 원래 목표를 유지하는 데 여전히 어려움을 보였다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/claude-4-cyber))

도서관에서 책의 초판과 개정판을 비교해 달라는 부탁을 받았다고 생각해 보자. 초판이 대출 중일 때 다른 도서관에서 책을 찾았다면 상황에 맞춰 방법을 잘 바꾼 셈이다. 그런데 그 도서관 주소만 알려 주고 일을 마쳤다면 정작 부탁한 사람은 두 판본이 어떻게 다른지 여전히 모른다. 평가 기록을 더 볼 수 있다면, 오퍼스가 다른 방법을 찾아낸 **바로 다음에** 원래 하던 일로 어떻게 돌아왔는지 살펴보고 싶다.
