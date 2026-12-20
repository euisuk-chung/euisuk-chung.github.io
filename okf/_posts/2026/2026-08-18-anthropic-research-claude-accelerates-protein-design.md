---
type: "Blog Post"
title: "[Anthropic][Science] (26.08.18) 단백질 후보 평가와 화학 데이터 분석에서 Claude를 시험하다"
description: "앤스로픽이 발표한 단백질 결합과 화학 데이터 분석의 결과, 두 평가의 확인 범위를 정리합니다."
date: "2026-08-18"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/Claude-accelerates-protein-design"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:38:28+09:00"
sources:
  - id: "article-3b54af01-9c82-4bf9-9531-0f6e1d76f2d3"
    resource: "https://www.anthropic.com/research/Claude-accelerates-protein-design"
    title: "How Claude is accelerating protein design and analytical chemistry"
    last_modified: "2026-11-13T22:37:05.601Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-proteins/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-accelerates-protein-design/"
---

15개 중 14개. 앤스로픽이 발표한 단백질 연구 결과입니다. 나눠 보면 약 93.3%입니다. 이 숫자만 보고 Claude가 제안한 후보 열 개 중 아홉 개꼴로 결합이 확인됐다고 읽으면 실제 결과와 꽤 멀어집니다. 여기서 15개는 후보가 아니라 **결합 여부를 알아보려 한 상대, 즉 표적의 수**입니다. (출처: [앤스로픽의 연구 소개](https://www.anthropic.com/research/Claude-accelerates-protein-design) · [표적별 평가 결과](https://www.anthropic.com/research/Claude-accelerates-protein-design#claudes-performance-on-the-targets))

같은 글에는 Claude가 화학 분석 보고서를 작성한 사례도 나옵니다. 단백질 평가에는 Mythos Preview와 Opus 4.8을, 화학 데이터 분석에는 Opus 5를 썼습니다. 앞에서는 실험에서 결합이 확인됐는지, 뒤에서는 같은 시료에 대한 두 보고서의 숫자가 얼마나 가까운지 비교했습니다. 두 결과를 읽을 때 가장 궁금했던 건 연구진이 무엇을 한 건으로 셌고, 누구의 결과와 대조했는지였습니다. (출처: [연구 요약과 평가에 사용한 모델](https://www.anthropic.com/research/Claude-accelerates-protein-design))

## 결합 후보와 표적의 성공률

먼저 표적마다 칸을 하나씩 그려 봤습니다. 해당 표적에 결합하는 후보를 하나라도 확인하면 한 칸을 칠합니다. 두 개를 확인하든 열 개를 확인하든 칠하는 칸은 하나입니다. 이번 발표에서 색이 칠해진 칸은 15개 중 14개였습니다. (출처: [표적별 평가 결과](https://www.anthropic.com/research/Claude-accelerates-protein-design#claudes-performance-on-the-targets))

![표적 15개 가운데 결합 후보를 하나 이상 확인한 14개를 청록색으로 표시한 그림](/img/reviews/2026/anthropic-research-proteins/target.png)

칸 하나가 표적 하나다. 발표문의 합계로 다시 그렸고 칸의 위치에는 의미가 없다. (출처: [표적별 평가 결과](https://www.anthropic.com/research/Claude-accelerates-protein-design#claudes-performance-on-the-targets))
{: .caption}

이번에는 후보를 하나씩 세어 보죠. 앤스로픽이 본문에 적은 전체 후보 수는 1,320개, 그중 결합이 확인된 후보는 354개입니다. 합계끼리 나누면 약 **26.8%**가 됩니다. 여러 모델의 결과를 합친 수치라 원문의 모델별 그래프에서 막대 하나를 골라 읽은 값과는 다릅니다. 이 합계만으로는 특정 모델 하나가 새로운 표적에서 어떤 성적을 낼지도 알 수 없습니다. (출처: [전체 후보와 결합이 확인된 후보 수](https://www.anthropic.com/research/Claude-accelerates-protein-design#claudes-performance-on-the-targets))

![전체 후보 1,320개 중 결합이 확인된 354개와 나머지 966개의 비율](/img/reviews/2026/anthropic-research-proteins/pool.png)

막대 전체를 후보 1,320개로 놓고 354개가 차지하는 비중을 표시했다. (출처: [앤스로픽의 전체 집계](https://www.anthropic.com/research/Claude-accelerates-protein-design#claudes-performance-on-the-targets))
{: .caption}

학교 세 곳이 대회에 학생을 열 명씩 내보냈다고 가정해 보겠습니다. 학교마다 한 명씩 상을 받으면 세 학교 모두 수상자를 냈지만 상을 받은 학생은 서른 명 중 세 명입니다. 같은 명단으로도 학교 기준 100%, 학생 기준 10%가 나옵니다. 앞의 93.3%와 26.8%도 이런 관계입니다. 둘을 빼서 성능이 얼마나 떨어졌는지 따질 수는 없습니다.

## 외부 평가 기관이 확인한 범위

연구진은 외부 평가 기관인 Adaptyv Bio가 결합 여부를 확인했다고 밝혔습니다. 모델이 낸 답에 모델 스스로 점수를 준 경우와 구별되는 대목입니다. 다만 외부 기관이 측정을 맡은 것과 별도 연구팀이 처음부터 같은 연구를 반복해 비슷한 결과를 얻은 것은 구분해야 합니다. 전자를 근거로 후자까지 확인했다고 쓰면 검증 범위가 달라집니다. (출처: [연구 참여 기관과 역할](https://www.anthropic.com/research/Claude-accelerates-protein-design))

앤스로픽은 일부 표적에서는 어려움을 겪었다고 따로 설명했습니다. 또 결합이 확인됐다는 사실만으로 치료 효과를 판단할 수는 없습니다. 이번 발표에서 15라는 분모를 그대로 남겨 두고 싶은 이유입니다. 독자는 그래야 연구진이 실제로 살펴본 범위가 어디까지인지 알 수 있습니다. (출처: [결과가 좋지 않았던 경우](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-struggled-against-some-targets) · [앤스로픽의 결론](https://www.anthropic.com/research/Claude-accelerates-protein-design))

발표 당시의 이용 범위도 눈여겨볼 만합니다. 의학 연구에 유용한 능력이 위험한 연구에도 쓰일 수 있다는 점을 이중용도(dual-use)라고 합니다. 앤스로픽은 2026년 8월 이 글에서 Claude Fable 5의 일부 생물학 연구 기능을 일반에 개방하지 않았다고 설명했습니다. 앞서 두 모델의 평가 결과를 소개한 부분과 서비스 접근 정책을 설명한 부분은 각각 다른 질문에 답합니다. (출처: [생물학 연구의 이중용도와 접근 정책](https://www.anthropic.com/research/Claude-accelerates-protein-design#agentic-biological-discovery-is-dual-use))

## 화학 데이터의 결과를 기존 분석과 대조했습니다

화학 분석에서는 **같은 시료 한 건**을 두고 나온 숫자들을 비교했습니다. 계약 실험실의 측정 자료를 해석한 Claude Opus 5의 결과와 실험실이 직접 작성한 보고서입니다. 앤스로픽에 따르면 핵자기공명(NMR) 데이터에서 피크별 수소 수의 차이는 0.08 이내였습니다. 순도는 Claude가 96.4%, 실험실이 96.33%로 보고했습니다. (출처: [분석화학 사례와 실험실 비교 결과](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))

![Claude가 보고한 순도 96.4%와 실험실이 보고한 순도 96.33%](/img/reviews/2026/anthropic-research-proteins/purity.png)

발표문에 표시된 자릿수를 유지했다. 두 수치의 차이는 0.07%포인트다. (출처: [순도 비교](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))
{: .caption}

이 차이를 Claude의 평균 오차라고 불러도 될까요? 시계 두 개가 각각 9시 5분과 9시 6분을 가리킨다고 해 보죠. 두 시계의 차이는 1분입니다. 그런데 표준 시각이 9시 정각이면 둘 다 빠릅니다. 시계끼리 얼마나 가까운지와 정확한 시각에서 얼마나 벗어났는지는 별개의 문제입니다.

이번 비교에서 기준으로 삼은 건 실험실이 같은 시료를 분석해 얻은 값입니다. 두 보고서가 표시한 소수점 자릿수도 다릅니다. 따라서 0.07%포인트는 **공개된 두 값을 뺐을 때의 차이**로 읽는 게 적절합니다. 다른 시료에서도 그만큼 가까운지 알려면 여러 시료에서 차이가 어떻게 분포하는지, 유독 차이가 컸던 사례에는 어떤 특징이 있는지 더 봐야 합니다. (출처: [분석 대상과 보고값](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))

## 23분과 19분을 더하면 안 되는 이유

발표문에는 23분, 19분, 25분이라는 시간이 나옵니다. NMR 데이터 처리에 23분, 액체 크로마토그래피 질량분석(LC-MS) 데이터 처리에 19분이 걸렸습니다. 두 작업은 동시에 진행됐고 Claude가 보고서까지 작성한 시점이 25분 이내였습니다. 각각 걸린 시간을 더한 42분은 사용자가 기다린 시간과 다릅니다. (출처: [두 분석의 소요 시간과 보고서 작성](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))

![NMR 분석 23분과 LC-MS 분석 19분을 같은 눈금으로 비교한 막대그래프](/img/reviews/2026/anthropic-research-proteins/time.png)

막대 길이는 각 분석에 걸린 시간이다. 실제 작업별 시작 시각을 나타내는 일정표는 아니다. (출처: [분석 시간](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))
{: .caption}

한편 실험실에서 최종 보고서가 도착한 건 첫 측정으로부터 나흘 뒤였습니다. 여기에는 다른 업무가 끼어들며 발생하는 대기도 포함될 수 있습니다. 이미 측정 자료를 받아 든 Claude가 보고서를 완성할 때까지의 시간과 출발점이 다릅니다. 나흘을 분으로 바꾼 뒤 25로 나누면 그럴듯한 배수가 나오지만, 분석가보다 몇 배 빠른지에 대한 답은 얻기 어렵습니다. (출처: [실험실의 처리 기록과 보고서 전달 시점](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))

![Claude의 분석과 작성에 걸린 시간과 실험실의 첫 측정부터 보고서 도착까지의 경과 시간 비교](/img/reviews/2026/anthropic-research-proteins/wait.png)

실제로 분석한 시간과 의뢰인이 결과를 기다린 시간을 구분해 정리했다. (출처: [두 보고서의 시간 기준](https://www.anthropic.com/research/Claude-accelerates-protein-design#claude-runs-the-analytical-chemistry-workflow))
{: .caption}

분석 담당자에게는 같은 자료를 받은 뒤 검토까지 몇 분이 드는지가 중요할 수 있습니다. 의뢰인이라면 자료를 맡긴 날부터 최종 보고서를 받기까지 며칠이 걸렸는지가 더 궁금하겠죠. 이 글에서 기억해 둘 만한 숫자를 하나씩 고른다면 14개 옆에는 ‘평가한 표적 15개 중’, 0.07%포인트 옆에는 ‘같은 시료 한 건의 두 보고값 차이’, 25분 옆에는 ‘두 분석을 병행하고 보고서를 작성하기까지’라고 적어 두겠습니다.
