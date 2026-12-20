# 近端策略优化算法

John Schulman，Filip Wolski，Prafulla Dhariwal，Alec Radford，Oleg Klimov  
OpenAI　{joschu, filip, prafulla, alec, oleg}@openai.com  
原题 *Proximal Policy Optimization Algorithms*。arXiv:1707.06347v2 [cs.LG]，2017 年 8 月 28 日。[英文原文](2017_PPO_en.pdf)

**正文**　[摘要](#abstract) · [引言](#intro) · [策略优化背景](#background) · [裁剪代理目标](#clip) · [自适应 KL 惩罚](#kl) · [算法](#algorithm) · [实验](#experiments) · [结论](#conclusion) · [致谢](#thanks) · [参考文献](#refs)  
**附录**　[A 超参数](#app-a) · [B 更多 Atari 游戏的结果](#app-b)

<a id="abstract"></a>

## 摘要

我们提出一类用于强化学习的策略梯度方法。算法交替进行两项操作：让策略与环境交互以采集数据，再用随机梯度上升优化一个代理目标。标准策略梯度方法中，每条样本只参与一次梯度更新。本文设计的目标函数允许将同一批样本分成小批量，反复训练多轮。

我们将这类方法称为**近端策略优化**（proximal policy optimization，PPO）。它保留了信赖域策略优化（TRPO）的部分优点，实现更简单，适用范围更广，在实验中也表现出更好的样本效率。我们在仿真机器人运动控制和 Atari 游戏等基准上测试了 PPO。结果表明，相较于其他在线策略梯度方法，PPO 整体表现更好，在样本需求、实现复杂度和实际运行时间之间取得了较好的平衡。

<a id="intro"></a>

## 1　引言

近年来，使用神经网络作为函数逼近器的强化学习发展出了多条路线，代表方法有深度 Q 学习 [Mni+15]、基础策略梯度方法 [Mni+16]，以及信赖域或自然策略梯度方法 [Sch+15b]。我们仍希望找到一种同时具备三种性质的方法：能扩展到大模型和并行实现，能高效利用环境交互数据，还能在多种问题上取得好结果而无需逐一调整超参数。

采用函数逼近的 Q 学习在许多简单问题上也会失败¹，其行为仍未得到充分理解。基础策略梯度方法的样本效率和鲁棒性较差。作者指出，当时的 TRPO 实现相对复杂，也与含随机噪声的网络结构（如 dropout）或共享参数的结构不兼容。后者包括策略与价值函数共享参数，以及与辅助任务共享参数。

我们希望仅用一阶优化就获得 TRPO 的数据效率和可靠性。为此，我们提出一种裁剪概率比的目标函数，对策略表现作保守估计。算法先用当前策略采样，再在同一批数据上进行多轮优化。第 3 节给出了这个保守估计的具体含义：裁剪目标构成未裁剪代理目标的下界。

我们比较了多种代理目标，发现裁剪概率比的版本表现最好。在连续控制任务上，PPO 整体上优于本文比较的其他算法。在 Atari 上，就样本效率而言，PPO 明显优于 A2C，与 ACER 相近，同时实现比 ACER 简单得多。

¹ DQN 在街机学习环境（Arcade Learning Environment）[Bel+15] 等离散动作游戏中表现良好。截至本文发表时，尚无结果表明它在 OpenAI Gym [Bro+16] 中的连续控制基准（参见 Duan 等 [Dua+16]）上也能取得良好表现。

<a id="background"></a>

## 2　背景：策略优化

### 2.1　策略梯度方法

策略梯度方法先估计策略梯度，再将估计值用于随机梯度上升。最常见的估计量为

$$
\hat g=\hat{\mathbb E}_t\!\left[\nabla_\theta\log\pi_\theta(a_t\mid s_t)\,\hat A_t\right]. \tag{1}
$$

其中，$\pi_\theta$ 为随机策略，$\hat A_t$ 为时间步 $t$ 的优势函数估计值。在交替采样与优化的算法中，$\hat{\mathbb E}_t$ 表示对有限批次的样本取经验平均。使用自动微分时，把采样所得的优势估计视为固定值，便可构造一个目标，使它对策略参数的梯度等于上述估计量。对下式求导即可得到 $\hat g$：

$$
L^{\rm PG}(\theta)=\hat{\mathbb E}_t\!\left[\log\pi_\theta(a_t\mid s_t)\,\hat A_t\right]. \tag{2}
$$

在同一条轨迹上对 $L^{\rm PG}$ 连做多次优化，看起来能更充分地利用数据，但这样做缺乏充分依据。实验中它往往导致策略更新幅度过大，破坏已有性能。第 6.1 节未单列这一结果，其表现与“无裁剪、无惩罚”相近或更差。

### 2.2　信赖域方法

TRPO [Sch+15b] 在限制策略更新幅度的条件下最大化代理目标。具体问题为

$$
\underset{\theta}{\operatorname{maximize}}\quad
\hat{\mathbb E}_t\!\left[\frac{\pi_\theta(a_t\mid s_t)}
{\pi_{\theta_{\rm old}}(a_t\mid s_t)}\hat A_t\right], \tag{3}
$$

$$
\text{满足}\quad \hat{\mathbb E}_t\!\left[
D_{\rm KL}\!\left(\pi_{\theta_{\rm old}}(\cdot\mid s_t)\,\Vert\,\pi_\theta(\cdot\mid s_t)\right)\right]\leq\delta. \tag{4}
$$

$\theta_{\rm old}$ 为更新前的策略参数向量。对目标作线性近似、对约束作二次近似后，可以用共轭梯度法高效地求得近似解。

为 TRPO 提供依据的理论实际上提示了另一种做法：把约束换成惩罚项，以系数 $\beta$ 控制惩罚强度，求解以下无约束问题：

$$
\underset{\theta}{\operatorname{maximize}}\quad\hat{\mathbb E}_t\!\left[
\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\rm old}}(a_t\mid s_t)}\hat A_t
-\beta D_{\rm KL}\!\left(\pi_{\theta_{\rm old}}(\cdot\mid s_t)\,\Vert\,\pi_\theta(\cdot\mid s_t)\right)\right]. \tag{5}
$$

