---
alias: SLA
title: "SLA: Scaling Spatial-Language-Action Model via Continual Pre-training"
year: "2026"
arxiv_number: "2611.08373"
tags:
  - geometry
opt_url: https://sla-team.github.io/omnisf_projectpage/
arxiv_url: https://arxiv.org/pdf/2611.08373
code_url: ""
need_revisit: false
---
有几点不错的takeaway：
1. 使用了Gated Attention，这样feature alignment可以multi-layer完成了（target feature仍然使用最后一层）
2. 统一base and eef的坐标系，并使用axis-angle最为rotation表征。同时每个旋转分量使用自己的channel-wise normalization，恰好pi05也是这么做的逐维normalize
$$
\tilde{r}_x = \frac{r_x - \mu_x}{s_x},
\quad
\tilde{r}_y = \frac{r_y - \mu_y}{s_y},
\quad
\tilde{r}_z = \frac{r_z - \mu_z}{s_z}
$$

