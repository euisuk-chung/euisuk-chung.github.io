---
type: "Blog Post"
title: "[Anthropic][Science] (26.10.08) 관측이 비어 있던 하늘을 자외선 지도로 채우다"
description: "여러 파장의 관측 자료로 자외선 지도에서 비어 있던 부분을 추정하고 검증한 과정을 정리합니다."
date: "2026-10-08"
tags:
  - "Anthropic"
resource: "https://www.anthropic.com/research/the-missing-map-of-the-sky"
generated:
  by: "process:anthropic-research"
  at: "2026-12-12T16:29:49+09:00"
sources:
  - id: "article-6cd5abad-d443-434c-aa1a-73c718772f14"
    resource: "https://www.anthropic.com/research/the-missing-map-of-the-sky"
    title: " The missing map of the sky"
    last_modified: "2026-10-18T17:13:06Z"
status: "stable"
year: "2026"
image: "/img/reviews/2026/anthropic-research-uvsky/cover.jpg"
redirect_from:
  - "/2026/12/12/anthropic-research-the-missing-map-of-the-sky/"
---

자외선으로 본 하늘에 희미한 원이 여럿 보였습니다. 큰 별이 폭발하면 주변의 가스와 먼지가 밀려나면서 고리 모양의 구조가 생기기도 합니다. 그런데 천체물리학자 브리스 메나르가 지도의 어두운 구석에서 발견한 원들은 크기가 유난히 비슷했습니다. 하나하나가 망원경으로 한 번에 찍은 하늘의 모양과 꼭 맞았습니다. (출처: [메나르가 발견한 원형 무늬](https://www.anthropic.com/research/the-missing-map-of-the-sky#trial-and-error) · [별의 폭발로 생긴 구조](https://www.anthropic.com/research/the-missing-map-of-the-sky#the-final-map))

메나르는 존스홉킨스대에서 천체물리학을 가르칠 때 학생들에게 같은 하늘을 여러 파장으로 보여 줍니다. 가시광에선 별이, 적외선에선 은하수를 따라 늘어선 먼지가, 전파에선 별 사이의 수소 기체가 잘 보입니다. 별빛을 받아 빛나는 먼지 구름을 설명하려고 자외선 지도를 펼칠 때마다 난처했습니다. 보여 주고 싶은 곳이 군데군데 비어 있었거든요. (출처: [The missing map of the sky](https://www.anthropic.com/research/the-missing-map-of-the-sky))

## 다른 파장의 관측을 이용해 빈 곳을 추정했습니다

이 지도에 쓰인 자외선은 지구의 오존층에 흡수되기 때문에 우주에서 관측합니다. NASA의 우주망원경 GALEX는 2003년부터 2013년까지 약 3만 8천 번에 걸쳐 하늘을 찍었습니다. 너무 밝은 별을 바라보면 검출기가 손상될 수 있어서 별이 밀집한 은하면을 비롯해 여러 곳을 피해 갔습니다. **하늘에서 빛이 강한 곳이 오히려 지도에서 비어 보일 수 있는 이유**입니다. (출처: [GALEX의 관측 제약](https://www.anthropic.com/research/the-missing-map-of-the-sky#why-no-complete-uv-map-existed))

![GALEX가 원자외선으로 촬영한 영역은 하늘의 64퍼센트이고 근자외선은 76퍼센트다](/img/reviews/2026/anthropic-research-uvsky/bands.png)

두 막대 모두 하늘 전체를 기준으로 삼았습니다. (출처: [메나르의 지도 제작 자료 중 GALEX 관측 범위](https://menard.pha.jhu.edu/uvmap/))
{: .caption}

메나르는 Claude Science의 에이전트들에게 공개 자료를 모아 한 장의 지도로 합치는 일을 맡겼습니다. 같은 망원경으로 찍었더라도 시기에 따라 달라진 밝기와 밝은 별 근처의 빛 번짐부터 보정했습니다. 망원경끼리 밝기 기준을 맞추는 교차 보정도 필요했습니다. 이어서 좌표계와 해상도를 맞춰야 서로 같은 위치를 비교할 수 있습니다. (출처: [여러 관측 자료를 합친 과정](https://www.anthropic.com/research/the-missing-map-of-the-sky#building-the-missing-map))

예를 들어 어떤 구역에 근자외선 영상만 있다면 두 파장의 관계를 이용해 원자외선 밝기를 추정할 수 있습니다. 한국의 FIMS/SPEAR로 은하면을 넓게 관측한 곳이라면 그 자료를 바탕으로 전체 밝기를 맞출 수 있습니다. 다만 이때 작은 구름 하나의 모양까지 그 해상도로 관측한 건 아닙니다. (출처: [원자외선 지도를 단계별로 채운 과정](https://menard.pha.jhu.edu/uvmap/))

![직접 촬영한 자외선 영상과 다른 파장에서 환산한 값, 여러 자료를 바탕으로 예측한 값의 우선순위](/img/reviews/2026/anthropic-research-uvsky/layers.png)

측정값을 우선으로 두고, 근거로 쓴 자료를 화소마다 기록했습니다. (출처: [프로젝트의 자료 결합 기준](https://menard.pha.jhu.edu/uvmap/))
{: .caption}

남은 빈 곳을 채우는 기법을 인페인팅(inpainting)이라고 합니다. 이 경우에는 자외선 관측값이 있는 곳에서 먼지와 별빛 등이 자외선 밝기와 어떤 관계를 보이는지 학습했습니다. 모델은 자외선 자료가 없는 위치에서도 플랑크 위성의 먼지 지도, 수소 방출선 지도, 가이아 위성이 측정한 별빛을 참고해 넓게 퍼진 자외선의 밝기를 추정할 수 있습니다. (출처: [원문의 처리 흐름도](https://www.anthropic.com/research/the-missing-map-of-the-sky#building-the-missing-map) · [예측에 사용한 지도와 회귀 모형](https://menard.pha.jhu.edu/uvmap/))

## 알고 있는 구역을 가려 검증했습니다

실제로 관측하지 않은 곳에서는 예측이 얼마나 맞는지 곧바로 확인할 방법이 없습니다. 그래서 이미 관측한 구역 일부를 가리고, 모델이 값을 채운 뒤에 그 자리를 다시 열어 봤습니다. 메나르는 여러 차례 개선한 뒤 숨겨 둔 측정값과의 차이가 약 10% 이내였다고 기고문에서 설명합니다. (출처: [관측 구역을 가린 검증 실험](https://www.anthropic.com/research/the-missing-map-of-the-sky#building-the-missing-map))

![기고문의 약 10퍼센트 설명과 원자외선 예측에서 나타난 전형적인 오차 약 12퍼센트의 조건 비교](/img/reviews/2026/anthropic-research-uvsky/error.png)

프로젝트의 원자외선 검증 도표는 전형적인 오차를 약 12%로 표시합니다. (출처: [기고문의 설명](https://www.anthropic.com/research/the-missing-map-of-the-sky#building-the-missing-map) · [프로젝트의 검증 도표](https://menard.pha.jhu.edu/uvmap/))
{: .caption}

기고문에서는 오차를 어떤 통계량으로 요약했는지 밝히지 않았습니다. 프로젝트 설명에는 원자외선과 근자외선을 구분한 검증 결과가 있고, 관측 자료에서 멀어질수록 오차가 커집니다. 특히 밝은 별을 피해서 생긴 공백이라면 검증용으로 가린 구역과 환경도 다를 수 있습니다. 어느 숫자든 **미관측 영역 전체의 오차 상한**으로 쓰기는 어렵습니다. (출처: [관측 제약](https://www.anthropic.com/research/the-missing-map-of-the-sky#why-no-complete-uv-map-existed) · [관측 영역과의 거리에 따른 오차](https://menard.pha.jhu.edu/uvmap/))

처음에 본 원은 이와 다른 문제였습니다. GALEX가 한 번에 찍는 시야는 원형입니다. 지구 대기에서 나오는 희미한 빛인 대기광이 사진마다 조금씩 다르게 남으면, 한 장을 찍은 영역이 통째로 이웃보다 밝거나 어두워 보입니다. 에이전트가 두 차례 검토하는 동안 놓친 흔적을 메나르가 발견했습니다. (출처: [처리한 영상에 남은 대기광](https://www.anthropic.com/research/the-missing-map-of-the-sky#trial-and-error))

![원형 관측 시야의 밝기 차이가 배경을 한 번 빼고도 남아 있다가 겹친 부분을 보정하며 사라지는 모식도](/img/reviews/2026/anthropic-research-uvsky/rings.png)

왼쪽부터 관측 시야의 흔적, 첫 보정 뒤 남은 흔적, 추가 보정의 효과를 그린 예시입니다. (출처: [원문의 세 단계 비교 사진](https://www.anthropic.com/research/the-missing-map-of-the-sky#trial-and-error))
{: .caption}

관측이 겹치는 곳은 같은 하늘을 두 번 찍은 셈입니다. 그 부분의 밝기가 서로 맞도록 약 3만 8천 건의 관측 자료에서 배경 밝기를 다시 조정했더니 원이 사라졌습니다. 이 문제를 찾을 때는 가려 둔 값을 얼마나 잘 맞혔느냐보다 사진의 경계가 어디였느냐가 더 좋은 단서였습니다. (출처: [메나르의 재처리 요청과 결과](https://www.anthropic.com/research/the-missing-map-of-the-sky#trial-and-error) · [관측이 겹치는 영역의 보정](https://menard.pha.jhu.edu/uvmap/))

## 지도에서 관측과 예측을 구별할 수 있습니다

넓게 퍼진 배경 위에 별빛을 더했습니다. 가이아 목록에 있는 약 1억 1,900만 개 별의 자외선 밝기를 측정값과 추정값으로 채웠습니다. 메나르는 완성된 지도의 약 3분의 1에 예측이 쓰였다고 설명합니다. (출처: [전천 지도 설명](https://www.anthropic.com/research/the-missing-map-of-the-sky) · [별빛을 합친 마지막 단계](https://menard.pha.jhu.edu/uvmap/))

![원자외선과 근자외선을 합친 타원형 전천 지도 중앙을 가로지르는 밝은 은하수](/img/reviews/2026/anthropic-research-uvsky/sky.png)

브리스 메나르의 자외선 전천 지도를 축소해 한글 설명을 덧붙였습니다. (출처: [원문 첫 그림](https://www.anthropic.com/research/the-missing-map-of-the-sky) · [지도와 자료 출처](https://menard.pha.jhu.edu/uvmap/) · [그림 이용 조건](https://menard.pha.jhu.edu/uvmap/hires/uv_sky_colour_1920x960.jpg.txt) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
{: .caption}

지도는 Ménard(2026, 논문 준비 중)의 작업입니다. 밝기의 기준점은 Murthy(2014, ApJS 213, 32)에서 가져왔습니다. 관측에는 NASA의 GALEX와 Swift-UVOT, 한국천문연구원의 FIMS/SPEAR, 유럽의 TD-1과 ESA의 Planck, Gaia 자료가 쓰였습니다. (출처: [지도 제작자의 자료별 기여 설명](https://menard.pha.jhu.edu/uvmap/))

지도를 확대하다가 흥미로운 고리를 발견했다면, 그 위치의 화소에 어떤 자료가 얼마나 쓰였는지와 불확실성을 함께 확인해 보세요. 넓은 영역의 밝기는 관측으로 알지만 고리의 세부 형태는 모델이 추정한 것일 수도 있습니다. 수업에서 별과 먼지의 관계를 살펴보는 데는 좋은 예시가 됩니다. 새로운 천체 구조를 발견했다고 말하려면 그 모양을 뒷받침하는 별도의 관측이 필요합니다. (출처: [자료 출처와 불확실성 읽는 법](https://menard.pha.jhu.edu/uvmap/))