理论依据是，若在各状态上取 KL 散度的**最大值**，相应的代理目标就给出了策略性能的下界，即保守估计。式（4）、（5）在实际计算中采用的是样本状态上的**平均值**。TRPO 采用硬约束，是因为很难找到一个在不同问题上都合适的固定 $\beta$。即使在同一个问题中，学习过程的特性也会变化。实验表明，要靠一阶方法取得类似 TRPO 的单调改进，仅固定 $\beta$ 并用随机梯度法优化式（5）还不够。

<a id="clip"></a>

## 3　裁剪代理目标

令 $r_t(\theta)=\pi_\theta(a_t\mid s_t)/\pi_{\theta_{\rm old}}(a_t\mid s_t)$ 表示新旧策略对同一状态下已采样动作给出的概率比（连续动作时为概率密度之比）。更新开始时 $r_t(\theta_{\rm old})=1$。TRPO 最大化的代理目标是

$$
L^{\rm CPI}(\theta)=\hat{\mathbb E}_t\!\left[
\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\rm old}}(a_t\mid s_t)}\hat A_t\right]
=\hat{\mathbb E}_t\!\left[r_t(\theta)\hat A_t\right]. \tag{6}
$$

上标 CPI 指保守策略迭代（conservative policy iteration），这一目标最初在该工作 [KL02] 中提出。如果不加约束，最大化 $L^{\rm CPI}$ 会导致策略更新过大。我们因此修改目标，限制优化器因概率比偏离 1 而获得的收益。本文提出的主要目标为

$$
L^{\rm CLIP}(\theta)=\hat{\mathbb E}_t\!\left[
\min\!\left(r_t(\theta)\hat A_t,\;
\operatorname{clip}(r_t(\theta),1-\epsilon,1+\epsilon)\hat A_t\right)\right]. \tag{7}
$$

$\epsilon$ 是超参数，例如可取 0.2。最小值中的第一项是式（6）的单样本项。第二项先把概率比裁剪到 $[1-\epsilon,1+\epsilon]$，再乘以优势估计。最后对两项取较小值，因此 $L^{\rm CLIP}$ 是未裁剪目标 $L^{\rm CPI}$ 的下界。具体来说，$\hat A_t>0$ 时，只有超过 $1+\epsilon$ 的部分被截平；$\hat A_t<0$ 时，只有低于 $1-\epsilon$ 的部分被截平。在另一侧，即使概率比越界，该样本的目标仍等于 $r_t(\theta)\hat A_t$。裁剪调整了样本对目标的贡献，实际策略的概率比仍可越界。

