---
alias: vflash
title: |-
  VFlash: Fast, Accurate Visual Planning via Flash Primitive
  Decoding
year: "2026"
arxiv_number: "2611.08449"
tags:
  - CoT
opt_url: ""
arxiv_url: https://arxiv.org/pdf/2611.08449
code_url: ""
need_revisit: false
---
VLM + drafter结构 （VLM先训当teacher，一个hundreds M大小的drafter bidirectional输出所有内容，学习VLM teacher的tokens）
先根据图片预测bbox, 2d&&3d traj，然后基于这些condition (将output输入回VLM)，后续的action policy cross-atten on these hidden features.
![[vflash-pipeline.png]]