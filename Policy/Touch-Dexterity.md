---
alias: Touch-Dexterity
title: "Rotating without Seeing:\r

  Towards In-hand Dexterity through Touch"
year: "2023"
arxiv_number: "2303.10880"
tags:
  - tactile
  - sim2real
opt_url: ""
arxiv_url: https://arxiv.org/pdf/2303.10880
code_url: ""
need_revisit: false
---
论文直接使用的是binary signal，即物体是否和灵巧手的特定位置的sensor接触。
Q1: 他仿真和现实中的阈值怎么设定 + 对齐的？
A1：就是类似的system-id的方式。文章的figure7其实也已经展示出sim and real信号在疏密程度上存在差异，但是这并不是阻碍——作者通过1）随机dropout信号让其从1变成0；2）模拟不同delay的方式做randomization让sim and real对齐。

Q2：训练中存在rotation axis，这个向量表达在哪个frame中呢？以及对应的normal plane我又如何理解呢？
A2: 这里rotation axis不是实时计算的，而是目标旋转轴/方向指令。在仿真训练中，因为能拿到物体真实的朝向（通过引入normal plan），因此可以额外计算rotation reward。


---
Takeaway1: 他们每次新产出的action都加在previous position target，并且为保证action的continuous，他们使用EMA将当前的action与上一步action做smooth（保留80%的current action）。

Takeaway2: 理论上可以直接读物体的角速度等计算rotation reward，但是作者发现直接从仿真中读到对应的角速度噪声太大了 -> "Nevertheless, we find that the angular velocity provided by the simulator in our setting is very noisy since the motion of the object is very complex"，因此转换成差分的$\Delta \theta$.