在 $\theta_{\rm old}$ 附近，即 $r=1$ 附近，两个目标的一阶近似相同。随着参数远离 $\theta_{\rm old}$，两者开始出现差异。图 1 展示了一个时间步对目标的贡献。

<div class="paper-figure">

![单样本裁剪目标随概率比的变化](PPO_figures/fig1.png)

**图 1**　横轴为概率比，纵轴为式（7）中一个时间步对裁剪目标的贡献。左图中优势为正，概率比超过上界后曲线变平；右图中优势为负，概率比低于下界时曲线变平。红圈表示优化起点（概率比为 1）。整个批次的目标由许多这样的项取平均得到。

</div>

从另一个角度看，可以沿 PPO 在连续控制任务上得到的更新方向改变策略参数，观察几个目标如何变化（图 2）。在图示的更新方向上，步子迈得过大时，$L^{\rm CLIP}$ 低于 $L^{\rm CPI}$，体现了裁剪对大步更新的抑制作用。

<div class="paper-figure">

![沿一次策略更新方向的代理目标](PPO_figures/fig2.png)

**图 2**　以 Hopper-v1 的第一次 PPO 更新为例，沿更新方向线性插值。横轴 0 对应旧参数，1 对应更新后的参数。图中比较平均 KL 散度、未裁剪目标、仅裁剪概率比的项，以及最终取较小值的裁剪目标。新旧策略的平均 KL 散度约为 0.02，此处裁剪目标达到最大值。超参数见第 6.1 节。

</div>

<a id="kl"></a>

## 4　自适应 KL 惩罚系数

另一种做法是对 KL 散度加惩罚，并调整惩罚系数，使每次更新前后策略的 KL 散度接近目标值 $d_{\rm targ}$。这种惩罚可以替代裁剪，也可以与裁剪并用。实验中，KL 惩罚的表现不及裁剪目标；我们仍给出这一方法，因为它是重要的对照基线。

最简单的实现包含两个步骤。首先，对数据做多轮小批量随机梯度优化，最大化带 KL 惩罚的目标：

$$
L^{\rm KLPEN}(\theta)=\hat{\mathbb E}_t\!\left[
\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\rm old}}(a_t\mid s_t)}\hat A_t
-\beta D_{\rm KL}\!\left(\pi_{\theta_{\rm old}}(\cdot\mid s_t)\,\Vert\,\pi_\theta(\cdot\mid s_t)\right)\right]. \tag{8}
$$

然后计算更新后的实际平均散度 $d=\hat{\mathbb E}_t[D_{\rm KL}(\pi_{\theta_{\rm old}}(\cdot\mid s_t)\Vert\pi_\theta(\cdot\mid s_t))]$，确定**下一次策略更新**使用的系数：

- 若 $d<d_{\rm targ}/1.5$，令 $\beta\leftarrow\beta/2$。
- 若 $d>1.5\,d_{\rm targ}$，令 $\beta\leftarrow2\beta$。
- 其余情况下保持当前 $\beta$。

个别更新的 KL 散度仍会显著偏离目标，但这种情况较少，惩罚系数也能很快调整。1.5 和 2 是经验值，算法对它们不太敏感。$\beta$ 的初值也是超参数，由于调整很快，其实际影响较小。

<a id="algorithm"></a>

## 5　算法

只需略微修改常规策略梯度的实现，就能计算前述代理目标及其导数。使用自动微分时，将式（2）的 $L^{\rm PG}$ 换成 $L^{\rm CLIP}$ 或 $L^{\rm KLPEN}$，然后在同一批数据上执行多步随机梯度上升即可。

许多降低优势估计方差的方法都要学习状态价值函数 $V(s)$，例如广义优势估计（GAE）[Sch+15a] 和有限时域估计 [Mni+16]。若策略网络与价值函数共享参数，就需要把策略代理目标与价值预测误差合并。还可按以往工作 [Wil92；Mni+16] 的做法加入熵奖励，以维持充分探索。每次迭代近似最大化下式：

