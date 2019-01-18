# Reference Paper, Link
W. Ge _et al._, "Image Super-Resolution via Deterministic-Stochastic Synthesis and Local Statistical Rectification," 2018, SIGGRAPH ASIA.

Arxiv : [[link](https://arxiv.org/abs/1809.06557)]

# Introduction

Super Resolution은 ill posed problem이다. 즉 하나의 low resolution image에 해당하는 많은 high resolution image들이 존재할 수 있다. 따라서 저자는 high resolution image를 deterministic한 부분과 stochastic한 부분으로 나눠서 볼 수 있다고 판단하게 되었다. 
Downsampling을 하게 되면 high frequency 성분들은 사라지고 low frequency 성분들만 남게 되기 때문에, high frequency 성분들을 얼마나 잘 복원할 수 있는지가 SR의 핵심이 되는데, deterministic한 부분은 low frequency 성분들 및 low frequency 성분들과 관련이 깊은 high frequency 성분들을 나타내고, stochastic한 부분은 나머지 high frequency 성분들을 나타낸다고 정의하였다.

## Problem Settings

이 논문에서 좋은 SR을 하기 위해서는 다음과 같은 두 가지를 잘 해야 한다고 말한다.
1. High resolution image에서 deterministic component를 제대로 복원한다. Deterministic한 부분은 답이 정해져 있기 때문에 그대로 복원하는 것이 중요하다.
2. High resolution image에서 stochastic component를 잘 만들어내어 low resolution image와 비슷해 보이면서 자연스럽게 보이게 한다.

하지만 실제로 이 방법을 잘 하기 위해서는 하나의 전제가 더 필요한데,  
3. 주어진 image에서 deterministic한 부분과 stochastic한 부분을 잘 분류한다.  
라는 내용이다. 논문에서 이 부분이 상대적으로 weak하기 때문에 명시하지 않은 것으로 보인다.

Geometric적으로 보았을 때, deterministic한 부분은 curvilinear한 부분들이 많다(edge, contour 등). 따라서 그림에서 curvilinear의 요소가 많은 부분들과 그렇지 않은 부분들을 나눠서 각각을 다른 방법의 SR기법에 적용시키게 된다.

# Methods
앞서 설명한 것처럼 이 논문에서는 deterministic한 부분(structural한 부분)과 stochastic한 부분(non-structural한 부분)에 대해 다른 SR 기법을 적용한다.

## 