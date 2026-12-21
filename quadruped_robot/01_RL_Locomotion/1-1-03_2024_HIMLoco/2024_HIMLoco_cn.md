<link rel="stylesheet" href="pdf.css" media="print">

# 混合内模：利用仿真中的机器人响应学习敏捷足式运动

<div class="paper-meta">

Junfeng Long¹\*，Zirui Wang¹˒²\*，Quanyi Li¹，Jiawei Gao¹˒³，Liu Cao¹˒³，Jiangmiao Pang¹（通信作者）  
¹ 上海人工智能实验室 OpenRobotLab　² 浙江大学　³ 清华大学　\* 同等贡献  

arXiv:2312.11460v3 [cs.RO]，2024 年 1 月 2 日

[项目主页与演示视频：https://junfeng-long.github.io/HIMLoco/](https://junfeng-long.github.io/HIMLoco/)

</div>

<div class="paper-figure">

![最少传感器配置与四类运动场景](HIMLoco_figures/fig1.png)

**图 1**　我们的运动策略能够驱动机器人在任意扰动下行走于任意地形。关键在于利用机器人的响应来间接估计环境动力学。

</div>

<a id="abstract"></a>

## 摘要

鲁棒的运动控制依赖于准确的状态估计。然而，大多数足式机器人的传感器只能提供部分且带有噪声的观测，这使得状态估计极具挑战性，尤其是对地面摩擦和高程图等外部状态的估计。受经典内模控制原理的启发，我们将这些外部状态视为扰动，并提出混合内模（Hybrid Internal Model，HIM），根据机器人的响应来估计这些扰动。

我们将这一响应称为混合内部嵌入。它包含机器人的显式速度和隐式稳定性表示，分别对应运动任务的两个主要目标，即显式地跟踪速度和隐式地维持稳定性。机器人的后继状态中自然包含这一响应，因此我们利用对比学习优化该嵌入，使其接近机器人的后继状态。

HIM 具有以下几项优势。它只需要机器人的本体感知信息作为观测，即来自关节编码器和惯性测量单元（IMU）的信息。它创新性地使仿真参考策略与实机策略的观测保持一致，避免了模仿学习中的信息损失。它利用批次级信息，对噪声具有更强的鲁棒性，并保持较高的样本效率。只需在一块 RTX 4090 上训练 1 小时，就能使四足机器人在任意扰动下穿越任意地形。大量实机实验展示了它的敏捷性，即使在高难度任务和训练过程中从未出现过的情况下也是如此，体现了出色的开放世界泛化能力。

<a id="intro"></a>

## 1　引言

近年来，基于学习的四足运动控制取得了显著进展（Hwangbo 等，2019；Peng 等，2020；Yang 等，2020；Xie 等，2021；Imai 等，2022；Yu 等，2021；Yang 等，2022；Margolis 等，2022；Rudin 等，2022；Agrawal 等，2022；Yang 等，2023b；Margolis 与 Agrawal，2023；Yang 等，2023b）。无论在野外（Lee 等，2020；Miki 等，2022b），还是在低成本硬件平台上（Kumar 等，2021；Wu 等，2022），学习方法都表现出超越传统控制方法的敏捷性。借助大量多样化的仿真数据，训练所得控制器可以直接驱动实机，任务也从基本移动扩展到操作（Fu 等，2022；Ji 等，2023；Cheng 等，2023）和跑酷（Yang 等，2023a；Zhuang 等，2023；Caluwaerts 等，2023）。

为了实现高度敏捷的运动，必须为四足机器人提供准确且完整的外部状态（Hartley 等，2018）。然而，大多数机载传感器对机器人自身和周围环境只能提供部分且带有噪声的观测，阻碍了鲁棒机器人系统的发展。为解决这一问题，近期基于学习的方法通常采用两阶段训练策略。首先，在仿真器中训练能够获取地面摩擦、高程图等外部状态的参考策略（Oracle），并通过域随机化增强其在不同地形条件下的泛化能力。随后，通过模仿将该策略中的知识迁移到另一个策略中。在这一阶段，外部状态不再可用（Miki 等，2022a），或由其他信息推断得到（Kumar 等，2021）。

尽管基于这一策略的方法取得了可喜的结果，但其性能仍受到两方面的限制。（1）域随机化虽有利于从仿真到实机的迁移（sim2real），但引入的噪声限制了模型的进一步优化，尤其是在直接学习回归环境参数的绝对值时。（2）这种两阶段训练范式使训练过程复杂化，而且无论采用模仿学习（Miki 等，2022a）还是适应方法（Kumar 等，2021），都不可避免地会在模仿阶段造成信息损失。此外，某些方案还需要额外的外感知传感器，如相机（Agarwal 等，2023）或激光雷达（Rudin 等，2022），而不同机器人平台上的传感器配置各不相同。因此，训练并部署适用于各种平台的策略具有挑战性。

本文提出一种在整个训练过程中策略网络都无需访问任何外部状态的方法。具体而言，我们将这一方法称为混合内模（HIM），它将高程图和地面摩擦等所有外部状态视为系统扰动。经典内模控制（Internal Model Control，IMC）通过模拟系统响应来估计扰动（Rivera 等，1986）。受此启发，我们尝试根据仿真中机器人的响应来估计这些系统扰动。我们将以速度和稳定性为特征的响应称为混合内部嵌入，并从一系列历史观测中提取这一嵌入。考虑到机器人的后继状态自然包含这一响应，我们通过对比学习优化混合内部嵌入，拉近该嵌入与未来状态之间的距离。

我们使用近端策略优化（PPO）训练策略网络，将部分观测和混合内部嵌入一同输入该网络。在每次 PPO 迭代中，我们都通过混合内模优化（Hybrid Internal Optimization，HIO）优化这一嵌入，使策略能够隐式推断并区分来自外部环境的扰动。因此，策略能够部署在多种真实环境中。此外，对比学习使策略对噪声更具鲁棒性，批次级信息进一步提高了样本效率。另一方面，我们的方法是轻量级的，适用于所有能够通过 IMU 和关节传感器提供基本本体感知信息的足式机器人平台。

我们在 Isaac Gym（Makoviychuk 等，2021）中训练，并将策略部署在宇树 Aliengo、A1 和 Go1 机器人上。我们精心设计了基准和指标，在仿真和真实环境中评估方法的性能并开展消融实验。实验表明，HIM 仅需最少的传感器，即关节编码器和 IMU，就能驱动机器人在任意扰动下穿越任意地形。策略仅需 2 亿个样本即可收敛，在一块 RTX 4090 GPU 上仅需训练 1 小时即可部署。我们还观察到，该方法在长楼梯等高难度任务以及组合地形、可变形斜坡等训练过程中从未出现过的情况下表现出色，体现了优异的开放世界泛化能力。我们希望这一简单高效的方法能为研究界带来新的启发。

<a id="related"></a>

## 2　相关工作

<div class="paper-table table-1">

**表 1**　我们的方法与以往方法的比较。“当前环境参数”包括当前帧的高程图、摩擦系数和恢复系数等。Teacher–Student 指 Miki 等（2022a），MONO 指 Agarwal 等（2023），AMP 为对抗运动先验（Wu 等，2022；Escontrela 等，2022），RMA 为快速运动适应（Kumar 等，2021）。

| 方法 | 表示对象 | 外部传感器 | 模仿目标 | 参考数据集 | 样本数（百万） |
|---|---|---|---|---|---:|
| Teacher–Student | 当前环境参数 | 激光雷达 | 行为 | — | 未知 |
| MONO | 当前环境参数 | 深度相机 | 行为 | — | 未知 |
| AMP | 当前环境参数 | — | 行为 | 需要 | 600 |
| RMA | 当前环境参数 | — | 隐表示 | — | 1,280 |
| 本文 | 仿真中的机器人响应 | — | — | — | **200** |

</div>

足式机器人长期依靠传统控制方法获得稳定性和鲁棒性，其中许多控制器基于显式模型设计（Bosworth 等，2015；Xiang 等，2010；Yin 等，2007；Sreenath 等，2011；Hutter 等，2016；Bledt 等，2018）。当物理条件从冰面变为崎岖路面或可变形材料时，这类控制器很难适应。物理仿真器的发展（Todorov 等，2012；Panerati 等，2021），尤其是支持大规模并行仿真的 Isaac Gym（Makoviychuk 等，2021）的出现，使深度强化学习（DRL）在足式运动中展现出良好的应用潜力。研究者可以在仿真中训练控制器适应动力学变化，再部署到实机（Tan 等，2018；Lee 等，2020；Kumar 等，2021；Fu 等，2021；Rudin 等，2022）。

尽管从仿真到实机的迁移框架具有诸多优点，仿真与实机之间仍存在两方面的差距。多数实机无法直接获取高程图、接触力等外部状态，实际观测也总有噪声。以往工作通过模仿学习弥补环境信息缺失，主要分为适应框架（Kumar 等，2021；Agrawal 等，2022；Margolis 与 Agrawal，2023）和教师–学生框架（Lee 等，2020；Chen 等，2019；Margolis 等，2022；Wu 等，2022）。这些方法缓解了迁移问题，但与参考策略相比，可部署策略的性能仍大幅下降。

与此同时，另一类方法通过引入动力学学习来改进足式运动。DayDreamer（Wu 等，2023）遵循基于模型的强化学习（MBRL）框架，使用学习得到的“世界模型”合成无限多的交互。DreamWaQ（Nahrendra 等，2023）利用通过变分自编码器（VAE）学习到的表示来提高足式运动性能。这些方法的共同之处是采用回归目标来学习模型或表示，这要求神经网络完全拟合目标。然而，由于域随机化带来的不确定性，网络倾向于拟合随机噪声，最终导致表示坍塌。

我们的方法也可归入这一类，但与上述工作的一个显著区别在于，我们既不采用计算开销高昂的 MBRL 框架，也不使用可能导致表示坍塌的回归目标作为辅助损失。相反，我们遵循 IMC 原理，采用基于原型的对比学习（Caron 等，2020；Yarats 等，2021；Deng 等，2022）作为辅助损失。这只要求编码器根据历史观测辨别当前情形与其他情形有何不同。这样可以更充分地利用样本，而由样本驱动的正则化带来了更好的鲁棒性（LeCun，2022）。

<a id="method"></a>

## 3　方法

我们的混合内模（HIM）能够高效地训练出一种策略，既有助于从仿真迁移到实机，又显著提高了机器人的敏捷性。该方法受经典内模控制原理启发，在基于学习的框架中实现。下面我们先介绍框架概况，再详细说明各部分。

### 3.1　框架概览

为了控制足式机器人，算法需要根据机器人的本体感知信息，确定各执行器应如何运动才能达到期望速度。我们遵循 Rudin 等（2022）的范式，将足式运动任务建模为序贯决策问题。整个框架如图 2 所示。优化过程包括两个阶段，即训练混合内模的混合内模优化（HIO）和优化策略网络的近端策略优化（PPO）。在每次迭代中，我们先更新 HIM 的参数，随后冻结这些参数，再优化 Actor 和 Critic 模块。

<div class="paper-figure">

![混合内模训练框架](HIMLoco_figures/fig2.png)

**图 2**　我们的框架概览。策略网络接收部分观测和混合内部嵌入。通过对比学习优化混合内部嵌入，使其接近机器人的后继状态。整个框架采用 HIO 和 PPO 交替优化。

</div>

**状态空间。** 策略的部分观测 $o_t^a$ 包括期望速度、本体感知和上一时刻的动作 $a_{t-1}$。指令 $c_t=[v_x^c,v_y^c,\omega_{\rm yaw}^c]$ 分别给出纵向、横向线速度和偏航角速度。关节编码器提供关节位置 $\theta_t$ 与关节速度 $\dot\theta_t$，IMU 提供机身角速度 $\omega_t$ 和机体坐标系中的重力方向 $g_t$。训练时，价值网络还可读取特权信息，以便更准确地估计状态价值。其输入 $o_t^c$ 在 $o_t^a$ 的基础上增加了当前外力 $f_t$ 和周围地面高度 $h_t$。

**动作空间。** 每个执行器的动作表示目标关节位置相对于标称位置 $\theta_0$ 的偏移。为减小网络输出带来的不稳定性，用系数 $k\leq 1$ 缩放策略输出 $a_t$，得到 $\theta_{\rm target}=\theta_0+ka_t$。动作空间 $A$ 的维数等于执行器数。以宇树 A1 和 ANYmal 为例，每条腿有 3 个执行器，共 12 维动作。

**奖励函数。** 采用 Rudin 等（2022）和 Agarwal 等（2023）的奖励函数及默认权重，各项定义见[附录 A.1](#rewards)。

### 3.2　混合内模

经典内模控制（IMC）理论（Rivera 等，1986）指出，无需直接对扰动建模也能实现鲁棒控制。如图 3（a）所示，IMC 利用内模模拟系统响应，进而估计系统扰动，提高闭环稳定性。内模越准确，控制的鲁棒性就越强。

<div class="paper-figure">

![经典内模控制与混合内模的闭环结构](HIMLoco_figures/fig3.png)

**图 3**　（a）内模控制（IMC）与（b）我们的实现。

</div>

在足式运动中，高程图、地面摩擦和地面恢复系数等外部环境动力学因素是系统的扰动。然而，要准确估计它们极具挑战性。受 IMC 启发，我们提出一种可行的替代方案，即用模型估计机器人的响应。如前所述，机器人在运动时会显式地接收到期望速度。同时，它还隐式地接收到维持稳定性的指令。为此，我们引入混合内模，同时估计显式速度和另一种隐式响应。将这些估计值与机器人的观测一同输入策略网络，便构成了一个完整的闭环控制系统。该框架如图 3（b）所示。

具体而言，HIM 从连续历史观测 $o^a_{t-H:t}$ 提取混合内部嵌入 $(\hat v_t,\hat l_t)$，分别表示估计速度和隐式响应，默认 $H=5$。提取器是一个三层多层感知机（MLP），各隐藏层的宽度依次为 512、256、128。策略根据该嵌入与当前观测 $o_t^a$ 输出动作。

### 3.3　混合内模优化

对于内部嵌入 $(\hat v_t,\hat l_t)$，最关键的问题是如何对其进行优化，以模拟机器人的响应。这一响应自然包含在机器人的后继状态 $o^a_{t+1}$ 中。根据 IMC 原理，给定 $o^a_{t-H:t}$，我们可以直接估计 $o^a_{t+1}$。然而，机器人状态的维数很高，仿真与现实之间又存在差异，因此直接估计颇具挑战性。另一种做法是，考虑到我们在仿真环境中训练该框架，可以直接利用真值学习回归显式速度 $\hat v_t$。对于隐式响应 $\hat l_t$，我们提出在潜空间 $\mathcal Z\subset\mathbb R^{16}$ 中对其建模，并通过对比学习进行优化，使其接近后继状态。

在实际训练中，我们在每次迭代时收集各环境的轨迹，组成一个批次。若 $o^a_{t+1}$ 和 $o^a_{t-H:t}$ 属于同一条轨迹，则二者构成正样本对，否则构成负样本对。我们采用类似于 SwAV（Caron 等，2020）的交换分配任务来优化这些样本对。给定从展开轨迹中采样的一系列本体观测，我们将一次状态转移得到的后继观测 $o^a_{t+1}$ 作为目标向量，将拼接后的历史观测 $o^a_{t-H:t}$ 作为源向量。我们确保各时间步的数据增强保持一致。

将源向量和目标向量分别输入源编码器和目标编码器，得到潜在特征 $l_t^{\rm source}$ 和 $l_t^{\rm target}$，再通过 $L_2$ 归一化将它们映射到高维空间的单位球面上。为根据 $l_t^{\rm source}$ 和 $l_t^{\rm target}$ 预测簇分配概率 $p_t^{\rm source}$ 和 $p_t^{\rm target}$，我们首先对原型进行 $L_2$ 归一化，得到归一化矩阵 $E=\{\bar e_1,\ldots,\bar e_K\}$，然后对源向量或目标向量与所有原型的点积应用 softmax 函数。

$$
p_t^{\rm source}=\frac{\exp\!\left(\frac{1}{\tau}{l_t^{\rm source}}^\top e_k\right)}{\sum_{k^\prime}\exp\!\left(\frac{1}{\tau}{l_t^{\rm source}}^\top e_{k^\prime}\right)},
\qquad p_t^{\rm target}=\frac{\exp\!\left(\frac{1}{\tau}{l_t^{\rm target}}^\top e_k\right)}{\sum_{k^\prime}\exp\!\left(\frac{1}{\tau}{l_t^{\rm target}}^\top e_{k^\prime}\right)} .
\tag{1}
$$

其中，$p_t^{\rm source}$ 和 $p_t^{\rm target}$ 是历史观测 $o^a_{t-H:t}$ 映射到索引为 $k$ 的各个簇的预测概率，$\tau$ 为温度参数。

为得到上述预测概率对应的目标 $(q_1^{\rm source},\ldots,q_K^{\rm source})$ 和 $(q_1^{\rm target},\ldots,q_K^{\rm target})$，同时避免平凡解，我们对两个编码器都应用 Sinkhorn–Knopp 算法（Cuturi，2013）。得到簇分配的预测值和目标值后，表示学习的目标就是最大化预测准确率。

$$
J^{\rm SwAV}=-\frac{1}{2H}\sum_{t=1}^{H}
\left(q_t^{\rm source}\log p_t^{\rm target}
+q_t^{\rm target}\log p_t^{\rm source}\right). \tag{2}
$$

<div class="paper-figure">

![对比学习与回归学习的地形潜空间](HIMLoco_figures/fig4.png)

**图 4**　（a）我们的混合内模与（b）Nahrendra 等（2023）所用方法的潜空间可视化。

</div>

**分析。** 我们的方法能够最大化历史观测与下一时刻观测之间的潜在特征相似度，无需回归即可对外部状态进行隐式建模。利用批次级信息，即不同类型地形所具有的不同环境属性，还可以提高运动策略的性能。我们对本方法和回归方法（Nahrendra 等，2023）输出的隐表示进行 t-SNE 降维（Van der Maaten 与 Hinton，2008）。可视化结果表明，我们的混合内模对环境的编码具有更好的可分性。这意味着我们的方法保留了更多有价值的环境信息，因而能更好地识别机器人所处的地形类型。

### 3.4　训练细节

**仿真设置。** 我们使用 Isaac Gym（Rudin 等，2022），设置 4,096 个并行环境，每次轨迹展开（rollout）的长度为 100 个时间步。训练过程需要 1,000 次展开，在 NVIDIA RTX 4090 上实际耗时 1 小时。不过，性能会持续提升，直至展开次数达到 2,000 次。

**动力学随机化。** 每个回合都随机设置机身与连杆质量、质心位置、机身负载、地面摩擦与恢复系数、电机输出能力、关节级 PD 增益、系统延迟、外力及初始关节位置，以提高鲁棒性并促进实机迁移。各项范围见附录 A.2。

**课程训练。** 参考 Rudin 等（2022）和 Wu 等（2022），我们建立由 200 块地形组成的高度场，按 $20\times10$ 排列。每块地形为 $10\,\mathrm m\times10\,\mathrm m$，同一行采用同类地形，难度逐级增加（附录 A.3）。起初，机器人分布在不同类型地形的最低难度上。线速度跟踪奖励达到 80% 时提高难度；若一个回合内走过的距离不足地形长度的一半，则降低难度。

我们使用简单的指令课程，帮助机器人由易到难地学习。在楼梯和离散障碍上，纵向、横向速度均从 $[-1,1]$ m/s 采样，偏航角速度从 $[-2,2]$ rad/s 采样。在斜坡和粗糙斜坡上，纵向速度范围扩大到 $[-3,3]$ m/s，偏航角速度扩大到 $[-3,3]$ rad/s。每台机器人独立均匀采样，每 25 个时间步更新一次指令。

<a id="experiments"></a>

## 4　实验

本节中，我们在仿真和真实环境中评估所提方法的性能，并开展消融实验。演示视频见[项目主页](https://junfeng-long.github.io/HIMLoco/)。有关实验设置、基线方法和超参数的补充说明见附录。

### 4.1　评估设置

**对比方法。** 我们将所提方法与以下方法进行比较。

- **基线（Baseline）。** 保留源编码器，直接用 PPO 优化，取消 HIM 训练。
- **无速度输入。** 将策略接收的估计速度置零。
- **无速度损失。** 移除速度估计任务。
- **无隐表示输入。** 将输入策略的内部隐表示置零。
- **无隐表示损失。** 移除内部隐表示估计任务。
- **回归（Regression）。** 改用回归方法优化混合内模。
- **全信息参考策略（Oracle）。** 使用完整观测的历史序列训练策略。
- **RMA。** 快速运动适应（Kumar 等，2021）。
- **MoB。** *Walk These Ways* 的多行为控制（Margolis 与 Agrawal，2023）。
- **内置 MPC。** 仅在实机实验中比较机载模型预测控制器。

**实机实验设置。** 我们将策略部署在宇树 A1、Go1 和 Aliengo 上。策略以 50 Hz 运行，PD 控制器以 500 Hz 跟踪目标。A1 和 Go1 采用 $k_p=30.0$、$k_d=0.75$，Aliengo 采用 $k_p=40.0$、$k_d=2.0$。我们在真实环境中通过鲁棒性测试比较各方法，共设置 3 类基准和 8 项任务，详情见附录 B.1。

**仿真实验设置。** 在仿真中，我们根据跟踪误差比较各方法。线速度误差为 $\lVert v_{xy}-v_{xy}^{\rm target}\rVert_2$，偏航角速度误差为 $\lVert\omega_{\rm yaw}-\omega_{\rm yaw}^{\rm target}\rVert_2$。我们在不同地形条件和运动范围下测试跟踪性能。详细说明见附录 B.2。

### 4.2　主要结果

<div class="paper-table table-2">

**表 2**　实机基准上的平均表现，每项 20 次试验，数值越大越好。± 表示 95% 置信区间，粗体为各行最佳值。

| 基准 | 任务（平台） | 指标 | 本文 | RMA | MoB | 内置 MPC |
|---|---|---|---:|---:|---:|---:|
| 楼梯 | 短楼梯（A1） | 成功率（%） | **100** | 60 | 0 | 0 |
| 楼梯 | 长楼梯（Aliengo） | 连续登阶数 | **176.5 ± 7.81** | 75.35 ± 19.98 | 0.0 ± 0.0 | 0.0 ± 0.0 |
| 未见地形 | 组合地形（Aliengo） | 成功率（%） | **85** | 45 | 0 | 0 |
| 未见地形 | 可变形斜坡（A1） | 成功率（%） | **55** | 10 | 0 | 0 |
| 抗扰 | 拖拽障碍物（A1） | 最大质量（kg） | **10** | **10** | 7 | 3 |
| 抗扰 | 竖直撞击（A1） | 最大质量（kg） | **8** | 7.5 | 7 | 5 |
| 抗扰 | 负载行走（A1） | 最大质量（kg） | **8** | 7 | 4 | 7 |
| 抗扰 | 踏空落地（Aliengo） | 成功率（%） | **100** | 0 | 0 | 0 |

</div>

**实机结果。** 在实机基准上，我们将所提方法与 RMA（Kumar 等，2021）、MoB（Margolis 与 Agrawal，2023）和内置 MPC 进行比较。表 2 的结果显示，我们的方法在所有任务中都优于其他方法，并保持了更自然的步态。这证明我们的方法能够很好地继承仿真中的策略，并且易于部署到真实环境中。我们还观察到，我们的方法在长楼梯等高难度任务以及组合地形、可变形斜坡等训练过程中从未出现过的情况下表现出色，体现出优异的开放世界泛化能力。

**仿真结果。** 在仿真基准上，我们使用宇树 Aliengo，将所提方法与基线、回归方法、RMA（Kumar 等，2021）和 MoB（Margolis 与 Agrawal，2023）进行比较。表 3 的结果显示，我们的方法在几乎所有任务中都优于其他方法。与其他方法相比，我们的方法取得了更大的性能提升，并且显著优于回归方法。此外，在简单地形上，我们的方法在 66.67% 的速度范围内也表现得更好。

<div class="paper-table table-3">

**表 3**　仿真中 $4096\times5$ 次试验的平均跟踪误差（↓）。最佳结果以粗体标出。

| 地形类型 | 速度类型 | 范围 | 本文 | 回归 | RMA | 基线 | MoB（小跑） |
|---|---|---|---:|---:|---:|---:|---:|
| 斜坡 | 线速度 | [−1, 1] m/s | 0.073 | **0.071** | 0.158 | 0.271 | 0.103 |
| 斜坡 | 线速度 | [−2, 2] m/s | **0.075** | 0.077 | 0.270 | 0.305 | 0.126 |
| 斜坡 | 角速度 | [−1, 1] rad/s | 0.084 | 0.086 | 0.091 | 0.164 | **0.081** |
| 斜坡 | 角速度 | [−2, 2] rad/s | 0.124 | 0.130 | 0.134 | 0.202 | **0.114** |
| 斜坡 | 联合 | [−1, 1] m/s | 0.078 | 0.075 | 0.155 | 0.207 | **0.069** |
| 斜坡 | 联合 | [−1, 1] rad/s | **0.047** | 0.050 | 0.074 | 0.143 | 0.052 |
| 斜坡 | 联合 | [−2, 2] m/s | **0.094** | 0.107 | 0.203 | 0.224 | 0.103 |
| 斜坡 | 联合 | [−2, 2] rad/s | **0.067** | 0.071 | 0.102 | 0.157 | 0.069 |
| 粗糙斜坡 | 线速度 | [−1, 1] m/s | **0.086** | 0.091 | 0.201 | 0.287 | 0.105 |
| 粗糙斜坡 | 线速度 | [−2, 2] m/s | **0.085** | 0.088 | 0.294 | 0.331 | 0.124 |
| 粗糙斜坡 | 角速度 | [−1, 1] rad/s | **0.097** | 0.108 | 0.142 | 0.160 | 0.119 |
| 粗糙斜坡 | 角速度 | [−2, 2] rad/s | 0.143 | 0.150 | 0.147 | 0.187 | **0.135** |
| 粗糙斜坡 | 联合 | [−1, 1] m/s | **0.088** | 0.095 | 0.167 | 0.220 | 0.147 |
| 粗糙斜坡 | 联合 | [−1, 1] rad/s | **0.054** | 0.070 | 0.086 | 0.169 | 0.092 |
| 粗糙斜坡 | 联合 | [−2, 2] m/s | **0.103** | 0.137 | 0.221 | 0.284 | 0.195 |
| 粗糙斜坡 | 联合 | [−2, 2] rad/s | **0.076** | 0.096 | 0.117 | 0.201 | 0.114 |
| 楼梯 | 线速度 | [−1, 1] m/s | **0.147** | 0.194 | 0.306 | 0.377 | 1.108 |
| 楼梯 | 角速度 | [−1, 1] rad/s | **0.087** | 0.101 | 0.241 | 0.370 | 0.930 |
| 楼梯 | 联合 | [−1, 1] m/s | **0.135** | 0.217 | 0.337 | 0.405 | 1.270 |
| 楼梯 | 联合 | [−1, 1] rad/s | **0.096** | 0.154 | 0.201 | 0.289 | 0.992 |
| 离散障碍 | 线速度 | [−1, 1] m/s | **0.125** | 0.182 | 0.311 | 0.279 | 0.973 |
| 离散障碍 | 角速度 | [−1, 1] rad/s | **0.083** | 0.097 | 0.175 | 0.253 | 0.841 |
| 离散障碍 | 联合 | [−1, 1] m/s | **0.125** | 0.206 | 0.305 | 0.374 | 1.254 |
| 离散障碍 | 联合 | [−1, 1] rad/s | **0.075** | 0.133 | 0.177 | 0.246 | 0.976 |

</div>

### 4.3　消融实验

**仿真消融实验。** 我们主要使用 Aliengo 在仿真中进行消融实验。评价指标包括归一化线速度跟踪得分、归一化角速度跟踪得分和最高可达地形等级。任务和指令采样见第 3.4 节。地形等级的定义见附录 A.3。地形包括粗糙平地、金字塔斜坡、粗糙金字塔斜坡、波浪地形、楼梯和带离散障碍物的平地，相应比例为 $[0.1,0.2,0.6,0.1]$。归一化线速度跟踪得分（NLTS）和归一化角速度跟踪得分（NATS）定义如下。

$$
\mathrm{NLTS}=\exp\!\left(-\frac{\lVert v_{xy}-v_{xy}^{\rm target}\rVert_2^2}{0.25}\right),\qquad
\mathrm{NATS}=\exp\!\left(-\frac{\lVert\omega_{\rm yaw}-\omega_{\rm yaw}^{\rm target}\rVert_2^2}{0.25}\right).
$$

<div class="paper-figure">

![三项仿真消融指标的学习曲线](HIMLoco_figures/fig5.png)

**图 5**　Isaac Gym 中的消融实验学习曲线。（a）归一化线速度跟踪得分，（b）归一化角速度跟踪得分，（c）最高可达地形等级。

</div>

实验结果如图 5 所示。图中的曲线是对 10 个随机种子的结果取平均得到的，阴影区域表示不同随机种子之间的标准差。尽管我们的方法不需要地形信息，但其结果与 Oracle 策略最为接近。我们还得出以下结论。

1. 在我们的混合内模中，内部嵌入和速度估计都能提升策略的性能。缺少其中任何一项都可能导致性能下降。
2. 我们的混合内模优化方法优于回归方法。这证明我们的方法可以利用批次级信息，更好地理解不同地形的属性。
3. RMA 无法模仿 Oracle 策略的所有优异表现。我们的方法使仿真与现实中的观测保持一致，取得了更好的性能。

**实机消融实验。** 我们还在实机基准上进行了消融实验。表 4 的结果表明，我们的混合内模有助于提升性能，其中内模起着关键作用。

<div class="paper-table table-4">

**表 4**　实机基准上的消融实验结果，给出 20 次试验的平均表现（↑）。± 表示 95% 置信区间。最佳结果以粗体标出。

| 基准 | 环境 | 指标 | 本文 | 无速度<br>输入 | 无速度<br>损失 | 无隐表示<br>输入 | 无隐表示<br>损失 | 回归 | 基线 |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| 楼梯 | 短楼梯（A1） | 成功率（%） | **100** | 85 | 80 | 50 | 55 | 85 | 10 |
| 楼梯 | 长楼梯（Aliengo） | 连续登阶数 | **176.5<br>± 7.81** | 51.45<br>± 25.67 | 54.6<br>± 24.68 | 13.3<br>± 13.42 | 10.6<br>± 9.68 | 155.7<br>± 13.48 | 0.0<br>± 0.0 |
| 未见<br>地形 | 组合地形（Aliengo） | 成功率（%） | **85** | 70 | 75 | 50 | 50 | 70 | 15 |
| 未见<br>地形 | 可变形斜坡（A1） | 成功率（%） | **55** | 30 | 25 | 0 | 0 | 30 | 0 |
| 抗扰 | 拖拽障碍物（A1） | 最大质量<br>（kg） | **10** | **10** | **10** | 5 | 5 | **10** | 4 |
| 抗扰 | 竖直撞击（A1） | 最大质量<br>（kg） | **8** | 7 | 6.5 | 4 | 4 | **8** | 5.5 |
| 抗扰 | 负载行走（A1） | 最大质量<br>（kg） | **8** | 7 | 7 | 3.5 | 3.5 | 7.5 | 3 |
| 抗扰 | 踏空落地（Aliengo） | 成功率（%） | **100** | 90 | 90 | 5 | 0 | 65 | 0 |

</div>

<div class="paper-conclusion">

<a id="conclusion"></a>

## 5　结论

我们的工作提出了一个具有前景的框架，揭示了基于学习的运动控制与经典内模控制原理之间的联系。此外，实验结果表明，关节编码器和一个 IMU 就能提供足够的信息。我们还证明，与回归相比，对比学习得到的表示在抗噪性和样本效率方面更优。据我们所知，我们的方法是首个借助 Isaac Gym 的大规模并行仿真，在运动任务中充分利用批次级信息的系统。

然而，由于缺乏视觉信息等外部感知，足式机器人只具备一些基本技能。未来，我们将把所提方法与外部感知相结合，以应对更具挑战性的环境和更高层次的任务。

**致谢。** 本研究由上海人工智能实验室资助。

</div>

<a id="refs"></a>

## 参考文献

<div class="paper-references">

[1] **利用第一视角视觉在复杂地形上实现足式运动**。Ananye Agarwal, Ashish Kumar, Jitendra Malik, and Deepak Pathak. Legged locomotion in challenging terrains using egocentric vision. In Conference on Robot Learning (CoRL), 2023.

[2] **借助运动库实现视觉辅助的离散地形四足动态运动**。Ayush Agrawal, Shuxiao Chen, Akshara Rai, and Koushil Sreenath. Vision-aided dynamic quadrupedal locomotion on discrete terrain using motion libraries. In International Conference on Robotics and Automation (ICRA), 2022.

[3] **MIT Cheetah 3：鲁棒动态四足机器人的设计与控制**。Gerardo Bledt, Matthew J Powell, Benjamin Katz, Jared Di Carlo, Patrick M Wensing, and Sangbae Kim. Mit cheetah 3: Design and control of a robust, dynamic quadruped robot. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2018.

[4] **MIT Super Mini Cheetah：面向动态运动的小型低成本四足机器人**。Will Bosworth, Sangbae Kim, and Neville Hogan. The mit super mini cheetah: A small, low-cost quadrupedal robot for dynamic locomotion. In 2015 IEEE International Symposium on Safety, Security, and Rescue Robotics (SSRR), 2015.

[5] **Barkour：评测四足机器人能否达到动物水平的敏捷性**。Ken Caluwaerts, Atil Iscen, J Chase Kew, Wenhao Yu, Tingnan Zhang, Daniel Freeman, Kuang-Huei Lee, Lisa Lee, Stefano Saliceti, Vincent Zhuang, et al. Barkour: Benchmarking animal-level agility with quadruped robots. arXiv preprint arXiv:2305.14654, 2023.

[6] **通过对比聚类分配无监督学习视觉特征**。Mathilde Caron, Ishan Misra, Julien Mairal, Priya Goyal, Piotr Bojanowski, and Armand Joulin. Unsupervised learning of visual features by contrasting cluster assignments. Advances in neural information processing systems, 2020.

[7] **通过“作弊”学习**。Dian Chen, Brady Zhou, Vladlen Koltun, and Philipp Krähenbühl. Learning by cheating. In Conference on Robot Learning (CoRL), 2019.

[8] **让腿充当机械臂：将四足机器人的敏捷性扩展到操作**。Xuxin Cheng, Ashish Kumar, and Deepak Pathak. Legs as manipulator: Pushing quadrupedal agility beyond locomotion. In IEEE International Conference on Robotics and Automation (ICRA), 2023.

[9] **Sinkhorn 距离：快速计算最优传输**。Marco Cuturi. Sinkhorn distances: Lightspeed computation of optimal transport. Advances in neural information processing systems, 2013.

[10] **DreamerPro：利用原型表示实现无需重建的基于模型的强化学习**。Fei Deng, Ingook Jang, and Sungjin Ahn. Dreamerpro: Reconstruction-free model-based reinforcement learning with prototypical representations. In International Conference on Machine Learning, 2022.

[11] **用对抗运动先验替代复杂奖励函数**。Alejandro Escontrela, Xue Bin Peng, Wenhao Yu, Tingnan Zhang, Atil Iscen, Ken Goldberg, and Pieter Abbeel. Adversarial motion priors make good substitutes for complex reward functions. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2022.

[12] **最小化能耗使足式机器人自然形成步态**。Zipeng Fu, Ashish Kumar, Jitendra Malik, and Deepak Pathak. Minimizing energy consumption leads to the emergence of gaits in legged robots. In Conference on Robot Learning (CoRL), 2021.

[13] **深度全身控制：学习统一的操作与运动策略**。Zipeng Fu, Xuxin Cheng, and Deepak Pathak. Deep whole-body control: Learning a unified policy for manipulation and locomotion. In Conference on Robot Learning (CoRL), 2022.

[14] **结合正运动学与预积分接触因子的足式机器人状态估计**。Ross Hartley, Josh Mangelson, Lu Gan, Maani Ghaffari Jadidi, Jeffrey M Walls, Ryan M Eustice, and Jessy W Grizzle. Legged robot state-estimation through combined forward kinematic and preintegrated contact factors. In 2018 IEEE International Conference on Robotics and Automation (ICRA), pp. 4422–4429. IEEE, 2018.

[15] **ANYmal：高机动性动态四足机器人**。Marco Hutter, Christian Gehring, Dominic Jud, Andreas Lauber, C Dario Bellicoso, Vassilios Tsounis, Jemin Hwangbo, Karen Bodie, Peter Fankhauser, Michael Bloesch, et al. Anymal-a highly mobile and dynamic quadrupedal robot. In IEEE/RSJ international conference on intelligent robots and systems (IROS), 2016.

[16] **为足式机器人学习敏捷的动态运动技能**。Jemin Hwangbo, Joonho Lee, Alexey Dosovitskiy, Dario Bellicoso, Vassilios Tsounis, Vladlen Koltun, and Marco Hutter. Learning agile and dynamic motor skills for legged robots. Science Robotics, 2019.

[17] **通过多模态延迟随机化实现视觉引导的野外四足运动**。Chieko Imai, Minghao Zhang, Yuchen Zhang, Marcin Kierebinski, Ruihan Yang, Yuzhe Qin, and Xiaolong Wang. Vision-guided quadrupedal locomotion in the wild with multi-modal delay randomization. In IEEE/RSJ international conference on intelligent robots and systems (IROS), 2022.

[18] **DribbleBot：野外动态足式操作**。Yandong Ji, Gabriel B Margolis, and Pulkit Agrawal. Dribblebot: Dynamic legged manipulation in the wild. In IEEE International Conference on Robotics and Automation (ICRA), 2023.

[19] **RMA：足式机器人的快速运动适应**。Ashish Kumar, Zipeng Fu, Deepak Pathak, and Jitendra Malik. Rma: Rapid motor adaptation for legged robots. In Robotics: Science and Systems, 2021.

[20] **通向自主机器智能的路径**。Yann LeCun. A path towards autonomous machine intelligence. Open Review, 2022.

[21] **学习在复杂地形上实现四足运动**。Joonho Lee, Jemin Hwangbo, Lorenz Wellhausen, Vladlen Koltun, and Marco Hutter. Learning quadrupedal locomotion over challenging terrain. Science robotics, 2020.

[22] **Isaac Gym：面向机器人学习的高性能 GPU 物理仿真**。Viktor Makoviychuk, Lukasz Wawrzyniak, Yunrong Guo, Michelle Lu, Kier Storey, Miles Macklin, David Hoeller, Nikita Rudin, Arthur Allshire, Ankur Handa, et al. Isaac gym: High performance gpu-based physics simulation for robot learning. Advances in neural information processing systems, 2021.

[23] **Walk These Ways：通过多样化行为调节控制器的泛化能力**。Gabriel B Margolis and Pulkit Agrawal. Walk these ways: Tuning robot control for generalization with multiplicity of behavior. In Conference on Robot Learning (CoRL), 2023.

[24] **通过强化学习实现高速移动**。Gabriel B Margolis, Ge Yang, Kartik Paigwar, Tao Chen, and Pulkit Agrawal. Rapid locomotion via reinforcement learning. In Robotics: Science and Systems, 2022.

[25] **学习四足机器人在野外的鲁棒感知运动控制**。Takahiro Miki, Joonho Lee, Jemin Hwangbo, Lorenz Wellhausen, Vladlen Koltun, and Marco Hutter. Learning robust perceptive locomotion for quadrupedal robots in the wild. Science Robotics, 2022a.

[26] **利用 GPU 构建用于运动与导航的高程图**。Takahiro Miki, Lorenz Wellhausen, Ruben Grandia, Fabian Jenelten, Timon Homberger, and Marco Hutter. Elevation mapping for locomotion and navigation using gpu. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2022b.

[27] **DreamWaQ：通过深度强化学习和隐式地形想象实现鲁棒四足运动**。I Made Aswin Nahrendra, Byeongho Yu, and Hyun Myung. Dreamwaq: Learning robust quadrupedal locomotion with implicit terrain imagination via deep reinforcement learning. In IEEE International Conference on Robotics and Automation (ICRA), 2023.

[28] **学习飞行：面向多四旋翼强化学习控制的 PyBullet Gym 环境**。Jacopo Panerati, Hehui Zheng, SiQi Zhou, James Xu, Amanda Prorok, and Angela P Schoellig. Learning to fly—a gym environment with pybullet physics for reinforcement learning of multi-agent quadcopter control. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2021.

[29] **通过模仿动物学习敏捷的机器人运动技能**。Xue Bin Peng, Erwin Coumans, Tingnan Zhang, Tsang-Wei Lee, Jie Tan, and Sergey Levine. Learning agile robotic locomotion skills by imitating animals. In Robotics: Science and Systems, 2020.

[30] **内模控制：PID 控制器设计**。Daniel E Rivera, Manfred Morari, and Sigurd Skogestad. Internal model control: Pid controller design. Industrial & engineering chemistry process design and development, 1986.

[31] **利用大规模并行深度强化学习在数分钟内学会行走**。Nikita Rudin, David Hoeller, Philipp Reist, and Marco Hutter. Learning to walk in minutes using massively parallel deep reinforcement learning. In Conference on Robot Learning (CoRL), 2022.

[32] **用于 MABEL 稳定、高效、快速双足行走的柔顺混合零动态控制器**。Koushil Sreenath, Hae-Won Park, Ioannis Poulakakis, and Jessy W Grizzle. A compliant hybrid zero dynamics controller for stable, efficient and fast bipedal walking on mabel. The International Journal of Robotics Research, 2011.

[33] **从仿真到实机：为四足机器人学习敏捷运动**。Jie Tan, Tingnan Zhang, Erwin Coumans, Atil Iscen, Yunfei Bai, Danijar Hafner, Steven Bohez, and Vincent Vanhoucke. Sim-to-real: Learning agile locomotion for quadruped robots. In Robotics: Science and Systems, 2018.

[34] **MuJoCo：用于基于模型控制的物理引擎**。Emanuel Todorov, Tom Erez, and Yuval Tassa. Mujoco: A physics engine for model-based control. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2012.

[35] **使用 t-SNE 可视化数据**。Laurens Van der Maaten and Geoffrey Hinton. Visualizing data using t-sne. Journal of machine learning research, 2008.

[36] **利用对抗运动先验学习鲁棒敏捷的足式运动**。Jinze Wu, Guiyang Xin, Chenkun Qi, and Yufei Xue. Learning robust and agile legged locomotion using adversarial motion priors. IEEE Robotics and Automation Letters, 2022.

[37] **DayDreamer：用于实体机器人学习的世界模型**。Philipp Wu, Alejandro Escontrela, Danijar Hafner, Pieter Abbeel, and Ken Goldberg. Daydreamer: World models for physical robot learning. In Conference on Robot Learning (CoRL), 2023.

[38] **人体步行的物理建模与仿真：基于优化及其他方法的综述**。Yujiang Xiang, Jasbir S Arora, and Karim Abdel-Malek. Physics-based modeling and simulation of human walking: a review of optimization-based and other approaches. Structural and multidisciplinary optimization, 2010.

[39] **重新审视动力学随机化：四足运动案例研究**。Zhaoming Xie, Xingye Da, Michiel Van de Panne, Buck Babich, and Animesh Garg. Dynamics randomization revisited: A case study for quadrupedal locomotion. In IEEE International Conference on Robotics and Automation (ICRA), 2021.

[40] **自适应足式运动的多专家学习**。Chuanyu Yang, Kai Yuan, Qiuguo Zhu, Wanming Yu, and Zhibin Li. Multi-expert learning of adaptive legged locomotion. Science Robotics, 2020.

[41] **使用跨模态 Transformer 端到端学习视觉引导的四足运动**。Ruihan Yang, Minghao Zhang, Nicklas Hansen, Huazhe Xu, and Xiaolong Wang. Learning vision-guided quadrupedal locomotion end-to-end with cross-modal transformers. In International Conference on Learning Representations, 2022.

[42] **通用动物模仿器：借助多用途运动先验实现敏捷运动**。Ruihan Yang, Zhuoqun Chen, Jianhan Ma, Chongyi Zheng, Yiyu Chen, Quan Nguyen, and Xiaolong Wang. Generalized animal imitator: Agile locomotion with versatile motion prior. arXiv preprint arXiv:2310.01408, 2023a.

[43] **用于视觉运动控制的神经体积记忆**。Ruihan Yang, Ge Yang, and Xiaolong Wang. Neural volumetric memory for visual locomotion control. In Conference on Computer Vision and Pattern Recognition, 2023b.

[44] **采用原型表示的强化学习**。Denis Yarats, Rob Fergus, Alessandro Lazaric, and Lerrel Pinto. Reinforcement learning with prototypical representations. In International Conference on Machine Learning, 2021.

[45] **SIMBICON：简单双足运动控制**。KangKang Yin, Kevin Loken, and Michiel Van de Panne. Simbicon: Simple biped locomotion control. ACM Transactions on Graphics (TOG), 2007.

[46] **视觉运动：借助视觉学习在复杂地形上行走**。Wenhao Yu, Deepali Jain, Alejandro Escontrela, Atil Iscen, Peng Xu, Erwin Coumans, Sehoon Ha, Jie Tan, and Tingnan Zhang. Visual-locomotion: Learning to walk on complex terrains with vision. In Conference on Robot Learning (CoRL), 2021.

[47] **机器人跑酷学习**。Ziwen Zhuang, Zipeng Fu, Jianren Wang, Christopher Atkeson, Soeren Schwertfeger, Chelsea Finn, and Hang Zhao. Robot parkour learning. In Conference on Robot Learning (CoRL), 2023.

</div>

<a id="app-a"></a>

## 附录 A　超参数

<a id="rewards"></a>

### A.1　奖励函数

我们在训练中使用的奖励函数如表 5 所示，取自 Kumar 等（2021）、Agarwal 等（2023）、Margolis 与 Agrawal（2023）和 Fu 等（2021）。

<div class="paper-table table-5">

**表 5**　各奖励项 $r_i$ 与权重 $w_i$。

| 奖励项 | 表达式 $r_i$ | 权重 $w_i$ |
|---|---|---:|
| 线速度跟踪 | $\exp(-\lVert v_{xy}^{\rm cmd}-v_{xy}\rVert_2^2/\sigma)$ | 1.0 |
| 角速度跟踪 | $\exp(-(\omega_{\rm yaw}^{\rm cmd}-\omega_{\rm yaw})^2/\sigma)$ | 0.5 |
| 竖直线速度 | $v_z^2$ | −2.0 |
| 水平面两轴的角速度 | $\lVert\omega_{xy}\rVert_2^2$ | −0.05 |
| 姿态 | $\lVert g\rVert_2^2$ | −0.2 |
| 关节加速度 | $\lVert\ddot\theta\rVert^2$ | $-2.5\times10^{-7}$ |
| 关节功率 | $\lvert\tau\rvert\,\lvert\dot\theta\rvert^{\mathsf T}$ | $-2\times10^{-5}$ |
| 机身高度 | $(h^{\rm target}-h)^2$ | −1.0 |
| 足端离地高度 | $\sum_{i=0}^{3}(p_z^{\rm target}-p_z^i)^2\cdot v_{xy}^i$ | −0.01 |
| 动作变化量 | $\lVert a_t-a_{t-1}\rVert_2^2$ | −0.01 |
| 动作平滑度 | $\lVert a_t-2a_{t-1}+a_{t-2}\rVert_2^2$ | −0.01 |

</div>

在表 5 中，$\sigma$ 为跟踪奖励的塑形尺度，我们取 $\sigma=0.25$。$h^{\rm target}$ 为相对于地面的期望机身高度，$p_z^{\rm target}$ 和 $p_z^i$ 分别为足端在机器人坐标系 $z$ 轴上的期望位置和实际位置，$v_{xy}^i$ 为足端在机器人坐标系 $xy$ 平面内的速度。

### A.2　域随机化

本文方法及对照方法在训练时采用表 6 的域随机化设置，取自 Wu 等（2022）和 Nahrendra 等（2023）。

<div class="paper-table table-6">

**表 6**　域随机化参数及各自的范围。

| 参数 | 范围 | 单位 |
|---|---|---|
| 机身质量 | 标称值 × [0.8, 1.2] | kg |
| 连杆质量 | 标称值 × [0.8, 1.2] | kg |
| 质心偏移 | 三个轴分别为 [−0.1, 0.1] | m |
| 负载质量 | [−1, 3] | kg |
| 地面摩擦系数 | [0.2, 2.75] | — |
| 地面恢复系数 | [0.0, 1.0] | — |
| 电机输出能力 | 电机转矩 × [0.8, 1.2] | N·m |
| 关节比例增益 $K_p$ | 20 × [0.8, 1.2] | — |
| 关节微分增益 $K_d$ | 0.5 × [0.8, 1.2] | — |
| 初始关节位置 | 标称值 × [0.5, 1.5] | rad |
| 系统延迟 | $[0,3\Delta t]$ | s |
| 外力 | 三个轴分别为 [−30, 30] | N |

</div>

### A.3　训练地形

训练场包含斜坡、粗糙斜坡、楼梯和离散障碍。两类斜坡的坡角均为 0° 至 40°。粗糙斜坡还叠加均匀噪声，幅度随难度从 ±1 cm 增至 ±8 cm。楼梯踏面宽度在 20–40 cm 之间随机选取，阶高为 5–23 cm。离散障碍的高度变化幅度为 ±5 cm 至 ±15 cm。

我们用 0 到 9 的整数表示地形难度等级。具体而言，对于用 $\mathrm{level}_{\mathrm{terrain}}$ 表示的地形等级，各类地形的参数如下。

- **斜坡。** 坡角为 $(40\times\frac{\mathrm{level}_{\mathrm{terrain}}}{9})^\circ$。
- **粗糙斜坡。** 噪声幅度为 $(1+7\times\frac{\mathrm{level}_{\mathrm{terrain}}}{9})$ cm，坡角为 $(40\times\frac{\mathrm{level}_{\mathrm{terrain}}}{9})^\circ$。
- **楼梯。** 阶高为 $(5+18\times\frac{\mathrm{level}_{\mathrm{terrain}}}{9})$ cm。
- **离散障碍物。** 高度为 $(5+10\times\frac{\mathrm{level}_{\mathrm{terrain}}}{9})$ cm。

上述各类地形所占比例依次为 0.1、0.2、0.6 和 0.1。

### A.4　训练超参数

<div class="paper-table table-7">

**表 7**　训练超参数。

| 模块 | 超参数 | 值 |
|---|---|---:|
| 通用 | 批大小 | 4096 × 200 |
| 通用 | 小批大小 | 4096 × 50 |
| 通用 | 每批训练轮数 | 5 |
| PPO | 裁剪范围 | 0.2 |
| PPO | 熵系数 | 0.01 |
| PPO | 折扣因子 | 0.99 |
| PPO | 广义优势估计（GAE）折扣因子 | 0.95 |
| PPO | 目标 KL 散度 | 0.01 |
| PPO | 学习率 | $1\times10^{-3}$ |
| PPO | Adam 的 $\epsilon$ | $1\times10^{-8}$ |
| PPO | 梯度裁剪阈值 | 10 |
| HIM | 原型数 | 16 |
| HIM | 对比损失权重 | 1.0 |
| HIM | 速度估计损失权重 | 1.0 |
| HIM | 学习率 | $1\times10^{-3}$ |
| HIM | Adam 的 $\epsilon$ | $1\times10^{-8}$ |
| HIM | 梯度裁剪阈值 | 10 |

</div>

<a id="app-b"></a>

## 附录 B　实验细节

### B.1　实机基准设置

我们的基准由楼梯、未见地形和抗扰动三部分组成。

**楼梯**

- **短楼梯。** 该场景包含两段楼梯，每段 5 级。台阶的高度和宽度分别为 16 cm 和 27 cm。我们使用宇树 A1 机器人在该场景中测试策略，指标为通过两段楼梯的成功率。该场景的照片见图 6（a）左列。
- **长楼梯。** 该场景由数百级高 17 cm、宽 25 cm 的台阶组成。我们在宇树 Aliengo 机器人上部署待测策略，指标为机器人不停步所能登上的台阶数。该场景的照片见图 6（a）右列。

**未见地形**

- **组合地形。** 该场景由碎石路面与楼梯交替组成，如图 6（b）上图所示。我们在宇树 Aliengo 机器人上部署待测策略，指标为通过三次地形交替的成功率。
- **可变形斜坡。** 该场景使用两张软床搭成可变形斜坡，如图 6（b）下图所示。我们使用宇树 A1 机器人测试策略，指标为通过该斜坡的成功率。

**抗扰动**

- **拖拽障碍物。** 该任务模拟机器人腿部被障碍物拖住的情形。我们将木箱系在机器人的后腿上，阻碍其运动。评价指标是机器人能够拖动的最大重量。该任务使用宇树 A1 机器人，如图 6（c）左上图所示。
- **侧向撞击。** 该任务评估机器人受到推力后恢复平衡的能力。重物从 107 cm 高处摆下，对机器人施加侧向力。该任务使用宇树 A1 机器人，指标为机器人受到撞击时能够承受的重物最大重量。示意见图 6（c）右上图。
- **负载。** 该任务评估机器人的负载能力。我们使用宇树 A1 机器人，测量其行走时能够承载的最大重量。示意见图 6（c）左下图。
- **踏空。** 该任务模拟机器人踏空并从高台跌落时的反应。平台高 42 cm，如图 6（c）右下图所示。该任务使用宇树 Aliengo 机器人，指标为落地后保持平衡的成功率。

<div class="paper-figure">

![三类实机定量基准场景](HIMLoco_figures/fig6.png)

**图 6**　第 4.1 节定量分析所用的实机基准场景快照。

</div>

### B.2　仿真基准设置

对于每种地形，我们考虑 3 种不同指令范围下的跟踪任务。在斜坡和粗糙斜坡上，我们在以下两个范围内测试跟踪误差。

$$
[-1,1]\,\mathrm{m/s}\times[-1,1]\,\mathrm{m/s}\times[-1,1]\,\mathrm{rad/s},
$$

$$
[-2,2]\,\mathrm{m/s}\times[-1,1]\,\mathrm{m/s}\times[-2,2]\,\mathrm{rad/s}.
$$

所有其他测试均在第一组范围内进行。上述范围依次对应前向线速度、侧向线速度和绕竖直轴的角速度。

测试线速度跟踪误差时，将目标角速度设为 0。测试角速度跟踪误差时，将目标线速度设为 0。在联合速度测试中，两个速度分量均不设为 0。我们在上述范围内均匀采样测试指令。如附录 A.3 所述，环境的地形等级设为 1、2、3、4，各占 25%。

### B.3　原型数量消融

我们对原型数量进行了消融实验。默认情况下，我们将原型数量设为 16，即地形类型数量的平方。

不同原型数量下的训练曲线如图 7 所示。可以观察到，随着原型数量增加，我们的方法性能稳步提升，直至原型数量达到 64。此后，性能开始下降。

这一发现表明，环境动力学的表示无需像纯回归那样稠密，但过于稀疏的表示同样不足。此外，较多的原型能够加快初期训练速度，却会损害最终性能。反之，较少的原型可能使初期训练较慢，但最终能取得更好的性能。

因此，确定合适的原型数量对于平衡训练速度和最终性能至关重要。这个问题值得在未来的研究中进一步探讨。

<div class="paper-figure">

![原型数量对线速度跟踪的影响](HIMLoco_figures/fig7.png)

**图 7**　归一化线速度跟踪得分随原型数量的变化。

</div>

### B.4　户外实验

我们在更多真实场景中进一步评估了策略。视频见[此链接](https://junfeng-long.github.io/HIMLoco/)。图 8 展示了户外实验中出现的场景。

<div class="paper-figure">

![四足机器人户外敏捷性测试](HIMLoco_figures/fig8.png)

**图 8**　用于评估四足机器人敏捷性的各种户外场景快照。

</div>