$$
L_t^{\rm CLIP+VF+S}(\theta)=\hat{\mathbb E}_t\!\left[
L_t^{\rm CLIP}(\theta)-c_1L_t^{\rm VF}(\theta)+c_2S[\pi_\theta](s_t)\right]. \tag{9}
$$

其中 $c_1,c_2$ 为系数，$S[\pi_\theta](s_t)$ 为状态 $s_t$ 下策略的熵奖励，$L_t^{\rm VF}=(V_\theta(s_t)-V_t^{\rm targ})^2$ 为价值预测的平方误差。

一种由 [Mni+16] 推广、适合循环神经网络的实现方式是：每次让策略运行 $T$ 步，$T$ 远小于一个回合的长度，然后用这段数据更新参数。因此，优势估计可以利用片段内的奖励和末端状态的价值估计，但不能依赖时间步 $T$ 之后的观测。[Mni+16] 采用以下估计量。这里开始，单独出现的 $r_t$ 表示**即时奖励**，与式（6）中带参数的概率比 $r_t(\theta)$ 含义不同。

$$
\hat A_t=-V(s_t)+r_t+\gamma r_{t+1}+\cdots+
\gamma^{T-t+1}r_{T-1}+\gamma^{T-t}V(s_T). \tag{10}
$$

$t$ 是长度为 $T$ 的轨迹片段中的时间索引，原文记为 $t\in[0,T]$。下式为截断的广义优势估计。按逐步折扣展开，取 $\lambda=1$ 应恢复式（10）所描述的有限时域估计。原文两式的末项指数见式（12）后译注。

$$
\hat A_t=\delta_t+(\gamma\lambda)\delta_{t+1}+\cdots+
(\gamma\lambda)^{T-t+1}\delta_{T-1}, \tag{11}
$$

$$
\delta_t=r_t+\gamma V(s_{t+1})-V(s_t). \tag{12}
$$

**译注**　式（10）、（11）保留了所附英文 v2 的印式。按式（12）从 $t$ 展开到 $T-1$，最后一个奖励 $r_{T-1}$ 和最后一个残差 $\delta_{T-1}$ 的指数应为 $T-1-t$；式（10）的末端价值 $V(s_T)$ 的指数仍为 $T-t$。例如，片段只剩最后一步时，$\hat A_{T-1}=\delta_{T-1}=r_{T-1}+\gamma V(s_T)-V(s_{T-1})$。

**算法 1　演员–评论家形式的 PPO**

每次迭代按以下顺序执行：

1. 让 $N$ 个并行采样器分别使用旧策略 $\pi_{\theta_{\rm old}}$ 与环境交互 $T$ 步。
2. 对每个采样器得到的轨迹片段，计算 $T$ 个优势估计 $\hat A_1,\ldots,\hat A_T$。
3. 在合计 $NT$ 个时间步上构造代理目标 $L$，对参数 $\theta$ 优化 $K$ 轮，小批量大小为 $M\le NT$。可使用小批量随机梯度法，通常 Adam [KB14] 表现更好。
4. 令 $\theta_{\rm old}\leftarrow\theta$，进入下一次迭代。

<a id="experiments"></a>

## 6　实验

### 6.1　代理目标比较

我们首先比较不同超参数下的几种代理目标，包括 $L^{\rm CLIP}$ 及其变体和消融版本。下面列出单个样本的目标项。为简洁起见，记 $r=r_t(\theta)$。

- **无裁剪、无惩罚**　$r\hat A_t$。
- **裁剪**　$\min(r\hat A_t,\operatorname{clip}(r,1-\epsilon,1+\epsilon)\hat A_t)$，按式（7）书写。
- **KL 惩罚**　$r\hat A_t-\beta D_{\rm KL}(\pi_{\theta_{\rm old}}\Vert\pi_\theta)$，两种策略分布均以 $s_t$ 为条件。

KL 惩罚可以采用固定系数 $\beta$，也可按第 4 节的规则，以 $d_{\rm targ}$ 为目标调整系数。我们还试过在对数空间中裁剪，表现没有改善。

