---
alias: WAM-TTT
title: "WAM-TTT: Steering World-Action Models by Watching Human Play at Test Time"
year: "2026"
arxiv_number: "2607.06988"
tags:
  - test-adaptation
opt_url: ""
arxiv_url: https://arxiv.org/html/2607.06988
code_url: ""
need_revisit: false
---
从标题看，如果要学习human视频，那训练数据里面就要有human-robot对应的pair：一个pair内二者用类似的动作完成任务，但只需要robot的动作。
在一个pretrained好的，比如Fast-wam上，进行进一步的SFT训练，使用的就是上述的pair数据集。训练的方式最简单的就是做cross-attention到human video上，但是这也意味着在inference时也同样需要一直处理human video，因此作者的想法是通过可学习的weight存储"memory"
总结起来就是
$$
\underbrace{(D_h,D_r)\rightarrow
(\Theta,\theta,W_{\mathrm{init}})}_{\text{Learn how to adapt}}

\underbrace{D_h^*\rightarrow W^*}_{\text{Learn from human video}}

\underbrace{(o_t,g;W^*)\rightarrow a_{t:t+k}}_{\text{Execute robot actions}}
$$
###### 具体实现：
- $\Theta$: pretrained WAM backbone parameters.
- $\theta=\{P_K,P_V,P_Q,P_O\}$: slow projection parameters.
- $W$: fast weights of the memory network $f_W$.
- $W_{\mathrm{init}}$: learnable initialization of fast weights.
- $D_h,D_r$: paired human and robot demonstrations, where only $D_r$ contains action labels.
首先是处理human的数据，主要解决“到底从中拿什么东西”
Given human video hidden states $H_h$, construct keys and values:
$$
K_h=P_K(H_h), \qquad V_h=P_V(H_h).
$$
Define the Key-Value Mapping (KVM) loss and human video prediction loss:
$$
\mathcal{L}_{\mathrm{KVM}}(W)
=\|f_W(K_h)-V_h\|_2^2.
$$$$
\mathcal{L}_h(W)
=\mathcal{L}_{\mathrm{video}}^h(W)
+\lambda\mathcal{L}_{\mathrm{KVM}}(W).
$$
Update only fast weights:

$$
W_0=W_{\mathrm{init}}, \qquad
W_{i+1}=W_i-\eta\nabla_{W_i}\mathcal{L}_h(W_i).
$$
其次再想办法将内容给到robot端
The robot reads human memory through a residual branch:
$$
H_r'=\widehat{H}_r+P_O f_{W_N}(P_Q(H_r)).
$$
Optimize the backbone, slow projections, and fast-weight initialization using paired robot demonstrations:
$$
\min_{\Theta,\theta,W_{\mathrm{init}}}
\mathbb{E}_{(D_h,D_r)}
\left[
\mathcal{L}_{\mathrm{video}}^r(W_N)
+\mathcal{L}_{\mathrm{action}}^r(W_N)
+\lambda\mathcal{L}_{\mathrm{KVM}}(W_N)
\right].
$$

然后在部署时拿到新的video，直接调整W就可以了
Given a new action-free human demonstration $D_h^*$, freeze $\Theta$, $\theta$, and $W_{\mathrm{init}}$. Adapt only fast weights:
$$
W_0=W_{\mathrm{init}},
$$
$$
W_{i+1}=W_i-\eta\nabla_{W_i}
\left[
\mathcal{L}_{\mathrm{video}}^{h^*}(W_i)
+\lambda\mathcal{L}_{\mathrm{KVM}}^{h^*}(W_i)
\right].
$$

The resulting fast weights
$$
W^*=W_N
$$
最后按照调整好的weight进行推理
$$
H_r'=\widehat{H}_r+P_O f_{W^*}(P_Q(H_r)).
$$


