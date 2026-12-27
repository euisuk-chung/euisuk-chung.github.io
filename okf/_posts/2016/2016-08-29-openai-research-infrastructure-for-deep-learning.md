---
type: "Blog Post"
title: "[OpenAI][Conclusion] (16.08.29) 딥러닝 연구를 위한 인프라"
description: "한 서버에 GPU 네 장이 필요한 작업을 예로 들어 2016년 OpenAI가 대기 중인 실험의 요청에 맞춰 서버를 늘리고 줄인 방식을 살펴봅니다."
date: "2016-08-29"
tags:
  - "OpenAI"
resource: "https://openai.com/index/infrastructure-for-deep-learning/"
generated:
  by: "process:openai-research"
  at: "2026-12-27T21:06:13+09:00"
sources:
  - id: "1WB9O2chMymAs6Fma1sbKT"
    resource: "https://openai.com/index/infrastructure-for-deep-learning/"
    title: "Infrastructure for deep learning"
    last_modified: "2026-12-18T01:39:25.577Z"
  - id: "arXiv:1606.03498v1"
    resource: "https://arxiv.org/abs/1606.03498v1"
status: "stable"
year: "2016"
image: "/img/reviews/2016/openai-research-infrastructure-for-deep-learning/cover.jpg"
---

<!-- paper-video:start -->
<div style="position: relative; width: 100%; padding-top: 56.25%; margin-bottom: 1rem;">
  <iframe src="https://www.youtube-nocookie.com/embed/Sgza6zR-HQM"
    title="포스트 리뷰 영상" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>
<p><a href="https://www.youtube.com/watch?v=Sgza6zR-HQM">YouTube에서 영상 보기</a></p>
<!-- paper-video:end -->

GPU가 여덟 장 비어 있습니다. 한 서버에 네 장씩 필요한 학습 작업 두 개를 지금 시작할 수 있을까요?

빈자리가 서버 두 대에 네 장씩 있다면 가능합니다. 그런데 네 대에 두 장씩 흩어져 있다면 두 작업 모두 기다려야 합니다. 서버 한 대 안에서 네 장을 같이 써야 한다는 조건 때문입니다. 설명을 위해 만든 예인데, 이때 클러스터 전체의 GPU 사용률만 보고 서버를 늘릴지 결정하면 어떤 일이 생길까요?

