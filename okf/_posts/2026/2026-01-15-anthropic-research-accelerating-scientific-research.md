---
type: "Blog Post"
title: "[Anthropic][Science] (26.01.15) 과학자가 AI로 줄인 작업 시간은 어떻게 검증할까"
description: "웨어러블 데이터 분석에 걸린 35분과 전문가의 예상 작업 기간 3주를 비교하고, 연구 시간을 얼마나 아꼈는지 확인하려면 어떤 기록이 필요한지 살펴봅니다."
date: "2026-01-15"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/accelerating-scientific-research"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T17:06:46+09:00"
sources:
  - id: "article-3c5fc1d0-8abc-49ad-85a8-a3ff61746139"
    resource: "https://www.anthropic.com/research/accelerating-scientific-research"
    title: "How scientists are using Claude to accelerate research and discovery"
    last_modified: "2026-12-02T07:43:29.295Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-discovery/cover.jpg"
---

전문가에게 3주쯤 걸릴 일을 AI가 35분 만에 끝냈다고 합니다. ‘35분’에 눈이 가지만, 비교할 때 중요한 단어는 ‘걸릴’입니다. 전문가가 같은 자료를 받아 실제로 3주 동안 분석했다면 두 시간을 나란히 놓고 비교할 수 있겠죠. 원문에 나온 3주는 예상 기간입니다. (출처: [Anthropic의 Biomni 사례](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))

