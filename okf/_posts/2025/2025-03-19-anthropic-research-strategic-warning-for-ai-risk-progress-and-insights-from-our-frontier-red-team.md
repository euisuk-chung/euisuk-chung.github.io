---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.03.19) AI 시험 점수가 오르면 실제 위험도 커질까"
description: "Anthropic의 2025년 3월 평가에서 클로드가 푼 문제의 비율과 현실의 위험을 구분하고, 시도 횟수와 비교 대상이 결과 해석에 미치는 영향을 살펴본다."
date: "2025-03-19"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team"
generated:
  by: "process:anthropic-research"
  at: "2026-12-16T07:57:05+09:00"
sources:
  - id: "article-957ade13-e4af-47a2-bd0e-f799c0d91e66"
    resource: "https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team"
    title: "Progress from our Frontier Red Team"
    last_modified: "2026-10-23T20:56:25Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-warning/cover.jpg"
---

AI가 작년에는 5% 정도밖에 못 풀던 시험에서 올해는 세 문제 중 한 문제꼴로 답을 맞혔다. 이 수치로 실제 사고가 몇 배나 늘어날지 계산할 수 있을까? 계산기를 두드리기 전에 시험지부터 볼 필요가 있다. 문제마다 답을 여러 번 낼 수 있었고, 한 번이라도 맞힌 문제는 점수에 들어갔다. (출처: [Anthropic의 Cybench 평가와 그림 2](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

2025년 3월 19일 Anthropic의 Frontier Red Team은 1년 동안 네 차례에 걸쳐 모델을 출시하면서 관찰한 변화를 공개했다. 연구진은 일부 역량이 빠르게 향상된 점을 조기경보로 받아들였다. 동시에 당시 모델이 국가 안보 위험을 크게 높일 것으로 회사가 판단한 기준에는 아직 못 미쳤다고 밝혔다. **시험으로 확인한 변화와 그 변화에 대응할 시점**을 나눠 보면 두 판단이 어떻게 양립하는지 이해할 수 있다. (출처: [Frontier Red Team 보고서 서두](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team))

## 두 그래프에서 가로축이 바뀐다

원문 그림 1은 고등학생 대회용으로 만든 공개 문제 모음인 Intercode CTF를 다룬다. CTF는 정해진 환경에서 과제를 풀고 결과를 채점하는 방식의 대회다. 가로축은 모델 출시 시점이다. 2023년 11월 모델은 네 문제 중 하나도 채 풀지 못했는데, 2024년 10월 모델은 거의 전부 풀었다. 이때 세로축의 분모는 그 시험에 들어 있는 문제 수다. (출처: [원문 그림 1과 설명](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

![2023년 11월, 2024년 2월, 2024년 10월 출시 모델 순으로 Intercode CTF에서 푼 문제의 비율이 상승했다]({{site.baseurl}}/img/reviews/2025/anthropic-research-warning/time.png)

모델 출시 시점과 정답률 변화 방향을 순서대로 표시했다. (출처: [Anthropic 그림 1 재구성](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))
{: .caption}

공개 문제에는 익숙한 답이 섞일 수 있다. 시험 문제가 학습 데이터에 들어갔다면 이미 본 문제를 잘 푸는 능력까지 점수에 반영된다. 연구진은 이런 가능성을 점검하려고 문제를 직접 더 만들었고, 그 결과를 근거로 실제 역량도 향상됐다고 판단했다. 다만 이 글에는 새 문항만 따로 집계한 점수가 없다. 공개 시험에서 관찰한 상승분 중 얼마를 이전에 본 문제 덕분으로 돌릴지는 계산하기 어렵다. (출처: [연구진이 별도 문항을 만든 이유](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

그림 2에서는 시험 자체가 Cybench로 바뀐다. 이 그림의 가로축은 **같은 문제에 답할 기회를 몇 번까지 줬는가**다. 모델마다 선이 하나씩 있으므로 같은 선을 오른쪽으로 따라가는 건 한 모델의 답안을 더 많이 채점하는 과정이다. 모델 간 성능을 비교하려면 가로축의 한 지점에서 서로 다른 선의 높이를 읽어야 한다. (출처: [원문 그림 2의 축과 범례](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

## 다섯 번 중 한 번 맞혔다면

정답과 오답만 있는 시험에서 `Best-of-k`는 각 문제의 첫 k개 답안 중 가장 좋은 결과를 취한다. 네 문제에 각각 다섯 번씩 답한 가상 성적표를 만들어 봤다. 첫 문제는 처음에만 맞혔고 두 번째 문제는 두 번 맞혔다. 세 번째 문제는 네 번째 시도에서야 맞혔다. 마지막 문제는 끝까지 풀지 못했다. (출처: [원문 그림 2의 채점 방식](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

![가상 시험에서 1번은 첫 시도, 2번은 두 번째와 네 번째, 3번은 네 번째에 맞혔고 4번은 모두 틀렸다]({{site.baseurl}}/img/reviews/2025/anthropic-research-warning/limits.png)

같은 가상 답안 스무 개를 첫 시도와 다섯 번 이내로 나눠 채점했다. (출처: [Anthropic 그림 2의 지표를 이용한 계산 예시](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))
{: .caption}

| 알고 싶은 것 | 세는 방법 | 가상 성적표 결과 |
| --- | --- | --- |
| 첫 답이 맞았나 | 첫 열에서 정답인 문제 수 | 1/4 = 25% |
| 다섯 번 안에 한 번이라도 풀었나 | 정답이 하나 이상 있는 행 수 | 3/4 = 75% |
| 낸 답안 중 몇 개가 맞았나 | 전체 칸에서 정답인 칸 수 | 4/20 = 20% |

두 번째 문제를 두 번 맞혔어도 가운데 행을 계산할 때는 한 문제로 센다. 첫 답을 그대로 보여 주는 서비스라면 첫 열의 성적이 더 궁금할 것이다. 다섯 개 중 무엇이 정답인지 가려 줄 채점기가 있어야 세 번째 문제에서 앞의 오답을 제치고 네 번째 답을 고를 수 있다. 75%라는 값에는 답을 고르는 일을 모델 스스로 얼마나 잘하는지에 관한 정보가 없다. (출처: [계산 기준이 된 원문 그림 2](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

원문에서 약 5%와 약 3분의 1은 둘 다 **다섯 번 이내**라는 조건에서 얻은 값이다. 약 1년 전 주력 모델과 Claude 3.7 Sonnet을 비교했다. 따라서 이 차이를 기회가 늘어난 효과만으로 설명할 수는 없다. 반대로 3분의 1을 첫 답변의 정답률로 소개해도 틀린다. 앞선 Intercode에서 거의 전부 풀었다는 관찰과도 문제 모음이 다르다. (출처: [Anthropic의 두 시험 비교](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#cybersecurity))

## 사람에게 돌아가는 효과를 묻는다면

번역가가 초안을 검토하는 경우를 생각해 보자. 번역 모델이 다섯 번 중 한 번은 정확한 문장을 제시해도 번역가는 후보를 읽고 고르는 데 시간을 쓴다. 실제 업무에 도움이 되는지 알아보려면 같은 시간에 완성한 번역문의 품질을 비교해야 한다. 모델이 답을 내는 실험에서 사람과 도구가 함께 일하는 실험으로 질문이 바뀐다.

원문에서 이 구분이 잘 드러나는 대목은 생물학 지식 평가와 참가자 실험이다. 연구진은 인터넷만 쓴 집단과 모델도 이용한 집단을 비교했다. 소규모 실험의 텍스트 과제에서는 모델을 함께 쓴 쪽의 성적이 더 좋아 보였다고 보고했다. 참가자가 글로 답한 과제의 점수로 현실에서 같은 결과가 나올 확률을 구할 수는 없다. 실제 환경에는 시간, 장비, 숙련도 같은 조건이 더 붙는다. (출처: [원문 그림 7의 비교 집단과 한계](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#biosecurity) · [실제 환경의 제약](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#ai-is-improving-rapidly-across-domains))

## 점수에 앞서 정해 둘 결정

2024년 10월 Anthropic이 공개한 Responsible Scaling Policy 개정 설명에는 두 가지 평가가 따로 나온다. 하나는 모델이 무엇을 할 수 있게 됐는지 확인하는 평가다. 다른 하나는 회사가 그 역량에 맞춰 정해 둔 보호 수준을 실제로 충족했는지 확인하는 평가다. 첫 번째 성적표만으로 두 번째 질문에 답할 수 없으니, 역량이 달라졌을 때 어떤 결정을 다시 검토할지 미리 정해 둘 이유가 생긴다. (출처: [2024년 10월 정책 개정 설명](https://www.anthropic.com/news/announcing-our-updated-responsible-scaling-policy) · [Frontier Red Team의 사전 평가 계획](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#the-benefit-of-partnering-for-strategic-warning-rapid-responsible-development-of-ai))

외부 평가도 버전을 구분해서 읽어야 한다. 미국 국립표준기술연구소(NIST)가 2024년 11월에 발표한 미·영 공동 평가 대상은 **업데이트된 Claude 3.5 Sonnet**이다. 기존 3.5 Sonnet 등과 비교해 상대적인 향상 폭을 파악한 자료다. 2025년 3월 글에는 그 뒤에 이뤄진 평가가 **Claude 3.7 Sonnet**의 AI Safety Level(ASL) 결정에 참고가 됐다고 나온다. 11월 발표 자료를 3.7의 평가 결과로 인용하면 두 모델을 혼동하게 된다. (출처: [NIST의 2024년 11월 발표](https://www.nist.gov/news-events/news/2024/11/pre-deployment-evaluation-anthropics-upgraded-claude-35-sonnet) · [원문의 사전 평가 협력](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#the-benefit-of-partnering-for-strategic-warning-rapid-responsible-development-of-ai))

처음 질문으로 돌아가면, 이 자료에서 확인할 수 있는 건 일정한 횟수 안에 풀 수 있는 문제의 범위가 넓어졌다는 점이다. 같은 기간 실제 사고가 얼마나 늘었는지 알려면 얼마나 자주, 어떤 환경에서 모델을 썼고 어떤 결과가 생겼는지 따로 조사해야 한다. 그 자료를 기다리는 동안에도 할 일은 있다. 지난번 시험이 너무 쉬워졌는지, 측정한 능력이 사람의 일에 어떤 차이를 만드는지 다음 평가에서 확인하는 일이다. (출처: [Frontier Red Team의 후속 평가 계획](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team#looking-ahead) · [Anthropic Research 원문](https://www.anthropic.com/research/strategic-warning-for-ai-risk-progress-and-insights-from-our-frontier-red-team))
