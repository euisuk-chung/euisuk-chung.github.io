---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.27) 신약 개발의 어떤 과정에 Claude가 쓰였나"
description: "앤스로픽이 공개한 제약사 협업 사례에서 제조 문서 검토와 연구 운영에 쓰인 AI의 범위를 살펴봅니다."
date: "2026-10-27"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/early-progress-drug-development"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "98db1dd3-b386-4211-ae58-b8d091aa2e60"
    resource: "https://www.anthropic.com/research/early-progress-drug-development"
    title: "Early progress on accelerating drug development with Claude"
    last_modified: "2026-11-13T22:37:05.582Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-drugstudy/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-early-progress-drug-development/"
---

25시간 53분이 걸리던 일이 2시간 46분 만에 끝났습니다. 약 89% 단축입니다. 앤스로픽이 제약 분야 협업을 소개하며 든 사례인데, 이 숫자를 이해하려면 먼저 스톱워치를 어디서 켜고 껐는지 알아야 합니다. 시간을 잰 구간은 **의약품 제조 기록 네 건을 검토하는 일**이었습니다. (출처: [Anthropic Research 발표](https://www.anthropic.com/research/early-progress-drug-development) · [Enveda 기술 보고서 그림 6](https://enveda.com/CMC-Document-Processor/))

## 후보를 만드는 일 밖에도 시간이 들어갑니다

앤스로픽이 소개한 협력 기관은 여섯 곳입니다. 그중 Enveda는 제조 기록을 읽고 규제 기관에 제출할 문서의 초안을 쓰는 데, Bristol Myers Squibb는 임상시험 계획을 검토하는 데 Claude를 썼습니다. The Column Group은 작은 팀이 더 많은 연구를 운영할 수 있을지 알아보기 위해 Pleiades라는 회사를 설립하고 있다고 밝혔습니다. 각 사례를 읽을 때 무엇을 빨리 해냈는지, 무엇은 아직 계획인지 구분할 필요가 있습니다. (출처: [기관별 협업 사례](https://www.anthropic.com/research/early-progress-drug-development#case-studies))

Enveda의 사례에서는 발표에 나온 수치를 회사의 기술 보고서까지 따라가 볼 수 있습니다. 검토한 자료는 한 임상 개발 프로젝트에서 나온 제조 기록 네 건으로, 대부분 손으로 쓴 문서를 스캔한 자료입니다. 네 건을 합쳐 1,061쪽입니다. 페이지 수만 보면 규모가 꽤 크지만 서로 다른 프로젝트 1,061개에서 검증한 결과로 읽을 수는 없습니다. (출처: [Enveda의 평가 자료와 그림 4](https://enveda.com/CMC-Document-Processor/))

![한 프로젝트에 속한 제조 기록 네 건을 네 묶음으로 나타낸 그림](/img/reviews/2026/anthropic-research-drugstudy/sample.png)

네 묶음의 전체 분량이 1,061쪽입니다. (출처: [Enveda 그림 4의 평가 단위를 재구성](https://enveda.com/CMC-Document-Processor/))
{: .caption}

## 문서 검토에서 측정한 시간

Enveda가 만든 CMC Document Processor(CDP)는 Claude를 활용해 담당자가 확인할 부분을 문서에 의견으로 남깁니다. 시스템이 지적한 내용을 받아들일지는 사람이 판단합니다. 담당자가 어느 페이지에서 왜 그런 의견이 나왔는지 대조하는 시간도 평가에 들어갑니다. (출처: [Enveda 그림 1과 그림 6](https://enveda.com/CMC-Document-Processor/))

![사람이 직접 검토한 1,553분과 CDP 처리 및 사람의 확인을 합친 166분을 같은 축에 표시한 그래프](/img/reviews/2026/anthropic-research-drugstudy/clock.png)

두 방식의 차이는 1,387분으로, 직접 검토 시간의 약 89.3%입니다. (출처: [Enveda 그림 6의 내부 검토 기록을 재구성](https://enveda.com/CMC-Document-Processor/))
{: .caption}

보고서에서 비교한 두 시간을 정리하면 다음과 같습니다. (출처: [Enveda의 시간 측정 기준](https://enveda.com/CMC-Document-Processor/))

| 구분 | 시간에 포함된 일 | 합계 |
| --- | --- | ---: |
| 내부 담당자의 직접 검토 | 담당자가 문서를 직접 읽고 검토 | 1,553분 |
| CDP를 활용한 검토 | 시스템의 문서 처리와 담당자가 의견 및 해당 쪽을 확인한 시간 | 166분 |

따라서 ‘Claude가 혼자서 166분 만에 검토를 끝냈다’고 쓰면 담당자의 일이 빠집니다. 또 이 수치를 전체 신약 개발 기간에 그대로 적용하면 짧아진 구간을 지나치게 크게 보는 셈입니다. 예를 들어 업무가 순서대로 이어지는 100시간짜리 일정에서 문서 검토에 10시간이 든다고 가정해 봅시다. 검토를 1시간으로 줄여도 나머지 업무가 그대로라면 전체 일정은 91시간입니다. 검토 시간은 90% 줄고, 전체 시간은 9% 줄어듭니다.

## 문제 11건과 검토 의견 96개가 함께 나오는 이유

시간을 줄이면서 중요한 문제를 놓치지는 않았을까요? 보고서를 읽다 보면 사람이 찾은 문제는 11건인데, 사람이 쓴 검토 의견은 96개라고 나옵니다. 두 수치는 세는 단위가 다릅니다. (출처: [Enveda 그림 5a와 5b](https://enveda.com/CMC-Document-Processor/))

가령 세 사람이 회의록을 검토하다가 모두 표지 날짜가 본문과 다르다고 썼다고 해 보겠습니다. 작성자는 댓글 세 개를 읽지만 고칠 곳은 한 곳입니다. 반대로 의견 하나가 문제를 여러 건 짚을 수도 있습니다.

![세 사람이 각각 남긴 회의록 날짜에 관한 의견을 날짜 불일치 한 건으로 묶은 예시](/img/reviews/2026/anthropic-research-drugstudy/example.png)

회의록은 의견 수와 문제 수의 차이를 설명하기 위해 만든 예입니다. (출처: [Enveda 그림 5의 집계 원리](https://enveda.com/CMC-Document-Processor/))
{: .caption}

Enveda의 평가자는 정정하거나 설명을 보태거나 근거를 제시해야 하는 지적을 ‘조치가 필요한 의견’으로 분류했습니다. 같은 문제를 가리키는 의견은 모아서 셌습니다. 첫 평가자가 분류한 결과를 다른 한 사람이 다시 확인했습니다. (출처: [Enveda 그림 4c와 평가 기준](https://enveda.com/CMC-Document-Processor/))

사람이 지적한 서로 다른 문제 11건은 **각각 CDP를 실행한 결과 중 적어도 한 번은** 등장했습니다. 실행할 때마다 11건을 전부 찾아냈다는 주장과는 차이가 있습니다. 더구나 사람과 시스템 양쪽이 모두 놓친 문제가 있었는지는 이 비교만으로 알 수 없습니다. (출처: [Enveda 그림 5a의 일치 기준](https://enveda.com/CMC-Document-Processor/))

![Opus 4.7을 쓴 평가에서 추가로 발견한 7건과 Opus 5.5를 쓴 평가에서 추가로 발견한 6건](/img/reviews/2026/anthropic-research-drugstudy/extra.png)

오른쪽 6건 중 4건은 이전 실행에서 나오지 않았습니다. (출처: [Enveda 그림 5a와 두 번째 모델 평가](https://enveda.com/CMC-Document-Processor/))
{: .caption}

앤스로픽이 요약에서 소개한 추가 7건은 Claude Opus 4.7을 사용한 결과입니다. 사람이 지적하지 않았고 평가자가 조치할 필요가 있다고 인정한 항목입니다. Opus 5.5를 썼을 때 나온 6건에는 앞서 나온 항목이 섞여 있습니다. 두 결과를 더해 새 문제 13건을 발견했다고 쓰면 중복이 생깁니다. (출처: [앤스로픽의 Enveda 사례](https://www.anthropic.com/research/early-progress-drug-development#case-studies) · [Enveda의 추가 평가](https://enveda.com/CMC-Document-Processor/))

### 조치가 필요 없는 의견도 읽어야 합니다

검토자가 실제로 마주치는 것은 개별 의견입니다. Enveda가 그림 5b에서 집계한 사람의 의견 96개 중 79개, CDP의 의견 42개 중 33개는 추가로 조치할 일이 없다고 판정됐습니다. 두 쪽 모두 다섯 개 중 네 개꼴입니다. (출처: [Enveda 그림 5b](https://enveda.com/CMC-Document-Processor/))

![사람의 의견 가운데 약 82%, CDP 의견 가운데 약 79%가 추가 조치가 필요 없다고 판정된 비율](/img/reviews/2026/anthropic-research-drugstudy/comments.png)

진한 부분은 추가 조치가 필요 없었던 의견의 비율입니다. (출처: [Enveda 그림 5b의 의견 수를 비율로 재구성](https://enveda.com/CMC-Document-Processor/))
{: .caption}

조치가 필요 없었다는 말이 곧 틀린 지적이었다는 뜻은 아닙니다. 예를 들어 글씨를 읽기 어려웠다는 의견은 작성자의 실제 경험을 담고 있어도 이 평가의 정정 기준을 충족하지 않을 수 있습니다. 그래서 저는 두 수치 중 어느 쪽이 더 낮은지보다, 담당자가 이런 의견까지 확인하는 데 걸린 시간을 비교에 넣었는지가 더 궁금했습니다. 앞에서 본 166분에는 그 확인 과정이 들어갑니다. (출처: [Enveda의 의견 분류와 시간 비교](https://enveda.com/CMC-Document-Processor/))

## 임상 효과를 판단하는 근거

규제 제출용 문서에서도 서로 다른 두 사례가 나옵니다. 한 문서의 초안은 수작업으로 약 3개월 걸리던 일을 Claude로 4시간에 마쳤다는 보고입니다. **다른 문서**에서는 기존 검토 절차를 거쳐 경미한 오류 한 건을 발견했습니다. 이 두 문장을 ‘4시간 만에 쓴 초안에 오류가 한 건뿐이었다’로 합치면 원문에 없는 주장이 됩니다. (출처: [Enveda의 문서 작성 사례](https://www.anthropic.com/research/early-progress-drug-development#case-studies))

Bristol Myers Squibb가 Claude로 초기 임상시험 계획을 분석하고 성공 가능성을 추정했다는 설명도 마찬가지입니다. 실제로 성공률이 높아졌는지는 이후에 확인할 질문입니다. 앤스로픽은 발표 시점에 연구 대부분이 전임상 단계라고 밝혔습니다. 지금 구체적으로 답할 수 있는 질문은 네 건의 기록을 검토하는 데 얼마나 걸렸고 누가 결과를 확인했느냐입니다. 약을 쓴 환자에게 어떤 변화가 있었는지는 별도의 임상 근거가 필요합니다. (출처: [임상시험 계획 검토 사례](https://www.anthropic.com/research/early-progress-drug-development#case-studies) · [연구 단계에 관한 설명](https://www.anthropic.com/research/early-progress-drug-development#extending-our-work-in-the-life-sciences))
