---
alias: sim2real-vla-2603
title: |-
  Grounding Sim-to-Real Generalization in Robotic
  Manipulation: An Empirical Study with
  Vision-Language-Action Models
year: "2026"
arxiv_number: "2603.22876"
tags:
  - sim2real
opt_url: ""
arxiv_url: https://arxiv.org/pdf/2603.22876
code_url: ""
need_revisit: false
---
1. Spatial features speak louder than appearance -> 改桌面高度+相机位置
2. Frame-wise domain randomization yields better zeroshot transfer than episode-wise strategies -> 每一帧的背景都可以改的
3. Simulation fidelity enhances Sim2Real transfer -> 与真机越接近的仿真（这里只有rendering效果）肯定更好，但是有明显上限
4. RL finetuning in sim helps (based on the SFT ckpt). ==🔴但是没有和等长时间的SFT进行对比！==