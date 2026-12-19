---
type: "Blog Post"
title: "[Anthropic][Science] (26.06.08) 생명과학 데이터 수집에서 재현성이 중요한 이유"
description: "생명과학 데이터 연구에서 에이전트가 수집 조건과 결과를 일관되게 검증하기 어려웠던 사례를 정리합니다."
date: "2026-06-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/agents-in-biology"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-426ad506-d080-451f-bf4c-ea273d33731f"
    resource: "https://www.anthropic.com/research/agents-in-biology"
    title: "Paving the way for agents in biology"
    last_modified: "2026-10-09T00:31:39Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-biology/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-agents-in-biology/"
---

도서관에 이번 주 신간 목록을 두 번 물어봤다고 가정해 보겠습니다. 처음엔 《봄》, 《여름》, 《가을》, 《겨울》이 나왔습니다. 다음엔 마지막 책만 《장마》로 바뀌었습니다. 검색 결과 화면에는 두 번 다 ‘4건’이라고 뜹니다. 건수만 기록해 뒀다면 나중에 누가 어떤 책을 참고했는지 확인하기 어렵습니다.

앤스로픽의 로라 뤼베르트(Laura Luebbert)가 소개한 생명과학 연구에도 비슷한 문제가 등장합니다. 같은 질문을 받은 AI 에이전트가 매번 같은 자료를 내놓을까요? 세 번 모두 같은 목록을 내놨다면 그 목록을 믿고 써도 될까요? 두 질문은 답이 다를 수 있습니다. (출처: [앤스로픽의 생명과학 에이전트 연구](https://www.anthropic.com/research/agents-in-biology))

## 검색 기록과 분석용 데이터는 다릅니다

연구진은 VirBench라는 평가에 질문 120개를 담고, 비교 기준으로 쓸 답안을 직접 확인했습니다. 여섯 시스템의 평균 정확도를 비교했고 같은 질문을 세 번 했을 때 답이 얼마나 달라지는지도 살폈습니다. 에이전트가 스스로 자료를 찾는 조건에서는 같은 시스템도 실행할 때마다 상당히 다른 답을 내놓는 경우가 있었다고 합니다. (출처: [평가 설계와 반복 관찰 결과](https://www.anthropic.com/research/agents-in-biology#what-happens-when-agents-try-anyway))

이 차이를 도서관 예시로 살펴보겠습니다. 도서관이 확정한 목록의 마지막 책이 《겨울》이라고 해 보죠. 에이전트가 세 번 다 《겨울》 대신 《장마》를 넣었다면 답변끼리는 완전히 일치합니다. 그런데 기준 목록과 대조하면 매번 한 권이 빠지고 엉뚱한 한 권이 들어갔습니다.

![도서관 기준 목록의 마지막 책은 겨울이고 세 번 반복한 답변의 마지막 책은 모두 장마인 가상 사례](/img/reviews/2026/anthropic-research-biology/repeat.png)

세 답변이 같아도 기준 목록과 다를 수 있습니다. 연구의 반복 평가를 설명하려고 만든 가상 사례입니다. (출처: [정확도와 재현성에 관한 원문 논의](https://www.anthropic.com/research/agents-in-biology#what-happens-when-agents-try-anyway))
{: .caption}

반대로 평균이 같아도 답변이 달라지는 경우가 있습니다. 도서 예시에서만 간단히 정답에 포함된 책을 몇 권 맞혔는지 세어 보겠습니다. 세 번에 걸쳐 3권, 3권, 3권을 맞힌 경우와 4권, 2권, 3권을 맞힌 경우의 평균은 모두 3권입니다. 첫 번째는 맞힌 권수가 일정하고 두 번째는 들쭉날쭉합니다. 더구나 세 번 다 3권을 맞혔더라도 매번 같은 책을 빠뜨렸는지는 권수만 보고 알 수 없습니다.

## 조건이 같은 작업은 결과도 비교할 수 있어야 합니다

원문 그래프는 에이전트가 스스로 처리한 조건과 자료를 가져오는 방식을 고정한 조건을 나란히 보여 줍니다. 아래 그림은 원문에서 두 조건을 모두 비교한 여섯 시스템만 순서대로 옮겼습니다. 각 줄의 왼쪽과 오른쪽은 같은 시스템입니다. (출처: [VirBench 평균 정확도 그래프](https://www.anthropic.com/research/agents-in-biology))

![여섯 시스템의 평균 정확도가 단독 조건에서 16.9~91.3%, 자료 접근 방식을 고정한 조건에서 90.0~99.7%인 비교표](/img/reviews/2026/anthropic-research-biology/both.png)

두 열의 눈금은 0~100%로 같습니다. 원문 막대 위 평균값을 옮겼고 오차 막대와 별도 단독 비교군은 생략했습니다. (출처: [원문 그래프 Agent accuracy on VirBench](https://www.anthropic.com/research/agents-in-biology))
{: .caption}

가령 다섯 번째 줄은 Claude Opus 4.7입니다. 두 조건의 평균 정확도는 83.2%와 98.3%로 15.1%포인트 차이가 납니다. 이번에는 한 줄을 따라가는 대신 각 열에서 가장 긴 막대와 가장 짧은 막대를 찾아보겠습니다. (출처: [시스템별 두 조건의 평균](https://www.anthropic.com/research/agents-in-biology))

첫 번째 조건에서는 최고 91.3%에서 최저 16.9%를 빼면 74.4%포인트입니다. 두 번째 조건에서는 최고 99.7%와 최저 90.0%의 차이가 9.7%포인트입니다. 본문에는 두 번째 조건에서 모두 90%를 넘겼다고 적혀 있지만 그래프의 두 번째 줄에는 소수점 한 자리까지 90.0%로 표시돼 있어 그림의 표기를 따랐습니다. (출처: [원문의 평균 정확도 그래프와 본문 설명](https://www.anthropic.com/research/agents-in-biology))

![각 조건에서 최고 평균과 최저 평균의 차이가 74.4%포인트와 9.7%포인트로 나타난 계산](/img/reviews/2026/anthropic-research-biology/spread.png)

여섯 시스템의 평균값 사이에 얼마나 차이가 나는지 계산했습니다. 한 시스템을 반복해서 측정한 변동 폭과는 구분해야 합니다. (출처: [VirBench 결과 그래프](https://www.anthropic.com/research/agents-in-biology))
{: .caption}

연구진은 두 번째 조건에서는 같은 시스템을 여러 번 실행했을 때 생기는 차이도 대부분 사라졌다고 보고했습니다. 이 대목은 본문에서 따로 확인해야 합니다. 위에서 구한 9.7%포인트는 서로 다른 시스템의 평균을 비교한 값이라 특정 시스템이 세 번에 걸쳐 어떤 답을 냈는지는 알려 주지 않습니다. (출처: [반복 실행 결과에 대한 저자의 설명](https://www.anthropic.com/research/agents-in-biology))

## 99.7%만으로는 알 수 없는 것

가장 높은 평균 정확도는 99.7%였습니다. 이 숫자만으로 지금 받은 답변에 몇 개의 항목이 빠졌는지, 다음 질문에 완전한 목록을 받을 확률이 얼마인지는 알 수 없습니다. 연구진이 평가한 범위도 자료를 모으는 과제까지입니다. 그 자료를 바탕으로 연구자가 내린 과학적 결론의 정확도까지 측정한 값은 아닙니다. (출처: [연구에서 평가한 과제](https://www.anthropic.com/research/agents-in-biology#what-happens-when-agents-try-anyway) · [결과와 해석](https://www.anthropic.com/research/agents-in-biology))

도서관 이야기로 돌아가서 조건을 하나 바꿔 보죠. 월요일에는 마지막 책이 《겨울》이었는데 화요일에 도서관이 명단을 정정해 《장마》로 바꿨다면 어떨까요? 월요일의 첫 답변과 화요일의 두 번째 답변은 달라도 둘 다 맞을 수 있습니다. 그래서 저는 ‘신간 4건’이라는 숫자 옆에 어느 날의 목록을 기준으로 삼았는지, 실제로 어떤 네 권이 들어 있었는지 함께 남기겠습니다. 그래야 답이 달라졌을 때 원래 자료가 바뀐 건지, 같은 자료를 두고도 다른 답이 나온 건지 구분할 수 있습니다.
