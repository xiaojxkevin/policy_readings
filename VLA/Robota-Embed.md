---
alias: Robota-Embed
title: "Robota-Embed: Unified VLA Embeddings for Robot In-Context Learning and Evolution"
year: "2026"
arxiv_number: "2610.19495"
tags:
  - retrieval
opt_url: ""
arxiv_url: https://arxiv.org/abs/2610.19495
code_url: ""
need_revisit: false
---
这篇论文的一些实验细节还没有看得非常仔细。
从motivation上看，作者希望做一类retrieval的工作：给定当前帧的（ROI cropped image, prompt 和当前的动作），希望在建立的database中找到与其最为接近的未来帧（未来的动作+视频）
![[robota_fig2.png]]
那么接下来就是如何利用当前的database。一个非常简单的想法是，离线用冻结的 Robota-Embed 把人类操作视频（EgoDex）提前压成“检索向量 + 时序上下文 Token”存进硬盘；在线时只做一次 Top-1 查表，把取出的 Token 映射到transformer的hidden dim，当成condition使用。