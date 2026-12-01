---
alias: EyeRobot 2.0
title: |-
  EyeRobot 2.0: Active Gaze for
  Precise Manipulation without Wrist Cameras
year: "2026"
arxiv_number: "2610.03710"
tags:
  - view
opt_url: https://eyerobot2.github.io/
arxiv_url: https://arxiv.org/pdf/2610.03710
code_url: ""
need_revisit: false
---
非常有趣的一篇文章，重点参考 https://eyerobot2.github.io/
核心是：使用stereo实时“跟踪”需要看到的部分（即使双目相机的位置固定），因此他们虚拟了一个动态的camera frame + 将action chunk 表达在动态的camera frame内。