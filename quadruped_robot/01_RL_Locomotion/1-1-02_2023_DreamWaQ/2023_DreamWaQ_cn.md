<link rel="stylesheet" href="pdf.css" media="print">

# DreamWaQ：通过深度强化学习与隐式地形想象学习鲁棒的四足运动

<div class="paper-meta">

I Made Aswin Nahrendra¹，Byeongho Yu¹，Hyun Myung¹（通信作者，IEEE 高级会员）  
¹ 韩国科学技术院（KAIST）电气工程学院，韩国大田 34141　{anahrendra, bhyu, hmyung}@kaist.ac.kr  

arXiv:2301.10602v2 [cs.RO]，2023 年 3 月 3 日

本研究由韩国政府产业通商资源部（MOTIE）通过韩国产业技术评价管理院（KEIT）资助，项目编号为 20018216，项目名称为“面向实际应用，开发足式机器人在动态与非典型环境中自主导航的移动智能软件”。学生作者得到 BK21 FOUR 计划资助。

[项目主页](https://sites.google.com/view/dreamwaq)

</div>

<div class="paper-figure">

![DreamWaQ 的仿真训练与实机部署流程](DreamWaQ_figures/fig1.png)

**图 1**　DreamWaQ 概览。通过在仿真中学习运动策略，机器人可以借助从仿真到实机的零样本迁移，在楼梯等具有挑战性的地形上行走。

</div>

<a id="abstract"></a>

## 摘要

四足机器人与足式动物一样，具有在非结构化地形上行走的能力。然而，由于四足机器人的功能复杂，且需要适应多种地形，为其设计控制器是一项重大挑战。近年来，受足式动物通过自身经验学习行走的启发，研究人员已开始利用深度强化学习生成自然的四足运动。

然而，当前最先进的方法高度依赖复杂而可靠的感知框架。此外，以往仅依赖本体感知的研究对如何通过困难地形的展示有限，尤其是在长距离行走方面。本文提出一种新的四足运动学习框架，使四足机器人即使在感知模态有限的情况下也能通过困难地形。我们在真实的户外环境中验证了所提出的框架，机器人在单次长距离行走中经历了多种不同的环境条件。

<a id="intro"></a>

## 1　引言

近年来，四足机器人在工业巡检、环境探索等应用中发挥着重要作用 [1]–[6]。与轮式移动机器人相比，四足机器人能通过非结构化地形，控制起来却更困难。传统的基于模型的控制器通常包含状态估计、轨迹优化、步态优化和执行器控制等多个环节 [1]–[3]、[7]–[11]。精确建模和细致调参需要投入大量人力。四足机器人模型经过线性化后，控制器的性能也常常受到限制，难以充分发挥机器人的运动能力。

足式动物能通过视觉感知周围地形，有效规划步态。受此启发，许多研究利用深度强化学习（RL）训练具备环境感知能力的运动策略，让四足机器人通过非结构化地形 [12]–[15]。这些工作为机器人配备相机或激光雷达等外感知传感器，控制器再根据周围环境的信息规划轨迹与步态，确保机器人安全通行。

外感知有时并不可靠。恶劣天气和不利的光照条件可能导致相机发生故障。三维激光雷达虽然能识别地面和可通行区域，却仍难以准确估计地形的物理特性 [16]–[18]。例如，积雪看起来像坚实、可通行的地面，踩上去却松软易变形。相反，相机看来难以通行的高草丛，足式机器人可能很容易就能穿过。

与此同时，与外感知传感器相比，惯性测量单元（IMU）和关节编码器等本体感知传感器相对轻便且鲁棒。近期研究表明，通过结合不同模态的本体感知信息，四足机器人可以学会估计周围地形 [19]–[23] 和机身状态 [24]。然而，这些工作对在多种困难地形上长距离运行的实验验证仍然有限。在此类地形上，较大的不确定性和估计误差可能导致足式机器人运行失败。

在学习运动策略的同时通过本体感知估计周围地形的特性，需要一个迭代过程 [19]、[20]、[23]。策略需要理解地形特性，才能学到鲁棒的行为。然而，为了充分学习地形特性，机器人应当能够相应地行走，并探索多种不同的地形特性。这一困境通常称为表示学习瓶颈 [25]，可能阻碍最优策略的学习。因此，需要一种能够联合学习鲁棒策略和准确环境表示的学习框架。

本文提出了一种名为 Dream Walking for Quadrupedal Robots（DreamWaQ）的框架，利用深度强化学习算法，仅凭本体感知为四足机器人训练鲁棒的运动策略。DreamWaQ 训练运动策略，使其隐式推断高程图、摩擦系数、恢复系数和障碍物等地形信息。由此，机器人可以调整步态，在各种地形上安全行走。我们将 DreamWaQ 部署在宇树 A1 [26] 机器人上，使其能在具有挑战性的自然和人工环境中稳健行走。

本文有三项主要贡献。

1. 提出一种基于非对称 Actor–Critic 架构的新型运动学习框架，仅利用本体感知对地形特性进行隐式想象。
2. 提出一种上下文辅助估计网络，联合估计机身状态和环境上下文。与策略结合后，我们的方法优于现有的基于学习的方法。
3. 通过让机器人在多种户外环境中行走，我们在真实环境中评估了所学策略的鲁棒性和耐久性。据我们所知，这是首次展示体型明显小于 ANYmal 的宇树 A1 机器人能够在山坡和庭院等困难地形上持续行走。

本文其余部分安排如下。第 2 节详细介绍我们提出的方法。第 3 节介绍实验设置和实验结果，并深入比较所提出的方法与基线方法。最后，第 4 节总结本文并简要讨论未来的研究方向。

<a id="method"></a>

## 2　DreamWaQ

<a id="preliminaries"></a>

### 2.1　预备知识

我们将环境建模为无限时域的部分可观测马尔可夫决策过程（POMDP），用元组 $\mathcal M=(\mathcal S,\mathcal O,\mathcal A,d_0,p,r,\gamma)$ 表示。完整状态 $s\in\mathcal S$、局部观测 $o\in\mathcal O$ 和动作 $a\in\mathcal A$ 均为连续变量。环境从初始分布 $d_0(s_0)$ 采样初始状态，按照转移概率 $p(s_{t+1}\mid s_t,a_t)$ 演化。每次转移的奖励由 $r:\mathcal S\times\mathcal A\to\mathbb R$ 给出，折扣因子为 $\gamma\in[0,1)$。

此外，我们将时刻 $t$ 过去 $H$ 次测量形成的时序观测定义为 $o_t^H=[o_t,\ o_{t-1},\ \ldots,\ o_{t-H}]^\top$。我们还定义了上下文向量 $z_t$，其中包含世界状态的隐表示。上下文向量通过第 2.3 节介绍的方法推断得到。

<a id="imagination"></a>

### 2.2　隐式地形想象

近期研究采用了教师–学生训练范式 [27]。尽管实验表明学生策略的表现与教师策略相当，但行为克隆（BC）使学生策略的性能受限于教师策略 [19]、[20]、[23]。此外，依次训练教师网络和学生网络的数据效率较低 [24]。学生策略可能无法探索教师策略在强化学习早期曾从中学习的失败状态。这是因为在行为克隆过程中，学生策略只能获得教师策略提供的良好动作作为监督。

为了学习隐式地形想象，我们采用非对称 Actor–Critic 架构 [28]。我们发现，仅靠策略网络与价值网络在训练中的相互作用，策略就能学会从一段局部观测中隐式推断特权观测所包含的信息，从而获得鲁棒的运动能力。如图 1 所示，策略端（Actor）使用历史观测 $o_t^H$，价值网络（Critic）则读取完整状态 $s_t$。本文取 $H=5$。整个过程只需一个训练阶段，因此显著提高了训练时的数据效率。策略在训练时可以自行探索所有可能的轨迹，通过泛化提高鲁棒性。本文采用近端策略优化（PPO）算法 [29] 更新策略。

**1）策略网络。** 策略 $\pi_\phi(a_t\mid o_t,v_t,z_t)$ 是参数为 $\phi$ 的神经网络，给定本体观测 $o_t$、机身线速度 $v_t$ 和隐状态 $z_t$，输出动作 $a_t$。观测 $o_t$ 直接由关节编码器和 IMU 测得，$v_t$ 和 $z_t$ 则由第 2.3 节的上下文辅助估计网络（CENet）估计。观测 $o_t$ 是一个 $n\times 1$ 的列向量。

$$
o_t=[\omega_t,\ g_t,\ c_t,\ \theta_t,\ \dot\theta_t,\ a_{t-1}]^\top . \tag{1}
$$

其中 $\omega_t$、$g_t$、$c_t$、$\theta_t$、$\dot\theta_t$ 和 $a_{t-1}$ 分别为机身角速度、机身坐标系下的重力向量、机身速度指令、关节角、关节角速度和上一时刻的动作。

**2）价值网络。** 我们训练价值网络，使其输出状态价值 $V(s_t)$ 的估计值。与策略不同，价值网络接收特权观测 $s_t$，其定义为

$$
s_t=[o_t,\ v_t,\ d_t,\ h_t]^\top . \tag{2}
$$

其中 $d_t$ 是随机施加在机器人机身上的扰动力，$h_t$ 是机器人周围的高程图扫描结果，为价值网络提供外感知线索。在所提出的 DreamWaQ 中，我们训练策略网络，使其从本体感知中隐式推断 $d_t$ 和 $h_t$。

**3）动作空间。** 动作空间由一个 $12\times 1$ 的向量 $a_t$ 表示，对应于机器人的期望关节角。为便于学习，我们训练策略，使其以机器人的静止站立姿态 $\theta^{\mathrm{stand}}$ 为基准推断期望关节角。因此，机器人的期望关节角定义为

$$
\theta^{\mathrm{des}}=\theta^{\mathrm{stand}}+a_t . \tag{3}
$$

每个关节都由比例–微分（PD）控制器跟踪其期望角度。

**4）奖励函数。** 我们的奖励函数与已有工作 [12]、[19]、[20]、[22]、[24]、[30] 的设计基本一致，以突出 DreamWaQ 各组成部分的作用，而非奖励调参的作用。奖励函数包括用于跟踪速度指令的任务奖励和用于生成稳定、自然运动行为的稳定性奖励。奖励函数的细节见表 1。

<div class="paper-table">

**表 1**　奖励项及权重。$\exp$ 和 $\operatorname{var}$ 分别表示指数与方差运算，上标 $\mathrm{des}$ 和 $\mathrm{cmd}$ 分别表示期望值和指令值。$x$、$y$ 和 $z$ 在机器人机身坐标系中定义，其中 $x$ 轴朝前，$z$ 轴朝上。$g$ 为重力向量在机身坐标系中的投影，$v_{xy}$ 和 $\omega_{\mathrm{yaw}}$ 分别为平面线速度和偏航角速度，$h$ 为机身相对地面的高度，$p_{f,z,k}$ 和 $v_{f,xy,k}$ 分别为第 $k$ 只脚的足端高度和侧向速度，$\tau$ 为关节力矩。

| 奖励项 | 表达式 $r_i$ | 权重 $w_i$ |
|---|---|---:|
| 平面线速度跟踪 | $\exp\{-4(v_{xy}^{\mathrm{cmd}}-v_{xy})^2\}$ | $1.0$ |
| 偏航角速度跟踪 | $\exp\{-4(\omega_{\mathrm{yaw}}^{\mathrm{cmd}}-\omega_{\mathrm{yaw}})^2\}$ | $0.5$ |
| 竖直线速度 | $v_z^2$ | $-2.0$ |
| 横滚与俯仰角速度 | $\omega_{xy}^2$ | $-0.05$ |
| 机身姿态 | $\lvert g\rvert^2$ | $-0.2$ |
| 关节角加速度 | $\ddot\theta^2$ | $-2.5\times10^{-7}$ |
| 关节功率 | $\lvert\tau\rvert\lvert\dot\theta\rvert$ | $-2\times10^{-5}$ |
| 机身高度 | $(h^{\mathrm{des}}-h)^2$ | $-1.0$ |
| 足端离地高度 | $(p_{f,z,k}^{\mathrm{des}}-p_{f,z,k})^2\cdot v_{f,xy,k}$ | $-0.01$ |
| 动作变化率 | $(a_t-a_{t-1})^2$ | $-0.01$ |
| 动作平滑性 | $(a_t-2a_{t-1}+a_{t-2})^2$ | $-0.01$ |
| 功率分配 | $\operatorname{var}(\tau\cdot\dot\theta)^2$ | $-10^{-5}$ |

</div>

策略在各状态下执行动作所获得的总奖励为

$$
r_t(s_t,a_t)=\sum_i r_i w_i . \tag{4}
$$

其中 $i$ 为表 1 中各奖励项的索引。用于学习运动策略的复杂奖励函数通常含有降低电机功率的项，但仅降低总功率无法保证各电机负担均衡。长时间运行时，部分电机可能比其他电机更早过热。为此，我们加入功率分配奖励，惩罚各电机之间过大的功率方差，以减少实机运行中的电机过热现象。

**5）课程学习。** 我们采用受游戏关卡启发的课程设计 [12]，逐步增加地形难度。训练地形包括平滑地面、粗糙地面、离散化地形和楼梯，坡度在 $0^\circ$ 至 $22^\circ$ 之间分为 10 级。我们还发现，在低速行走时使用网格自适应课程 [23]，能让机器人转向更平稳，避免绊脚。

<a id="cenet"></a>

### 2.3　上下文辅助估计网络

第 2.2 节的策略需要机身线速度 $v_t$ 和上下文向量 $z_t$，两者都可以从本体感知中估计。以往研究将 $z_t$ 作为理解地形特性的隐变量 [20]、[21]、[23]。另有研究发现，用学习得到的网络估计 $v_t$，可以消除累积漂移，显著提高运动策略的鲁棒性 [24]。

受上述工作启发，我们发现，地形估计与机身状态估计之间的相互作用显著提高了机身状态的估计精度。我们提出上下文辅助估计网络（CENet）架构，联合学习机器人状态的显式估计和环境隐表示的推断。所提出的 CENet 具有两项优点。其一，共享编码器架构大幅简化了网络结构，并使网络在推理时同步运行。其二，编码器网络可以通过自编码机制联合学习机器人的正向和逆向动力学，从而提高估计精度。

<div class="paper-figure">

![CENet 共享编码器、机身速度估计分支和观测重建分支](DreamWaQ_figures/fig2.png)

**图 2**　CENet 由共享同一个编码器的机身速度估计模型和自编码器模型组成。我们训练共享编码器，使其能够对机身状态和上下文进行鲁棒的联合估计。

</div>

如图 2 所示，CENet 采用单编码器和多头解码器架构。编码器将 $o_t^H$ 编码为 $v_t$ 和 $z_t$。第一个输出头估计机身线速度 $v_t$，第二个输出头重建下一时刻的观测 $o_{t+1}$。自编码部分采用 $\beta$ 变分自编码器（$\beta$-VAE）[31]–[33]。CENet 的联合损失为

$$
\mathcal L_{\mathrm{CE}}=\mathcal L_{\mathrm{est}}+\mathcal L_{\mathrm{VAE}} . \tag{5}
$$

其中 $\mathcal L_{\mathrm{est}}$ 为机身线速度估计损失，$\mathcal L_{\mathrm{VAE}}$ 为变分自编码器损失。显式状态估计采用预测速度 $\tilde v_t$ 与仿真器提供的真值 $v_t$ 之间的均方误差（MSE）。

$$
\mathcal L_{\mathrm{est}}=\operatorname{MSE}(\tilde v_t,v_t) . \tag{6}
$$

标准的 $\beta$-VAE 损失包含重建损失与隐变量损失。前者用均方误差衡量，后者用 Kullback–Leibler 散度（KL 散度）[34] 衡量。

$$
\mathcal L_{\mathrm{VAE}}=
\operatorname{MSE}(\tilde o_{t+1},o_{t+1})
+\beta D_{\mathrm{KL}}\!\left(q(z_t\mid o_t^H)\,\Vert\,p(z_t)\right) . \tag{7}
$$

其中 $\tilde o_{t+1}$ 是重建的下一时刻观测，$q(z_t\mid o_t^H)$ 是给定历史观测后 $z_t$ 的后验分布，$p(z_t)$ 是上下文向量的高斯先验分布。由于所有观测都已归一化为零均值、单位方差，我们选择标准正态分布作为先验。

<a id="adaboot"></a>

此外，在策略网络训练期间，利用估计网络进行自举可能提高所学策略从仿真迁移到实机时的鲁棒性 [24]。然而，我们发现，由于学习初期噪声较大，自举也可能损害策略的性能。因此，我们提出一种自适应自举（AdaBoot）方法，在训练过程中自适应地调整自举概率。

AdaBoot 由 $m$ 个域随机化环境中回合回报的变异系数（CV）控制，即标准差与均值之比。其核心思想是，当 $m$ 个智能体回报的变异系数较小时，需要进行自举，使策略对不准确的估计更具鲁棒性。然而，当各智能体的回报呈现较大的变异系数，表明它们尚未充分学习时，则不应进行自举。我们将每次学习迭代的自举概率定义为

$$
p_{\mathrm{boot}}=1-\tanh\!\left(\operatorname{CV}(R)\right) . \tag{8}
$$

其中 $p_{\mathrm{boot}}\in[0,1]$ 为自举概率，$R$ 为由 $m$ 个域随机化环境的回合回报组成的 $m\times 1$ 向量。$\operatorname{CV}(\cdot)$ 和 $\tanh(\cdot)$ 分别表示变异系数和双曲正切运算。使用 $\tanh$ 是为了将 $\operatorname{CV}(R)$ 的上界平滑地限制为 1。

<a id="experiments"></a>

## 3　实验

### 3.1　对比方法

为了进行比较评估，我们对比了以下仅能获取本体感知信息的算法。

1. **Baseline** [12]。训练时不引入任何适应机制。
2. **AdaptationNet** [20]、[21]。采用教师–学生框架训练策略，用编码器隐式表示环境因素。策略网络由一维卷积神经网络（CNN）层和多层感知机（MLP）层组成。
3. **EstimatorNet** [24]。策略与估计网络同步训练，估计网络显式估计机身状态，不估计环境上下文。
4. **DreamWaQ w/o AdaBoot**。去掉自适应自举的 DreamWaQ。
5. **DreamWaQ w/ AdaBoot**。采用自适应自举的所提方法。

所有方法均采用第 2 节的课程策略和奖励函数。为公平比较，我们对所有方法采用相同的网络架构，并固定初始随机种子。所有网络的隐藏层均使用指数线性单元（ELU）[35] 作为激活函数。

### 3.2　仿真实验

我们基于文献 [12] 的开源实现，在 Isaac Gym 仿真器 [36] 中并行训练 4,096 个智能体。每个环境分别进行域随机化，参数范围见表 2。策略网络、价值网络和 CENet 同步训练 1,000 轮。所有方法都使用 PPO 训练策略，裁剪参数为 0.2，广义优势估计（GAE）参数为 0.95，折扣因子为 0.99。各网络均采用 Adam 优化器 [37]，学习率为 $10^{-3}$。

<div class="paper-table">

**表 2**　仿真中采用的域随机化范围。

| 参数 | 随机化范围 | 单位 |
|---|---|---|
| 负载 | $[-1,2]$ | kg |
| 比例增益 $K_p$ 缩放系数 | $[0.9,1.1]$ | N·m/rad |
| 微分增益 $K_d$ 缩放系数 | $[0.9,1.1]$ | N·m·s/rad |
| 电机输出强度缩放系数 | $[0.9,1.1]$ | N·m |
| 质心偏移 | $[-50,50]$ | mm |
| 摩擦系数 | $[0.2,1.25]$ | — |
| 系统延迟 | $[0.0,15.0]$ | ms |

</div>

训练使用一台配备 Intel Core i7-8700（3.20 GHz）、32 GB 内存和 NVIDIA RTX 3060 Ti 显卡的台式机。DreamWaQ 训练约 1 小时，生成的数据量相当于实机连续训练约 46 天。

<div class="paper-figure">

![宇树 A1 各运动策略的回合回报学习曲线](DreamWaQ_figures/fig3.png)

**图 3**　不同算法的学习曲线。图中结果由 10 个不同的随机种子得到。曲线和阴影区域分别表示这 10 个随机种子下奖励的均值和标准差。与文献 [12] 相同，Oracle 策略可获取机器人周围高程图的测量值。

</div>

图 3 比较了 DreamWaQ 与其他所有方法学习宇树 A1 机器人运动策略时的学习曲线。可以看到，尽管 EstimatorNet 的平均回合回报起初高于 AdaptationNet，但随着训练迭代次数增加，它遇到了更困难的地形，性能随之急剧下降。相比之下，DreamWaQ 的表现始终优于其他所有方法。此外，尽管 DreamWaQ 在行走时不使用外感知，其表现几乎与能够直接获取周围地形高程图的 Oracle 策略相当。

### 3.3　实机实验设置

我们在宇树 A1 [26] 上开展实机实验。所有估计与控制计算都在机器人背部的 Intel NUC 上运行，通过文献 [38] 提供的 PyBind 接口向机器人发送关节角指令。加装的机载计算机和电池共增加约 500 g 负载。推理时，策略与 CENet 以 50 Hz 同步运行。底层 PD 控制器以 200 Hz 跟踪期望关节角，比例增益 $K_p=28$，微分增益 $K_d=0.7$。

### 3.4　指令跟踪

为获得准确的真值，我们在 Gazebo 仿真中评估指令跟踪性能。每次实验持续 10 分钟，每隔 10 秒从 $[-1.0,1.0]$ 均匀采样一次随机指令。同一轮对比中，各控制器使用相同的随机种子生成指令。为检验可重复性，每个控制器用不同的随机种子运行 5 次。我们采用绝对跟踪误差（ATE）作为性能指标，并绘制了如图 4 所示的条形图。

<div class="paper-figure">

![前向速度、侧向速度和偏航角速度的绝对跟踪误差箱线图](DreamWaQ_figures/fig4.png)

**图 4**　指令跟踪误差箱线图。$v_x^e$ 和 $v_y^e$ 分别为前向和侧向速度跟踪误差，单位为 m/s。$\omega_z^e$ 为偏航角速度跟踪误差，单位为 rad/s。图中四颗星号表示相应测量结果的 $p$ 值小于 $10^{-4}$。

</div>

我们采用配对 $t$ 检验评估 DreamWaQ 相对于其他方法的性能提升是否显著。图 4 的结果表明，DreamWaQ 的表现始终优于各基线方法。此外，由于在训练中采用了基于统计量的自举策略，所提出的 AdaBoot 方法也显著提高了 DreamWaQ 的性能。

### 3.5　显式状态估计对比

我们在仿真中让机器人在楼梯环境中行走，以比较 CENet 和 EstimatorNet 的估计误差平方，如图 5 所示。在正常行走条件下，得益于 VAE 的自编码机制所实现的正向和逆向动力学学习，CENet 在平坦地形上的误差很小。

<div class="paper-figure">

![机器人在楼梯上绊脚前后的机身线速度估计误差](DreamWaQ_figures/fig5.png)

**图 5**　CENet 和 EstimatorNet 的估计误差。当机器人的脚被台阶绊住时，CENet 的优势尤为明显。

</div>

机器人下楼梯时绊脚，最能体现 CENet 的优势。此时 EstimatorNet 无法准确估计机身速度。严重时，不准确的估计可能导致灾难性故障。相比之下，CENet 能够准确估计机身速度，使机器人可以安全地爬楼梯。

我们推测，这可能得益于两个因素。第一，正向和逆向动力学的学习使机器人在各种地形上都能获得更准确的估计。第二，在 DreamWaQ 中，编码器同时接受预测地形特性的训练，因此能够隐式推理地形特性，这有助于为显式估计提供条件信息。

### 3.6　鲁棒性分析

在仿真中，我们每隔 1 秒沿机身坐标系的 $x$、$y$、$z$ 轴施加随机速度扰动，模拟来自不同方向的推搡，直至机器人摔倒。各轴的扰动速度从 $[-v_{\mathrm{push}}^{\max},v_{\mathrm{push}}^{\max}]$ 均匀采样，其中 $v_{\mathrm{push}}^{\max}\geq 0$ 为最大扰动速度。我们还测量了存活率，即在 30 分钟随机行走测试中，机器人的存活时间所占的百分比。鲁棒性测试结果汇总于表 3。

<div class="paper-table">

**表 3**　仿真鲁棒性测试。粗体表示该列的最佳结果。

| 方法 | 可承受的最大扰动速度（m/s） | 存活率（%） |
|---|---:|---:|
| Baseline | 0.511 ± 0.053 | 20.51 ± 6.44 |
| AdaptationNet | 0.714 ± 0.096 | 82.37 ± 2.49 |
| EstimatorNet | 0.871 ± 0.124 | 80.92 ± 5.73 |
| DreamWaQ w/o AdaBoot | 1.015 ± 0.121 | 90.71 ± 1.25 |
| DreamWaQ w/ AdaBoot | **1.121 ± 0.164** | **95.23 ± 1.61** |

</div>

对于所有方法，机器人摔倒大多发生在指令向量显著变化时，此时机器人需要迅速制动并改变运动。尽管如此，DreamWaQ 的鲁棒性显著优于所有其他方法，其较高的存活率和可承受的最大推搡速度从定量上验证了这一点。DreamWaQ 的鲁棒性源于准确估计与鲁棒策略学习之间的相互作用。此外，所提出的 AdaBoot 方法在不牺牲基本性能的情况下进一步提高了鲁棒性。

在真实环境中，DreamWaQ 的策略对非结构化地形具有鲁棒性。图 6 展示了机器人绊脚和打滑时的足部反射。机器人能够立即调整步态并稳定姿态。得益于鲁棒且准确的 CENet，机器人的机身速度估计没有出现问题，能够继续行走，性能也没有下降。

<div class="paper-figure">

![实机遇到台阶和不规则落脚点时的足端高度变化与恢复过程](DreamWaQ_figures/fig6.png)

**图 6**　在非结构化地形上，足部对（a）绊脚和（b）打滑所引起的不确定性的反射反应。实时实验视频可在[项目主页](https://sites.google.com/view/dreamwaq)查看。

</div>

如图 6（a）所示，机器人下楼和上楼时表现出不同的步态。下楼时，机器人倾向于倾斜机身，使其更靠近地面，并让前足与机身保持较远的距离。这是快速找到稳定落脚点的关键步态特征。上楼时，机器人则通过显著提高抬脚高度来调整步态。这样的步态对于足端在攀爬时安全越过台阶并找到稳定的落脚点是必要的。

此外，图 6（b）展示了机器人如何适应打滑。机器人可以立即检测到不规则的落脚点并调整步态。随后，机器人尝试恢复正常步态并继续行走。

### 3.7　长距离行走

为了展示 DreamWaQ 的鲁棒性，我们将机器人部署在两条具有挑战性的户外路线上。路线 A 位于校园内的一处庭院，其中有许多斜坡和可变形地面。路线 B 位于校园内的一座小山上，爬升高度可达 22 m。路线 A 和 B 的总长度分别为 430 m 和 465 m。两条路线的详情见图 7。我们使用安装在机器人顶部的实时动态差分 GPS（RTK–GPS）[39]，以 10 Hz 的频率测量机器人的轨迹。完整的实验视频请见[项目主页](https://sites.google.com/view/dreamwaq)。

<div class="paper-figure">

![庭院路线 A 与登山路线 B 的实景、行走轨迹和相对高程](DreamWaQ_figures/fig7.png)

**图 7**　用于测试 DreamWaQ 策略性能的户外行走轨迹由安装在机器人上的 RTK–GPS 记录。路线 A 包含庭院中的多种非结构化自然地形，路线 B 为登山步道。色条表示两条路线各自相对于起点的高程，单位为米。

</div>

**1）路线 A。** 在这条路线上，机器人面临着坡度各异的非结构化自然路面。机器人还遇到了困住其腿部的茂密植被。不过，机器人通过提高关节功率成功调整了速度，摆脱了困境。

这条路线最困难的路段是楼梯和受力后会变形的斜坡。凭借稳健的运动策略和准确的状态估计，机器人安全通过了这些路段。我们分别在地面干燥和雨后地面湿润的条件下测试。雨后下楼时，台阶表面容易打滑。在泥泞的斜坡上，足端也会更深地陷入地面。尽管如此，由 DreamWaQ 控制的机器人仍毫无困难地通过了湿滑地面。

**2）路线 B。** 机器人需要沿登山步道爬上一座小山，途中经过沥青路面、碎石路和斜坡。实验在夏季进行，电机升温很快，因此我们下达低速行走指令，以减小所需力矩。爬坡时，前腿电机尤其容易过热，电机会进入过热保护模式。尽管如此，借助 DreamWaQ，我们的机器人仍成功爬上了这座山，在 10 分钟内走完了 465 m 的路线并到达山顶。

<div class="paper-conclusion">

<a id="conclusion"></a>

## 4　结论

本文介绍了 DreamWaQ，这是一种鲁棒的四足运动框架，使四足机器人仅依靠本体感知就能通过非结构化地形。与现有基于学习的控制器相比，DreamWaQ 的性能有所提升。宇树 A1 机器人在山坡和非结构化庭院中行走了约 10 分钟，验证了 DreamWaQ 的鲁棒性。

DreamWaQ 的局限在于其适应机制，机器人必须先用腿碰到障碍物。应对台阶较高的楼梯等更复杂的结构是我们未来工作的一部分。这需要将外感知融入运动系统，以便在接触障碍物之前更好地规划步态。

</div>

<a id="refs"></a>

## 参考文献

<div class="paper-references">

[1] **ANYmal：高机动性动态四足机器人**。M. Hutter, C. Gehring, D. Jud, A. Lauber, C. D. Bellicoso, V. Tsounis, J. Hwangbo, K. Bodie, P. Fankhauser, M. Bloesch, et al., “ANYmal – A highly mobile and dynamic quadrupedal robot,” in Proc. IEEE/RSJ international Conference on Intelligent Robots and Systems (IROS), 2016, pp. 38–44.

[2] **Mini Cheetah：探索四足动态控制极限的平台**。B. Katz, J. Di Carlo, and S. Kim, “Mini cheetah: A platform for pushing the limits of dynamic quadruped control,” in Proc. IEEE International Conference on Robotics and Automation (ICRA), 2019, pp. 6295–6301.

[3] **KAIST HOUND 的设计：借助齿轮系的混合整数非线性优化实现快速高效运动的四足机器人平台**。Y.-H. Shin, S. Hong, S. Woo, J. Choe, H. Son, G. Kim, J.-H. Kim, K. Lee, J. Hwangbo, and H.-W. Park, “Design of KAIST HOUND, a quadruped robot platform for fast and efficient locomotion with mixed-integer nonlinear optimization of a gear train,” in Proc. International Conference on Robotics and Automation (ICRA), 2022, pp. 6614–6620.

[4] **现场作业中的 ANYmal：用四足机器人完成海上高压直流输电平台的工业巡检**。C. Gehring, P. Fankhauser, L. Isler, R. Diethelm, S. Bachmann, M. Potz, L. Gerstenberg, and M. Hutter, “ANYmal in the field: Solving industrial inspection of an offshore HVDC platform with a quadrupedal robot,” in Field and Service Robotics, G. Ishigami and K. Yoshida, Eds. Singapore: Springer, 2021, ch. 16, pp. 247–260.

[5] **DARPA 地下挑战赛中的 CERBERUS 系统**。M. Tranzatto, T. Miki, M. Dharmadhikari, L. Bernreiter, M. Kulkarni, F. Mascarich, O. Andersson, S. Khattak, M. Hutter, R. Siegwart, et al., “CERBERUS in the DARPA subterranean challenge,” Science Robotics, vol. 7, no. 66, p. eabp9742, 2022.

[6] **QR-SCAN：利用轻量级预计算轨迹为四足机器人探索扫描可通行区域**。E. M. Lee, D. Seo, J. Jeon, and H. Myung, “QR-SCAN: Traversable region scan for quadruped robot exploration using lightweight precomputed trajectory,” in Proc. 21st International Conference on Control, Automation and Systems (ICCAS), 2021, pp. 957–961.

[7] **STEP：基于预积分足端速度因子的足式机器人状态估计器**。Y. Kim, B. Yu, E. M. Lee, J.-H. Kim, H.-W. Park, and H. Myung, “STEP: State estimator for legged robots using a preintegrated foot velocity factor,” IEEE Robotics and Automation Letters, vol. 7, no. 2, pp. 4456–4463, 2022.

[8] **不稳定及湿滑地形上的足式机器人状态估计**。M. Bloesch, C. Gehring, P. Fankhauser, M. Hutter, M. A. Hoepflinger, and R. Siegwart, “State estimation for legged robots on unstable and slippery terrain,” in Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2013, pp. 6058–6064.

[9] **基于轨迹优化和分层全身控制的四足运动**。C. Gehring, C. D. Bellicoso, P. Fankhauser, S. Coros, and M. Hutter, “Quadrupedal locomotion using trajectory optimization and hierarchical whole body control,” in Proc. IEEE International Conference on Robotics and Automation (ICRA), 2017, pp. 4788–4794.

[10] **四足机器人的动态运动与全身控制**。C. D. Bellicoso, F. Jenelten, P. Fankhauser, C. Gehring, J. Hwangbo, and M. Hutter, “Dynamic locomotion and whole-body control for quadrupedal robots,” in Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2017, pp. 3359–3365.

[11] **TAMOLS：面向足式系统的地形感知运动优化**。F. Jenelten, R. Grandia, F. Farshidian, and M. Hutter, “TAMOLS: Terrain-aware motion optimization for legged systems,” IEEE Transactions on Robotics, 2022, doi:10.1109/TRO.2022.3186804.

[12] **利用大规模并行深度强化学习在几分钟内学会行走**。N. Rudin, D. Hoeller, P. Reist, and M. Hutter, “Learning to walk in minutes using massively parallel deep reinforcement learning,” in Proc. Conference on Robot Learning (CoRL), 2022, pp. 91–100.

[13] **学习四足机器人在野外的鲁棒感知运动**。T. Miki, J. Lee, J. Hwangbo, L. Wellhausen, V. Koltun, and M. Hutter, “Learning robust perceptive locomotion for quadrupedal robots in the wild,” Science Robotics, vol. 7, no. 62, p. eabk2822, 2022.

[14] **融合视觉与本体感知实现足式机器人导航**。Z. Fu, A. Kumar, A. Agarwal, H. Qi, J. Malik, and D. Pathak, “Coupling vision and proprioception for navigation of legged robots,” in Proc. IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2022, pp. 17273–17283.

[15] **视觉运动控制：借助视觉学习在复杂地形上行走**。W. Yu, D. Jain, A. Escontrela, A. Iscen, P. Xu, E. Coumans, S. Ha, J. Tan, and T. Zhang, “Visual-locomotion: Learning to walk on complex terrains with vision,” in Proc. Conference on Robot Learning (CoRL), 2021, pp. 1291–1302.

[16] **Patchwork：利用三维激光雷达的地面似然估计进行同心分区地面分割**。H. Lim, M. Oh, and H. Myung, “Patchwork: concentric zone-based region-wise ground segmentation with ground likelihood estimation using a 3D LiDAR sensor,” IEEE Robotics and Automation Letters, vol. 6, no. 4, pp. 6458–6465, 2021.

[17] **TRAVEL：基于三维激光雷达扫描的图表示分割可通行地面与地上物体**。M. Oh, E. Jung, H. Lim, W. Song, S. Hu, E. M. Lee, J. Park, J. Kim, J. Lee, and H. Myung, “TRAVEL: Traversable ground and above-ground object segmentation using graph representation of 3D LiDAR scans,” IEEE Robotics and Automation Letters, vol. 7, no. 3, pp. 7255–7262, 2022.

[18] **Patchwork++：利用三维点云解决局部欠分割问题的快速鲁棒地面分割方法**。S. Lee, H. Lim, and H. Myung, “Patchwork++: Fast and robust ground segmentation solving partial under-segmentation using 3D point cloud,” arXiv:2207.11919, 2022.

[19] **学习在困难地形上的四足运动**。J. Lee, J. Hwangbo, L. Wellhausen, V. Koltun, and M. Hutter, “Learning quadrupedal locomotion over challenging terrain,” Science Robotics, vol. 5, no. 47, p. eabc5986, 2020.

[20] **RMA：足式机器人的快速运动适应**。A. Kumar, Z. Fu, D. Pathak, and J. Malik, “RMA: Rapid motor adaptation for legged robots,” in Proc. Robotics: Science and Systems, 2021.

[21] **最小化能耗促使足式机器人涌现不同步态**。Z. Fu, A. Kumar, J. Malik, and D. Pathak, “Minimizing energy consumption leads to the emergence of gaits in legged robots,” in Proc. Conference on Robot Learning (CoRL), 2021, pp. 928–937.

[22] **用对抗运动先验替代复杂奖励函数**。A. Escontrela, X. B. Peng, W. Yu, T. Zhang, A. Iscen, K. Goldberg, and P. Abbeel, “Adversarial motion priors make good substitutes for complex reward functions,” arXiv:2203.15103, 2022.

[23] **通过强化学习实现快速运动**。G. B. Margolis, G. Yang, K. Paigwar, T. Chen, and P. Agrawal, “Rapid locomotion via reinforcement learning,” in Proc. Robotics: Science and Systems, 2022.

[24] **并行训练控制策略与状态估计器，实现动态且鲁棒的足式运动**。G. Ji, J. Mun, H. Kim, and J. Hwangbo, “Concurrent training of a control policy and a state estimator for dynamic and robust legged locomotion,” IEEE Robotics and Automation Letters, vol. 7, no. 2, pp. 4630–4637, 2022.

[25] **在强化学习中无需重建即可学习不变表示**。A. Zhang, R. McAllister, R. Calandra, Y. Gal, and S. Levine, “Learning invariant representations for reinforcement learning without reconstruction,” in Proc. International Conference on Learning Representations (ICLR), 2021.

[26] **宇树 A1 四足机器人**。“Unitree A1,” accessed on 2022.08.24. [Online]. Available: <https://m.unitree.com/products/a1>

[27] **通过“作弊”学习**。D. Chen, B. Zhou, V. Koltun, and P. Krähenbühl, “Learning by cheating,” in Proc. Conference on Robot Learning (CoRL), 2020, pp. 66–75.

[28] **面向基于图像的机器人学习的非对称 Actor–Critic 方法**。L. Pinto, M. Andrychowicz, P. Welinder, W. Zaremba, and P. Abbeel, “Asymmetric actor critic for image-based robot learning,” in Proc. Robotics: Science and Systems, 2018.

[29] **近端策略优化算法**。J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov, “Proximal policy optimization algorithms,” arXiv:1707.06347, 2017.

[30] **学习足式机器人的敏捷动态运动技能**。J. Hwangbo, J. Lee, A. Dosovitskiy, D. Bellicoso, V. Tsounis, V. Koltun, and M. Hutter, “Learning agile and dynamic motor skills for legged robots,” Science Robotics, vol. 4, no. 26, p. eaau5872, 2019.

[31] **自编码变分贝叶斯**。D. P. Kingma and M. Welling, “Auto-encoding variational Bayes,” arXiv:1312.6114, 2013.

[32] **β-VAE：在受约束的变分框架中学习基本视觉概念**。I. Higgins, L. Matthey, A. Pal, C. Burgess, X. Glorot, M. Botvinick, S. Mohamed, and A. Lerchner, “β – VAE: Learning basic visual concepts with a constrained variational framework,” in Proc. International Conference on Learning Representations (ICLR), 2017.

[33] **理解 β-VAE 中的表示解耦**。C. P. Burgess, I. Higgins, A. Pal, L. Matthey, N. Watters, G. Desjardins, and A. Lerchner, “Understanding disentangling in β – VAE,” Advances in Neural Information Processing (NeurIPS) Workshop on Learning Disentangled Representations, 2017.

[34] **论信息与充分性**。S. Kullback and R. A. Leibler, “On information and sufficiency,” The Annals of Mathematical Statistics, vol. 22, no. 1, pp. 79–86, 1951.

[35] **利用指数线性单元快速、准确地训练深度网络**。D.-A. Clevert, T. Unterthiner, and S. Hochreiter, “Fast and accurate deep network learning by exponential linear units (ELUs),” in Proc. International Conference on Learning Representations (ICLR), 2016.

[36] **Isaac Gym：面向机器人学习的高性能 GPU 物理仿真**。V. Makoviychuk, L. Wawrzyniak, Y. Guo, M. Lu, K. Storey, M. Macklin, D. Hoeller, N. Rudin, A. Allshire, A. Handa, et al., “Isaac Gym: High performance GPU-based physics simulation for robot learning,” Advances in Neural Information Processing Systems, Track on Datasets and Benchmarks, 2021.

[37] **Adam：一种随机优化方法**。D. P. Kingma and J. Ba, “Adam: A method for stochastic optimization,” in Proc. International Conference on Learning Representations (ICLR), 2015.

[38] **通过模仿动物学习敏捷的机器人运动技能**。X. B. Peng, E. Coumans, T. Zhang, T.-W. E. Lee, J. Tan, and S. Levine, “Learning agile robotic locomotion skills by imitating animals,” in Robotics: Science and Systems, 07 2020.

[39] **H-RTK F9P 螺旋天线 GPS 定位设备**。“H-RTK F9P Helical GPS,” accessed on 2022.09.02. [Online]. Available: <http://www.holybro.com/product/h-rtk-f9p/>

</div>
