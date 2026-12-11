---
alias: N0-Foundation
title: "𝒩0-Foundation: Towards the Age of Tactile Intelligence"
year: "2026"
arxiv_number: "2607"
tags:
  - tactile
opt_url: https://research.neoteai.com/n0-foundation/
arxiv_url: ""
code_url: ""
need_revisit: false
---
结合后续的VLA和WAM，工作很完整地说明了整个pipeline
###### 数据从哪里来
UMI-like；在原始RGB信息基础上，他们会计算force，也就是硅胶膜形变的两个切向剪切分量和一个法向压力分量。
###### 怎么训练
VLA：大致都和pi05的架构类似。只不过可以使用VAE+JEPA (DINOv2) 等方式先训练encoder，处理成token后再一并入self-attention
WAM：就是增加RGB图像，可以预测future/force等，然后IDM类型的架构。
但是我目前最大的问题是：无论如何预测/采集tactile的信息，怎么感觉就是在做multitask呢？这类condition感觉和action本身像是无关的。为什么最终有tactile会更好呢？只是更好的拟合训练数据？