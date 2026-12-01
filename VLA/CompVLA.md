---
alias: CompVLA
title: "CompVLA: A Variable Compliance Vision-Language-Action Model for Contact-rich Manipulation"
year: "2026"
arxiv_number: "2609.23614"
tags:
  - force
opt_url: https://compvla.github.io
arxiv_url: https://arxiv.org/pdf/2609.23614
code_url: ""
need_revisit: false
---
传统的motion control (high stiffness to external forces) 不考虑力，因此在擦黑板等任务上，我们只能通过设定“在黑板里”的target motion来实现“下压力”，但这样的力不受控制。因此作者在末端构造了一套可由 VLA 动态调节的虚拟弹簧–阻尼系统，通过调节虚拟弹簧的刚度和平衡位置，间接实现接触力控制。这个expert也是action-expert-like的DiT
![[compvla_fig1.png]]
\(k_t\) 和 \(d_t\) 分别解决两个不同的问题：
- \(k_t\)（Stiffness）：机器人受到外力时，应该表现得多硬或多软。
- \(d_t\)（Virtual Displacement）：机器人应该主动沿什么方向、以多大的程度施加接触力。
因此他们需要一个力传感器采集数据进行训练，但是推理时并不需要了（因为可以直接预测参数实现控制）。