由于每个算法变体都要搜索超参数，我们选择了计算成本较低的基准。实验使用 OpenAI Gym [Bro+16] 中基于 MuJoCo 物理引擎 [TET12] 的 7 个机器人仿真任务²，每个任务训练 100 万个时间步。除需要搜索的裁剪参数 $\epsilon$、惩罚系数 $\beta$ 和目标散度 $d_{\rm targ}$ 外，其他超参数列于附录 A 的表 3。

策略采用全连接多层感知机（MLP），有两个隐藏层，每层 64 个单元，激活函数为 tanh。网络输出高斯动作分布的均值；该分布的标准差也可变化，沿用 [Sch+15b；Dua+16] 的设置。此处策略与价值函数各自使用独立参数，因而式（9）的系数 $c_1$ 与策略优化无关；本组实验也未使用熵奖励。

每个算法设置在 7 个环境中各运行 3 个随机种子。单次运行的分数取最后 100 个回合的平均回报，即先对每个回合的奖励求和，再对这 100 个总和取平均。我们分别对每个环境的分数作平移和缩放，使随机策略得 0 分、该环境中的最佳结果得 1 分，再对 21 次运行取平均，为每种设置得到一个总分。

**表 1**　连续控制基准的平均归一化分数。自适应惩罚的 $\beta$ 初值为 1。

| 算法设置 | 平均归一化分数 |
|---|---:|
| 无裁剪、无惩罚 | −0.39 |
| 裁剪，$\epsilon=0.1$ | 0.76 |
| 裁剪，$\epsilon=0.2$ | **0.82** |
| 裁剪，$\epsilon=0.3$ | 0.70 |
| 自适应 KL，$d_{\rm targ}=0.003$ | 0.68 |
| 自适应 KL，$d_{\rm targ}=0.01$ | 0.74 |
| 自适应 KL，$d_{\rm targ}=0.03$ | 0.71 |
| 固定 KL，$\beta=0.3$ | 0.62 |
| 固定 KL，$\beta=1$ | 0.71 |
| 固定 KL，$\beta=3$ | 0.72 |
| 固定 KL，$\beta=10$ | 0.69 |

无裁剪、无惩罚时平均分为负，原因在于该设置在 HalfCheetah 上得分极低，甚至低于初始随机策略。

² 七个环境为 HalfCheetah、Hopper、InvertedDoublePendulum、InvertedPendulum、Reacher、Swimmer 和 Walker2d，版本均为 v1。

### 6.2　连续控制任务上的算法比较

接下来，将采用式（7）裁剪目标的 PPO 与多种适用于连续控制的算法比较。对照组均采用调过参的实现，包括 TRPO [Sch+15b]、交叉熵方法（CEM）[SL06]、自适应步长的基础策略梯度³、A2C [Mni+16]，以及加入信赖域的 A2C [Wan+16]。

A2C 是优势演员–评论家（advantage actor-critic），也是 A3C 的同步版本。我们发现，其表现与异步版本相当或更好。PPO 沿用上一节的超参数，并取 $\epsilon=0.2$。在几乎所有测试的连续控制环境上，PPO 的表现都优于此前的方法（图 3）。

