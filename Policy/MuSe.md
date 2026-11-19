---
alias: MuSe
title: |-
  Multisensory Continual Learning: Adapting
  Pretrained Visuomotor Policies to Force
year: "2026"
arxiv_number: "2606.30988"
tags:
  - new-modality
opt_url: https://jadenvc.github.io/multisensory-continual-learning/
arxiv_url: https://arxiv.org/pdf/2606.30988
code_url: ""
need_revisit: false
---
High-level ideas:
1. Continual learning是有意义的：因为我们不一定能在一开始就获得所有的模态信息，但是可以考虑后续加入新的模态
2. MuSe leverages F/T to improve success rate on **contact-rich** tasks, while vision-action pretraining improves generalization on task variations. 引入新模态不是万能的，也许只是更好拟合数据呢？
然后一些技术实现层面的tricks: 比如做early and late fusion；在post-training时同时训练pretrained dataset (==🔴但是并没有考虑如果我的pretrain dataset is extremely large的case，他们好像数据比例是3:1==)，而且在pretrain dataset，作者没有做hard masking掉缺失的信息，而是使用了learnable的tokens作为替代进入attention
![[muse_fig2.png]]