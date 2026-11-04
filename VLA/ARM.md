---
alias: ARM
title: "ARM: Advantage Reward Modeling for Long-Horizon Manipulation"
year: "2026"
arxiv_number: "2604.03037"
tags:
  - data-annotation
  - failure-use
  - reward-model
opt_url: ""
arxiv_url: https://arxiv.org/pdf/2604.03037
code_url: https://github.com/limxdynamics/FluxVLA
need_revisit: false
---
![[arm_fig1.png]]
A. 一段比较长的序列，比如5s的窗口，预测四个advantage和任务是否完成。这里的advantage先人工标注，之后可以model-in-the-loop进行标注
B. 假设已经能够在5s窗口内预测稀疏advantage后，将原始dense的视频切成多个短窗口，并行预测，累积成RECAP类似的整条曲线
C. 
计算gain 和 weight，用weight引导loss
$$
\begin{aligned}
\Delta G_t
&= (P_{t+50} - P_t)\frac{L_{\mathrm{seq}}}{\bar{L}}, \\[8pt]
w_t
&= \operatorname{clip}\left(
\frac{\Delta G_t - (\mu - 2\sigma)}
{4\sigma + \epsilon},\, 0,\, 1
\right), \\[8pt]
\mathcal{L}_{\mathrm{AW-BC}}
&= -\mathbb{E}\left[
w_t \log \pi_\theta
\left(a_{t:t+49}\mid o_t\right)
\right].
\end{aligned}
$$

