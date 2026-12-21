---
type: "Blog Post"
title: "[Anthropic][Science] (26.11.09) Claude가 설계한 전자 기기 세 가지는 어떻게 만들어졌나"
description: "회로와 기구, 펌웨어를 함께 설계해 시제품을 만든 실험과 실제 제조에서 남은 검증을 살펴봅니다."
date: "2026-11-09"
tags:
  - "Anthropic"
  - "Claude"
resource: "https://www.anthropic.com/research/claude-electronics-design"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:24:39+09:00"
sources:
  - id: "b951c42c-3d78-4e6f-b93c-b733125395f9"
    resource: "https://www.anthropic.com/research/claude-electronics-design"
    title: "Testing Claude on real-world electronics design"
    last_modified: "2026-11-09T18:51:01Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-devices/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-claude-electronics-design/"
---

스피커폰 기판을 케이스 안에 놓고 보니 음소거 스위치의 손잡이가 옆면 구멍에 꼭 맞았다. 그런데 기판을 케이스 위에서 수직으로 내려 보면 손잡이가 케이스 벽에 걸린다. 완성된 모습만 보고는 놓치기 쉬운 문제다. 이 기판을 안에 넣으려면 어디부터 손봐야 할까? (출처: [스피커폰 조립 과정](https://www.anthropic.com/research/claude-electronics-design#keeping-track-of-constraints-and-downstream-effects))

앤스로픽과 Diode Computers가 Claude Fable 5.2에 설계를 맡긴 세 기기 가운데 하나가 이 스피커폰이다. 나머지 둘은 가정용 음성 비서 허브와 손에 들고 다니는 가상 반려동물 기기였다. 세 기기 모두 Diode 엔지니어들이 설계 파일로 시제품을 만들었고, 회로를 고치지 않고도 작동했다. 앤스로픽은 각주에서 Diode와 상업적 관계가 있다고 밝혔다. (출처: [앤스로픽 원문과 각주 1](https://www.anthropic.com/research/claude-electronics-design))

## 부품 목록으로는 조립할 수 없습니다

스피커폰을 주문한 문장은 짧았다. USB-C로 컴퓨터에 연결하고 마이크와 스피커를 갖춘 원반 모양 기기에, 기판에 그린 안테나로 블루투스를 쓸 수 있게 해 달라는 요청이었다. 어느 칩의 어느 핀에 무슨 신호를 연결할지, 기판에서 선이 지나갈 자리를 어디에 남길지, 외장을 어떻게 만들지는 Claude가 정했다. 부품 목록과 펌웨어도 작성했다. 중간에 사람이 회로도를 정리하라고 하거나 작업을 계속하라고 지시한 적은 있었다. (출처: [스피커폰 요구 사항과 각주 2](https://www.anthropic.com/research/claude-electronics-design))

이 가운데 기판의 공간을 쓰는 능력만 따로 평가한 결과가 있다. Diode의 내부 벤치마크 **PCB Gym**에서는 기존 인쇄회로기판(PCB) 설계에서 부품의 배치와 배선을 지운다. 모델은 부품을 다시 놓고 필요한 연결을 복원해야 한다. 원문 그림 2는 가로축에 총 API 비용, 세로축에 이 과제의 점수를 표시했다. 아래는 그중 두 모델의 점수만 꺼내 비교한 그림이다. (출처: [PCB Gym의 평가 방식](https://www.anthropic.com/research/claude-electronics-design#reasoning-through-geometric-problems))

![Diode PCB Gym에서 Fable 5는 25%, Fable 5.2는 69%를 기록했다](/img/reviews/2026/anthropic-research-devices/score.png)

그림 1. 원문에서 추론 노력을 최대로 설정한 두 점을 비교했다. 차이는 44%포인트다. (출처: [원문 그림 2](https://www.anthropic.com/research/claude-electronics-design#reasoning-through-geometric-problems))
{: .caption}

69%를 기기 100개 중 69개가 작동했다는 뜻으로 읽을 수는 없다. 기판 배치 점수는 부품을 넣고 선을 다시 잇는 과제에서 나왔다. 한편 엔지니어가 실제로 조립해 전원을 넣어 본 기기는 세 종류다. 앞에서 본 스위치처럼 기판을 잘 그려도 조립 경로를 따져 봐야 드러나는 문제가 있다. (출처: [PCB Gym 비교](https://www.anthropic.com/research/claude-electronics-design#reasoning-through-geometric-problems) · [시제품 검증 범위](https://www.anthropic.com/research/claude-electronics-design#limitations-and-next-steps))

## 배선을 짧게 그리는 것보다 중요한 조건

음성 비서 허브에서 Claude는 USB와 이더넷 배선부터 그렸다. 두 가닥이 한 쌍으로 신호를 전달하는 구간에서는 두 선의 간격과 길이를 함께 맞춰야 한다. 한쪽 선만 부품을 돌아가면 두 신호가 도착하는 시점이 달라질 수 있다. Claude가 짧은 선에 지그재그 구간을 넣어 길이를 늘린 이유다. (출처: [허브의 고속 신호 배선](https://www.anthropic.com/research/claude-electronics-design#reasoning-through-geometric-problems))

![왼쪽은 한쪽 선만 돌아가는 경로이고 오른쪽은 짧은 쪽에도 굴곡을 더한 경로다](/img/reviews/2026/anthropic-research-devices/pair.png)

그림 2. 두 선의 길이를 맞추는 원리다. 실제 기판의 배선 위치와 간격은 생략했다. (출처: [원문 1절의 길이 조정 설명](https://www.anthropic.com/research/claude-electronics-design#reasoning-through-geometric-problems))
{: .caption}

신호가 가는 선을 그린 뒤에는 전류가 돌아올 길도 봐야 한다. 허브 기판 뒤쪽에는 고속 신호를 전송하는 선이 많다. Claude는 그 배선 대부분의 바로 뒤에 오도록 이웃한 전원층 두 곳에 접지와 연결한 구리 영역을 뒀다. 가까운 곳에 귀환 경로를 마련해 간섭을 줄이려는 설계다. (출처: [허브 기판의 네 구리층과 귀환 경로](https://www.anthropic.com/research/claude-electronics-design#designing-for-real-world-manufacturing))

스피커폰에서는 터치 휠이 문제였다. 네 겹의 구리층 사이를 오가려면 비아(via)라는 작은 구멍을 뚫어야 한다. 터치 휠 아래에서 층을 바꾸면 손가락을 감지하는 전극에 구멍이 난다. 선이 교차할 때마다 다른 층으로 피해 가기 어려운 자리다. (출처: [터치 휠 아래의 전극과 배선](https://www.anthropic.com/research/claude-electronics-design#designing-for-real-world-manufacturing))

Claude는 두 칩에서 신호를 맡길 핀을 다시 정했다. 연결을 시작하는 순서를 바꾸자 각 선이 터치 휠 아래를 한 층에서 통과할 수 있었다. 기판 뒷면에 선이 많아졌을 때도 서로 바꿔 쓸 수 있는 핀의 신호를 교환하고 모서리 한 구역을 다시 그렸다. 배선이 막혔을 때 앞에서 정한 핀 배정까지 돌아가 본 셈이다. (출처: [설계 수정 과정](https://www.anthropic.com/research/claude-electronics-design#revising-designs))

![두 선이 교차하는 배정과 교환 가능한 핀의 신호를 바꿔 평행하게 이은 배정](/img/reviews/2026/anthropic-research-devices/pins.png)

그림 3. A와 B는 핀 배정의 효과를 보여 주기 위한 가상의 신호다. (출처: [원문 2절의 스피커폰 사례](https://www.anthropic.com/research/claude-electronics-design#revising-designs))
{: .caption}

## 선을 그리는 도구까지 바꾼 이유

허브에는 핀이 100개 달린 커넥터가 있었다. Diode가 제공한 환경에서 KiCad의 라우터를 쓰면 Claude가 두 지점을 고를 때마다 그 사이에 배선 한 줄을 그렸다. 긴 선마다 지점을 직접 골라 주는 데 손이 많이 가자 Claude는 기판을 격자로 나누고 비어 있는 경로를 찾는 라우터를 따로 작성했다. 약 30분 만에 만든 도구로 긴 배선 한 줄을 그리는 데 약 1초가 걸렸다. (출처: [설계 도구와 자체 라우터](https://www.anthropic.com/research/claude-electronics-design#using-software-and-documentation))

![회색 장애물을 피해 두 점을 잇는 격자 경로 예시와 도구 작성 시간 및 배선 한 줄의 처리 시간](/img/reviews/2026/anthropic-research-devices/router.png)

그림 4. 왼쪽은 격자 탐색을 설명하는 예시다. 오른쪽 1초는 긴 배선 한 줄에 걸린 시간이다. (출처: [원문 3절의 라우터 설명](https://www.anthropic.com/research/claude-electronics-design#using-software-and-documentation))
{: .caption}

일단 길을 찾은 뒤에도 배선은 바뀌었다. 오디오 클록 신호선이 이더넷 배선에 너무 가까이 붙자 Claude는 민감한 선 주변을 더 넓게 비워 두도록 라우터를 고쳤다. 마이크 근처에서는 소리가 들어오는 구멍을 둘러싼 접지 링을 선이 가로질렀다. 원문의 전후 그림을 보면 수정한 기판에서는 선이 링 바깥으로 돌아간다. (출처: [라우터 조건 수정](https://www.anthropic.com/research/claude-electronics-design#using-software-and-documentation) · [마이크 배선 전후 비교](https://www.anthropic.com/research/claude-electronics-design#revising-designs))

휴대용 가상 반려동물 기기에서는 제조사 자료를 읽어야 답할 수 있는 질문이 나왔다. 배터리를 빼도 켜질까? Claude는 충전 칩의 데이터시트를 읽고 USB 전원으로 동작할 수 있다고 답했다. 배터리 자리에 있는 작은 커패시터를 충전 칩이 반복해서 충전하면서 표시등이 깜빡일 수 있다는 예상도 덧붙였다. 원문은 이 깜빡임을 Claude의 예측으로 소개했다. (출처: [배터리 없이 작동하는지 묻는 사례](https://www.anthropic.com/research/claude-electronics-design#using-software-and-documentation))

## 설계가 조립 순서까지 바꾼 사례

처음 스피커폰으로 돌아가 보자. 스위치를 다른 곳에 달거나 손잡이를 줄이면 옆면의 구멍도 다시 맞춰야 한다. Claude는 기판을 **약 25도 기울여** 스위치 쪽부터 끼운 다음 반대편을 내려 수평으로 맞추는 방법을 찾았다. 기판과 케이스의 3D 모델에서 이 순서로 움직여 보고 조립 설명서에 그 단계를 넣었다. (출처: [스위치와 뒷벽 사이의 간섭](https://www.anthropic.com/research/claude-electronics-design#keeping-track-of-constraints-and-downstream-effects))

![왼쪽은 기판을 기울여 스위치를 먼저 끼운 모습이고 오른쪽은 기판을 수평으로 돌린 모습이다](/img/reviews/2026/anthropic-research-devices/tilt.png)

그림 5. 주홍색 손잡이가 케이스 벽에 걸리지 않고 옆면 구멍에 들어가는 순서다. (출처: [원문 스피커폰 단면도](https://www.anthropic.com/research/claude-electronics-design#designing-for-real-world-manufacturing))
{: .caption}

허브에서는 케이스 모양 자체를 바꿨다. 소리가 마이크까지 들어가는 통로가 25mm일 때 예상 공진 주파수는 약 3.4kHz로 음성 대역 안에 있었다. 이 부근의 소리가 유난히 강조될 수 있다는 뜻이다. 케이스 뒤는 높게 두고 앞을 낮추면 마이크 쪽 통로가 약 10mm로 짧아진다. Claude는 그때 공진이 약 8.9kHz에서 일어날 것으로 계산했다. (출처: [마이크 통로 길이와 공진](https://www.anthropic.com/research/claude-electronics-design#keeping-track-of-constraints-and-downstream-effects))

![케이스 앞쪽을 낮춰 마이크 통로를 25mm에서 약 10mm로 줄이면 예상 공진 주파수가 약 3.4kHz에서 약 8.9kHz로 바뀐다](/img/reviews/2026/anthropic-research-devices/sound.png)

그림 6. 청록색은 마이크 통로다. 두 주파수는 설계 중 계산한 값이다. (출처: [원문 4절의 외장 설계](https://www.anthropic.com/research/claude-electronics-design#keeping-track-of-constraints-and-downstream-effects))
{: .caption}

스피커폰에서는 기판에 정해 둔 전류 한도가 펌웨어 동작까지 바꿨다. 소리가 커지면 고리 모양으로 배열한 LED의 밝기를 낮춰 기기 전체가 한도를 넘지 않게 했다. 겉으로는 소리에 맞춰 조명이 변하는 기능이지만, 설계 과정에서 풀어야 했던 문제는 전류였다. (출처: [스피커폰의 조명 제어](https://www.anthropic.com/research/claude-electronics-design#keeping-track-of-constraints-and-downstream-effects))

## 시제품에서 양산까지 남은 확인

공장이 이 모양대로 기판을 만들 수 있는지는 제조 용이성 설계(DFM) 검사로, 부품을 실제로 구할 수 있는지는 유통사 재고 확인으로 점검했다. 허브에서는 기판을 보호하는 솔더 마스크가 너무 가늘게 남는 곳이 여섯 군데였다. Claude는 부품을 옮기지 않고 보호막을 비워 두는 영역을 넓혔다. 반면 검사기가 오류로 표시한 두 접지 사이의 연결은 의도한 설계로 판단해 그대로 뒀다. (출처: [제조 조건과 부품 조달 확인](https://www.anthropic.com/research/claude-electronics-design#designing-for-real-world-manufacturing))

Diode는 세 기판 모두 제조를 위해 설계 변경을 요청할 필요가 없었다고 밝혔다. 다만 Claude는 조립 설비나 계측기에 연결돼 있지 않았다. 실물을 만들고 시험한 주체는 Diode 엔지니어들이었다. 발표 시점에 세 기기는 전기 검증, 안테나 조정, 열 시험과 인증을 거치지 않았고 양산을 염두에 둔 설계도 아니었다. 스위치를 어느 방향으로 끼워야 하는지 알아낸 뒤에도, 같은 공정으로 여러 대를 만들고 오래 쓸 수 있는지는 따로 확인해야 한다. (출처: [제조사 피드백](https://www.anthropic.com/research/claude-electronics-design#designing-for-real-world-manufacturing) · [검증 한계와 후속 과제](https://www.anthropic.com/research/claude-electronics-design#limitations-and-next-steps))
