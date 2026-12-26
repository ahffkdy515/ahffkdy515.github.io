---
layout: article
title: 네 점으로 보는 컬 0
tags:
  - 미분방정식
mathjax: true
aside:
  toc: true
sidebar:
  nav: math
---

곡면의 높이에서 나온 $$M\,dx+N\,dy$$는 왜 $$\dfrac{\partial M}{\partial y}=\dfrac{\partial N}{\partial x}$$를 만족할까? 점 네 개만 놓고 보면 눈으로 확인할 수 있다.

<!--more-->

## 출발점

곡면의 높이를 $$z$$라고 하면 작은 높이 변화는 다음과 같다.

$$dz=\frac{\partial z}{\partial x}dx+\frac{\partial z}{\partial y}dy=M\,dx+N\,dy$$

가로 $$dx$$, 세로 $$dy$$인 직사각형의 꼭짓점을 $$a$$(왼쪽 아래), $$b$$(오른쪽 아래), $$c$$(왼쪽 위), $$d$$(오른쪽 위)라고 하자. $$z(a)$$는 $$a$$점의 높이다.

## 그림으로 보기

파란 선은 $$x$$축 방향, 주황 선은 $$y$$축 방향이다. 점선은 마주 보는 변의 오름을 그대로 반복한 예측선이고, 보라색은 실제 $$z(d)$$와 예측의 틈이다. 그림은 끌어서 돌릴 수 있고, 슬라이더로 네 점의 높이를 바꿀 수 있다.

<iframe src="/demos/curl-zero-four-points.html" title="네 점으로 보는 컬 0 시뮬레이터" width="100%" height="1320" style="border:0"></iframe>

## 틈은 하나다

$$a$$에서 $$x$$방향 오름과 $$y$$방향 오름을 그냥 더하면 $$d$$의 높이를 예측할 수 있다. 실제 높이와의 차이는 다음과 같다.

$$z(d)-\Big[z(a)+\big(z(b)-z(a)\big)+\big(z(c)-z(a)\big)\Big]=z(a)+z(d)-z(b)-z(c)$$

이 틈 하나를 두 가지로 읽을 수 있다.

- $$y$$로 $$dy$$ 옮겼을 때, $$x$$방향의 오름이 달라진 양
- $$x$$로 $$dx$$ 옮겼을 때, $$y$$방향의 오름이 달라진 양

## M을 y로 미분

$$\frac{\partial M}{\partial y}\approx\frac{\dfrac{z(d)-z(c)}{dx}-\dfrac{z(b)-z(a)}{dx}}{dy}=\frac{\big(z(d)-z(c)\big)-\big(z(b)-z(a)\big)}{dx\,dy}$$

## N을 x로 미분

$$\frac{\partial N}{\partial x}\approx\frac{\dfrac{z(d)-z(b)}{dy}-\dfrac{z(c)-z(a)}{dy}}{dx}=\frac{\big(z(d)-z(b)\big)-\big(z(c)-z(a)\big)}{dx\,dy}$$

## 결론

두 분자는 모두 $$z(a)+z(d)-z(b)-z(c)$$로 같다. 따라서

$$\frac{\partial N}{\partial x}-\frac{\partial M}{\partial y}=0$$

한 바퀴($$a\to b\to d\to c\to a$$) 돌면서 높이 변화를 더해도 제자리로 오므로 $$0$$이다.

$$\big(z(b)-z(a)\big)+\big(z(d)-z(b)\big)+\big(z(c)-z(d)\big)+\big(z(a)-z(c)\big)=0$$

## 조건

위의 차분식은 근사다. $$dx,\,dy\to0$$ 극한을 취해야 하고, $$z$$의 2계 편도함수가 연속이어야 한다(클레로 정리). 반대로 "컬이 0이면 $$z$$가 있다"는 말은 영역에 구멍이 없을 때 성립한다.