2016년 8월 OpenAI가 공개한 글에는 연구자가 코드를 한 줄 고칠 때부터 며칠씩 걸리는 학습을 시작할 때까지 어떤 과정에서 시간을 쓰는지 나옵니다. 당시 연구팀은 클러스터에 들어온 작업이 **어떤 서버를 몇 대 요구하는지** 직접 계산하는 도구도 함께 공개했습니다. (출처: [OpenAI, Infrastructure for deep learning](https://openai.com/index/infrastructure-for-deep-learning/))

## 모델을 조금 바꿨는데 매번 이미지를 다시 빌드해야 할까

생성 모델이 매번 똑같은 사진을 내놓는다고 해 보겠습니다. 사진 한 장씩 보여 주면 판별자가 제법 그럴듯하다고 판단할 수 있습니다. 사진을 모아서 보여 주면 어떨까요? 입력을 바꿨는데도 사진이 전부 같다는 단서가 생깁니다. Tim Salimans가 시도한 미니배치 판별은 한 묶음에 들어 있는 샘플끼리 특징이 얼마나 비슷한지 계산해서 판별자에게 같이 알려 줍니다. (출처: [Salimans 외, 논문 3.2절](https://arxiv.org/pdf/1606.03498v1#page=3))

아이디어가 통하는지 보려고 처음부터 큰 모델을 학습시키지는 않았습니다. 연구진은 MNIST와 CIFAR-10으로 작은 모델부터 돌렸습니다. 이때는 코드를 바꾸고, 실행하고, 나온 이미지를 보고 다시 고칩니다. 한 번 실행할 때 몇 초가 더 들면 코드를 고칠 때마다 그만큼 더 기다리게 됩니다. (출처: [OpenAI 원문의 An example과 Orchestration](https://openai.com/index/infrastructure-for-deep-learning/#orchestration))

OpenAI는 간단한 실험을 바로 돌릴 수 있게 GPU가 있는 서버와 없는 서버에 SSH로 접속할 수 있도록 했습니다. 여러 서버에 일을 배정할 때는 Kubernetes를 썼습니다. 작업마다 Docker 이미지에 코드와 라이브러리를 묶으면 그때 쓴 환경을 남기기 좋습니다. 그런데 코드를 고칠 때마다 이미지를 새로 빌드하면 짧은 실험에선 그 시간도 아깝습니다. 그래서 연구자의 노트북에서 바뀐 코드를 표준 이미지로 보내 실행하는 방법도 마련했습니다. (출처: [OpenAI 원문의 Orchestration](https://openai.com/index/infrastructure-for-deep-learning/#orchestration))

## 사용률이 90%여도 답을 얻는 데 며칠이 걸렸다

CIFAR-10에서 꽤 그럴듯한 이미지가 나오자 Ian Goodfellow는 ImageNet으로 실험을 옮겼습니다. 여러 GPU에 계산을 나눴고, 여러 서버에서 CPU와 GPU 사용률이 90%에 이르렀습니다. 그래도 학습 한 번에 며칠이 걸렸습니다. 한 번의 실행이 비싸지니 무엇을 바꿨을 때 어떤 결과가 나왔는지 실험마다 꼼꼼히 기록했습니다. (출처: [OpenAI 원문의 An example](https://openai.com/index/infrastructure-for-deep-learning/#an-example))

논문 그림 6을 보면 연구진이 기대에 못 미쳤다고 말한 대목을 이해하기 쉽습니다. 연구진은 ILSVRC 2012의 1,000개 범주를 대상으로 가로세로 128픽셀 이미지를 생성했습니다. 기본 DCGAN이 만든 이미지에는 색과 질감이 비슷한 덩어리가 보입니다. 여러 학습 기법을 적용하자 털과 눈, 코를 알아볼 수 있게 됐지만, 동물의 얼굴에서 눈과 코가 있어야 할 자리에 제대로 붙어 있지는 않았습니다. 여러 기법을 같이 쓴 결과라 미니배치 판별 하나가 만들어 낸 차이로 해석하기는 어렵습니다. (출처: [논문 6.4절과 그림 6](https://arxiv.org/pdf/1606.03498v1#page=8))

여기서 90%는 장비가 얼마나 바쁘게 일했는지를 알려 줍니다. GPU를 두 배로 늘렸을 때 학습 시간이 얼마나 줄어들지는 이 숫자로 알 수 없습니다. 같은 모델과 데이터를 두고 장비 수를 바꿔 가며 걸린 시간을 따로 재야 합니다.

## 다음 실험에는 서버를 몇 대 준비해야 할까

원문의 자동 확장 절에는 몇 주 사이에 필요한 GPU 수가 크게 바뀐 사례가 하나 더 나옵니다. 처음에는 Titan X 한 장으로 코드를 고쳐 가며 실험했습니다. 실험 단계에선 60장을 썼고, 나중에는 AWS에서 GPU가 1,600장 가까이 필요해졌습니다. 원문은 이 실험의 이름을 밝히지 않았습니다. (출처: [OpenAI 원문의 kubernetes-ec2-autoscaler](https://openai.com/index/infrastructure-for-deep-learning/#kubernetes-ec2-autoscaler))

![몇 주에 걸친 한 실험의 GPU 수요가 Titan X 1장에서 60장으로, 이후 AWS GPU 약 1,600장으로 바뀐 과정]({{ '/img/reviews/2016/openai-research-infrastructure-for-deep-learning/figure.png' | relative_url }})

한 실험의 단계별 GPU 수요입니다. 마지막 값은 AWS에서 필요했던 대략적인 수량입니다. (출처: [OpenAI의 자동 확장 사례를 바탕으로 재구성](https://openai.com/index/infrastructure-for-deep-learning/#kubernetes-ec2-autoscaler))
{: .caption}

사용률이 높아질 때마다 서버를 조금씩 더하는 방식이라면, 서버가 올라오고 다시 사용률을 재는 동안 나머지 작업은 기다립니다. 그런데 배치 작업을 제출할 때는 이미 몇 개의 작업이 CPU와 메모리, GPU를 얼마나 요청했는지 알 수 있습니다. 대기열을 보면 다음 결정을 앞당길 수 있는 셈입니다. (출처: [OpenAI가 비교한 당시 AWS Scaling Policies](https://openai.com/index/infrastructure-for-deep-learning/#kubernetes-ec2-autoscaler))

첫 질문으로 돌아가 보겠습니다. 서버마다 비어 있는 GPU 수를 순서대로 적으면 다음과 같습니다. 여기서는 모든 서버가 다른 조건을 충족하고, 기존 작업을 옮기지 않는다고 가정했습니다.

| 서버별 빈 GPU | 합계 | 즉시 실행 |
| --- | ---: | ---: |
| 4, 4, 0, 0 | 8장 | 2개 |
| 4, 2, 2, 0 | 8장 | 1개 |
| 2, 2, 2, 2 | 8장 | 0개 |

서버마다 빈 GPU 수를 4로 나눈 몫을 먼저 구하고 그 값을 더합니다. 두 번째 줄에서 뒤쪽 서버 두 대의 빈자리를 합치면 네 장이지만, 어느 쪽에도 작업 하나가 들어갈 자리가 없습니다. 이 계산은 배치 조건을 이해하기 위한 예시입니다. 당시 OpenAI가 공개한 도구는 메모리와 CPU, 인스턴스 크기, 사용할 수 있는 리전까지 고려했습니다. (출처: [OpenAI의 자원 요청 조건](https://openai.com/index/infrastructure-for-deep-learning/#kubernetes-ec2-autoscaler) · [공개한 autoscaler 저장소](https://github.com/openai/kubernetes-ec2-autoscaler))

## 서버를 끄려는 순간에 작업이 들어오면

이 도구는 주기적으로 Kubernetes에서 작업 요청과 서버 상태를 읽었습니다. 여유가 생기면 줄일 서버에 새 작업이 들어가지 않도록 하고 기존 작업을 비우는 절차를 밟았습니다. 아직 서버를 끄기 전이라면 수요가 다시 늘었을 때 새 작업을 받도록 풀어 줄 수 있습니다. 이때는 새 서버가 부팅될 때까지 기다릴 필요가 없습니다. 그래도 부족하면 필요한 서버 종류를 계산해서 해당 Auto Scaling 그룹의 크기를 늘렸습니다. (출처: [OpenAI의 노드 축소와 재사용 설명](https://openai.com/index/infrastructure-for-deep-learning/#kubernetes-ec2-autoscaler))

물론 서버를 요청한다고 언제나 받을 수 있는 건 아닙니다. 당시 OpenAI는 AWS 리전 세 곳에 걸쳐 클러스터를 운영했습니다. 한 리전에서 증설 요청이 시간 초과로 끝나거나 오류가 나면 다른 리전으로 넘기는 기능도 뒀습니다. 원문에는 이 방식으로 대기 시간이나 비용을 얼마나 줄였는지 비교한 수치가 없습니다. (출처: [OpenAI 원문의 Orchestration과 자동 확장 사례](https://openai.com/index/infrastructure-for-deep-learning/#orchestration))

지금 같은 문제를 맡는다면 작업을 제출한 시각, 서버에 배정된 시각, 첫 결과를 확인한 시각부터 남겨 보겠습니다. 배정까지 오래 걸린 작업은 어떤 자원 조건을 채우지 못했는지 확인합니다. 배정은 빨랐는데 첫 결과가 늦었다면 이미지 준비와 데이터 로딩에 쓴 시간을 살펴봅니다. GPU 여덟 장이 비었다는 같은 화면을 보고도, 이 기록이 있으면 어느 서버의 빈자리를 확인할지부터 달라집니다.
