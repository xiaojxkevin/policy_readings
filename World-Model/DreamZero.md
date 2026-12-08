---
alias: DreamZero
title: World Action Models are Zero-shot Policies
year: "2026"
arxiv_number: "2602.15922"
tags:
  - manipulation
opt_url: ""
arxiv_url: http://arxiv.org/abs/2602.15922
code_url: ""
need_revisit: false
---
早期的WAM论文，他们使用的是autoregressive的diffusion，但其实也就是分成了一些chunks，训练时一次forward就行，推理时不断更新chunk的observation等，每次只出下一个chunk
![[dream_zero_fig14.png]]
这样的好处是可以变长输出token。他们做smoothing的方式是直接filtering
> Action Chunk Smoothing. To suppress high-frequency noise in generated actions, we upsample chunks to 2× resolution, apply a Savitzky-Golay filter, and downsample to original resolution
