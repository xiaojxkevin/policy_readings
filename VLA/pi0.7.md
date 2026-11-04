---
alias: pi0.7
title: |-
  π0.7: a Steerable Generalist Robotic Foundation
  Model with Emergent Capabilities
year: "2026"
arxiv_number: "2604.15483"
tags:
  - manipulation
opt_url: ""
arxiv_url: https://arxiv.org/abs/2604.15483
code_url: ""
need_revisit: false
---
![[pi07_fig2.png]]
个人感觉pi07想做的事情是：1）过去模型非常容易“过拟合”到某种特定数据的feature上，而通常来说，这种feature不是真正work的feature，比如文中Exp B.中的dataset biases。因此作者希望通过：1）steerable，即通过认为引导的方式增加diversity，消除数据中的fixed correlation；2）使用各种个样的数据，即不一定perfect的演示就是唯一，有更多种类的次优数据都可能被实际利用起来。