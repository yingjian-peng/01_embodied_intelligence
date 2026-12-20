# 混合内模：利用仿真中的机器人响应学习敏捷足式运动

Junfeng Long¹\*，Zirui Wang¹˒²\*，Quanyi Li¹，Jiawei Gao¹˒³，Liu Cao¹˒³，Jiangmiao Pang¹（通信作者）  
¹ 上海人工智能实验室 OpenRobotLab　² 浙江大学　³ 清华大学　\* 同等贡献  
原题 *Hybrid Internal Model: Learning Agile Legged Locomotion with Simulated Robot Response*。arXiv:2312.11460v3 [cs.RO]，2024 年 1 月 2 日。[项目主页与演示视频](https://junfeng-long.github.io/HIMLoco/)

**正文**　[摘要](#abstract) · [引言](#intro) · [相关工作](#related) · [方法](#method) · [实验](#experiments) · [结论](#conclusion) · [参考文献](#refs)  
**附录**　[A 奖励、地形与训练参数](#app-a) · [B 实验细节](#app-b)

<div class="paper-figure">

![最少传感器配置与四类运动场景](HIMLoco_figures/fig1.png)

**图 1**　作者将策略的能力概括为“在任意扰动下穿越任意地形”。其思路是从机器人自身的响应间接估计环境动力学。上排依次展示关节编码器和 IMU、免去模仿训练的框架以及约 2 亿帧的训练量。下排展示冲刺、楼梯、粗糙斜坡与高台场景。

</div>

<a id="abstract"></a>

## 摘要

稳健的运动控制依赖准确的状态估计。足式机器人的机载传感器通常只能得到局部且带噪声的观测，尤其难以估计地面摩擦、高程图等外部状态。受经典内模控制原理启发，我们把这些外部状态视为扰动，提出混合内模（Hybrid Internal Model，HIM），从机器人自身的响应间接估计外部扰动。

我们用一个**混合内部嵌入**描述响应。它显式估计机身速度，并用隐向量表示与稳定性有关的信息，对应运动控制的两项目标：跟踪给定速度，同时保持平衡。机器人的下一时刻状态自然包含环境作用于机器人的结果。我们通过对比学习，使从历史观测得到的隐表示与下一时刻状态的表示接近。

策略只需要关节编码器和惯性测量单元（IMU）提供的本体感知。仿真训练与实机部署使用相同类型的策略观测，省去了模仿参考策略时的信息损失。对比学习还利用同一批次中不同样本之间的关系，提高了抗噪性和样本效率。**在一块 RTX 4090 上训练约 1 小时后，所得策略即可驱动四足机器人在扰动下穿越地形。** 作者将这一能力概括为可在任意扰动下穿越任意地形。实机实验展示了机器人的运动敏捷性，以及面对高难度任务和训练中未出现的情形时的泛化能力。具体测试条件与成功率见表 2。

<a id="intro"></a>

## 1　引言

近年来，基于学习的四足运动控制取得了显著进展（Hwangbo 等，2019；Peng 等，2020；Yang 等，2020；Xie 等，2021；Imai 等，2022；Yu 等，2021；Yang 等，2022；Margolis 等，2022；Rudin 等，2022；Agrawal 等，2022；Yang 等，2023b；Margolis 与 Agrawal，2023）。无论在野外（Lee 等，2020；Miki 等，2022b），还是在低成本硬件平台上（Kumar 等，2021；Wu 等，2022），学习方法都表现出超越传统控制方法的敏捷性。借助大量多样化的仿真数据，训练所得控制器可以直接驱动实机，任务也从基本移动扩展到操作（Fu 等，2022；Ji 等，2023；Cheng 等，2023）和跑酷（Yang 等，2023a；Zhuang 等，2023；Caluwaerts 等，2023）。

要实现敏捷运动，控制器需要准确、完整地掌握外部状态（Hartley 等，2018）。然而，机载传感器对自身和环境的观测既不完整，又含有噪声。为此，许多方法采用两阶段训练。第一阶段让参考策略（Oracle）在仿真中直接读取摩擦系数、高程图等外部状态，并通过域随机化覆盖多种地形条件。第二阶段再让可部署策略模仿参考策略，此时移除外部状态（Miki 等，2022a），或用其他信息推断它们（Kumar 等，2021）。

这一做法有两处限制。首先，域随机化有利于从仿真迁移到实机（sim-to-real），但它引入的不确定性使进一步优化变得困难，尤其是在直接回归环境参数的绝对值时。其次，两阶段训练较复杂，无论模仿参考策略的行为还是适配其内部表示，知识转移都会损失信息。一些方案还依赖相机（Agarwal 等，2023）或激光雷达（Rudin 等，2022）。不同机器人的传感器配置各异，增加了跨平台训练与部署的难度。

本文的策略网络在整个训练过程中都无需读取外部状态。经典内模控制（Internal Model Control，IMC；Rivera 等，1986）通过模拟系统响应估计扰动。沿用这一思路，HIM 把地形高程、地面摩擦等视作系统扰动，根据一段历史观测提取表征速度与稳定性的混合内部嵌入。在仿真中，后继状态记录了机器人的实际响应，因此可以用对比学习拉近历史观测的表示与后继状态的表示。

我们用近端策略优化（PPO）训练策略，输入包括当前局部观测和混合内部嵌入。每轮 PPO 迭代都通过混合内模优化（Hybrid Internal Optimization，HIO）更新嵌入，使策略能间接辨别外界扰动。对比学习利用整个批次的信息，既提高样本效率，也减少噪声的影响。该方法轻量，按作者的设计，只要足式机器人能通过 IMU 和关节传感器提供基本的本体感知，就可以使用这一方法。

我们在 Isaac Gym（Makoviychuk 等，2021）中训练，并在宇树 Aliengo、A1 和 Go1 上部署。仿真与实机基准均包含对照与消融实验。作者报告策略用约 2 亿个样本收敛，在一块 RTX 4090 上约 1 小时即可达到可部署水平。仅凭关节编码器和 IMU，机器人就能在连续长楼梯等高难度场景中行进，也能通过训练中未见过的组合地形和可变形斜坡。我们希望这种简单而高效的方法能为足式运动控制研究提供新的思路。

<a id="related"></a>

## 2　相关工作

**表 1**　运动控制方法的训练与感知需求。“当前环境参数”包括当前帧的高程图、摩擦系数和恢复系数等。Teacher–Student 指 Miki 等（2022a），MONO 指 Agarwal 等（2023），AMP 为对抗运动先验（Wu 等，2022；Escontrela 等，2022），RMA 为快速运动适应（Kumar 等，2021）。

| 方法 | 表示对象 | 外部传感器 | 模仿目标 | 参考数据集 | 样本数（百万） |
|---|---|---|---|---|---:|
| Teacher–Student | 当前环境参数 | 激光雷达 | 行为 | — | 未知 |
| MONO | 当前环境参数 | 深度相机 | 行为 | — | 未知 |
| AMP | 当前环境参数 | — | 行为 | 需要 | 600 |
| RMA | 当前环境参数 | — | 隐表示 | — | 1,280 |
| 本文 | 仿真中的机器人响应 | — | — | — | **200** |

足式机器人长期依靠传统控制方法获得稳定性和鲁棒性，其中许多控制器基于显式模型设计（Bosworth 等，2015；Xiang 等，2010；Yin 等，2007；Sreenath 等，2011；Hutter 等，2016；Bledt 等，2018）。当物理条件从冰面变为崎岖路面或可变形材料时，这类控制器很难适应。物理仿真器的发展（Todorov 等，2012；Panerati 等，2021），特别是 Isaac Gym 提供的大规模并行仿真，使深度强化学习成为可行的途径。研究者可以在仿真中训练控制器适应动力学变化，再部署到实机（Tan 等，2018；Lee 等，2020；Kumar 等，2021；Fu 等，2021；Rudin 等，2022）。

仿真与实机之间有两项重要差异。多数实机无法直接获取高程图、接触力等外部状态，实际观测也总有噪声。以往工作通过模仿学习弥补环境信息缺失，主要分为适应框架（Kumar 等，2021；Agrawal 等，2022；Margolis 与 Agrawal，2023）和教师–学生框架（Lee 等，2020；Chen 等，2019；Margolis 等，2022；Wu 等，2022）。这些方法缓解了迁移问题，但可部署策略与参考策略之间仍有明显的性能差距。

另一类方法通过学习动力学改善足式运动。DayDreamer（Wu 等，2023）采用基于模型的强化学习（MBRL），用学得的世界模型不断合成交互经验。DreamWaQ（Nahrendra 等，2023）通过变分自编码器（VAE）学习表示。它们都使用回归目标训练模型或表示，要求网络拟合目标值。在域随机化带来的不确定性下，网络容易拟合随机噪声，最终可能导致表示坍塌。

本文同样学习与动力学有关的表示，但训练策略无需运行计算开销较大的 MBRL 流程。我们依据 IMC 原理，采用基于原型的对比学习（Caron 等，2020；Yarats 等，2021；Deng 等，2022）作为辅助损失来训练隐表示。编码器只需根据历史观测辨别当前情形与其他情形的差异。这种目标能更充分地利用样本，样本本身产生的正则化有助于提高鲁棒性（LeCun，2022）。

<a id="method"></a>

## 3　方法

HIM 将经典内模控制的思路用于学习型控制器，使策略能在较短时间内训练，并兼顾实机迁移和运动敏捷性。

### 3.1　框架概览

给定期望速度和本体感知，算法需要确定各执行器的动作。我们沿用 Rudin 等（2022）的做法，把运动控制建模成序贯决策问题。每轮训练分两步。先通过 HIO 更新混合内模，再冻结其参数，用 PPO 更新演员网络（策略）和评论家网络（价值函数）。

<div class="paper-figure">

![混合内模训练框架](HIMLoco_figures/fig2.png)

**图 2**　源编码器读取本体观测历史，目标编码器读取后继观测。对比学习使对应的隐表示接近。策略使用当前观测和混合内部嵌入，评论家在训练时还读取地形和外力信息。HIO 与 PPO 交替更新。

</div>

**状态空间。** 策略的局部观测 $o_t^a$ 包括期望速度、本体感知和上一时刻的动作 $a_{t-1}$。指令 $c_t=[v_x^c,v_y^c,\omega_{\rm yaw}^c]$ 分别给出纵向、横向线速度和偏航角速度。关节编码器提供关节位置 $\theta_t$ 与关节速度 $\dot\theta_t$，IMU 提供机身角速度 $\omega_t$ 和机体坐标系中的重力方向 $g_t$。训练时，价值网络还可读取特权信息，以便更准确地估计状态价值。其输入 $o_t^c$ 在 $o_t^a$ 的基础上增加了当前外力 $f_t$ 和周围地面高度 $h_t$。

**动作空间。** 每个执行器的动作表示目标关节位置相对于标称位置 $\theta_0$ 的偏移。为减小网络输出带来的不稳定性，用系数 $k\leq 1$ 缩放策略输出 $a_t$，得到 $\theta_{\rm target}=\theta_0+ka_t$。动作空间的维数等于执行器数。以宇树 A1 和 ANYmal 为例，每条腿有 3 个执行器，共 12 维动作。

**奖励函数。** 采用 Rudin 等（2022）和 Agarwal 等（2023）的奖励函数及默认权重，各项定义见[附录 A.1](#rewards)。

### 3.2　混合内模

按经典 IMC 的思路（Rivera 等，1986），即使难以直接建立扰动模型，也可以实现鲁棒控制。图 3(a) 中的内模模拟系统响应，再据此估计扰动，从而提高闭环稳定性。内模对响应的估计越准确，控制器应对扰动的能力就越强。

<div class="paper-figure">

![经典内模控制与混合内模的闭环结构](HIMLoco_figures/fig3.png)

**图 3**　（a）经典 IMC 根据系统输出与模型响应之间的差异进行反馈。（b）本文用显式速度估计和隐式响应补充策略观测。圆圈中的加号表示相加，C 表示拼接。

</div>

对于足式运动，地形高程、地面摩擦和碰撞恢复系数都会影响系统，逐项准确估计它们很困难。但这些因素对机器人的作用会反映在运动响应中。机器人的显式任务是达到指令速度，同时还须维持稳定。为此，混合内模同时估计显式速度和隐式响应，并将两者连同机器人的当前观测送入策略，构成图 3(b) 所示的闭环系统。

具体而言，HIM 从连续历史观测 $o^a_{t-H:t}$ 提取混合内部嵌入 $(\hat v_t,\hat l_t)$，分别表示估计速度和隐式响应，默认 $H=5$。提取器使用多层感知机（MLP），三个隐藏层的宽度依次为 512、256、128。策略根据该嵌入与当前观测 $o_t^a$ 输出动作。

### 3.3　混合内模优化

如何让 $(\hat v_t,\hat l_t)$ 学到机器人真实的响应？机器人在扰动下的响应已经反映在后继观测中。一种直接的做法是从历史观测预测下一时刻的观测 $o^a_{t+1}$。但机器人状态维数较高，仿真与实机之间又有差异，逐项预测并不容易。我们因此分别处理两部分响应。速度 $\hat v_t$ 用仿真真值监督回归。隐式响应 $\hat l_t$ 位于潜空间 $\mathcal Z\subset\mathbb R^{16}$，通过对比学习与后继状态的表示对齐。

每轮从各并行环境收集轨迹组成一个批次。同一轨迹中，一次状态转移对应的历史观测与后继观测构成正样本对，不同轨迹的观测构成负样本对。我们借鉴 SwAV（Caron 等，2020），让两种观测互相预测对方的原型分配。将拼接的历史观测 $o^a_{t-H:t}$ 作为源向量，单步后继观测 $o^a_{t+1}$ 作为目标向量。各时间步采用一致的数据增强。

源编码器和目标编码器分别输出 $l_t^{\rm source}$ 和 $l_t^{\rm target}$，经 $L_2$ 归一化映射到单位球面。对 $K$ 个原型也做 $L_2$ 归一化，得 $E=\{\bar e_1,\ldots,\bar e_K\}$。将每个特征与所有原型做点积并施加 softmax，即得它属于第 $k$ 个簇的概率。对两种输入，式（1）可统一写成

$$
p_{t,k}^{s}=\frac{\exp\!\left((l_t^{s})^\top \bar e_k/\tau\right)}
{\sum_{k'=1}^{K}\exp\!\left((l_t^{s})^\top \bar e_{k'}/\tau\right)},
\qquad s\in\{\mathrm{source},\mathrm{target}\}. \tag{1}
$$

其中 $\tau$ 是温度参数。为生成两组预测各自的目标分配 $q^{\rm source}$、$q^{\rm target}$，并避免所有样本落入同一簇等平凡解，对两个编码器的输出分别应用 Sinkhorn–Knopp 算法（Cuturi，2013）。随后交换目标，用一方的预测匹配另一方的目标分配。最小化下式的交叉熵损失，可使每一支更准确地预测另一支的原型分配：

$$
J^{\rm SwAV}=-\frac{1}{2H}\sum_{t=1}^{H}
\left(q_t^{\rm source}\log p_t^{\rm target}
+q_t^{\rm target}\log p_t^{\rm source}\right). \tag{2}
$$

式中，每个 $q\log p$ 表示对各原型分量加权求和。这样，无需回归外部状态的数值，也可以通过提高历史与后继观测在潜空间中的一致性，学到环境对运动的影响。批次中包含不同地形，样本之间的差异也为训练提供了信息。

<div class="paper-figure">

![对比学习与回归学习的地形潜空间](HIMLoco_figures/fig4.png)

**图 4**　（a）本文方法；（b）Nahrendra 等（2023）的回归方法。两轴为 t-SNE 投影坐标，颜色区分楼梯、粗糙斜坡、斜坡和离散障碍。

</div>

我们对本文方法及回归方法（Nahrendra 等，2023）的隐向量做 t-SNE 降维（Van der Maaten 与 Hinton，2008）。图 4 中，本文方法对不同地形的编码区分得更清楚，表明其隐表示保留了更多有助于辨认地形的信息。

### 3.4　训练细节

**仿真设置。** 我们沿用 Rudin 等（2022）的仿真设置，在 Isaac Gym 中运行 4,096 个并行环境，每段轨迹展开（rollout）长 100 个时间步。按本节报告，在 NVIDIA RTX 4090 上训练 1,000 次展开约需 1 小时。继续训练到 2,000 次展开，性能仍有提升。

**动力学随机化。** 每个回合都随机设置机身与连杆质量、质心位置、机身负载、地面摩擦与恢复系数、电机输出能力、关节级 PD 增益、系统延迟、外力及初始关节位置，以提高鲁棒性并促进实机迁移。各项范围见附录 A.2。

**课程训练。** 参考 Rudin 等（2022）和 Wu 等（2022），我们建立由 200 块地形组成的高度场，按 $20\times10$ 排列。每块地形为 $10\,\mathrm m\times10\,\mathrm m$，同一行采用同类地形，难度逐级增加（附录 A.3）。起初，机器人分布在不同类型地形的最低难度上。线速度跟踪奖励达到 80% 时提高难度；若一个回合内走过的距离不足地形长度的一半，则降低难度。

速度指令也按地形设置。在楼梯和离散障碍上，纵向、横向速度均从 $[-1,1]$ m/s 采样，偏航角速度从 $[-2,2]$ rad/s 采样。在斜坡和粗糙斜坡上，纵向速度范围扩大到 $[-3,3]$ m/s，偏航角速度扩大到 $[-3,3]$ rad/s。每台机器人独立均匀采样，每 25 个时间步更新一次指令。

<a id="experiments"></a>

## 4　实验

我们在仿真与实机上评估运动控制性能，并通过消融实验考察各组成部分的作用。实验视频见项目主页，场景、指令采样与超参数见附录。

### 4.1　评估设置

**比较方法。** 下列设置区分了两种消融操作。将某个输入置零，编码器仍接受相应的训练信号；去掉某项估计，则取消该估计任务。

| 方法 | 设置 |
|---|---|
| 基线（Baseline） | 保留源编码器，直接用 PPO 优化，取消 HIM 训练。 |
| 无速度输入 | 将策略接收的估计速度置零。 |
| 无速度损失 | 移除速度估计任务。 |
| 无隐表示输入 | 将输入策略的内部隐表示置零。 |
| 无隐表示损失 | 移除内部隐表示估计任务。 |
| 回归（Regression） | 改用回归方法优化混合内模。 |
| 全信息参考策略（Oracle） | 使用完整观测的历史序列训练策略。 |
| RMA | 快速运动适应（Kumar 等，2021）。 |
| MoB | *Walk These Ways* 的多行为控制（Margolis 与 Agrawal，2023）。 |
| 内置 MPC | 在实机实验中比较机载模型预测控制器。 |

**实机。** 在宇树 A1、Go1 和 Aliengo 上，策略以 50 Hz 输出目标关节位置，PD 控制器以 500 Hz 跟踪目标。A1 和 Go1 采用 $k_p=30.0$、$k_d=0.75$，Aliengo 采用 $k_p=40.0$、$k_d=2.0$。三类基准共含八项任务，分别考察通过楼梯、通过未见地形和抵抗扰动的能力（附录 B.1）。

**仿真。** 在不同地形与指令范围下测量速度跟踪误差。线速度误差为 $\lVert v_{xy}-v_{xy}^{\rm target}\rVert_2$，偏航角速度误差为 $\lVert\omega_{\rm yaw}-\omega_{\rm yaw}^{\rm target}\rVert_2$。具体采样方式见附录 B.2。

### 4.2　主要结果

**表 2**　实机基准上的平均表现，每项 20 次试验，数值越大越好。± 表示 95% 置信区间，粗体为各行最佳值。

| 基准 | 任务（平台） | 指标 | 本文 | RMA | MoB | 内置 MPC |
|---|---|---|---:|---:|---:|---:|
| 楼梯 | 短楼梯（A1） | 成功率（%） | **100** | 60 | 0 | 0 |
| 楼梯 | 长楼梯（Aliengo） | 连续登阶数 | **176.5 ± 7.81** | 75.35 ± 19.98 | 0.0 ± 0.0 | 0.0 ± 0.0 |
| 未见地形 | 组合地形（Aliengo） | 成功率（%） | **85** | 45 | 0 | 0 |
| 未见地形 | 可变形斜坡（A1） | 成功率（%） | **55** | 10 | 0 | 0 |
| 抗扰 | 后腿拖物（A1） | 最大质量（kg） | **10** | **10** | 7 | 3 |
| 抗扰 | 摆锤撞击（A1） | 最大质量（kg） | **8** | 7.5 | 7 | 5 |
| 抗扰 | 负载行走（A1） | 最大质量（kg） | **8** | 7 | 4 | 7 |
| 抗扰 | 踏空落地（Aliengo） | 成功率（%） | **100** | 0 | 0 | 0 |

在八项实机任务中，本文方法七项单独最优，一项与 RMA 并列。作者还观察到机器人保持了更自然的步态。在长楼梯上，Aliengo 平均连续登上 176.5 级。即使训练时未见过碎石与楼梯的组合或可变形斜坡，策略仍能迁移，但难度会影响成功率。在可变形斜坡上，A1 的成功率为 55%。

**表 3**　Aliengo 仿真基准的平均跟踪误差，试验数为 $4096\times5$，越小越好。线速度单位为 m/s，角速度单位为 rad/s。“联合”表示同时下发线速度和角速度指令，分别报告两种跟踪误差。表中线速度的 ±2 m/s 档仅将纵向指令扩至该范围，横向指令仍为 ±1 m/s（附录 B.2）。MoB 使用对角小跑步态。

| 地形 | 指令 | 分量范围 | 本文 | 回归 | RMA | 基线 | MoB |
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

我们在宇树 Aliengo 的仿真模型上比较了本文方法、基线、回归方法、RMA 与 MoB。在表 3 的 24 行结果中，本文有 19 行取得最低误差。在楼梯和离散障碍上，各项误差均低于回归方法及其余对照方法。例如，在楼梯上同时跟踪两种速度时，线速度和角速度误差分别为 0.135 m/s 和 0.096 rad/s，回归方法为 0.217 m/s 和 0.154 rad/s。简单地形上的结果随指令而异，部分设置由回归方法或 MoB 领先。原文另称，本文在简单地形上有 66.67% 的速度范围表现更好，但未说明该比例的统计口径。

### 4.3　消融实验

**仿真。** 我们主要在 Aliengo 上进行消融，指标为归一化线速度跟踪得分（NLTS）、归一化角速度跟踪得分（NATS），以及最高可达地形等级。任务与指令采样见第 3.4 节，难度定义见附录 A.3。原文在此列举了粗糙平地、金字塔斜坡、粗糙金字塔斜坡、波浪地形、楼梯及含离散障碍的平地，同时给出四个比例 0.1、0.2、0.6、0.1；这四个比例与四类训练地形的对应关系见附录 A.3。跟踪得分定义为

$$
\mathrm{NLTS}=\exp\!\left(-\frac{\lVert v_{xy}-v_{xy}^{\rm target}\rVert_2^2}{0.25}\right),\qquad
\mathrm{NATS}=\exp\!\left(-\frac{\lVert\omega_{\rm yaw}-\omega_{\rm yaw}^{\rm target}\rVert_2^2}{0.25}\right).
$$

<div class="paper-figure">

![三项仿真消融指标的学习曲线](HIMLoco_figures/fig5.png)

**图 5**　横轴为训练迭代次数。（a）归一化线速度跟踪得分；（b）归一化角速度跟踪得分；（c）最高可达地形等级。曲线为 10 个随机种子的均值，阴影表示种子间标准差，黑色水平虚线标出 RMA 的最终表现。

</div>

在图 5 中，本文策略无需输入地形信息，其表现却最接近全信息参考策略。作者据此得出三点观察。

1. 显式速度估计与内部隐表示都能改善策略，缺少任一部分都会降低性能。
2. HIO 优于回归方法。作者将其归因于对比目标利用批次内不同地形之间的差异来学习环境属性。
3. RMA 未能通过模仿复现参考策略的全部性能。本文在仿真与实机中保持策略观测一致，取得了更好的结果。

**实机。** 表 4 展示各项消融在相同实机任务上的结果。去掉内部隐表示后性能下降尤为明显。例如，取消隐表示损失后，长楼梯平均登阶数从 176.5 降至 10.6；在可变形斜坡和踏空落地任务上，成功率均降至 0%。

**表 4**　实机消融，每项 20 次试验，越大越好。± 表示 95% 置信区间。“隐”指内部隐表示。

| 任务（平台）与指标 | 本文 | 无速度输入 | 无速度损失 | 无隐输入 | 无隐损失 | 回归 | 基线 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 短楼梯（A1），% | **100** | 85 | 80 | 50 | 55 | 85 | 10 |
| 长楼梯（Aliengo），级 | **176.5 ± 7.81** | 51.45 ± 25.67 | 54.6 ± 24.68 | 13.3 ± 13.42 | 10.6 ± 9.68 | 155.7 ± 13.48 | 0.0 ± 0.0 |
| 组合地形（Aliengo），% | **85** | 70 | 75 | 50 | 50 | 70 | 15 |
| 可变形斜坡（A1），% | **55** | 30 | 25 | 0 | 0 | 30 | 0 |
| 后腿拖物（A1），kg | **10** | **10** | **10** | 5 | 5 | **10** | 4 |
| 摆锤撞击（A1），kg | **8** | 7 | 6.5 | 4 | 4 | **8** | 5.5 |
| 负载行走（A1），kg | **8** | 7 | 7 | 3.5 | 3.5 | 7.5 | 3 |
| 踏空落地（Aliengo），% | **100** | 90 | 90 | 5 | 0 | 65 | 0 |

<a id="conclusion"></a>

## 5　结论

本文建立了学习型运动控制与经典内模控制之间的联系。实机实验表明，关节编码器和 IMU 提供的信息足以支持本文考察的运动任务。相较于回归，对比学习得到的表示对噪声更稳健，样本效率也更高。据作者所知，这是首个借助 Isaac Gym 的大规模并行仿真、充分利用批次级信息学习运动控制的系统。

缺少视觉等外部感知仍限制了机器人能掌握的技能。未来工作将把该方法与外部感知结合，用于更具挑战性的环境和更高层次的任务。

## 致谢

本研究得到上海人工智能实验室支持。

<a id="refs"></a>

## 参考文献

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

<a id="app-a"></a>

## 附录 A　超参数

<a id="rewards"></a>

### A.1　奖励函数

训练使用的奖励项取自 Kumar 等（2021）、Agarwal 等（2023）、Margolis 与 Agrawal（2023）和 Fu 等（2021）。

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

$\sigma=0.25$ 控制跟踪奖励随误差衰减的尺度。$h^{\rm target}$ 是相对地面的期望机身高度。$p_z^{\rm target}$ 与 $p_z^i$ 分别为机体坐标系中足端的期望高度与第 $i$ 只脚的实际高度，$v_{xy}^i$ 为该足端在同一坐标系水平面内的速度。

### A.2　域随机化

本文方法及对照方法在训练时采用表 6 的域随机化设置，取自 Wu 等（2022）和 Nahrendra 等（2023）。

**表 6**　各参数的随机化区间。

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

### A.3　训练地形

训练场包含斜坡、粗糙斜坡、楼梯和离散障碍。两类斜坡的坡角均为 0° 至 40°。粗糙斜坡还叠加均匀噪声，幅度随难度从 ±1 cm 增至 ±8 cm。楼梯踏面宽度在 20–40 cm 之间随机选取，阶高为 5–23 cm。离散障碍的高度变化幅度为 ±5 cm 至 ±15 cm。

以整数 $L\in\{0,\ldots,9\}$ 标记地形难度，对应原文的地形等级。各级地形的构造如下。

- **斜坡（10%）**：坡角为 $(40L/9)^\circ$。
- **粗糙斜坡（20%）**：坡角同上，噪声幅度为 $(1+7L/9)$ cm。
- **楼梯（60%）**：阶高为 $(5+18L/9)$ cm。
- **离散障碍（10%）**：高度幅度为 $(5+10L/9)$ cm。

### A.4　训练超参数

**表 7**　通用训练设置、PPO 与混合内模的超参数。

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

**译注**　表 1 报告 2 亿个训练样本，第 3.4 节给出 4,096 个并行环境、每次展开 100 步、共 1,000 次展开。若按每环境每步计一次转移，相乘为 4.096 亿次。表 7 另列批大小为 4096 × 200。原文没有说明这些数字之间的换算关系，此处保留各处报告值。

<a id="app-b"></a>

## 附录 B　实验细节

### B.1　实机基准设置

**楼梯。** 短楼梯场景包含两段楼梯，每段 5 级，阶高 16 cm，踏面宽 27 cm。宇树 A1 连续通过两段楼梯才计为成功。长楼梯由数百级台阶组成，阶高 17 cm，踏面宽 25 cm。指标为 Aliengo 在不停步的情况下能连续登上的台阶数。图 6(a) 左、右列分别给出这两个场景。

**未见地形。** 组合地形让碎石路段与楼梯交替出现，统计 Aliengo 成功通过三次交替的比例。可变形斜坡由两张软床搭成，统计 A1 成功穿越斜坡的比例。见图 6(b) 上、下两图。

**抗扰。** 图 6(c) 中的四项任务分别考察以下能力。

- **后腿拖物（左上）。** 将木箱系在 A1 的后腿上，模拟障碍物拖住一条腿、阻碍行进的情形，测量 A1 仍能拖动的木箱最大质量。
- **摆锤撞击（右上）。** 从 107 cm 高处释放悬挂重物，从侧面撞击 A1，测量机器人受撞后仍能恢复平衡的最大重物质量。原文表 2、表 4 将此项写作 *Vertical Hit*（竖直撞击），本节写作 *Lateral hit*（侧向撞击）。译表统一按装置称为“摆锤撞击”。
- **负载行走（左下）。** 测量 A1 能一边行走一边承载的最大质量。
- **踏空落地（右下）。** 让 Aliengo 从 42 cm 高的平台踏空落下，统计落地后仍保持平衡的比例。

<div class="paper-figure">

![三类实机定量基准场景](HIMLoco_figures/fig6.png)

**图 6**　（a）短楼梯与长楼梯；（b）训练未见的组合地形与可变形斜坡；（c）后腿拖物、摆锤撞击、负载行走和踏空落地。各场景的定量结果见表 2 和表 4。

</div>

### B.2　仿真基准设置

对每类地形，分别测试纯线速度、纯角速度和联合速度三类指令。指令的三个分量依次为纵向线速度、横向线速度和绕竖直轴的角速度。在斜坡和粗糙斜坡上测试两档范围：

$$
[-1,1]\,\mathrm{m/s}\times[-1,1]\,\mathrm{m/s}\times[-1,1]\,\mathrm{rad/s},
$$

$$
[-2,2]\,\mathrm{m/s}\times[-1,1]\,\mathrm{m/s}\times[-2,2]\,\mathrm{rad/s}.
$$

其他地形均采用第一档范围。测试纯线速度时将目标角速度置零，测试纯角速度时将目标线速度置零。联合测试中，两类速度均可变化。所有测试指令均在相应范围内均匀采样。按附录 A.3 的定义，测试地形等级为 1、2、3、4，各占 25%。

### B.3　原型数量消融

默认使用 16 个原型，等于四类训练地形的类别数的平方。图 7 比较了不同原型数下的训练曲线。作者报告，随原型数增加，性能逐步改善，达到 64 后开始下降。过于稀疏的表示不足以刻画环境动力学，但也无需像直接回归那样拟合稠密表示。

原型数还会影响训练速度与最终表现。较多原型能加快早期学习，但过多会牺牲最终性能。使用较少原型时，初期进展可能较慢，最终得分却可能更高。如何在两者之间选取适当数量，仍值得研究。

<div class="paper-figure">

![原型数量对线速度跟踪的影响](HIMLoco_figures/fig7.png)

**图 7**　不同原型数下，归一化线速度跟踪得分随训练迭代的变化。横轴为训练迭代次数，纵轴为平均归一化线速度跟踪得分。各曲线分别对应 2、4、8、16、32、64、128 和 512 个原型。

</div>

### B.4　户外实验

我们还在更多真实户外场景中评估了策略。图 8 展示了其中部分场景，完整运动过程见[项目视频](https://junfeng-long.github.io/HIMLoco/)。

<div class="paper-figure">

![四足机器人户外敏捷性测试](HIMLoco_figures/fig8.png)

**图 8**　不同户外场景的实机快照，包括草地、台阶和碎石路面。

</div>
