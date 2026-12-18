---
alias: UniVTAC
title: "UniVTAC: A Unified Simulation Platform for Visuo-Tactile Manipulation Data Generation, Learning, and Benchmarking"
year: "2026"
arxiv_number: "2602.10093"
tags:
  - tactile
opt_url: https://univtac.github.io/
arxiv_url: https://arxiv.org/abs/2602.10093
code_url: ""
need_revisit: false
---
论文做了几件事
1. 好好处理了real-sim的对齐，特别是tactile相关的内容
2. 采集大量sim数据（可以带一些稍微叉歪了的动作），然后训练了一个通用的autoencoder，只在训练时decode各种不同模态的输出，比如重建RGB, fiducial markers, pose, depth等，其中中间高维的feature接回ACT-style的模型
3. 建立了一个良好的bench

这里补充记录一点是他的pose是 $T^{gelpad}_{obj}$，这里因为他训练sim数据可以拿到良好的object位姿，因此这个loss只在训练端提供，测试时discard

但这篇文章的问题很多，比如
1. 他宣称能scaling，但是Figure 4的scaling曲线并不良好，有点问题
2. 事实上他的各种loss可能会损害某些task的表现，如Table 2。因此多模态还是要辩证思考，尤其针对设定是小规模SFT这种。