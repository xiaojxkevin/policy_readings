---
alias: RoboRSI
title: |-
  RoboRSI: Stable, Efficient, and Reusable Robot Self-Evolution
  in Complex Real-World Environments
year: "2026"
arxiv_number: "2610.12424"
tags:
  - agents
opt_url: ""
arxiv_url: https://arxiv.org/pdf/2610.12424
code_url: ""
need_revisit: false
---
一类 top-down的方法：先确定四个大类的agents的功能和职责，然后建立skill tree (friendly to human && agents)，能够支持refine skill (允许扩充，修改skill，即利用DAgger类的数据)
![[roborsi_overview.svg]]
这里他的base skill是最底层的，比如“调用foundation pose得到物体的6D pose”；atomic skill这里则更大一些了。