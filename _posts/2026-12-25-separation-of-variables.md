---
layout: article
title: 변수분리를 눈으로 보기
tags: 미분방정식
mathjax: true
aside:
  toc: true
sidebar:
  nav: math
---

$$\frac{dy}{dx}=xy,\qquad y(0)=1$$

## 한 칸씩 계산하기

$$y_{n+1}=y_n+dy_n$$

<iframe src="/demos/separation.html" title="변수분리 시뮬레이터" width="100%" height="650" style="border:0"></iframe>

### 그래프 보는 법

- ① $x\,dx$를 쌓은 막대입니다.
- ② $\frac{1}{y}dy$를 쌓은 막대입니다. 칸마다 ①과 넓이가 같습니다.
- ③ 세로 $\ln y$, 가로 $x^2/2$로 보면 해가 직선입니다.
- ④ 원래의 $y$와 $x$ 그래프입니다.

## 식으로 풀기

$$\frac{1}{y}\,dy=x\,dx \;\Rightarrow\; \ln y=\frac{x^2}{2}+C$$

$y(0)=1$이므로 $C=0$, 즉 $y=e^{x^2/2}$입니다.

