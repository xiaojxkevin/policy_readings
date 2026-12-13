---
alias: SimScale
title: |-
  SimScale: Agentic Simulation Data Scaling
  for Sim-to-Real Policy Learning
year: "2026"
arxiv_number: "2611.41502"
tags:
  - sim2real
opt_url: https://simscale-agentic.github.io/
arxiv_url: https://arxiv.org/pdf/2611.41502
code_url: ""
need_revisit: false
---
这篇文章非常有趣，他们不做real2sim，而是只提供
1. Object descriptions (准确的物体geometry描述)
2. Task Description (任务描述)
3. 1 episode of human teleop (相当于提供了“如何完成任务”)
从上述的内容看，一些非常明显的点是1）他没有高保真的物理复现；2）他无法做出“demo”以外的动作。前者不一定是个很大的问题（高保真的物理复现是task-specific的，某些任务其实并不需要），但是后者是——我也会认为这是这篇论文的局限性

从takeaway的角度看
1. 如果要很好的zero-shot（比如真机SR接近90%），可能的一个比例是40 assets + 4k episodes。
2. 准确的物体资产（几何物理合理、且均匀铺满真实品类范围）+ “模仿学习友好”的轨迹是成功的关键