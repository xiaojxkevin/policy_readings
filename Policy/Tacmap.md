---
alias: Tacmap
title: "Tacmap: Bridging the Tactile Sim-to-Real Gap via Geometry-Consistent\r

  Penetration Depth Map"
year: "2026"
arxiv_number: "2602.21625"
tags:
  - tactile
opt_url: https://www.sharpa.com/blogs/research/tacmap-breaking-the-sim-to-real-deadlock-in-tactile-simulation-with-a-geometric-language
arxiv_url: https://arxiv.org/pdf/2602.21625
code_url: ""
need_revisit: false
---
把一个算得慢、不好对齐的“光学渲染 + 软体形变”难题，降维成了一个“有界几何噪声 + 刚体动力学近似”的可控问题 -> 使用刚体模拟+ray casting等快速计算depth

首先完成systemid。作者使用3轴自动运动台 + 力传感器，使用已知CAD模型的物体，压到真实的tactile sensor上，记录
1. 真实的RGB图像 $I_{real}$
2. 运动台编码器读出的压头相对指尖的精确 3D 位姿
3. 外部力传感器测到的真实三维合力 $F_{real}$
然后将3D位姿放到仿真中，使得最终真机和仿真的合力是对齐的（原文中的Figure 4），==🔴但是这里作者并没有给出非常明确的sysid方法==。同时得到仿真中的depth $D_{sim}$

随后分别训练两个网络，分别训练真实RGB合力和仿真depth的映射。之后使用PPO在仿真中大量训练。最终真机部署时使用学习的网络获得PPO网络的输入。

这篇工作的limitation也有的：
1. 使用刚体模拟必然和真机有些区别，因此合力的对齐应该不简单，且dynamics近似也许是过拟合在特定的条件上
2. 使用depth和合力都没有办法表达**切向力**等重要的触觉原始信息