---
type: "Blog Post"
title: "[Anthropic][Frontier Red Team] (26.06.08) 취약점 공개와 실제 패치 적용 사이의 시간"
description: "이미 공개된 취약점에 대한 모델 능력 평가가 방어팀의 패치 운영에 주는 의미를 정리합니다."
date: "2026-06-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/n-days"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:43:13+09:00"
sources:
  - id: "article-af067516-c7e4-4d3d-8b00-c661209d542c"
    resource: "https://www.anthropic.com/research/n-days"
    title: "Measuring LLMs’ impact on N-day exploits"
    last_modified: "2026-10-23T20:56:27Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-ndays/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-n-days/"
---

회사 노트북 100대 중 90대가 보안 업데이트를 받았다고 가정해 보겠습니다. 이대로 보고서에 ‘패치 적용률 90%’라고 적어도 될까요? 파일을 받은 뒤 재시작을 미룬 기기가 있다면, 지금 실행 중인 프로그램은 여전히 이전 버전일 수 있습니다. 미국 국립표준기술연구소(NIST)가 패치 관리에 설치 결과를 검증하는 일까지 포함하는 이유를 떠올려 볼 만한 상황입니다. (출처: [NIST의 기업 패치 관리 지침](https://csrc.nist.gov/pubs/sp/800/40/r4/final))

앤스로픽은 이미 공개됐지만 일부 기기에만 수정이 적용된 취약점을 N-day라고 부릅니다. 이 글에서 관심을 둔 건 패치가 나와도 기기마다 적용 시점이 달라 생기는 공백, 즉 패치 갭(patch gap)입니다. 연구진은 AI가 공개된 수정 정보를 바탕으로 기존 문제를 얼마나 빨리 재현할 수 있는지 평가했습니다. 방어팀이 업데이트를 마칠 때까지 시간이 충분하다고 가정해도 되는지 살펴본 겁니다. (출처: [앤스로픽의 N-day 연구](https://www.anthropic.com/research/n-days))

## 수정 발표와 조직의 설치는 같은 시점이 아닙니다

Firefox 사례에서 언급한 **19일**은 사용자가 업데이트 버튼을 누르기까지 걸린 시간이 아닙니다. 개발팀이 수정 내용을 공개한 시점부터 그 수정이 담긴 정식 버전이 나올 때까지 걸린 시간의 중앙값입니다. 연구진이 선정한 사례에 한정된 수치입니다. (출처: [Firefox 사례의 출시 시점](https://www.anthropic.com/research/n-days#n-days-on-firefox))

![수정 내용 공개부터 정식 버전 출시까지 중앙값 19일이고 기기 적용까지는 별도 구간인 시간표](/img/reviews/2026/anthropic-research-ndays/median.png)

실선이 연구진이 집계한 구간입니다. 점선의 길이는 기기별 적용 시간을 나타내지 않습니다. (출처: [Firefox 패치의 출시 간격](https://www.anthropic.com/research/n-days#n-days-on-firefox))
{: .caption}

Mozilla 개발팀은 데스크톱용 Firefox의 주요 버전 사이에 한 차례 내던 정기 소규모 업데이트를 매주 내는 계획을 발표했습니다. 수정이 정식 버전에 들어가기까지 기다리는 시간을 줄이려는 조치입니다. 사용자 쪽에는 다른 일이 남습니다. Firefox가 백그라운드에서 업데이트를 받아도 브라우저를 다시 시작해야 새 버전이 실행됩니다. (출처: [Mozilla 개발팀의 주간 출시 계획](https://groups.google.com/a/mozilla.org/g/dev-platform/c/yy4p-jmWDy8) · [브라우저의 업데이트 적용 방식](https://www.anthropic.com/research/n-days#n-days-on-firefox))

## 한 번이라도 재현한 문제와 매번 재현한 문제

연구진은 Firefox에서 선정한 18개 사례를 놓고 세 모델에 각각 같은 문제를 50번씩 풀게 했습니다. 이 반복 실험에서는 기존 문제를 재현해 프로그램이 비정상 종료되는지를 확인했습니다. 한 번이라도 성공한 사례를 세면 모델이 어디까지 할 수 있었는지 알 수 있습니다. 반면 50번 모두 성공한 사례를 세면 얼마나 일관되게 같은 결과가 나왔는지 볼 수 있습니다. (출처: [반복 평가의 기준과 결과](https://www.anthropic.com/research/n-days#results))

![Mythos Preview는 한 번 이상 성공 15개와 매번 성공 7개, Opus 4.8은 12개와 1개, Opus 4.6은 11개와 1개](/img/reviews/2026/anthropic-research-ndays/chart.png)

원문 반복 평가 그래프의 범례를 두 기준으로 나눠 그렸습니다. 한 칸은 사례 하나입니다. (출처: [Firefox의 50회 반복 실험 그래프](https://www.anthropic.com/research/n-days#results))
{: .caption}

Mythos Preview의 두 막대를 더하면 안 됩니다. 한 번이라도 성공한 15개 안에 매번 성공한 7개가 들어 있습니다. 나머지 8개는 성공한 때도 있고 실패한 때도 있었습니다. 전체 18개에서 아직 세지 않은 3개는 50번 동안 한 번도 성공하지 못했습니다. (출처: [모델별 성공 사례 수](https://www.anthropic.com/research/n-days#results))

여기서 ‘성공’은 연구진이 정한 실험 조건을 충족했다는 뜻입니다. Firefox 전체를 일상적으로 사용하는 환경과는 차이가 있고, 공개 모델을 평가할 때는 안전장치도 껐습니다. 따라서 18개 중 15개라는 수치로 실제 사용자에게 피해가 발생할 확률을 계산할 수는 없습니다. 연구진이 방어팀에 권한 일은 패치를 배포하는 데 걸리는 시간을 줄이는 것입니다. (출처: [연구 개요](https://www.anthropic.com/research/n-days) · [실험 범위](https://www.anthropic.com/research/n-days#setup) · [연구진의 결론](https://www.anthropic.com/research/n-days#conclusion))

## 설치 기한이 지나도 재시작이 남을 수 있습니다

Windows 사례에서는 모델 평가 결과를 조직의 업데이트 배포 일정과 함께 살펴봤습니다. 이때 업데이트를 받을 수 있게 된 날과 적용을 마친 날을 구분해야 합니다. 배포를 순차적으로 진행하는 조직이라면 어느 그룹에 속했는지에 따라 같은 업데이트를 받는 날도 달라집니다. (출처: [Windows 평가와 패치 일정](https://www.anthropic.com/research/n-days#n-days-on-windows))

구체적인 예로 6월 연구 이후 **2026년 10월 20일자 Microsoft Learn 문서**에 실린 일정을 보겠습니다. 업데이트 공개일을 기준으로 이틀 뒤에 다운로드와 설치를 시도합니다. 3일째가 설치 기한이고, 5일째까지 재시작하지 않으면 유예 기간이 끝나 강제로 재시작합니다. 특정 정책을 가정한 문서의 예시이므로 이 일정을 모든 조직의 기본 설정이나 6월 연구에서 측정한 값으로 읽으면 안 됩니다. (출처: [Microsoft의 Windows 품질 업데이트 일정 예시](https://learn.microsoft.com/en-us/windows/deployment/windows-autopatch/manage/windows-autopatch-windows-quality-update-end-user-exp#typical-update-experience))

## 방어팀이 확인할 범위

처음의 노트북 100대로 돌아가 보겠습니다. 파일을 받은 90대 중 새 버전이 실행 중인 기기가 78대이고, 나머지 12대는 재시작을 기다리고 있다고 해 보죠. 열 대는 파일을 받았는지조차 관리 화면에서 확인되지 않습니다.

![가상의 노트북 100대를 적용 확인 78대, 재시작 대기 12대, 수신 미확인 10대로 나눈 그림](/img/reviews/2026/anthropic-research-ndays/count.png)

설치 확인을 설명하려고 만든 가상 사례입니다. 한 칸은 노트북 한 대입니다. (출처: [NIST 패치 관리 지침의 설치 검증 개념](https://csrc.nist.gov/pubs/sp/800/40/r4/final))
{: .caption}

파일을 받은 90대만 기준으로 삼으면 78대를 90대로 나눈 약 86.7%입니다. 전체 관리 대상에서 적용을 확인한 비율은 78%입니다. 두 계산 모두 분자는 같지만 첫 번째 계산에서는 수신 기록이 없는 열 대가 빠집니다. 이 열 대에 패치가 설치되지 않았다고 단정할 수도 없습니다. 관리 기록이 오래됐을 가능성도 있기 때문입니다.

제가 보고서에 남길 문장은 “관리 대상 100대 중 78대에서 수정된 버전 실행을 확인했고, 12대는 재시작 대기, 10대는 수신 미확인”입니다. 이렇게 나누면 다음에 할 일도 달라집니다. 12대는 재시작 일정과 그 뒤의 실행 버전을 확인하고, 열 대는 마지막 접속 시각과 관리 대상 여부부터 다시 살핍니다. 두 집단 모두 담당자와 다음 확인 시각을 적어 두면 배포가 끝난 뒤에도 어떤 기기를 더 확인해야 하는지 알 수 있습니다.