³ 每处理一批数据后，根据更新前后策略的 KL 散度调整 Adam 步长，所用规则与第 4 节类似。[原文所引实现](https://github.com/berkeleydeeprlcourse/homework/tree/master/hw4)

<div class="paper-figure">

![七项 MuJoCo 连续控制任务的学习曲线](PPO_figures/fig3.png)

**图 3**　每个环境训练 100 万个时间步。图中比较 A2C、带信赖域的 A2C、CEM、裁剪版 PPO、自适应步长的基础策略梯度和 TRPO。

</div>

### 6.3　连续控制示例：人形机器人跑步与转向

为展示 PPO 处理高维连续控制问题的能力，我们在一组三维人形机器人任务上进行训练。机器人需要学会奔跑、转向、倒地后起身，在部分任务中还要应对飞来的方块。三个任务分别为：

1. **RoboschoolHumanoid**：只需向前运动。
2. **RoboschoolHumanoidFlagrun**：每 200 个时间步或每当机器人到达目标时，随机更换目标位置。
3. **RoboschoolHumanoidFlagrunHarder**：机器人还会受到方块撞击，倒地后需要重新站起来。

图 4 给出学习曲线，图 5 展示策略执行时的连续画面，超参数见表 4。同期工作中，Heess 等 [Hee+17] 使用第 4 节的自适应 KL 版本，为三维机器人学习运动策略。

<div class="paper-figure">

![三维人形控制任务的学习曲线](PPO_figures/fig4.png)

**图 4**　PPO 在 Roboschool 上的训练表现。从左至右为向前运动、跑向变化的目标、受方块撞击时跑向变化的目标。横轴为时间步。

</div>

<div class="paper-figure">

![人形机器人转向新目标的连续画面](PPO_figures/fig5.png)

**图 5**　RoboschoolHumanoidFlagrun 任务中，前六帧里机器人跑向原目标。目标随后被随机移到新位置，机器人转身并跑向新目标。

</div>

### 6.4　Atari 游戏上的算法比较

我们还在街机学习环境 [Bel+15] 上，将 PPO 与经过充分调参的 A2C [Mni+16] 和带经验回放的演员–评论家算法 ACER [Wan+16] 进行比较。三种算法采用与 [Mni+16] 相同的策略网络架构。PPO 的超参数见表 5。其余两种算法均使用为该基准调优的超参数。

附录 B 给出全部 49 款游戏的学习曲线与最终成绩。我们使用两个指标：（1）整个训练期间的平均每回合奖励，侧重学习速度；（2）训练结束前最后 100 个回合的平均每回合奖励，侧重最终表现。对每款游戏，先将每种算法的指标在三次试验中取平均，再确定得分最高者。表 2 汇总获胜游戏数。

**表 2**　49 款 Atari 游戏中各算法获胜的游戏数。两种计分方式各自评出胜者。

| 计分方式 | A2C | ACER | PPO | 平局 |
|---|---:|---:|---:|---:|
| 整个训练期间的平均每回合奖励 | 1 | 18 | **30** | 0 |
| 最后 100 个回合的平均每回合奖励 | 1 | **28** | 19 | 1 |

<a id="conclusion"></a>

## 7　结论

我们提出了近端策略优化。这一族方法在每次策略更新时，都对采集的数据做多轮随机梯度上升。它们具有信赖域方法的稳定性和可靠性，而在基础策略梯度的实现上只需修改几行代码。PPO 也适用于更广泛的设置，例如策略与价值函数共享网络结构的情形，并在本文实验中取得了更好的整体表现。

<a id="thanks"></a>

## 8　致谢

感谢 Rocky Duan、Peter Chen 和 OpenAI 的其他同事提出富有启发性的意见。

<a id="refs"></a>

## 参考文献

[Bel+15] **街机学习环境：用于评估通用智能体的平台**。M. Bellemare, Y. Naddaf, J. Veness, and M. Bowling. “The arcade learning environment: An evaluation platform for general agents”. In: Twenty-Fourth International Joint Conference on Artificial Intelligence. 2015.

[Bro+16] **OpenAI Gym**。G. Brockman, V. Cheung, L. Pettersson, J. Schneider, J. Schulman, J. Tang, and W. Zaremba. “OpenAI Gym”. In: arXiv preprint arXiv:1606.01540 (2016).

[Dua+16] **连续控制深度强化学习基准评测**。Y. Duan, X. Chen, R. Houthooft, J. Schulman, and P. Abbeel. “Benchmarking Deep Reinforcement Learning for Continuous Control”. In: arXiv preprint arXiv:1604.06778 (2016).

[Hee+17] **丰富环境中运动行为的涌现**。N. Heess, S. Sriram, J. Lemmon, J. Merel, G. Wayne, Y. Tassa, T. Erez, Z. Wang, A. Eslami, M. Riedmiller, et al. “Emergence of Locomotion Behaviours in Rich Environments”. In: arXiv preprint arXiv:1707.02286 (2017).

[KL02] **近似最优的近似强化学习**。S. Kakade and J. Langford. “Approximately optimal approximate reinforcement learning”. In: ICML. Vol. 2. 2002, pp. 267–274.

[KB14] **Adam：一种随机优化方法**。D. Kingma and J. Ba. “Adam: A method for stochastic optimization”. In: arXiv preprint arXiv:1412.6980 (2014).

[Mni+15] **通过深度强化学习实现人类水平的控制**。V. Mnih, K. Kavukcuoglu, D. Silver, A. A. Rusu, J. Veness, M. G. Bellemare, A. Graves, M. Riedmiller, A. K. Fidjeland, G. Ostrovski, et al. “Human-level control through deep reinforcement learning”. In: Nature 518.7540 (2015), pp. 529–533.

[Mni+16] **深度强化学习的异步方法**。V. Mnih, A. P. Badia, M. Mirza, A. Graves, T. P. Lillicrap, T. Harley, D. Silver, and K. Kavukcuoglu. “Asynchronous methods for deep reinforcement learning”. In: arXiv preprint arXiv:1602.01783 (2016).

[Sch+15a] **使用广义优势估计进行高维连续控制**。J. Schulman, P. Moritz, S. Levine, M. Jordan, and P. Abbeel. “High-dimensional continuous control using generalized advantage estimation”. In: arXiv preprint arXiv:1506.02438 (2015).

[Sch+15b] **信赖域策略优化**。J. Schulman, S. Levine, P. Moritz, M. I. Jordan, and P. Abbeel. “Trust region policy optimization”. In: CoRR, abs/1502.05477 (2015).

[SL06] **用带噪交叉熵方法学习俄罗斯方块**。I. Szita and A. Lörincz. “Learning Tetris using the noisy cross-entropy method”. In: Neural computation 18.12 (2006), pp. 2936–2941.

[TET12] **MuJoCo：用于基于模型控制的物理引擎**。E. Todorov, T. Erez, and Y. Tassa. “MuJoCo: A physics engine for model-based control”. In: Intelligent Robots and Systems (IROS), 2012 IEEE/RSJ International Conference on. IEEE. 2012, pp. 5026–5033.

[Wan+16] **带经验回放的高样本效率演员–评论家算法**。Z. Wang, V. Bapst, N. Heess, V. Mnih, R. Munos, K. Kavukcuoglu, and N. de Freitas. “Sample Efficient Actor-Critic with Experience Replay”. In: arXiv preprint arXiv:1611.01224 (2016).

[Wil92] **用于联结主义强化学习的简单统计梯度跟随算法**。R. J. Williams. “Simple statistical gradient-following algorithms for connectionist reinforcement learning”. In: Machine learning 8.3-4 (1992), pp. 229–256.

<a id="app-a"></a>

## 附录 A　超参数

**表 3**　MuJoCo 连续控制基准的 PPO 超参数，每个任务运行 100 万个时间步。

| 超参数 | 取值 |
|---|---:|
| 采样时域 $T$ | 2048 |
| Adam 步长 | $3\times10^{-4}$ |
| 每批数据的优化轮数 | 10 |
| 小批量大小 | 64 |
| 折扣因子 $\gamma$ | 0.99 |
| GAE 参数 $\lambda$ | 0.95 |

**表 4**　Roboschool 人形机器人实验的 PPO 超参数。Adam 步长根据目标 KL 散度调整。

| 超参数 | 取值 |
|---|---|
| 采样时域 $T$ | 512 |
| Adam 步长 | 自适应（原表以星号标注） |
| 每批数据的优化轮数 | 15 |
| 小批量大小 | 4096 |
| 折扣因子 $\gamma$ | 0.99 |
| GAE 参数 $\lambda$ | 0.95 |
| 并行采样器数 | 32（向前运动），128（跑向目标） |
| 动作分布标准差的对数 | 从 −0.7 线性退火至 −1.6 |

**表 5**　Atari 实验的 PPO 超参数。训练过程中，$\alpha$ 从 1 线性减至 0。

| 超参数 | 取值 |
|---|---:|
| 采样时域 $T$ | 128 |
| Adam 步长 | $2.5\times10^{-4}\times\alpha$ |
| 每批数据的优化轮数 | 3 |
| 小批量大小 | $32\times8$ |
| 折扣因子 $\gamma$ | 0.99 |
| GAE 参数 $\lambda$ | 0.95 |
| 并行采样器数 | 8 |
| 裁剪参数 $\epsilon$ | $0.1\times\alpha$ |
| 价值函数系数 $c_1$（式 9） | 1 |
| 熵奖励系数 $c_2$（式 9） | 0.01 |

<a id="app-b"></a>

## 附录 B　更多 Atari 游戏的表现

本附录在 49 款 Atari 游戏上比较 PPO 与 A2C，图表中也列出了 ACER。图 6 展示三个随机种子各自的学习曲线，表 6 给出平均最终得分。

<div class="paper-figure">

![49 款 Atari 游戏的学习曲线](PPO_figures/fig6.png)

**图 6**　横轴为游戏帧数，纵轴为游戏得分。图中列出论文发表时 OpenAI Gym 收录的全部 49 款 Atari 游戏，蓝色、绿色、红色分别表示 A2C、ACER 和 PPO。

</div>

**表 6**　训练 4,000 万游戏帧（1,000 万个时间步）后的平均最终得分，以最后 100 个回合计分。保留英文游戏名，便于与图 6 对照。

| 游戏 | A2C | ACER | PPO |
|---|---:|---:|---:|
| Alien | 1141.7 | 1655.4 | 1850.3 |
| Amidar | 380.8 | 827.6 | 674.6 |
| Assault | 1562.9 | 4653.8 | 4971.9 |
| Asterix | 3176.3 | 6801.2 | 4532.5 |
| Asteroids | 1653.3 | 2389.3 | 2097.5 |
| Atlantis | 729265.3 | 1841376.0 | 2311815.0 |
| BankHeist | 1095.3 | 1177.5 | 1280.6 |
| BattleZone | 3080.0 | 8983.3 | 17366.7 |
| BeamRider | 3031.7 | 3863.3 | 1590.0 |
| Bowling | 30.1 | 33.3 | 40.1 |
| Boxing | 17.7 | 98.9 | 94.6 |
| Breakout | 303.0 | 456.4 | 274.8 |
| Centipede | 3496.5 | 8904.8 | 4386.4 |
| ChopperCommand | 1171.7 | 5287.7 | 3516.3 |
| CrazyClimber | 107770.0 | 132461.0 | 110202.0 |
| DemonAttack | 6639.1 | 38808.3 | 11378.4 |
| DoubleDunk | -16.2 | -13.2 | -14.9 |
| Enduro | 0.0 | 0.0 | 758.3 |
| FishingDerby | 20.6 | 34.7 | 17.8 |
| Freeway | 0.0 | 0.0 | 32.5 |
| Frostbite | 261.8 | 285.6 | 314.2 |
| Gopher | 1500.9 | 37802.3 | 2932.9 |
| Gravitar | 194.0 | 225.3 | 737.2 |
| IceHockey | -6.4 | -5.9 | -4.2 |
| Jamesbond | 52.3 | 261.8 | 560.7 |
| Kangaroo | 45.3 | 50.0 | 9928.7 |
| Krull | 8367.4 | 7268.4 | 7942.3 |
| KungFuMaster | 24900.3 | 27599.3 | 23310.3 |
| MontezumaRevenge | 0.0 | 0.3 | 42.0 |
| MsPacman | 1626.9 | 2718.5 | 2096.5 |
| NameThisGame | 5961.2 | 8488.0 | 6254.9 |
| Pitfall | -55.0 | -16.9 | -32.9 |
| Pong | 19.7 | 20.7 | 20.7 |
| PrivateEye | 91.3 | 182.0 | 69.5 |
| Qbert | 10065.7 | 15316.6 | 14293.3 |
| Riverraid | 7653.5 | 9125.1 | 8393.6 |
| RoadRunner | 32810.0 | 35466.0 | 25076.0 |
| Robotank | 2.2 | 2.5 | 5.5 |
| Seaquest | 1714.3 | 1739.5 | 1204.5 |
| SpaceInvaders | 744.5 | 1213.9 | 942.5 |
| StarGunner | 26204.0 | 49817.7 | 32689.0 |
| Tennis | -22.2 | -17.6 | -14.8 |
| TimePilot | 2898.0 | 4175.7 | 4342.0 |
| Tutankham | 206.8 | 280.8 | 254.4 |
| UpNDown | 17369.8 | 145051.4 | 95445.0 |
| Venture | 0.0 | 0.0 | 0.0 |
| VideoPinball | 19735.9 | 156225.6 | 37389.0 |
| WizardOfWor | 859.0 | 2308.3 | 4185.3 |
| Zaxxon | 16.3 | 29.0 | 5008.7 |
