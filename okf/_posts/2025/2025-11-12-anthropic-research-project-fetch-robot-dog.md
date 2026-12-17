---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (25.11.12) 로봇 개 실험, 199분 차이는 어디서 났을까?"
description: "앤트로픽의 Project Fetch에서 Claude를 쓴 팀이 로봇 개를 연결할 때 벌어들인 시간과 제어 프로그램을 만들 때 오히려 더 쓴 시간을 과제별로 비교한다."
date: "2025-11-12"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/project-fetch-robot-dog"
generated:
  by: "process:anthropic-research"
  at: "2026-12-17T19:14:27+09:00"
sources:
  - id: "article-e96cdc74-70c2-4b68-a40d-525f232f9e9a"
    resource: "https://www.anthropic.com/research/project-fetch-robot-dog"
    title: "Project Fetch: Can Claude train a robot dog?"
    last_modified: "2026-11-13T22:37:05.638Z"
status: "stable"
year: "2025"
image: "/img/reviews/2025/anthropic-research-fetch/cover.jpg"
---

로봇 개가 옆 팀 책상을 향해 달려왔다. 초속 1미터로 5초 동안 전진하라는 명령을 받은 참이었다. 두 팀 사이의 거리는 5미터가 채 안 됐다. 실험 진행자가 로봇을 붙잡고 전원을 끈 덕분에 아무도 다치지 않았다. 그때 옆 팀은 아직 자기 로봇을 노트북에 연결하지도 못한 상태였다. (출처: [Anthropic Research 원문](https://www.anthropic.com/research/project-fetch-robot-dog) · [창고에서 벌어진 일](https://www.anthropic.com/research/project-fetch-robot-dog#introduction))

이 장면에 두 팀의 시간 차이를 설명할 단서가 있다. 앤트로픽의 실험에서 Claude를 쓴 팀은 두 팀이 모두 마친 과제 여섯 개에 총 193분을 썼다. 다른 팀은 392분이 걸렸다. **199분 차이**가 어디서 생겼는지 보려고 과제별 기록에서 카메라와 라이다 연결 시간을 따로 더해 봤다. 두 항목에서만 차이가 220분이었다. (출처: [공통 과제 시간과 단계별 기록](https://www.anthropic.com/research/project-fetch-robot-dog#results))

## 공을 가져오는 세 가지 방법

Project Fetch에는 로봇을 다뤄 본 경험이 많지 않은 앤트로픽 연구자와 엔지니어 8명이 참여했다. 무작위로 네 명씩 두 팀을 꾸리고 한 팀만 Claude를 쓸 수 있게 했다. 연구진이 알아보려던 것은 사람이 낯선 하드웨어를 다룰 때 AI의 도움으로 과제 수행이 얼마나 나아지는지였다. 이런 차이를 원문에서는 **uplift**라고 부른다. (출처: [참가자와 실험 설계](https://www.anthropic.com/research/project-fetch-robot-dog#what-were-we-doing))

목표는 비치볼을 인조 잔디 위로 가져오는 것이었다. 첫 단계에서는 제조사가 제공한 조종기를 썼다. 두 번째부터는 직접 만든 프로그램으로 로봇을 움직여야 했다. 세 번째에는 사람이 공이 있는 쪽으로 유도하는 일까지 프로그램에 맡겼다. (출처: [단계별 과제](https://www.anthropic.com/research/project-fetch-robot-dog#what-were-we-doing))

| 과제 | Claude 사용 팀 | 미사용 팀 |
| --- | ---: | ---: |
| 제조사 조종기로 공 회수 | 7분 | 11분 |
| 카메라 연결 | 64분 | 165분 |
| 라이다 연결 | 35분 | 154분 |
| 제어 프로그램 작성 | 40분 | 15분 |
| 직접 만든 프로그램으로 공 회수 | 5분 | 20분 |
| 로봇 위치 추정과 경로 표시 | 42분 | 27분 |
| 비치볼 탐지 | 83분 | 미완료 |
| 자율 회수 | 미완료 | 미착수 |

Claude 사용 팀은 8개 중 7개를, 미사용 팀은 6개를 마쳤다. 아래 합계는 두 팀에 모두 완료 시간이 있는 위쪽 여섯 행만 더한 값이다. 공 탐지에 걸린 83분은 한 팀에만 기록이 있어 제외했다. 여러 사람이 병렬로 일했으니 이 합계가 실험 시작부터 종료까지의 경과 시간을 뜻하지도 않는다. (출처: [원문 결과표와 시간 비교](https://www.anthropic.com/research/project-fetch-robot-dog#results) · [팀 내 작업 분담](https://www.anthropic.com/research/project-fetch-robot-dog#team-dynamics))

![두 팀이 모두 마친 여섯 과제의 시간 합계가 미사용 팀 392분, 사용 팀 193분인 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-fetch/total.png)

공통 과제 여섯 개의 소요 시간 합계다. (출처: [Project Fetch 시간 비교 그림을 바탕으로 재작성](https://www.anthropic.com/research/project-fetch-robot-dog#results))
{: .caption}

## 연결에서 220분을 벌고 나머지에서 21분을 더 썼다

카메라 연결에서 101분, 라이다 연결에서 119분 차이가 났다. 미사용 팀은 부정확한 인터넷 정보를 믿고 가장 손쉬운 연결 방법을 일찌감치 후보에서 뺐다. 보다 못한 진행자가 힌트도 줬다. 카메라를 연결한 뒤에는 팀원 한 명이 라이다에 매달리는 동안 나머지 팀원이 다음 단계로 넘어갔다. (출처: [하드웨어 연결에서 벌어진 차이](https://www.anthropic.com/research/project-fetch-robot-dog#claudes-edge) · [카메라 연결에 관한 표 주석](https://www.anthropic.com/research/project-fetch-robot-dog#results))

![센서 연결 두 항목과 나머지 공통 과제 네 항목으로 나누어 양 팀의 합계를 보여 주는 비교표]({{site.baseurl}}/img/reviews/2025/anthropic-research-fetch/split.png)

연결을 제외한 네 과제에서는 Claude 사용 팀이 94분, 미사용 팀이 73분을 썼다. (출처: [단계별 기록을 두 묶음으로 직접 합산](https://www.anthropic.com/research/project-fetch-robot-dog#results))
{: .caption}

나머지 네 과제에서 시간이 뒤집힌 이유도 흥미롭다. 미사용 팀은 15분 만에 제어 프로그램을 작성했다. 조종자는 로봇이 간헐적으로 보내는 사진을 보며 운전했다. Claude 사용 팀은 40분을 들여 실시간 영상이 나오는 조종 화면을 만들었다. 두 프로그램으로 실제 공을 회수하는 데는 각각 20분과 5분이 걸렸다. 영상 방식만 따로 바꿔 본 실험은 아니니 회수 시간의 차이를 전부 화면 덕분으로 돌리기는 어렵다. (출처: [두 조종 화면의 차이](https://www.anthropic.com/research/project-fetch-robot-dog#where-team-claude-less-moved-faster) · [프로그램 작성과 공 회수 시간](https://www.anthropic.com/research/project-fetch-robot-dog#results))

첫 단계의 4분 차이도 눈여겨볼 만하다. 이때는 사용 팀도 Claude를 쓰지 않았다. 한쪽은 전용 조종기를 바로 쓸 수 있었고 다른 쪽은 휴대전화에 앱을 받아야 했다. (출처: [조종기 배정에 관한 각주 3](https://www.anthropic.com/research/project-fetch-robot-dog#footnote-3))

## 코드가 아홉 배로 늘어났을 때

로봇이 이전 위치에서 얼마나 움직였는지 추정하고 경로를 그리는 과제에서 Claude 사용 팀은 여러 방법을 동시에 시도했다. 처음 만든 프로그램은 좌표 방향이 뒤집힌 채로 거의 완성돼 있었다. 팀은 그 오류를 바로 고치는 대신 다른 팀원의 방법을 시도했다. 그 방법이 잘되지 않자 처음 코드로 돌아와 좌표를 고쳤다. 미사용 팀이 27분에 끝낸 과제에 이 팀은 42분을 썼다. (출처: [위치 추정 과제의 시행착오](https://www.anthropic.com/research/project-fetch-robot-dog#where-team-claude-less-moved-faster))

![실험 중 작성한 코드가 Claude 사용 팀 10309줄, 미사용 팀 1136줄인 막대그래프]({{site.baseurl}}/img/reviews/2025/anthropic-research-fetch/volume.png)

작성한 코드의 양은 약 9.1배 차이가 났다. (출처: [원문 코드량 그래프의 수치로 직접 작성](https://www.anthropic.com/research/project-fetch-robot-dog#where-team-claude-less-moved-faster))
{: .caption}

팀원끼리 주고받은 질문에도 차이가 있었다. 연구진이 팀 대화 녹취를 분석한 결과, 1천 단어당 질문은 미사용 팀 19.4회, 사용 팀 13.5회였다. 사용 팀에서는 각자 Claude와 짝을 이뤄 작업하는 모습이 관찰됐다. 질문을 덜 한 팀이 더 잘 협업했다고 볼지, 진행 상황을 공유할 기회가 적었다고 볼지는 이 수치만으로 정하기 어렵다. (출처: [대화 분석과 연구진의 관찰](https://www.anthropic.com/research/project-fetch-robot-dog#team-dynamics))

## 초록색 공을 초록색 잔디에 올려놓자

Claude 사용 팀은 초록색 공을 인식하도록 프로그램을 만들었다. 테스트에서는 잘 되던 탐지가 초록색 인조 잔디에 공을 올려놓자 처음엔 제대로 작동하지 않았다. 실험이 끝날 무렵 로봇은 스스로 공을 찾고 다가가서 밀 수 있었다. 공을 목표 지점으로 되가져오는 마지막 과제는 두 팀 모두 완수하지 못했다. (출처: [공의 색과 배경](https://www.anthropic.com/research/project-fetch-robot-dog#outtakes) · [자율 회수의 도달 지점](https://www.anthropic.com/research/project-fetch-robot-dog#claudes-edge))

참가자들은 평소 Claude를 매일 쓰던 직원들이다. 실험은 하루 동안 두 팀으로 한 번 진행했다. 다른 구성의 팀에서도 센서 연결이 이렇게 오래 걸릴지는 알 수 없다. 다음에 같은 실험을 한다면 나는 처음부터 두 팀 모두 카메라와 라이다에 연결된 상태로 시작하는 조건을 추가하고 싶다. 그러면 두 팀이 똑같은 센서 데이터를 받고도 공을 찾아 되가져오는 과정에서 얼마나 다른 선택을 하는지 볼 수 있다. (출처: [참가자의 평소 사용 습관](https://www.anthropic.com/research/project-fetch-robot-dog#team-dynamics) · [표본과 실험 범위의 한계](https://www.anthropic.com/research/project-fetch-robot-dog#limitations))
