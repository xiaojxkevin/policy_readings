---
alias: WACO
title: Towards Pose-Robust Few-Shot Vision-Language-Action Models
year: "2026"
arxiv_number: "2611.24360"
tags:
  - Aug
opt_url: https://peacelwh.github.io/WACO/
arxiv_url: https://arxiv.org/abs/2611.24360
code_url: ""
need_revisit: false
---
建议看他们的网站。作者提出的问题是：假如训练和测试时第三视角相机和机械臂的base frame发生了相对位移后，如何在不重新采集训练数据的情况下进行补偿。
那么应该就有几点：1）需要训练时的第一帧的RGB-D，测试时需要每一帧的RGB-D；2）重新做calibration，然后warp图像并transform states and action；3）重新训练时假如pose扰动的augmentations