앤트로픽은 2026년 1월 Claude를 연구에 활용한 세 팀을 소개했습니다. 한 팀은 데이터 분석 시간을 보고했고, 다른 팀은 AI가 제시한 설명을 어디까지 믿을지 이야기했습니다. 마지막 팀은 사람과 AI의 결과를 비교할 계획을 설명했습니다. 글을 읽다 보면 이미 확인한 결과와 앞으로 확인하려는 내용이 한 문단 안에서도 바뀝니다. (출처: [과학자들의 Claude 활용 사례](https://www.anthropic.com/research/accelerating-scientific-research))

## 35분 동안 분석한 자료

스탠퍼드 연구진이 만든 에이전트 Biomni가 분석한 웨어러블 기기 기록에는 연속 혈당 측정값, 온도, 신체 활동이 섞여 있었습니다. 참여자는 30명이고 파일은 450개가 넘었습니다. 한 사람에게서 여러 파일이 나올 수 있으니 파일 수로 참여자 규모를 짐작하기는 어렵습니다. (출처: [Biomni의 웨어러블 데이터 분석](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))

![참여자 30명에게서 수집한 450개 넘는 파일에 담긴 연속 혈당, 온도, 신체 활동 기록]({{ site.baseurl }}/img/reviews/2026/anthropic-research-discovery/sample.png)

분석에 쓰인 세 종류의 기록을 원문 설명에 따라 정리했다. (출처: [Anthropic 1절](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))
{: .caption}

여기서 보고한 35분은 Biomni가 자료를 분석하는 데 걸린 시간입니다. 파일을 모으고 정리하는 데 사람이 얼마나 시간을 썼는지, 결과가 나온 후 무엇을 확인했고 몇 번이나 다시 분석했는지까지 단계별로 나오지는 않습니다. 연구 일정을 짜는 입장이라면 이 차이가 꽤 큽니다. 아침에 파일을 건네면 점심 전에 결과를 회의에서 써도 될지 궁금하니까요. (출처: [원문에 보고된 분석 시간과 비교 조건](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))

![Biomni의 시연 시간 35분과 전문가의 예상 소요 기간 3주를 구분한 그림]({{ site.baseurl }}/img/reviews/2026/anthropic-research-discovery/clocks.png)

35분은 시연에서 보고한 값이고 3주는 전문가에게 걸릴 것으로 예상한 기간이다. (출처: [Anthropic 1절](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))
{: .caption}

3주를 분으로 바꾸려는 순간부터 가정이 들어갑니다. 하루에 몇 시간씩 이 작업에 매달리는지, 다른 업무를 보느라 기다리는 시간도 세는지에 따라 비교할 시간이 달라지죠. 두 수치를 나눠 몇 배 빨라졌다고 쓰기 전에 작업의 시작과 끝부터 맞춰야 합니다.

## 화요일에 시계를 두고 나왔다면

결과를 확인하는 데 어떤 일이 남는지 보려고 간단한 예를 만들었습니다. 아래 걸음 수는 Biomni가 분석한 실제 데이터와 무관합니다.

| 요일 | 기기에 남은 걸음 수 | 그날의 상황 |
| --- | ---: | --- |
| 월요일 | 6,000보 | 기기를 착용했다 |
| 화요일 | 기록 없음 | 시계를 두고 나왔다 |
| 수요일 | 8,000보 | 기기를 착용했다 |

이 파일로 하루 평균 걸음 수를 계산해 보죠. 기록이 있는 날만 세면 14,000보를 이틀로 나눠 하루 7,000보입니다. 프로그램이 빈칸에 0을 넣었다면 같은 합계를 사흘로 나눠 약 4,667보가 나옵니다.

![기록이 있는 이틀의 평균 7,000보와 빈칸을 0으로 채웠을 때 사흘의 평균 약 4,667보를 비교한 그림]({{ site.baseurl }}/img/reviews/2026/anthropic-research-discovery/mean.png)

웨어러블 기록의 누락을 설명하기 위해 만든 가상 계산이다. (출처: [예시의 배경이 된 웨어러블 사례](https://www.anthropic.com/research/accelerating-scientific-research#biomni-a-general-purpose-biomedical-agent-with-access-to-hundreds-of-tools-and-databases))
{: .caption}

화요일에 시계를 두고 나왔다는 사실만으로 그날 한 걸음도 걷지 않았다고 볼 수는 없습니다. 그렇다고 7,000보를 사흘간의 하루 평균으로 쓰기도 곤란합니다. 제가 검토자라면 보고서에 ‘기록이 남은 이틀의 평균은 7,000보이며 화요일은 미착용으로 제외했다’고 적겠습니다. 이 한 줄이 있어야 다른 사람이 결과를 재현할 수 있고, 사흘 전체를 묻던 사람도 아직 답이 나오지 않았다는 걸 알 수 있습니다.

## 어느 설명을 다시 읽을지 정하는 시간

Cheeseman 연구실 사례에서 흥미로웠던 대목은 연구자가 AI의 설명과 함께 확신도를 받는다는 점이었습니다. 연구실에서 쓰는 MozzareLLM은 분석 결과에 확신도를 표시합니다. 연구자는 이 정보를 참고해 어떤 해석에 시간을 더 들일지 판단합니다. 많은 설명이 한꺼번에 나오는 상황이라면 읽을 순서를 정하는 데도 시간이 드니까요. (출처: [Cheeseman 연구실 인터뷰](https://www.anthropic.com/research/accelerating-scientific-research#cheeseman-lab-automating-the-interpretation-of-large-scale-gene-knockout-experiments))

확신도가 높게 표시된 답을 얼마나 믿어도 될까요? 이 질문에 답하려면 여러 건의 설명을 따로 검증하고, 확신도가 높았던 묶음에서 실제로 맞은 비율을 구해야 합니다. 원문에서 연구자는 확신도를 어떻게 쓰는지 이야기합니다. 확신도 구간별로 정답률을 집계한 표까지 제시하지는 않습니다. (출처: [확신도에 관한 연구자의 설명](https://www.anthropic.com/research/accelerating-scientific-research#cheeseman-lab-automating-the-interpretation-of-large-scale-gene-knockout-experiments))

## 200개 중 150개라는 숫자 앞에 붙은 말

Lundberg 연구실을 다룬 마지막 절에는 200개 중 Claude가 150개, 전문가가 80개를 찾아내는 상황이 등장합니다. 숫자만 옮기면 AI가 앞선 비교 실험처럼 보입니다. 원문은 여기에 **hypothetically**라는 말을 붙였습니다. 비교 결과가 이렇게 나온다면 무엇을 알 수 있을지 설명하려고 든 가정입니다. (출처: [Lundberg 연구실의 비교 계획](https://www.anthropic.com/research/accelerating-scientific-research#lundberg-lab-testing-ai-led-hypothesis-generation-for-which-genes-to-study))

저라면 찾아낸 개수 옆에 잘못 포함한 개수도 적어 두겠습니다. 두 목록에 맞는 항목이 똑같이 열 개씩 있어도, 한쪽에 확인하고 지워야 할 항목이 백 개 더 있다면 검토자의 오후 일정은 꽤 달라질 겁니다.

처음의 35분으로 돌아가 보죠. 시간을 얼마나 아꼈는지 직접 비교하려면 양쪽에 같은 파일을 주고 자료를 받은 시각, 첫 결과가 나온 시각, 검토와 수정을 마친 시각을 적어 두면 됩니다. 그사이 사람이 직접 작업한 시간도 따로 남깁니다. 그러면 AI가 결과를 빨리 보여 준 덕에 회의를 앞당길 수 있었는지, 연구자가 손을 떼고 다른 일을 할 여유까지 생겼는지를 구분해서 답할 수 있습니다.
