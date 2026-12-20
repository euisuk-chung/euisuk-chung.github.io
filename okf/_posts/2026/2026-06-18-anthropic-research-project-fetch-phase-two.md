---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.06.18) 로봇 개 실험에서 빨라진 작업과 남은 어려움"
description: "Project Fetch 후속에서 모델이 수행한 로봇 활용 과제와 정밀 제어의 한계를 구분합니다."
date: "2026-06-18"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/project-fetch-phase-two"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-bc920415-bd09-4441-9073-3756a091aeb8"
    resource: "https://www.anthropic.com/research/project-fetch-phase-two"
    title: "Project Fetch: Phase two"
    last_modified: "2026-10-23T20:56:28Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-fetchphase/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-project-fetch-phase-two/"
---

로봇 개가 비치볼 뒤에 자리를 잡았습니다. 이제 앞으로 살짝 밀면 공이 출발 지점으로 돌아갈까요?

앤스로픽의 두 번째 Project Fetch 실험에서 Claude Opus 4.7은 공을 찾아 그 뒤까지 로봇 개를 옮겼습니다. 그런데 공을 출발 지점으로 돌려보내는 데는 실패했습니다. 이 결과를 발표한 글에는 사람 팀보다 **약 20배 빨랐다**는 설명도 나옵니다. 어느 순간에 초시계를 멈췄는지 살펴보면 두 결과가 함께 나온 이유를 알 수 있습니다. (출처: [Project Fetch 후속 실험](https://www.anthropic.com/research/project-fetch-phase-two))

## 이전 실험의 작업을 다시 비교했습니다

2025년 8월, 앤스로픽은 로봇 전문가가 아닌 직원 여덟 명을 무작위로 두 팀에 배정했습니다. 한 팀은 Claude를 쓸 수 있었고 다른 팀은 인터넷을 참고해 직접 문제를 풀었습니다. 당시 연구진은 Claude Opus 4.1 혼자서도 과제를 풀 수 있는지 별도로 확인했습니다. 모델은 로봇에 연결하는 단계에서부터 막혔습니다. (출처: [첫 실험의 설계](https://www.anthropic.com/research/project-fetch-robot-dog) · [후속 글에서 돌아본 Opus 4.1의 시도](https://www.anthropic.com/research/project-fetch-phase-two))

후속 실험에서는 연구자가 로봇에 노트북을 연결하고 첫 지시를 입력했습니다. 명령을 실행하거나 다음 과제로 넘어갈 때도 연구자가 승인했습니다. 그 사이에 어떤 방법을 쓸지 고르고 코드를 쓰는 일은 Claude Code에서 실행한 Opus 4.7이 맡았습니다. 연구진은 과제별로 세 번씩 시간을 쟀습니다. (출처: [실험 설정과 연구자의 역할](https://www.anthropic.com/research/project-fetch-phase-two#what-did-we-do))

[첫 실험을 정리한 글](/2025/11/12/anthropic-research-project-fetch-robot-dog/)에서는 두 팀이 모두 끝낸 여섯 과제를 비교했습니다. 이번에는 사람이 실물 조종기를 쓰는 과제를 뺐고, 모델이 만든 조종 프로그램으로 연구자가 직접 공을 옮기는 시간도 재지 않았습니다. 그러고 나니 두 팀과 모델이 모두 마친 과제는 카메라 연결, 라이다 연결, 조종 프로그램 작성, 로봇의 위치와 이동 경로 표시까지 네 가지였습니다. (출처: [첫 실험의 기록](https://www.anthropic.com/research/project-fetch-robot-dog#results) · [후속 비교에 포함한 과제](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))

![공통 과제 네 가지에 Claude 미사용 팀은 361분, 사용 팀은 181분, Opus 4.7은 평균 9분 35초가 걸렸다](/img/reviews/2026/anthropic-research-fetchphase/four.png)

네 과제의 총시간을 다시 그렸습니다. Claude 미사용 팀은 카메라 연결 때 힌트를 받았습니다. (출처: [공통 과제 시간 그래프와 각주](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))
{: .caption}

Claude를 쓴 팀의 181분은 10,860초입니다. 이 시간을 Opus 4.7의 평균인 9분 35초, 즉 575초로 나누면 약 18.9배입니다. Claude를 쓰지 않은 팀의 361분을 기준으로 계산하면 약 37.7배입니다. 두 숫자 모두 프로그램을 준비하고 센서를 연결하는 등의 과제에 걸린 시간을 비교한 값입니다. 공을 얼마나 빨리 몰고 왔는지는 여기에 들어가지 않습니다.

## 비치볼을 찾는 데 걸린 시간까지 더하면

과제별 표에는 한 줄이 더 있습니다. 카메라 영상에서 비치볼을 찾는 작업입니다. Claude를 쓰지 않은 팀은 여기까지 마치지 못했습니다. 표의 ‘미완료’ 자리에 0분을 넣으면 다섯 과제를 전부 끝낸 팀과 네 과제만 끝낸 팀을 같은 기준으로 비교하게 됩니다.

![과제별 두 팀과 모델의 기록과 비치볼 탐지까지 마친 Claude 사용 팀 264분, Opus 4.7 평균 12분 7초](/img/reviews/2026/anthropic-research-fetchphase/table.png)

원문 표에서 다섯 과제의 기록을 옮겼습니다. Opus 4.7의 개별 평균을 더하면 반올림 때문에 전체 평균보다 1초 짧습니다. (출처: [과제별 소요 시간과 반올림 설명](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))
{: .caption}

Claude를 쓴 팀은 비치볼을 탐지하는 데 83분이 더 걸렸습니다. 그래서 다섯 과제의 합계가 264분입니다. Opus 4.7은 공 탐지에 평균 2분 32초를 썼고, 앞의 네 과제와 합쳐 평균 12분 7초가 걸렸습니다. 이 시점에 공은 아직 출발 지점으로 돌아오지 않았습니다.

## 평균 2분 32초에서 보이지 않는 차이

아래 그림에서 세로선은 공 탐지에 걸린 평균 시간입니다. 가로축은 각 시행이 평균보다 얼마나 빨랐는지, 얼마나 더 걸렸는지를 초 단위로 나타냅니다. 첫 번째와 세 번째 시도는 평균보다 약 30초 빨랐습니다. 두 번째 시도는 1분 넘게 더 걸렸습니다.

![비치볼 탐지 세 번 중 첫 번째와 세 번째는 평균보다 약 32초 빨랐고 두 번째는 약 65초 더 걸렸다](/img/reviews/2026/anthropic-research-fetchphase/trials.png)

원문 산점도에서 공 탐지 행을 골라 시행별로 나눴습니다. 점의 위치는 눈금에서 읽은 근삿값입니다. (출처: [Opus 4.7의 세 번의 시행 기록](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))
{: .caption}

연구진은 모델이 처음에 오래된 물체 탐지 알고리즘을 선택한 일이 한 차례 지연과 관련됐을 가능성을 제시했습니다. 같은 조건에서 알고리즘만 바꿔 시간을 비교한 결과는 제시하지 않았습니다. (출처: [공 탐지 지연에 대한 연구진의 해석](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))

코드 분량을 비교한 그림도 각주를 읽어야 합니다. Claude를 쓴 팀은 10,309줄, 쓰지 않은 팀은 1,136줄, Opus 4.7은 1,045줄을 작성했습니다. 이 중 Opus 4.7의 코드 줄 수가 남은 건 한 번뿐입니다. 완료 시간과 달리 코드 분량은 세 번의 평균을 알 수 없습니다. (출처: [코드 분량 그래프와 각주](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-excel))

## 완료 시간만으로 제어 능력을 설명할 수는 없습니다

가령 로봇이 공을 살짝 밀었는데 공이 목표 지점 왼쪽으로 굴러갔다고 해 보겠습니다. 밀기 전에는 로봇과 공, 목표가 한 줄에 놓여 있었습니다. 이제는 공이 그 선을 벗어났습니다. 같은 방향으로 한 번 더 밀면 오차가 더 커질 수 있습니다.

![공이 목표 방향을 벗어나면 다음 동작도 바뀌어야 함을 보여 주는 가상의 평면도](/img/reviews/2026/anthropic-research-fetchphase/nudge.png)

점선은 목표 방향이고 주홍색 화살표는 가상의 공 이동 방향입니다. (출처: [비치볼 회수 과정에서 관찰한 어려움](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-struggle))
{: .caption}

공이 실제로 어디로 갔는지 보고 다음 동작을 조절하는 과정을 **폐루프 제어(closed-loop control)**라고 합니다. 첫 실험의 참가자들은 연습을 거쳐 직접 조종할 때는 공을 돌려보냈습니다. 하지만 회수까지 자동화하려던 참가자들과 후속 실험의 Opus 4.7은 모두 이 과제를 끝내지 못했습니다. 로봇 경험이 더 많은 연구자 한 명은 별도로 자율 회수 프로그램을 만드는 데 성공했습니다. (출처: [직접 조종과 자율 회수 결과](https://www.anthropic.com/research/project-fetch-phase-two#where-did-claude-struggle))

이 실험에는 로봇의 관절을 어떻게 움직일지 제어 정책을 새로 만드는 작업도 포함되지 않았습니다. 기성 로봇의 기능을 쓸 준비가 얼마나 빨리 끝났는지와, 공이 예상에서 벗어났을 때 움직임을 얼마나 잘 고쳤는지는 따로 봐야 합니다. 로봇 개가 공 뒤에 선 순간부터는 한 번 밀 때마다 공의 새 위치를 보고 다음 움직임을 정해야 하니까요. (출처: [연구진이 밝힌 실험 범위](https://www.anthropic.com/research/project-fetch-phase-two#what-does-this-mean))
