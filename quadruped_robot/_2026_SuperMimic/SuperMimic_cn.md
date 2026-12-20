# SuperMimic：用单一可微世界模型实现大规模人形机器人全身控制

Qiayuan Liao，Yiyang Shao\*，Junfeng Long\*，Kevin Zakka，Roberto Horowitz，Pieter Abbeel†，Koushil Sreenath†  
加利福尼亚大学伯克利分校。* 同等贡献，† 共同指导。  
第十届机器人学习会议（CoRL 2026），美国得克萨斯州奥斯汀。arXiv:2610.28480v1 [cs.RO]，2026 年 10 月 20 日。[项目主页](https://supermimic.github.io)

**正文**　[摘要](#abstract) · [引言](#intro) · [相关工作](#related) · [方法](#method) · [实验结果](#results) · [结论](#conclusion) · [局限](#limits) · [参考文献](#refs)

**附录**　[A 观测与奖励](#app-a) · [B 多接口训练](#app-b) · [C 网络架构](#app-c) · [D 训练参数](#app-d) · [E 数据筛选](#app-e) · [F 评估](#app-f) · [G 速度指令](#app-g)

<div class="paper-figure">

![世界模型中的轨迹展开与两种方法的训练资源对比](SuperMimic_figures/fig1.png)

**图 1**　用学习得到的可微世界模型训练人形机器人全身控制器，与集群规模的无模型强化学习相比，所需 GPU 小时数降至千分之一以下（第 4.1 节）。左图中，策略通过世界模型生成的想象轨迹得到改进。右图中，SONIC [1] 使用 128 块 L40 训练 168 小时，本文使用一块 H100 训练 3 小时。

</div>

<a id="abstract"></a>

## 摘要

训练人形机器人跟踪人体动作，是让它掌握多种全身动作、表现得更自然的一条主要途径。难点在于训练成本：动作库越大，现有的无模型强化学习方法就越依赖算力。有些方法先为不同动作训练专用策略，再将其蒸馏成一个策略，蒸馏过程会损失一部分能力。另一些方法直接在 GPU 集群上训练一个通用策略。

SuperMimic 利用了不同动作之间的共同点：无论机器人在做什么动作，其身体都遵循同一套动力学规律。我们用标准刚体仿真器记录的状态转移训练一个可微世界模型，让整个动作库共享它。训练跟踪策略时，先用世界模型向前预测若干步，得到一条短轨迹（下称“想象轨迹”），再沿轨迹反向传播，算出策略的解析梯度。世界模型和策略在同一循环中更新。模型生成轨迹的速度快，解析梯度又提高了每次策略更新的效率。

**在单块 GPU 上训练 3 小时，SuperMimic 的回报就超过了用 128 块 GPU 训练 7 天的基线，所用 GPU 小时数不足基线的千分之一。** 在由 129,514 个训练动作组成的评估基准上，此时 SuperMimic 有 25 个动作跟踪失败，基线有 179 个。改用两块 GPU 训练 9.8 小时后，SuperMimic 成功跟踪了全部基准动作。

当动作数据从 1 小时增至 264 小时，世界模型的预测误差保持稳定，达到同一目标回报所需的 GPU 小时数也只缓慢增长。训练所得策略能迁移到真实的宇树 G1 上，完成包括高难度技巧在内的多种动作。这些结果表明，算力已不再是扩大人形机器人全身控制规模的瓶颈，研究者可以实际测量动作跟踪的规模律。

**关键词**　人形机器人、全身控制、基于模型的强化学习

<a id="intro"></a>

## 1　引言

人形机器人要在人类日常生活和工作的环境中活动，需要一个能协调全身的控制器。行走、跳舞、下蹲和恢复平衡，都在它需要掌握的动作范围内。基于物理的动作模仿提供了一条途径：从大型动作捕捉数据集 [1] 中选出参考片段，再用强化学习（RL）训练策略，让机器人在仿真中跟踪这些动作 [2]。

现有方法通常先为每个片段训练专家策略，再将多个专家蒸馏成一个控制器 [3]，或直接在大型动作库上训练通用策略 [1]。两种方法都能从更多样的动作中获益，但扩充动作库也会推高训练成本。例如，SONIC [1] 用 128 块 GPU 训练约 168 小时，总计约 21,000 GPU 小时。

不同参考动作服从同一套人形机器人混合刚体动力学。无模型 RL 没有显式建模这些共有规律，每次都要从含噪的仿真轨迹中重新估计动作的后果。因此，多覆盖一些动作，往往就需要投入更多算力。

SuperMimic 从仿真器记录的状态转移中拟合单个可微世界模型，以解决这一效率问题。沿短时想象轨迹对学习到的模型做时间反向传播（BPTT），可以得到解析策略梯度，使一个动力学模型的学习成本分摊到整个动作捕捉库。这些梯度来自学习到的模型，无需对仿真器本身求导。因此，SuperMimic 兼容标准刚体仿真器，包括接触非光滑或实现不可微的仿真器。

在单块 GPU 上，SuperMimic 在 3 小时内超过了 SONIC 公开检查点的归一化回报，所用 GPU 小时数不足 SONIC 的千分之一（第 4.1 节）。在含 129,514 个动作的基准上，SuperMimic 单卡训练 3 小时后失败 25 个，双卡训练 9.8 小时后无一失败；SONIC 公开检查点失败 179 个（[附录 F](#app-f)）。

当数据集时长扩大到原来的 264 倍时，世界模型的预测误差保持稳定，达到固定回报所需的计算量增长缓慢。所得策略可以迁移到真实的宇树 G1 上。对下游接口的初步研究还表明，通过 RL 训练的速度编码器优于蒸馏基线。

**主要贡献**

- **将基于模型的强化学习（MBRL）用于可部署的人形机器人控制。** 在长期以无模型近端策略优化（PPO）[4] 为主的全身跟踪任务中，我们证明了可以通过对学习到的可微世界模型做 BPTT 来训练策略，并将所得控制器迁移到真实的宇树 G1 上。
- **算力不再是扩展规模的瓶颈。** SuperMimic 用单块 GPU 即可超过集群规模 PPO 流程 SONIC 的回报，所需 GPU 小时数降至其千分之一以下（第 4.1 节）。随着动作库扩大，训练成本增长缓慢，无需庞大的 GPU 基础设施也可扩大人形机器人全身控制的规模。
- **分析效率提升的来源。** 世界模型有三项性质降低了计算成本：数据集时长增至原来的 264 倍时预测误差保持稳定；轨迹生成速度超过仿真器的 10 倍；借助解析梯度，策略仅需约 1/64 的想象步数，即可达到 PPO 在世界模型上取得的最佳回报。
- **用 RL 训练下游控制接口。** 在初步研究中，我们通过同一个世界模型，用下游接口自身的任务奖励训练其目标编码器。对于速度指令，配备该编码器的策略比蒸馏基线跟踪得更准确。

<a id="related"></a>

## 2　相关工作

**大规模基于物理的动作跟踪。** 基于物理的动作模仿旨在训练控制器，使它在频繁发生接触的刚体仿真环境中重现参考动作。DeepMimic [2] 通过无模型 RL 展示了富有表现力的虚拟角色技能，PHC [11] 将这一范式扩展到大型动作集，并支持稳健的姿态恢复。SONIC [1] 进一步表明，扩大动作数据量、策略容量和训练算力，可以得到能迁移至人形机器人硬件的通用控制器。

这些结果表明，动作跟踪是覆盖广泛全身行为的可行途径。不过，训练此类大规模跟踪器需要生成大量仿真轨迹，计算开销很大。SuperMimic 学习一个跨动作共享的可微动力学模型，使策略可以利用解析梯度改进，省去了从轨迹中进行无模型估计的开销。

**表 1**　各方法在模仿、潜在表示和下游控制三个阶段所用的训练策略。合并单元格表示联合训练，分开的相邻单元格表示顺序训练，每个阶段开始时冻结前一阶段。任务信号指下游接口使用自身任务奖励（RL），或使用参考跟踪信号（蒸馏）。

<table>
<thead><tr><th>方法</th><th>模仿</th><th>潜在表示</th><th>下游控制</th><th>任务信号</th><th>真实机器人</th></tr></thead>
<tbody>
<tr><td>NPMP [5]</td><td>SVG(0)</td><td>BC</td><td>SVG(0)</td><td>RL</td><td>否</td></tr>
<tr><td>ControlVAE [6]</td><td colspan="2">MBRL</td><td>MBRL</td><td>RL</td><td>否</td></tr>
<tr><td>PhysicsVAE [7]</td><td>PPO</td><td>BC¹</td><td>PPO</td><td>RL</td><td>否</td></tr>
<tr><td>PULSE [8]</td><td>PPO</td><td>DAgger</td><td>PPO</td><td>RL</td><td>否</td></tr>
<tr><td>MaskedMimic [9]</td><td>A2C</td><td colspan="2">DAgger</td><td>蒸馏</td><td>否</td></tr>
<tr><td>BeyondMimic [3]</td><td>PPO</td><td>DAgger</td><td>CGD</td><td>蒸馏</td><td>是</td></tr>
<tr><td>SONIC [1]</td><td colspan="3">PPO</td><td>蒸馏²</td><td>是</td></tr>
<tr><td>LATENT [10]</td><td>PPO</td><td>DAgger</td><td>PPO</td><td>RL</td><td>是</td></tr>
<tr><td>SuperMimic</td><td colspan="3">MBRL</td><td>蒸馏 / RL</td><td>是</td></tr>
</tbody></table>

SVG(0) 为随机价值梯度；BC 为在固定专家轨迹上的离线行为克隆，DAgger（数据集聚合）则使用学生策略生成的轨迹；CGD 为分类器引导扩散；A2C 为优势演员–评论家算法。

¹ 行为克隆加入单步下一状态一致性项，该项通过已学习并冻结的动力学模型计算。

² 目标编码器与跟踪器通过动作跟踪奖励和潜在表示对齐损失联合训练，未使用任务专属奖励。

**面向动作控制的可微动力学模型学习。** SuperTrack [12] 学习仿真器的可微代理模型，并通过该模型优化动作控制策略。ControlVAE [6] 联合学习动力学模型、潜在技能表示和生成式控制器，MoConVQ [13] 将基于学习模型的训练扩展到数十小时数据上的离散动作表示。SuperDyno [14] 将可微神经动力学扩展到数万个动作片段。这些方法表明，学习得到的动力学与解析策略梯度可有效扩展仿真角色控制。

SuperMimic 沿着这一路线，用单块 GPU 训练大规模人形机器人动作跟踪器，并将它从仿真迁移到实机。世界模型以仿真上下文为条件，部署的策略网络只使用含噪的本体感觉观测和目标输入（第 3.2 节）。我们评估模型精度、轨迹生成吞吐量和可微策略更新对训练效率的贡献，考察动作覆盖面扩大时预测误差的变化（第 4.1–4.2 节），并展示所得控制器在实机上的部署（第 4.4 节）。

**基于模型的策略优化与机器人部署。** Dreamer [15] 和 DreamerV3 [16] 学习潜在动力学，在想象轨迹上进行演员–评论家学习；TD-MPC [17] 将短时规划与终端价值预测相结合。DayDreamer [18] 展示了直接在物理机器人上学习世界模型的方法。SHAC [19] 利用可微仿真进行短时域演员–评论家更新，启发了 SuperMimic 使用评论家进行自举估计的目标函数。

基于解析梯度的机器人控制也可以将简化的可微代理模型与高保真正向仿真器相结合，四足运动控制已有相应实例 [20]。SuperMimic 从仿真状态转移中学习代理模型，沿短时想象轨迹做反向传播，因此仍可使用标准刚体仿真器。

RWM [21] 和 RWM-U [22] 表明，在学习得到的神经仿真器中训练的策略可以迁移到真实机器人。两者都在想象轨迹上用 PPO 优化策略；RWM-U 还采用带不确定性惩罚的离线优化。SuperMimic 通过学习到的动力学对回报求导来优化策略。RWM 和 RWM-U 使用其他策略的轨迹预训练世界模型，SuperMimic 则在训练过程中用自身策略收集的数据拟合世界模型。

**可复用的动作表示与下游控制。** 可复用控制器将动作跟踪与下游目标接口连接起来（表 1）。NPMP [5] 和 PhysicsVAE [7] 从专家行为中学习潜在运动表示；PULSE [8] 和 LATENT [10] 使用学习到的动作表示进行下游强化学习。MaskedMimic [9] 通过动作补全支持局部身体目标和多模态目标，BeyondMimic [3] 使用引导扩散跟随目标。

SONIC [1] 使用跟踪奖励和潜在表示对齐损失联合训练目标编码器与跟踪器。ControlVAE [6] 冻结技能控制器，通过学习到的模型优化下游任务策略。SuperMimic 通过同一动力学模型联合训练各目标专属的编码器与共享解码器（附录 B）。目标接口既可优化参考跟踪奖励，也可优化自身任务奖励。在初步研究中，我们分别使用这两种目标进行实验，每次均将速度接口与动作跟踪接口同时训练（第 4.5 节）。

<a id="method"></a>

## 3　方法

### 3.1　SuperMimic 的训练循环

SuperMimic 在包含多种技能的动作库上训练一个全身控制器。控制器根据输入的目标选择动作，可接收参考动作、速度指令等不同形式的目标。各类动作共享一个可微世界模型。每轮训练分三步（图 2）：

1. **采集数据。** 用当前策略在仿真器中运行机器人，将状态转移存入经验回放缓冲区。
2. **拟合世界模型。** 从缓冲区抽取短时间窗口，用其中连续的状态转移训练模型。
3. **改进策略。** 按 Dyna 的方式 [23, 24]，从缓冲区取一个状态作为起点。固定世界模型的权重，让当前策略在模型中生成短时想象轨迹，再沿轨迹反向传播回报，更新策略。

<div class="paper-figure paper-figure-compact">

![采集数据、拟合世界模型与改进策略的训练循环](SuperMimic_figures/fig2.png)

**图 2**　SuperMimic 的训练循环。

</div>

- **（1）** 当前策略 $\pi_\theta$ 在仿真中采集状态转移，存入固定大小的回放缓冲区 $\mathcal B$，新记录覆盖最早的记录。

- **（2）** 从 $\mathcal B$ 采样 $k$ 步窗口，拟合可微世界模型（第 3.2 节）。

- **（3）** 沿冻结的世界模型展开 $H$ 个想象步，通过 BPTT 改进策略；同时训练价值网络（下称“评论家”）$V_\psi$，用它估计 $H$ 步以后的回报（自举估计，见第 3.3 节）。

虚线箭头表示梯度，雪花表示模块参数被冻结，火焰表示模块参数参与训练。

$g_t$ 为目标（如参考动作），$a_t$ 为动作，$\epsilon_t$ 为动作噪声，$o_t$ 为观测，$s$ 与 $\hat s$ 分别为状态和预测状态，$\xi$ 为仿真上下文（域随机化参数）。$\mathcal L_{\rm WM}$ 为世界模型损失，$\hat{\bar o}_t$ 为预测的无噪声观测，$\eta_t$ 为传感器噪声，$\hat r_{t+1}$ 为预测奖励，$\hat J(\theta)$ 为策略目标。

整个训练过程中，缓冲区不断接收新数据，动力学模型和控制策略也随之更新（附录 D，算法 A.1）。较早策略采集的数据仍然可以用来拟合模型，因为机体动力学与采集数据的策略无关。

用 $\mathcal M$ 表示以目标为条件的部分可观测马尔可夫决策过程（POMDP），用 $s_t$、$g_t$ 和 $a_t$ 分别表示状态、目标和动作。由状态 $s_t$ 得到本体感觉观测 $o_t$ 及终止标志 $d_t$，若 $s_t$ 为终止状态则 $d_t=1$。在 $s_t$ 执行 $a_t$ 得到奖励 $r_{t+1}$ 和下一状态 $s_{t+1}$。策略是确定性的，即 $a_t=\pi_\theta(o_t,g_t)$，动作 $a_t$ 表示归一化的关节设定值。跟踪动作时，从参考动作读取 $g_t$。

数据采集时，仿真器执行含噪动作 $a_t+\epsilon_t$，其中 $\epsilon_t\sim\rho_\epsilon$，缓冲区记录实际执行的含噪动作。噪声拓宽了拟合世界模型时覆盖的动作范围，仅用于模型拟合，可选择不添加。

计算回报时，用软存活权重表示回合继续到当前步的程度，令 $c_0=1$，$c_{t+1}=c_t(1-d_{t+1})$，则

$$
J(\theta)=\mathbb E\!\left[\sum_{t\ge0}\gamma^t c_t r_{t+1}\right],\qquad \gamma\in[0,1).
$$

仿真器记录离散的终止标志，学习到的模型预测终止概率 $\hat d_t\in[0,1]$，因此想象轨迹中的存活权重保持可微。全文以帽号标记仿真量在世界模型中的对应量。

我们还将观测分解为 $o_t=\bar o_t+\eta_t$，其中 $\bar o_t$ 为无噪声观测，已知分布的观测噪声 $\eta_t\sim\rho_\eta$ 在世界模型外部采样。完整的空间与奖励定义见[附录 A](#app-a)。

默认接口为完整参考动作跟踪。速度等其他目标接口与动作跟踪接口共享学习到的动力学，并与其联合训练（[附录 B](#app-b)）。

### 3.2　学习可微世界模型

仿真器所用的铰接多刚体动力学是已知的，但仿真器本身无需提供梯度。SuperMimic 通过学习可微代理模型获得策略梯度，由代理模型为第 3.3 节的 BPTT 更新提供预测及雅可比矩阵。这里的解析策略梯度是对代理目标关于策略参数求导得到的。该目标用世界模型估计策略在仿真器中的期望回报。

由于仿真器中随机性的来源已知，世界模型本身可保持确定性。它以每回合的仿真上下文 $\xi$（摩擦、标定偏移、躯干质心）为条件，预测无噪声观测 $\bar o_t$。

世界模型包含学习得到的动力学模型，以及奖励、观测和终止三个输出头。每个输出头均可通过学习获得，也可用解析式计算：

$$
\hat s_{t+1}=f_\omega(\hat s_t,a_t,\xi),\quad
\hat r_{t+1}=r_\omega(\hat s_t,a_t,g_t),\quad
\hat{\bar o}_t=g_\omega(\hat s_t,\xi),\quad
\hat d_t=d_\omega(\hat s_t,g_t).
$$

**世界模型怎样学会连续预测？** 我们从回放缓冲区取出连续 $k=8$ 步的记录。第一步从记录的状态 $\hat s_0=s_0$ 出发，之后每一步都使用模型刚预测的状态，并输入该步实际记录的动作。这样，模型在训练时就会遇到自身预测累积的误差。

将这 8 步的预测逐一与仿真记录比较，累加状态、奖励、无噪声观测和终止预测四项损失，再对采样窗口取平均。训练通过最小化下式更新模型权重 $\omega$：

$$
\mathcal L_{\rm WM}(\omega)=\mathbb E_{\mathcal B}\sum_{j=1}^{k}
\left[\|\hat s_j-s_j\|^2+(\hat r_j-r_j)^2+
\|\hat{\bar o}_j-\bar o_j\|^2+\operatorname{BCE}(\hat d_j,d_j)\right].
\tag{1}
$$

采用解析计算的输出头没有对应的损失项。$r_j$ 为仿真器奖励，$d_j\in\{0,1\}$ 为仿真器终止标签，BCE 为二元交叉熵。

### 3.3　通过世界模型学习策略

每次更新策略时，我们固定世界模型权重 $\omega$，在 $H=32$ 步的想象轨迹上优化 $\pi_\theta$ 和 $V_\psi$。评论家 $V_\psi$ 估计第 $H$ 步以后的回报，因此模型只需在这 $H$ 步内保持准确。

这个想象时域长于拟合模型时使用的 $k$ 步回放窗口（第 3.2 节）。在实践中，即使一直展开下去，学习到的模型也能保持稳定，因为 $k$ 步自回归拟合训练了模型纠正自身预测误差的能力。

每条想象轨迹从回放缓冲区采样的状态 $s_0\sim\rho_0$ 出发，并使用当时记录的仿真上下文 $\xi$。在第 $t$ 步，模型输出 $\hat{\bar o}_t$，我们重新加入传感器噪声，策略据此行动：$a_t=\pi_\theta(\hat{\bar o}_t+\eta_t,g_t)$，$\eta_t\sim\rho_\eta$。

**策略怎样评价一条想象轨迹？** 对于模型向前预测的 $H$ 步，策略把每一步的奖励按折扣和存活权重加起来。轨迹到达窗口末端后，由评论家估计剩余回报。式（2）把这两部分合在一起：

$$
\hat J(\theta)=\mathbb E_{s_0\sim\rho_0,\,\pi_\theta}
\left[\sum_{t=0}^{H-1}\gamma^t\hat c_t\hat r_{t+1}+
\gamma^H\hat c_H V_\psi(\hat s_H,g_H,\xi)\right].
\tag{2}
$$

动作跟踪使用 BeyondMimic 的跟踪奖励 [3]，去掉了自碰撞惩罚（[附录 A](#app-a)）。

由于世界模型可微，BPTT 可以借助模型对 $\hat s_t$ 和 $a_t$ 的雅可比矩阵，沿 $H$ 个想象步计算一阶梯度 $\nabla_\theta\hat J$。

PPO 将动力学视为黑箱，用采样动作的优势值给随机策略的得分函数 $\nabla_\theta\log\pi_\theta$ 加权，得到似然比估计。BPTT 直接计算回报对各步动作的导数，在短时域内梯度方差小得多。

评论家 $V_\psi$ 的拟合目标是广义优势估计（GAE）回报 [25]，只使用想象的状态转移，按时间逆序计算：

$$
\begin{aligned}
\mathcal L_V(\psi)&=\mathbb E\sum_{t=0}^{H-1}(V_t-\hat R_t)^2,\\
\hat R_t&=\hat r_{t+1}+\gamma(1-\hat d_{t+1})
\left[(1-\lambda)V_{t+1}+\lambda\hat R_{t+1}\right].
\end{aligned}\tag{3}
$$

其中 $V_t=V_\psi(\hat s_t,g_t,\xi)$。递推从 $\hat R_H=V_H$ 开始，即由评论家估计时域以后的回报。每条轨迹的目标 $\hat R_t$ 仅计算一次，在拟合 $\psi$ 时保持固定。

策略更新与评论家更新共同构成短时域演员–评论家算法，思路与通过可微仿真器做反向传播的 SHAC [19] 相近。SuperMimic 将 SHAC 的硬回合终止替换为存活权重 $\hat c_t$，其评论家也不使用指数移动平均目标网络。

此前以解析梯度训练的动作跟踪控制器往往省略评论家，仅优化 $H$ 步奖励之和 [12, 6]。不用评论家也能获得相近的标称条件下的跟踪回报，但这种不含自举估计的目标更为短视。受到扰动后，恢复姿态或平衡所得的奖励可能落在想象窗口以外，此时评论家就很重要（第 4.3 节）。

<a id="results"></a>

## 4　实验结果

本节先比较 SuperMimic 与 PPO 的训练成本，再分析世界模型的哪些性质带来了效率提升。随后，我们在真实的宇树 G1 上检验策略迁移效果，并初步评估下游目标接口。

**实验设置。** 仿真器使用 MuJoCo [26] 的 GPU 实现 MuJoCo Warp。本文各项实验的计算开销均在 Lambda 按需实例的 NVIDIA H100（80 GB SXM5）上测得。我们用多个随机种子运行了训练，结果很稳定。我们认为这与动作跟踪在每个时间步都提供奖励有关，因此图中未报告不同种子间的波动。

**怎样读回报。** 下文将“归一化回报”简称为“回报”。计算时，先将一个完整回合中各步的奖励相加，不做折扣，再除以这一总和可能达到的最大值。因此，提前终止的策略得分较低。

### 4.1　以更少的 GPU 小时数达到 SONIC 的跟踪水平

我们与已发表的 SONIC 进行比较，该方法在 128 块 GPU 的集群上用 PPO 训练。两种方法均基于 BeyondMimic 的动作跟踪问题设定 [3]，因此 SONIC 是已有工作中最接近的比较对象。SuperMimic 在单卡训练 3 小时内超过了 SONIC 公开检查点的归一化回报（图 3a）。在包含 129,514 个动作的共同基准上，它失败的动作数也更少：单卡训练 3 小时后失败 25 个，双卡训练 9.8 小时后失败 0 个，SONIC 公开检查点则失败 179 个（[附录 F](#app-f)）。

3 小时是保守的取值：从这一时刻起，无论以回报还是失败动作数衡量，每个检查点领先 SONIC 的幅度，都至少达到 SuperMimic 最佳结果与 SONIC 之间差距的一半。因此，SuperMimic 的实际训练用时不足 SONIC 的 1/50，GPU 小时数不足其 1/1000。

**训练开销如何计算？** SONIC 报告使用 128 块 NVIDIA L40 训练 7 天，合计约 21,000 GPU 小时。SuperMimic 用一块 NVIDIA H100 训练 3 小时，回报就已超过 SONIC 的公开检查点。这 3 小时包括完整训练循环，检查点评估在训练结束后另行计时。按实际经过的时间算，两者相差约 **56 倍**（超过 50 倍）；按所有 GPU 累计的工作时数算，相差约 **7,200 倍**（超过 1,000 倍）。

两次训练的数据量和硬件也有差异。SuperMimic 使用 BONES-SEED [27] 的 264.56 小时动作，这是 SONIC 训练数据中的公开子集。SONIC 共使用 611 小时动作，约为本文的 2.3 倍。在硬件方面，H100 的 FP32 峰值吞吐量是 L40 的 0.74 倍，张量核心峰值吞吐量是后者的 5.5 倍。两次训练的实际峰值利用率均未知。即使考虑数据量相差 2.3 倍、GPU 峰值吞吐量最多相差 5.5 倍，这些差异仍不足以解释 GPU 小时数上千倍的差距。

图 4a 给出了 LAFAN1 [28] 上的受控比较。基线 PPO-Sim 在仿真器中训练 PPO。它与 SuperMimic 使用相同的动作、观测、奖励、终止条件、域随机化、演员与评论家网络规模及评估流程。PPO-Sim 使用 BeyondMimic 的 PPO 超参数 [3]，每块 GPU 并行运行 8,192 个环境，是 SuperMimic 的两倍。PPO-Sim 从采样的仿真轨迹中估计策略梯度，SuperMimic 则沿世界模型轨迹反向传播想象回报。

SuperMimic 在一块 GPU 上用 1.2 小时即达到 0.82 的评估回报。PPO-Sim 在 18 小时的预算内仍未达到这一水平：单卡最终回报为 0.60，四卡为 0.70，八卡为 0.72，从四卡增加到八卡收效甚微。

图 3b、c 表明，随着数据集时长增加，SuperMimic 达到目标回报所需的 GPU 小时数增长缓慢，同一组实验中的世界模型预测误差也保持稳定。第 4.2 节将这两种趋势归因于同一个世界模型能在不同动作间分摊共有动力学的学习成本。

<div class="paper-figure">

![归一化回报与计算量、数据集时长及预测误差的关系](SuperMimic_figures/fig3.png)

**图 3**　SuperMimic 以大幅减少的 GPU 小时数超过 SONIC 的跟踪回报。

</div>

- **（a）** 单块和两块 H100 上训练的 SuperMimic 均超过 SONIC 公开检查点（虚线）。三者均在 129,514 个动作（264 小时）的同一基准上评分。下方两行分别比较 SuperMimic（圆点）和 SONIC（菱形）的实际用时与 GPU 小时数，相差分别超过 50 倍和 1,000 倍。

- **（b、c）** 在同一组改变数据集时长的实验中，达到目标回报所需的 GPU 小时数（b）缓慢增长；数据由 1 小时扩展到 264 小时，世界模型的 8 步预测误差（c）保持在 0.007–0.011。这与单个世界模型跨动作共享机体和接触动力学的解释一致。此处预测误差只计状态，以预设标称误差归一化，在策略生成的轨迹上在线测量。

<div class="paper-figure paper-figure-compact">

![两种训练方法的回报，以及评论家和想象时域的影响](SuperMimic_figures/fig4.png)

**图 4**　SuperMimic 比 PPO-Sim 更快达到更高回报。加入评论家后，策略在较短的想象时域内也能学好。

</div>

- **（a）检查点评估。** 本图各实验均使用 LAFAN1 的全部 40 个片段，共 2.45 小时。SuperMimic 在单卡上通过世界模型反向传播想象回报。PPO-Sim 在 1、4 或 8 块 GPU 上运行仿真器，用 PPO 训练（第 4.1 节）。曲线上的每个点代表一个检查点在全部 40 个片段上的评估得分。
- **（b、c）训练回报。** 横轴是想象时域 $H$。有无评论家两种设置下，（b）给出最终训练回报，（c）给出训练回报达到 0.82 所需的实际小时数。训练回合的初始状态按回报采样（附录 D.1），其分布在训练中不断变化，因此训练回报与（a）中的评估得分含义不同。
- **图中标记。** （a、b）的虚线标示目标回报 0.82。（c）中的叉号表示未达到目标：$H=8$ 时两种设置均未达到，$H=16$ 时无评论家的设置未达到。阴影标示默认时域 $H=32$。

### 4.2　学习到的世界模型的性质

上述结果基于世界模型 $f_\omega$ 的三个性质：动作库扩大时精度保持稳定，轨迹生成速度快，并且轨迹生成过程可微。

**一个模型分摊整个动作库的学习成本。** 图 3c 中，数据集由 1 小时增至 264 小时，世界模型的 8 步预测误差始终在 0.007 至 0.011 之间。每个动作均由同一人形机器人执行，因此新增的片段提供了关于共有机体和接触动力学的更多信息，无需为每个动作另行增加模型容量。这与达到目标回报所需算力仅缓慢增长的现象一致（第 4.1 节）。

**想象加速轨迹生成。** 策略优化时，生成轨迹的速度决定更新成本。图 5a 显示，在实际使用的批量大小范围内，世界模型的运行速度超过 MuJoCo Warp 的 10 倍；在 64k 个并行环境中，速度可达后者的 62 倍。

<div class="paper-figure">

![世界模型与仿真器的吞吐量及两类策略更新所需的想象步数](SuperMimic_figures/fig5.png)

**图 5**　想象轨迹生成快速且可微。

</div>

- **（a）** 在 H100 上，实际使用的批量范围为 2k–16k 个并行环境（阴影）。在此范围内，世界模型的速度超过 MuJoCo Warp 的 10 倍；到 64k 时，MuJoCo Warp 的吞吐量已趋于平坦，速度差距扩大到 62 倍。一步指 50 Hz 下的一个控制步，MuJoCo Warp 每个控制步需要四个 5 ms 的子步；世界模型采用 SuperMimic 训练时使用的 TF32 精度。

- **（b）** 在 LAFAN1 [28] 的步行、跑步、冲刺动作上，用本文的演员–评论家更新训练 SuperMimic，达到 PPO 在世界模型轨迹上训练（PPO-WM）的最佳训练回报，只需约 1/64 的想象步数。PPO-WM 采用四种批量大小（并行轨迹数 × 每条轨迹步数），其中 16k × 32 最佳。各曲线均在想象步数的对数轴上取居中移动平均，窗口两侧各为 0.05 个十进数量级。

**一阶梯度所需的想象步数更少。** 图 5b 的消融实验单独考察一阶策略更新的作用。SuperMimic 仅用约 1/64 的想象步数就达到 PPO-WM 的最佳回报，说明效率提升也来自更新方法本身。

### 4.3　评论家支持更短的时域，并有助于受推后恢复平衡

图 4b、c 比较了有无评论家时不同 $H$ 的结果。不使用评论家时，$H\le16$ 的训练失败。使用评论家后，$H=16$ 即可达到无评论家时 $H=32$ 的水平，$H=32$ 则最快达到 0.82 的回报。将 $H$ 从 64 提高到 128，达到这一回报的用时接近原来的三倍，最终回报也有所降低。128 是单块 H100 显存能够容纳的最长时域。

即便回报相当，评论家仍会改变策略的行为。在仿真中，机器人保持静态 T 形姿态时受到 0.5–4 m/s 的速度扰动，带评论家的策略在 0.5–2.4 秒内恢复稳定。无评论家的策略始终未能稳定下来：即使扰动仅为 0.5 m/s，它也会持续踉跄；扰动达 4 m/s 时则会跌倒。

### 4.4　迁移到真实机器人

同一个通用动作跟踪器可以部署在真实宇树 G1 上，无需为每个动作单独调参（图 6）。四个动作覆盖移动（蹦跳）、躯干和四肢接触地面的全身动作（侧滚翻），以及技巧动作（90° 翻转与原地 360° 翻转）。

<div class="paper-figure">

![宇树 G1 执行蹦跳、侧滚翻及两种翻转的连续画面](SuperMimic_figures/fig6.png)

**图 6**　通过学习到的世界模型训练的同一个通用动作跟踪器迁移到真实宇树 G1 上。（a）蹦跳，（b）侧滚翻，（c）90° 翻转，（d）原地 360° 翻转。相邻画面间隔依次为 0.2、0.3、0.2 和 0.2 秒。

</div>

### 4.5　下游任务：RL 编码器与蒸馏基线

SuperMimic 联合训练下游目标编码器和动作跟踪接口，共享一个解码器和一个世界模型（[附录 B](#app-b)）。我们对下游接口的研究尚属初步。通过世界模型，我们用速度跟踪奖励训练一个速度编码器，并将其与蒸馏基线比较：后者也是速度编码器，但使用动作跟踪奖励训练，指令从参考动作中读取。

图 7 在覆盖速度空间的 672 个阶跃响应上评估两者（[附录 G](#app-g)）。其中 650 个响应上，采用 RL 编码器的策略稳态误差更小，另有 15 个响应上采用蒸馏编码器的策略误差更小。在动作库几乎未覆盖的七条快速转弯指令上，采用蒸馏编码器的策略均出现跌倒；采用 RL 编码器的策略在测试中始终未跌倒。

<div class="paper-figure">

![三个速度指令平面上的阶跃响应误差及参考动作数据分布](SuperMimic_figures/fig7.png)

**图 7**　与蒸馏基线相比，使用 RL 训练的速度编码器的策略能更准确地跟踪阶跃指令。每幅子图对应指令空间中的一个平面，第三个分量取零：（a）$v_x,v_y$，（b）$v_x,\omega_z$，（c）$v_y,\omega_z$。每个圆环对应一条指令，外圆面积正比于两个策略在该阶跃响应中较大的相对稳态误差，中心孔的面积正比于较小的误差，颜色标示表现较好的策略。底图表示每个网格单元所含参考动作数据的秒数。详见附录 G。

</div>

<a id="conclusion"></a>

## 5　结论

让机器人跟踪更多动作，过去往往需要相应增加算力。SuperMimic 让一个可微世界模型学习所有动作共有的动力学，再通过时间反向传播，将整个动作库用于训练同一个策略。在受控实验中，随着动作数据时长增加，训练成本仅缓慢增长。

单块 GPU 训练出的策略，回报超过了在 128 块 GPU 的集群上训练的策略，并能迁移到真实的宇树 G1 上。同一个世界模型还可以使用速度接口自身的任务奖励，直接训练这个下游接口。由此，扩大动作覆盖面的算力瓶颈得以消除，每次实验用一块 GPU 即可研究动作跟踪的规模律。

<a id="limits"></a>

## 6　局限与未来工作

- **多接口训练尚待深入研究。** 我们将速度编码器与动作跟踪器同时训练，但速度跟踪奖励只更新速度编码器，共享解码器的权重不接受这一更新（附录 B）。因此，就速度编码器的训练而言，同时训练等效于先训练跟踪器、再训练速度编码器，同时进行或许并非必要。如果让速度跟踪奖励也更新解码器，同时训练是否有益，尚未验证。
- **动力学数据仅来自仿真器。** 世界模型仅从仿真器状态转移中学习。真实机器人数据可用于进一步改进模型，其可微性也有望用于系统辨识。
- **尚未涉及地形或物体交互。** SuperMimic 只在平地上训练。我们正在研究如何将其扩展到不同地形及与物体的交互。

## 致谢

感谢 Bike Zhang、Sangli Teng、Nima Rahmanian 和 Songbo Hu 参与讨论并协助实验。本工作得到小松（Komatsu）、BAIR 人形智能中心、Apple 和 RAI Institute 的部分资助。感谢 Lambda 为本项目赞助算力。动作数据由 [Bones Studio](https://bones.studio/) 提供。

Pieter Abbeel 和 Koushil Sreenath 同时担任加利福尼亚大学伯克利分校教授和 Amazon Scholars。本文所述工作在加利福尼亚大学伯克利分校完成，与 Amazon 无关。

<a id="refs"></a>

## 参考文献

[1] **SONIC：扩展动作跟踪规模，实现自然的人形机器人全身控制**。Z. Luo, Y. Yuan, T. Wang, C. Li, F. Castañeda, S. Chen, Z.-A. Cao, J. Li, D. Minor, Q. Ben, J. Park, D. Sami, Z. Wang, X. Da, R. Ding, C. Hogg, L. Song, E. Lim, E. Jeong, T. He, H. Xue, W. Xiao, S. Yuen, J. Kautz, Y. Chang, U. Iqbal, L. Fan, and Y. Zhu. SONIC: Supersizing motion tracking for natural humanoid whole-body control. Science Robotics, 11(117):eaed4592, 2026. [DOI](https://doi.org/10.1126/scirobotics.aed4592).

[2] **DeepMimic：以示例引导深度强化学习，使物理仿真角色习得动作技能**。X. B. Peng, P. Abbeel, S. Levine, and M. van de Panne. DeepMimic: Example-guided deep reinforcement learning of physics-based character skills. ACM Transactions on Graphics, 37 (4):143:1–143:14, 2018. [DOI](https://doi.org/10.1145/3197517.3201311).

[3] **BeyondMimic：通过引导扩散从动作跟踪走向多用途人形机器人控制**。Q. Liao, T. E. Truong, X. Huang, Y. Gao, G. Tevet, K. Sreenath, and C. K. Liu. BeyondMimic: From motion tracking to versatile humanoid control via guided diffusion. Science Robotics, 11(117):eadx8924, 2026. [DOI](https://doi.org/10.1126/scirobotics.adx8924).

[4] **近端策略优化算法**。J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov. Proximal policy optimization algorithms. arXiv preprint arXiv:1707.06347, 2017. [原文](https://arxiv.org/abs/1707.06347).

[5] **用于人形机器人控制的神经概率运动基元**。J. Merel, L. Hasenclever, A. Galashov, A. Ahuja, V. Pham, G. Wayne, Y. W. Teh, and N. Heess. Neural probabilistic motor primitives for humanoid control. In International Conference on Learning Representations, 2019. [原文](https://openreview.net/forum?id=BJl6TjRcY7).

[6] **ControlVAE：通过基于模型的学习训练物理仿真角色的生成式控制器**。H. Yao, Z. Song, B. Chen, and L. Liu. ControlVAE: Model-based learning of generative controllers for physics-based characters. ACM Transactions on Graphics (TOG), 41(6):1–16, 2022. [DOI](https://doi.org/10.1145/3550454.3555434).

[7] **使用条件变分自编码器的物理仿真角色控制器**。J. Won, D. Gopinath, and J. Hodgins. Physics-based character controllers using conditional VAEs. ACM Transactions on Graphics (TOG), 41(4):1–12, 2022. [DOI](https://doi.org/10.1145/3528223.3530067).

[8] **面向基于物理控制的通用人形运动表示**。Z. Luo, J. Cao, J. Merel, A. Winkler, J. Huang, K. Kitani, and W. Xu. Universal humanoid motion representations for physics-based control. In International Conference on Learning Representations, volume 2024, pages 56766–56782, 2024. [原文](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fb19caf91f4966e426026685028cb73a-Abstract-Conference.html).

[9] **MaskedMimic：通过掩码动作补全统一物理角色控制**。C. Tessler, Y. Guo, O. Nabati, G. Chechik, and X. B. Peng. MaskedMimic: Unified physics-based character control through masked motion inpainting. ACM Transactions On Graphics (TOG), 43(6):1–21, 2024. [DOI](https://doi.org/10.1145/3687951).

[10] **从不完美的人体动作数据中学习人形机器人网球运动技能**。Z. Zhang, H. Lu, Y. Lian, Z. Chen, Y. Liu, C. Lin, H. Xue, Z. Zeng, Z. Qi, S. Zheng, Q. Luan, J. Wang, J. Xing, H. Wang, and L. Yi. Learning athletic humanoid tennis skills from imperfect human motion data. In Proceedings of the IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2026. [原文](https://arxiv.org/abs/2603.12686).

[11] **面向实时仿真化身的持续人形控制**。Z. Luo, J. Cao, A. Winkler, K. Kitani, and W. Xu. Perpetual humanoid control for real-time simulated avatars. In Proceedings of the IEEE/CVF International Conference on Computer Vision, pages 10895–10904, 2023. [原文](https://openaccess.thecvf.com/content/ICCV2023/html/Luo_Perpetual_Humanoid_Control_for_Real-time_Simulated_Avatars_ICCV_2023_paper.html).

[12] **SuperTrack：通过监督学习实现物理仿真角色的动作跟踪**。L. Fussell, K. Bergamin, and D. Holden. SuperTrack: Motion tracking for physically simulated characters using supervised learning. ACM Transactions on Graphics (TOG), 40(6):1–13, 2021. [DOI](https://doi.org/10.1145/3478513.3480527).

[13] **MoConVQ：通过可扩展的离散表示统一基于物理的动作控制**。H. Yao, Z. Song, Y. Zhou, T. Ao, B. Chen, and L. Liu. MoConVQ: Unified physics-based motion control via scalable discrete representations. ACM Transactions on Graphics (TOG), 43(4):1–21, 2024. [DOI](https://doi.org/10.1145/3658137).

[14] **通过可微神经网络动力学扩展人形机器人全身控制**。Y. Lei, Z. Luo, T. He, J. Cao, G. Shi, and K. Kitani. Scalable humanoid whole-body control via differentiable neural network dynamics. In ICLR 2025 Workshop on World Models: Understanding, Modelling and Scaling, 2025. [原文](https://openreview.net/pdf/b3031990328dd52267a571b265c15328bf6d6120.pdf).

[15] **在想象中学习控制：通过潜在空间中的想象学习行为**。D. Hafner, T. Lillicrap, J. Ba, and M. Norouzi. Dream to control: Learning behaviors by latent imagination. In International Conference on Learning Representations, 2020. [原文](https://openreview.net/forum?id=S1lOTC4tDS).

[16] **通过世界模型掌握多样化的控制任务**。D. Hafner, J. Pasukonis, J. Ba, and T. Lillicrap. Mastering diverse control tasks through world models. Nature, 640(8059):647–653, 2025. [DOI](https://doi.org/10.1038/s41586-025-08744-2).

[17] **用于模型预测控制的时序差分学习**。N. Hansen, X. Wang, and H. Su. Temporal difference learning for model predictive control. In K. Chaudhuri, S. Jegelka, L. Song, C. Szepesvari, G. Niu, and S. Sabato, editors, Proceedings of the 39th International Conference on Machine Learning, volume 162 of Proceedings of Machine Learning Research, pages 8387–8406. PMLR, 17–23 Jul 2022. [原文](https://proceedings.mlr.press/v162/hansen22a.html).

[18] **DayDreamer：用于实体机器人学习的世界模型**。P. Wu, A. Escontrela, D. Hafner, K. Goldberg, and P. Abbeel. DayDreamer: World models for physical robot learning. In Proceedings of The 6th Conference on Robot Learning, volume 205 of Proceedings of Machine Learning Research, pages 2226–2240. PMLR, 2023. [原文](https://proceedings.mlr.press/v205/wu23c.html).

[19] **以并行可微仿真加速策略学习**。J. Xu, V. Makoviychuk, Y. Narang, F. Ramos, W. Matusik, A. Garg, and M. Macklin. Accelerated policy learning with parallel differentiable simulation. In International Conference on Learning Representations, 2022. [原文](https://openreview.net/forum?id=ZSKRQMvttc).

[20] **使用可微仿真学习四足运动**。Y. Song, S. Kim, and D. Scaramuzza. Learning quadruped locomotion using differentiable simulation. In Proceedings of The 8th Conference on Robot Learning, volume 270 of Proceedings of Machine Learning Research, pages 258–271. PMLR, 2025. [原文](https://proceedings.mlr.press/v270/song25a.html).

[21] **机器人世界模型：用于稳健策略优化的神经网络仿真器**。C. Li, A. Krause, and M. Hutter. Robotic world model: A neural network simulator for robust policy optimization in robotics. arXiv preprint arXiv:2501.10100, 2025. [原文](https://arxiv.org/abs/2501.10100). Presented at the NeurIPS 2025 Workshop on Embodied World Models for Decision Making.

[22] **考虑不确定性的机器人世界模型使离线基于模型的强化学习可用于真实机器人**。C. Li, A. Krause, and M. Hutter. Uncertainty-aware robotic world model makes offline model-based reinforcement learning work on real robots. arXiv preprint arXiv:2504.16680, 2025. [原文](https://arxiv.org/abs/2504.16680). Presented at the 2nd Workshop on World Models at ICLR 2026.

[23] **Dyna：集学习、规划与反应于一体的架构**。R. S. Sutton. Dyna, an integrated architecture for learning, planning, and reacting. ACM SIGART Bulletin, 2(4):160–163, 1991. [DOI](https://doi.org/10.1145/122344.122377).

[24] **何时可以信任模型：基于模型的策略优化**。M. Janner, J. Fu, M. Zhang, and S. Levine. When to trust your model: Model-based policy optimization. In Advances in Neural Information Processing Systems, volume 32, 2019. [原文](https://papers.nips.cc/paper_files/paper/2019/hash/5faf461eff3099671ad63c6f3f094f7f-Abstract.html).

[25] **利用广义优势估计进行高维连续控制**。J. Schulman, P. Moritz, S. Levine, M. I. Jordan, and P. Abbeel. High-dimensional continuous control using generalized advantage estimation. In International Conference on Learning Representations, 2016. [原文](https://arxiv.org/abs/1506.02438).

[26] **MuJoCo：用于基于模型控制的物理引擎**。E. Todorov, T. Erez, and Y. Tassa. MuJoCo: A physics engine for model-based control. In IEEE/RSJ International Conference on Intelligent Robots and Systems, pages 5026–5033, 2012.

[27] **BONES-SEED：日常具身动作骨骼数据集**。Bones Studio. BONES-SEED: Skeletal everyday embodiment dataset, 2026. [原文](https://huggingface.co/datasets/bones-studio/seed).

[28] **稳健的动作中间帧生成**。F. G. Harvey, M. Yurick, D. Nowrouzezahrai, and C. Pal. Robust motion in-betweening. ACM Transactions on Graphics (Proceedings of ACM SIGGRAPH), 39(4):60:1–60:12, 2020. [DOI](https://doi.org/10.1145/3386569.3392480).

<a id="app-a"></a>

## 附录 A　具体设定：观测、动作、奖励与仿真上下文

本附录给出第 3.1 节 POMDP 各共享空间的具体定义。动作跟踪接口沿用 BeyondMimic [3] 的设定，改动之处在下文说明。

**观测。** 本体感觉观测 $o_t$ 包含关节相对默认姿态的位置 $q-q^0$、关节速度 $\dot q$、惯性测量单元（IMU）测得的基座角速度、投影到基座坐标系的重力，以及上一动作 $a_{t-1}$（表 A.1）。策略接收最近 10 帧观测。

**表 A.1**　本体感觉观测 $o_t$。噪声列给出各维度的传感器噪声 $\eta_t\sim\rho_\eta$。

| 观测项 | 维数 | 噪声分布 | 单位 |
|---|---:|---|---|
| 关节位置 $q-q^0$ | 29 | $\mathcal U[-0.01,0.01]$ | rad |
| 关节速度 $\dot q$ | 29 | $\mathcal U[-0.5,0.5]$ | rad/s |
| 基座角速度（IMU） | 3 | $\mathcal U[-0.2,0.2]$ | rad/s |
| 投影重力 | 3 | $\mathcal U[-0.05,0.05]$ | — |
| 上一动作 $a_{t-1}$ | 29 | — | — |

**目标。** 动作跟踪接口从参考动作中读取目标 $g_t$。与 BeyondMimic [3] 的单帧目标相比，我们的编码器以未来 $K=10$ 帧的参考序列为条件。其他目标接口将 $g_t$ 替换为相应的指令表示，如目标速度指令（附录 B）。

**动作。** 动作 $a_t$ 映射为以默认姿态 $q^0$ 为中心的关节设定值 $q^{\rm sp}=\alpha a_t+q^0$。与 BeyondMimic 一样，较低的比例–微分（PD）增益使该设定值在控制中可作为关节力矩的代理量，而非需要精确跟踪的关节位置目标。

**奖励。** 我们采用 BeyondMimic 的动作跟踪奖励（表 A.2），去掉自碰撞惩罚。此惩罚原本用于防止随机策略利用奖励设计的漏洞：当参考动作使两个刚体靠近却不接触时，将它们压在一起可以抑制动作噪声，从而提高速度跟踪奖励。我们的策略在想象轨迹中是确定性的（第 3.3 节），这种行为不会获益，所以无需此项。关节限位惩罚的权重由 −10 改为 −2，惩罚力度减弱。

**表 A.2**　动作跟踪接口奖励。$\mathcal T$ 为所跟踪的刚体集合。为便于排版，记 $\langle e_b\rangle_{\mathcal T}=\frac{1}{\lvert\mathcal T\rvert}\sum_{b\in\mathcal T}e_b$。上标 $\mathrm{des}$ 表示参考目标。

| 类别 | 奖励项 | 公式 | 权重 |
|---|---|---|---:|
| 跟踪 | 刚体位置 | $\exp(-\langle\lVert p_b^{\rm des}-p_b\rVert^2\rangle_{\mathcal T}/0.3^2)$ | 1.0 |
| 跟踪 | 刚体朝向 | $\exp(-\langle\lVert\log(R_b^{\rm des}R_b^\top)\rVert^2\rangle_{\mathcal T}/0.4^2)$ | 1.0 |
| 跟踪 | 刚体线速度 | $\exp(-\langle\lVert v_b^{\rm des}-v_b\rVert^2\rangle_{\mathcal T}/1.0^2)$ | 1.0 |
| 跟踪 | 刚体角速度 | $\exp(-\langle\lVert\omega_b^{\rm des}-\omega_b\rVert^2\rangle_{\mathcal T}/3.14^2)$ | 1.0 |
| 跟踪 | 根部位置 | $\exp(-\lVert p_{\rm root}^{\rm des}-p_{\rm root}\rVert^2/0.3^2)$ | 0.5 |
| 跟踪 | 根部朝向 | $\exp(-\lVert\log(R_{\rm root}^{\rm des}R_{\rm root}^\top)\rVert^2/0.4^2)$ | 0.5 |
| 正则化 | 动作平滑性 | $\lVert a_t-a_{t-1}\rVert^2$ | −0.1 |
| 正则化 | 关节限位 | $\sum_j[\max(0,q_j-q_j^{\max})+\max(0,q_j^{\min}-q_j)]$ | −2 |

**终止条件。** 若根部刚体相对于参考的高度或倾斜偏差超过阈值（$\lvert e_{p,z}\rvert>0.25$ m 或 $e_{\rm tilt}>0.8$），则回合终止。倾斜误差 $e_{\rm tilt}$ 是重力方向在参考根部坐标系与机器人根部（骨盆）坐标系中所表示的 $z$ 分量之差的绝对值。参考姿态直立时，约倾斜 78° 即达到 0.8。与 BeyondMimic 的做法不同，末端执行器偏差不会触发终止。

**仿真上下文与域随机化。** 每回合的仿真上下文 $\xi$ 包含输入世界模型的域随机化参数（第 3.2 节），见表 A.3。我们省略了 BeyondMimic 中对根部速度施加的扰动，因为这类推力会引入确定性世界模型无法捕捉的状态突变。我们发现，仅对物理参数做随机化就足以实现硬件迁移。

**表 A.3**　构成仿真上下文 $\xi$ 的域随机化参数。沿用 BeyondMimic [3]，去掉根部速度扰动。$\mathcal U$ 表示均匀分布。

| 随机化项目 | 采样分布 |
|---|---|
| 摩擦系数 | $\mu\sim\mathcal U[0.3,1.2]$ |
| 关节标定偏移（rad） | $\Delta q_j^0\sim\mathcal U[-0.01,0.01]$ |
| 躯干质心偏移（m） | $\Delta x\sim\mathcal U[-0.025,0.025]$，$\Delta y\sim\mathcal U[-0.05,0.05]$，$\Delta z\sim\mathcal U[-0.05,0.05]$ |

<a id="app-b"></a>

## 附录 B　跨目标接口的联合训练

第 3 节中的目标 $g_t$ 来自一个完整的参考动作。下游目标接口则只指定动作的一部分，或采用不同形式指定动作。由于它们共享同一机体的物理规律，一个动力学模型就能训练多个目标接口。

我们为每个目标接口分别建立一个 POMDP $\mathcal M_i$（如完整参考动作目标、速度指令、末端执行器位姿或 SMPL 人体姿态目标），各自具有目标空间 $\mathcal G_i$、奖励 $r_i$、终止条件 $d_i$ 和独立训练的评论家 $V_{\psi_i}$。单个策略网络为各接口设置独立的目标编码器 $\mathrm{enc}_{\theta,i}$，并使用共享解码器 $\mathrm{dec}_\theta$：

$$
z=\mathrm{enc}_{\theta,i}(g)\in\mathcal Z,\qquad
a=\mathrm{dec}_\theta(z,o),\qquad g\in\mathcal G_i .
\tag{A.1}
$$

训练优化扩展到多接口的目标 $\max_\theta\mathbb E_{i\sim p(\mathcal I)}[\hat J_i(\theta)]$，其中 $p(\mathcal I)$ 为目标接口集合 $\mathcal I$ 上的分布。因此，接口 $i$ 对应的策略为 $a=\pi_i(o,g):=\mathrm{dec}_\theta(\mathrm{enc}_{\theta,i}(g),o)$；速度编码器还接收观测历史的特征（表 A.4）。

各 $\hat J_i$ 均由式（2）给出，将其中的 $\pi_\theta$ 换为 $\pi_i$，并采用 $\mathcal M_i$ 的奖励和终止条件，以及评论家 $V_{\psi_i}$。所有接口均通过同一个动力学模型 $f_\omega$ 训练，无需为各接口重新训练动力学模型。

下游接口采用蒸馏还是 RL 训练，取决于使用的奖励。蒸馏从参考动作读取指令，采用动作跟踪奖励（第 3.3 节）；该奖励的梯度训练接口，使其能根据指令重现参考动作。RL 则通过世界模型直接优化接口自身的任务奖励，如速度跟踪奖励。

对于下游接口的轨迹，回报梯度经共享解码器传至该接口的编码器，但计算这一梯度时将解码器权重视为常数。共享解码器的权重由动作跟踪目标更新。对于采用参考指令的轨迹，第 4.5 节中以 RL 训练的速度编码器还使用一个损失项，使其潜在表示与动作编码器对齐（[附录 G](#app-g)）。

<a id="app-c"></a>

## 附录 C　网络架构

表 A.4 列出第 3.2 节的世界模型动力学网络，以及附录 B 的策略和评论家网络。

**表 A.4**　世界模型、策略和评论家的网络。MLP 表示多层感知机，括号内依次为各隐藏层宽度。潜在表示 $z$ 为 32 维，取值范围由 $\tanh$ 限定。

| 网络 | 输入 | 输出 | 架构 |
|---|---|---|---|
| 动力学 $f_\omega$ | $\hat s_t,a_t,\xi$ | $\hat s_{t+1}$ | MLP（2048，2048，2048） |
| 动作编码器 $\mathrm{enc}_{\theta,\mathrm{motion}}$ | 未来 $K=10$ 帧参考动作 | $z$ | MLP（2048，1024，512，256） |
| 速度编码器 $\mathrm{enc}_{\theta,\mathrm{vel}}$（附录 G） | 归一化指令 $(v_x,v_y,\omega_z)$，最近 10 帧观测 $o$ 的特征 | $z$ | MLP（256，256） |
| 共享解码器 $\mathrm{dec}_\theta$ | $z$，最近 10 帧观测 $o$ | $a_t$ | MLP（2048，1024，512，256） |
| 评论家 $V_{\psi_i}$ | $\hat s_t,g_t,\xi$ | 标量 | MLP（256，128），每个接口各一个 |

<a id="app-d"></a>

## 附录 D　训练循环与超参数

### D.1　算法

算法 A.1 概括了第 3.1 节的训练循环，其中三个阶段与图 2 的三个分图一一对应。

**算法 A.1　SuperMimic 训练。** 每轮迭代均更新 $\omega$ 和 $\theta$；仅在策略反向传播时固定 $\omega$（对其权重停止梯度传播）。对下游接口，$\hat J_i$ 只更新其编码器 $\mathrm{enc}_{\theta,i}$。

**输入**　世界模型 $f_\omega$、接口 $\{\mathcal M_i\}_{i\in\mathcal I}$ 共享的策略 $\pi_\theta$、回放缓冲区 $\mathcal B$。

1. 对每轮迭代，执行以下步骤。
2. **采集数据。** 在仿真中向 $\pi_\theta$ 的动作加入噪声并生成轨迹；将状态转移写入 $\mathcal B$，覆盖最旧记录。
3. 按回报采样重置时的起点（见本节下文）。
4. **拟合世界模型。** 从 $\mathcal B$ 采样一个已记录的 $k$ 步窗口，以记录的动作为输入，自回归地展开 $f_\omega$，按式（1）更新 $\omega\leftarrow\omega-\alpha_\omega\nabla_\omega\mathcal L_{\rm WM}$。
5. **改进策略。** 采样接口 $i\sim p(\mathcal I)$，并从 $\mathcal B$ 采样起始状态。
6. 在固定的 $f_\omega$ 中按当前策略想象 $H$ 步，$\hat s_{t+1}=f_\omega(\hat s_t,\pi_i(\hat{\bar o}_t+\eta_t,g_t),\xi)$。
7. 用评论家 $V_{\psi_i}$ 估计时域以后的回报，按式（2）经 $f_\omega$ 反向传播求得解析策略梯度，并更新 $\theta\leftarrow\theta+\alpha_\theta\nabla_\theta\hat J_i$。
8. 按式（3）用想象轨迹的 GAE 目标拟合评论家 $V_{\psi_i}$。
9. 结束本轮循环。

**基于回报的重置采样。** 仿真回合重置到动作库中的某个时间点，优先选取当前策略回报低的位置。将动作时间轴划分为 1 秒的时间段，每段 $b$ 维护一个从该段出发的折扣回报滚动估计 $G_b$，用策略自身生成的轨迹更新。重置时按以下比例选取时间段：

- **50%** 在时间段上均匀采样。
- **40%** 按 $\operatorname{softmax}_b(-25G_b/G_{\max})$ 采样，其中 $G_{\max}$ 为可达到的最大折扣回报。
- **10%** 按各段过去的 softmax 权重成比例采样，使较难的动作在学会后仍能得到一定练习。

### D.2　超参数

**表 A.5**　SuperMimic 的超参数。如单卡与双卡的取值不同，分别列出表 A.8 对应两次训练的数值。

| 模块 | 超参数 | 取值 |
|---|---|---|
| 世界模型 | 窗口长度 $k$ | 8 |
| 世界模型 | 优化器 | Adam |
| 世界模型 | 学习率 $\alpha_\omega$ | 单卡 $2\times10^{-4}$；双卡 $\sqrt{2}\times2\times10^{-4}$ |
| 世界模型 | 批量大小 | 每次更新 10 批，每批 2048 个窗口 |
| 世界模型 | 梯度裁剪 | 全局范数 1.0 |
| 想象与策略 | 想象时域 $H$ | 32 |
| 想象与策略 | 优化器 | Adam，$\beta=(0.9,0.95)$ |
| 想象与策略 | 学习率 $\alpha_\theta$ | 同 $\alpha_\omega$ |
| 想象与策略 | 批量大小 | 每次更新 4096 条想象轨迹 |
| 想象与策略 | 梯度裁剪 | 先按全局范数 1.0 裁剪，再逐元素按 0.1 裁剪 |
| 想象与策略 | 折扣因子 $\gamma$ | 0.99 |
| 想象与策略 | 传感器噪声 $\eta_t\sim\rho_\eta$ | 见表 A.1 |
| 评论家 | GAE 参数 $\lambda$ | 0.95 |
| 评论家 | 优化器 | Adam |
| 评论家 | 学习率 | 同 $\alpha_\omega$ |
| 评论家 | 梯度裁剪 | 全局范数 1.0 |
| 评论家 | 每次更新的训练轮数 | 5 轮，每轮遍历 4 个打乱顺序的小批量 |
| 数据采集 | 每块 GPU 的仿真环境数 | 4096 |
| 数据采集 | 动作噪声 $\epsilon_t\sim\rho_\epsilon$ | 每个动作维度均为 $\mathcal N(0,0.1^2)$ |
| 数据采集 | 回放缓冲区大小 | 每个环境 1000 步 |
| 训练调度 | 更新与数据之比 | 0.4 |
| 训练调度 | 每次世界模型更新对应的策略更新次数 | 1 |
| 训练调度 | 学习率调度 | 在 250,000 次迭代内按余弦衰减至初始值的 0.03 倍，此后保持不变 |
| 训练调度 | 训练长度 | 320,000 次迭代 |
| 训练调度 | 多 GPU 训练 | 数据并行，跨 GPU 对梯度取平均 |

**表 A.6**　用于训练 RL 速度编码器的速度跟踪奖励与终止条件。

| 类别 | 项目 | 公式 | 权重 |
|---|---|---|---:|
| 速度跟踪 | 线速度 | $\exp(-\lVert v_{xy}-v_{xy}^{\rm cmd}\rVert^2/0.5^2)$ | 2.0 |
| 速度跟踪 | 偏航角速度 | $\exp(-(\omega_z-\omega_z^{\rm cmd})^2/0.5)$ | 2.0 |
| 正则化 | 动作平滑性 | $\lVert a_t-a_{t-1}\rVert^2$ | −0.3 |
| 正则化 | 关节限位 | $\sum_j[\max(0,q_j-q_j^{\max})+\max(0,q_j^{\min}-q_j)]$ | −2 |
| 正则化 | 躯干侧倾 | $\sin^2\phi_{\rm torso}$ | −4 |
| 正则化 | 躯干横滚与俯仰角速度 | $\omega_{\rm roll}^2+\omega_{\rm pitch}^2$ | −0.05 |
| 终止（跌倒） | 根部过低或倾斜过大 | $h_{\rm root}<0.35\,\mathrm m$ 或 $1+u_z>0.7$ | — |

$v_{xy}$ 是航向坐标系中的根部平面速度，$\omega_z$ 是世界坐标系中的偏航角速度，$(v_{xy}^{\rm cmd},\omega_z^{\rm cmd})$ 是指令。$\phi_{\rm torso}$ 为躯干 $z$ 轴的侧倾角（不惩罚前倾），$\omega_{\rm roll},\omega_{\rm pitch}$ 为躯干的横滚和俯仰角速度，这些躯干量均在航向坐标系中表示。

$h_{\rm root}$ 为根部高度，$u_z$ 为单位重力方向在根部坐标系中的 $z$ 分量。因此，直立时 $1+u_z=0$，倒置时为 2，倾斜约 73° 时触发终止。此表及表 A.2 的各奖励项均乘以控制周期 $\Delta t=0.02$ s。

<a id="app-e"></a>

## 附录 E　动作数据筛选

我们使用公开的、已重定向到 G1 的 BONES-SEED 动作集 [27] 训练。原始版本包含 142,220 个片段，但其中许多动作涉及机器人在当前环境下无法利用的地形或物体（楼梯、箱子、梯子、椅子），或存在重定向伪影，导致独立站立在平地上的人形机器人无法执行。我们分两轮剔除这些片段，保留 129,514 个片段（表 A.7）。

**表 A.7**　BONES-SEED 筛选前及各轮筛选后的片段数。

| 阶段 | 片段数 |
|---|---:|
| 原始 BONES-SEED（已重定向至 G1） | 142,220 |
| 按名称筛选后 | 129,667 |
| 可行性筛选后 | 129,514 |

**按名称筛选。** 各片段按动作命名。如果名称含有指示机器人会接触不可用地形或物体的词，即剔除该片段，例如 stair（楼梯）、ladder（梯子）、box（箱子）、chair（椅子）、sit（坐）、climb（攀爬）、jump off 50cm（从 50 cm 高处跳下）、look over fence（从围栏上方朝另一侧张望）。该轮筛选采用 SONIC 公开数据处理代码 [1] 中的关键词表，补充了部分遗漏词，共剔除 12,553 个片段。

**可行性筛选。** 名称筛选会漏掉一些名称未体现问题的片段，例如某个连续动作中途走上箱子。我们用 MuJoCo 对每个动作做正向运动学计算，依据得到的机体连杆与足部几何体轨迹标记问题。以地面为 $z=0$，记 $z_{\min}(t)=\min_b z_b(t)$ 为时刻 $t$ 最低机体连杆的高度。筛查以下情况：

- **高处支撑。** $z_{\min}$ 持续至少 0.6 s 高于 0.20 m（如站在或爬上箱子）。
- **穿透地面。** $z_{\min}$ 曾低于 −0.12 m，或在超过片段时长 80% 的时间里低于 −0.08 m（如重定向错误使腿部穿入地面）。
- **双足悬空。** 骨盆直立并处于站立高度、身体近乎静止时，双足的离地距离均大于 0.02 m，且这一状态持续至少 0.5 s。足部离地距离使用 MuJoCo 的精确几何体到平面距离函数（mj_geomDistance）从足部碰撞几何体算得，不能用连杆原点高度代替。一个无外部支撑的人形机器人不可能静止站立而双足离地，因此，无论其成因是低矮平台、重定向造成的悬浮，还是缓慢升起，该动作在平地上都不可行；近乎静止的条件排除了腾空跳跃。正常地面站姿的距离为 $-0.004\pm0.004$ m，因此 0.02 m 的阈值与正常地面位置相隔数个标准差。

该轮再剔除 153 个片段。所有阈值均针对 50 Hz 的 G1 重定向数据调定。

<a id="app-f"></a>

## 附录 F　评估

### F.1　基准指标

我们在同一份筛选后的 BONES-SEED **训练集基准**上评估 SONIC 与 SuperMimic，共评估 129,514 个动作。对于 SONIC，我们分别评估其公开检查点和 v1.1 检查点 [1]。每个动作从第一帧开始执行一次。各策略的仿真条件相同：足部摩擦系数为 1.0，关闭域随机化和观测噪声，采用确定性物理仿真。

每个策略使用自己的执行器增益与动作缩放系数，并按各自训练环境的构造方式接收观测。若轨迹触发 SuperMimic 的训练终止条件（[附录 A](#app-a)），该动作记为失败。SONIC 自身的成功判据考察根部和末端执行器的高度偏差，超过 0.25 m 即判为失败，不含朝向项 [1]。

### F.2　失败动作

表 A.8 按动作组统计失败数。SONIC 在几个组内全部失败（44 个翻转、22 个侧滚翻，以及某套舞蹈的 8 个动作），24 个立定跳远动作中也有 15 个失败。它的 v1.1 检查点失败 239 个动作，其中包括同样的全部翻转和舞蹈动作，以及 22 个侧滚翻中的 19 个。

SuperMimic 单卡训练 3 小时后，失败主要集中在少数几个高难度动作组。表 A.8 前五组共含 195 个动作，25 个失败动作中有 14 个出自这五组。每一组中，它的失败数都没有超过 SONIC。双卡训练 9.8 小时后，SuperMimic 无一失败。图 A.1 给出失败数随训练的变化。

这些基准动作对两种方法而言都是训练动作，因此失败数衡量的是策略对训练动作的覆盖程度，不能据此衡量对新动作的泛化能力。

**表 A.8**　筛选后的 BONES-SEED 训练集基准中各组失败动作数。SONIC 使用公开检查点。加粗表示该策略在组内全部失败。

| 动作组（动作数） | SONIC | SuperMimic，单卡 × 3 h | SuperMimic，双卡 × 9.8 h |
|---|---:|---:|---:|
| 侧滚翻（22） | **22** | 2 | 0 |
| 翻转：360°、180°、90°（44） | **44** | 1 | 0 |
| “fire-in-the-hole” 转身（20） | 3 | 3 | 0 |
| 交叉腿（10） | 9 | 0 | 0 |
| 躺卧、休息与起身（99） | 28 | 8 | 0 |
| 立定跳远（24） | 15 | 0 | 0 |
| 成套舞蹈（8） | **8** | 0 | 0 |
| 其余所有动作（129,287） | 50 | 11 | 0 |
| 合计（129,514） | 179 | 25 | 0 |

<div class="paper-figure">

![单卡与双卡训练期间的失败动作数随实际用时的变化](SuperMimic_figures/figA1.png)

**图 A.1**　在筛选后的 BONES-SEED 训练集基准上，失败动作数随训练的变化。对图 3a 的训练过程，每隔 4,000 次迭代评估一次检查点。SONIC 的水平线表示其公开检查点的结果。

</div>

### F.3　实验流程

**图 3。** SuperMimic 在筛选后的 BONES-SEED 数据集（附录 E）上训练。（b、c）中改变数据集时长的实验分别采用 1、7、40 和 264 小时的子集。

<a id="app-g"></a>

## 附录 G　速度指令任务

### G.1　训练设置

第 4.5 节的速度编码器将指令 $(v_x,v_y,\omega_z)$ 和最近 10 帧观测 $o$ 的特征映射为共享潜在表示。

RL 速度编码器与蒸馏速度编码器分别在独立的训练中从头学习，与动作跟踪接口联合训练 100,000 次迭代。两次训练均使用从 LAFAN1 与 BONES-SEED 中筛选出的行走与跑步动作库。4,096 个仿真环境中有一半使用速度接口，每批想象轨迹也有一半使用速度接口，因而 $p(\mathcal I)$ 是均匀分布。算法 A.1 每次更新采样一个接口，而此处在每批想象轨迹中混用两种接口。

**指令。** 指令 $g_t=(v_x,v_y,\omega_z)$ 由航向坐标系（只考虑偏航旋转）中的目标根部平面速度，以及世界坐标系中的目标偏航角速度拼接而成。参考指令由参考根部速度在参考动作航向坐标系下取以当前帧为中心的 25 帧均值得到。

对于 RL 编码器，每个环境在每次重置时及每过 250 个控制步（5 s）重新采样指令来源。两种来源各占一半：

- **参考指令。** 在每一步从参考片段中读取指令。
- **随机指令。** 均匀采样一条指令，并保持到下次重采样，范围为 $v_x\in[-1.5,2]$ m/s、$v_y\in[-1.32,1.32]$ m/s、$\omega_z\in[-3.35,3.35]$ rad/s。这条采样指令以 0.1 的概率置零（站立）。

**编码器。** 在使用参考指令生成的轨迹上，以权重为 0.1 的均方误差损失使速度潜在表示靠近动作编码器在同一时间步的潜在表示，并对动作潜在表示停止梯度传播。

**轨迹、奖励和终止条件。** 每个接口的想象轨迹均从自身仿真环境记录的状态出发。RL 编码器的速度轨迹采用速度跟踪奖励，仅在跌倒时终止（表 A.6）；蒸馏基线采用附录 A 的动作跟踪奖励及终止条件。

### G.2　阶跃响应测试

**测试流程。** 策略从站立开始，接收持续 5 s 的固定指令，每条指令测试四次。计算相对稳态误差时，先对最后 2 s 的速度误差向量取时间平均，再取该平均向量的范数，除以指令向量的范数。根部平移速度在航向坐标系中测量。每条指令的误差取该指令下所有未跌倒试验的相对稳态误差的中位数。

在三个指令平面上分别构造 $15\times15$ 的网格，覆盖上述均匀采样范围；各平面均去掉站立指令，共得到 672 个阶跃响应。在图 7 中，大于 0.9 的误差按 0.9 绘制，四次试验均跌倒的策略也按此上限绘制。

**结果。** 在 672 个阶跃响应中，RL 编码器有 650 个响应误差更小，蒸馏编码器有 15 个响应误差更小。采用 RL 编码器与蒸馏编码器的策略，相对稳态误差的中位数分别为 0.16 和 0.49。对其中七条指令，采用蒸馏编码器的策略每条指令的四次试验均跌倒。这些指令都要求在平移的同时以至少 2.8 rad/s 的角速度转弯，动作库在此区域几乎没有数据。两种策略各使用一个训练随机种子。
