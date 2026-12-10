---
alias: Fast-RUA
title: "Fast-RUA: Post-Training a Real-Time Robot-Use Agent"
year: "2026"
arxiv_number: "2612.06021"
tags:
  - RL
opt_url: https://roboterax.github.io/Fast-RUA/
arxiv_url: http://arxiv.org/abs/2612.06021
code_url: ""
need_revisit: false
---
这篇工作完全是基于PEAR改进的，他的核心就是Fast，那么这同时体现在两个方面：1）训练的efficiency，即更少的RL step就行收敛；2）推理时不用thinking，因此cost更少。
作者主要从两个方面进行的加速
1. 改成调用python tools，比如measure就是调用sam3拿到mask等；goto(target) 就是直接使用机械臂本身的API进行移动。他们采用这样的harness，也就是调用工具，避免让模型自己在感知层面进行大量重复计算。我个人也认为这样的工具调用是有意义的
2. 先SFT（cotraining with VQA data）再GRPO。SFT给了模型一个很高的起点。这里和PEAR的不做post-trianing SFT在思想上是有些矛盾的。我个人更加倾向于PEAR的作法，这里和VQA co-train可惜没有ablation，但是我感觉作者的意图就是避免SFT破坏原来qwen的权重。这里感觉还有很多可以继续挖掘的点。