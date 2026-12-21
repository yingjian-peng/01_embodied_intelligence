<link rel="stylesheet" href="pdf.css" media="print">

# 利用大规模并行深度强化学习在几分钟内学会行走

<div class="paper-meta">

Nikita Rudin¹˒²，David Hoeller¹˒²，Philipp Reist²，Marco Hutter¹  
¹ 苏黎世联邦理工学院　² NVIDIA

rudinn@ethz.ch　dhoeller@ethz.ch　preist@nvidia.com　mahutter@ethz.com

arXiv:2109.11978v3 [cs.RO]，2022 年 8 月 19 日

</div>

## 摘要

本文介绍并研究了一种训练方案，利用工作站上的单块 GPU 进行大规模并行计算，为真实世界中的机器人任务快速生成策略。我们分析并讨论了在大规模并行条件下，训练算法的不同组成部分对策略最终性能和训练时间的影响。此外，我们还提出了一种受游戏启发的新型课程，适合同时训练数千台仿真机器人。

我们通过训练四足机器人 ANYmal 在困难地形上行走来评估这一方法。采用并行方法，训练平坦地形上的策略用时不到 4 分钟，训练不平整地形上的策略用时 20 分钟。与以往工作相比，训练速度提高了数个数量级。最后，我们将策略迁移到真实机器人上，以验证这一方法。我们开源了训练代码，希望借此加快基于学习的足式运动领域的后续研究。[https://leggedrobotics.github.io/legged_gym/](https://leggedrobotics.github.io/legged_gym/)

<div class="paper-keywords">

**关键词**　强化学习，足式机器人，从仿真到实机的迁移

</div>

<div class="paper-figure">

![数千台机器人在仿真中学习行走](base_loca_RL_figures/fig1.png)

**图 1**　数千台机器人在仿真中学习行走。

</div>

## 1　引言

深度强化学习（DRL）正逐渐成为机器人领域的有力工具。足式运动 [1]、操作 [2] 和导航 [3] 等任务已经借助这些新工具得到解决，研究人员还在不断攻克更具挑战性的任务。训练策略所需的数据量随任务复杂度的增加而增大。因此，大多数工作都侧重于先在仿真中训练，再将策略迁移到真实机器人上。如今，使用现有仿真器完整地训练一个智能体，往往需要数天甚至数周。例如，OpenAI 的方块姿态调整任务训练了长达 14 天，而其解魔方策略的训练则耗时数月 [4]。深度强化学习还需要调整超参数才能得到合适的解，这意味着必须依次重复耗时的训练过程，使问题更加突出。因此，采用本文介绍的大规模并行方法缩短训练时间，可以在相同的时间内对训练方案进行更多次迭代，从而有助于提高 DRL 策略的质量，缩短从训练到部署的时间。

本文研究大规模并行对同策略（on-policy）深度强化学习算法的影响，并讨论应如何调整标准强化学习问题的表述及最常用的超参数，以便在高度并行的条件下高效学习。此外，我们提出一种受游戏启发的新型课程，它能根据策略的表现自动调整任务难度。所提出的课程结构易于实现，无需调参，适合大规模并行训练。MuJoCo [5]、Bullet [6] 和 RaiSim [7] 等常用机器人仿真器都具备高效的多体动力学实现。然而，这些仿真器是为在 CPU 上运行而开发的，并行度有限。本文使用 NVIDIA 的 Isaac Gym 仿真环境 [8]，它能在 GPU 上同时运行仿真和训练，并行仿真数千台机器人。

以往已有研究在分布式系统中探索过大规模并行训练 [4, 9]。这些系统由数千个联网的 CPU 组成，每个 CPU 运行一个独立的仿真实例。通过对不同工作进程的梯度取平均来实现并行，同时保持每个智能体提供的样本数不变。这样一来，每次策略更新的批大小就达到了数百万个样本，虽能改善学习过程的动态特性，却未能使总训练时间达到最优。与此同时，近期的一些工作致力于提高仿真吞吐量，缩短标准 DRL 基准任务的训练时间。文献 [10] 提出将并行仿真与多 GPU 训练相结合的框架，利用数百个并行智能体实现快速训练。在视觉导航领域，研究人员采用大批量仿真来提高训练吞吐量 [11]。此外，已有研究表明，GPU 加速的物理仿真可以显著缩短 Humanoid 奔跑任务的训练时间 [12]。在 Google 的 TPU 上运行的可微仿真器也被证明能大幅加速多项任务的训练 [13]。我们在文献 [10, 12] 的基础上进一步提高并行度，优化训练算法，并将这一方法应用于一项具有挑战性的真实机器人任务。

让足式机器人在非结构化环境中实现具备感知能力的动态运动是一项艰巨的任务。直到不久前，研究人员还只能借助复杂的基于模型的方法部分展示这一能力 [14, 15]。基于学习的方法正逐渐成为一种有前景的替代方案。对于四足机器人，已有研究使用 DRL 训练出对高度起伏的地面具有鲁棒性的盲行策略 [16]（训练 12 小时）。通过将学习与最优控制技术相结合，研究人员实现了困难地形上的感知运动 [17, 18]（分别训练 82 和 88 小时）。最近，一种完全基于学习的方法在这一场景中表现出很强的鲁棒性 [19]（训练 120 小时）。类似地，双足机器人也已通过训练学会在楼梯上盲行 [20]（未报告训练时间）。

使用我们的方法，只需一块 GPU，不到 20 分钟就能训练出具备感知能力的策略。我们还处理了从仿真迁移到真实硬件所带来的复杂问题。这一迁移对性能和鲁棒性提出了更高的要求，也为整个方法提供了明确的验证。在几分钟内训练出这些行为，带来了许多令人振奋的新可能性，从自动调参到利用特定环境的扫描数据进行定制训练。

## 2　大规模并行强化学习

现有的同策略强化学习算法分为数据采集和策略更新两部分。对于神经网络而言，策略更新对应于反向传播，很容易在 GPU 上并行执行。数据采集的并行化则没有这么简单。每一步都包括策略推理、仿真以及奖励和观测的计算。目前常用的流程在 CPU 上执行仿真、计算奖励和观测，由此产生的通信瓶颈使 GPU 不适合承担策略推理。众所周知，通过 PCIe 传输数据是 GPU 加速中最薄弱的环节，其耗时可达单纯用 GPU 处理数据所需时间的 50 倍 [21]。此外，使用 CPU 采集数据时，每次更新策略都必须向 GPU 发送大量数据，拖慢了整个过程。

利用多个 CPU 核心启动大量进程，每个进程为一个智能体运行仿真，可以实现有限的并行。然而，智能体数量很快就会受到核心数和内存占用等因素的限制。我们利用 Isaac Gym 在 GPU 上端到端地完成数据采集和策略更新，探索大规模并行的潜力，从而显著减少数据复制并提高仿真吞吐量。

### 2.1　仿真吞吐量

影响仿真总吞吐量的主要因素是并行仿真的机器人数量。现代 GPU 可以并行处理数万条指令。类似地，Isaac Gym 的 PhysX 引擎能在一次仿真中处理数千台机器人。我们还对整个流程中的其他计算进行了向量化，使其在机器人数量增加时具有良好的扩展性。

在同一个仿真中运行数千台机器人带来了一些新的挑战。例如，所有机器人必须共用一个地形网格，而且很难在每次重置时更改网格。为解决这一问题，我们将所有类型和难度等级的地形并排铺设，构建一个完整的网格。通过在网格上实际移动机器人，我们就能改变它们所处的地形等级。在补充材料中，我们给出了流程中各部分的计算耗时，考察了这些耗时随机器人数量的变化情况，并介绍了优化仿真吞吐量的其他技术。

### 2.2　深度强化学习算法

我们的工作基于自行实现的近端策略优化（PPO）算法 [22]。这一实现将所有运算和数据存储都放在 GPU 上。为了高效地从数千台并行运行的机器人那里学习，我们对算法做了几项必要的修改，并调整了一些常用超参数的取值。

#### 2.2.1　超参数调整

在 PPO 等同策略算法中，每次策略更新之前，都使用固定策略采集指定数量的数据。这一批大小 $B$ 是决定学习能否成功的关键超参数。数据过少时，梯度噪声过大，算法无法有效学习。数据过多时，样本开始重复，算法无法从中提取更多信息。这些样本浪费了仿真时间，拖慢了整个训练过程。

批大小为 $B=n_{\mathrm{robots}}n_{\mathrm{steps}}$，其中 $n_{\mathrm{steps}}$ 是每次策略更新前每台机器人执行的步数，$n_{\mathrm{robots}}$ 是并行仿真的机器人数量。由于我们将 $n_{\mathrm{robots}}$ 提高了几个数量级，就必须选取较小的 $n_{\mathrm{steps}}$，使 $B$ 保持在合理范围内，从而优化训练时间。在同策略强化学习算法中，这样的设置尚未得到广泛研究。

事实表明，$n_{\mathrm{steps}}$ 不能任意减小。算法需要具有连贯时序信息的轨迹才能有效学习。尽管理论上可以利用单个时间步的信息，但我们发现，当步数低于某个阈值时，算法无法收敛到最优解。这可以用我们采用的广义优势估计（GAE）[23] 来解释，该方法需要多个时间步的奖励才能发挥作用。对于我们的任务，当提供的连续步数少于 25 步，即仿真时间不足 0.5 秒时，算法就很难有效学习。

必须区分 $n_{\mathrm{steps}}$ 与触发超时和重置的最大回合长度。我们将最大回合长度设为 20 秒。环境在达到这一最长时限时重置，而不会在每次迭代后重置，因此一个回合可以跨越多次策略更新。这限制了并行训练的机器人总数，使我们无法充分利用 GPU 的全部计算能力。

进行反向传播时，我们将一批数据划分成若干小批，每一份的大小即为小批大小（mini-batch size）。我们发现，在大规模并行的应用场景中，将小批大小设得远高于通常的推荐值是有益的。我们使用包含数万个样本的小批，观察到这样可以稳定学习过程，同时不会增加总训练时间。

#### 2.2.2　重置处理

训练过程中，每当机器人摔倒时都必须重置。此外，还要每隔一段时间重置一次，让机器人持续探索新的轨迹和地形。PPO 算法包含一个评论家网络（Critic），用于预测无限时域内未来折扣奖励之和。重置破坏了这一无限时域假设，如果处理不当，可能导致评论家网络的性能下降。由于评论家网络可以预测失败或到达目标引起的重置，这两类重置不会造成问题。然而，超时引起的重置无法预测，因为我们没有在观测中提供回合内已经过的时间。

解决办法是区分这两种终止方式，并在发生超时时，将未来折扣奖励的无穷和的期望值加到奖励中。换言之，我们用评论家网络自身的预测值对其目标值进行自举。文献 [24] 已经讨论过这一解决方案。有趣的是，广泛使用的 Gym 环境接口 [25] 没有区分这两种情况，Stable-Baselines [26] 等流行实现也忽略了这一区别。¹

在考察了多种实现之后，我们发现，许多实现通过假设环境永不超时，或只在一批数据采集的最后一步超时，避开了这一重要细节。在我们的设置中，每批数据里每台机器人执行的步数很少，而一个长度合理的回合会覆盖多个批次的数据采集，因此不能作出这样的假设。我们修改了标准 Gym 接口，使其能够检测超时，并实现了上述自举方法。在补充材料中，我们展示了这一方法对总奖励和评论家网络损失的影响。

<div class="paper-note">

¹ Spinning Up [27] 的 PPO 实现在算法内部跟踪回合长度，采用了相同的自举方法，从而绕开了 Gym 接口的限制。

</div>

## 3　任务描述

四足机器人必须学会在跟踪机身航向和线速度指令的同时，穿越包括不平整地面、斜坡、楼梯和障碍物在内的困难地形。我们使用 ANYbotics 的 ANYmal C 机器人完成了大部分仿真和实机部署实验。此外，我们还在仿真中为 ANYmal B、加装机械臂的 ANYmal C 和宇树 A1 机器人训练策略，以展示该方法更广泛的适用性。

### 3.1　受游戏启发的课程

<div class="paper-figure">

![随机粗糙地形、斜坡、楼梯和离散障碍物](base_loca_RL_figures/fig2.png)

**图 2**　仿真训练和测试所用的地形类型。（a）起伏为 0.1 m 的随机粗糙地形。（b）倾角为 25° 的斜坡。（c）台阶宽 0.3 m、高 0.2 m 的楼梯。（d）高度可达 ±0.2 m 的随机离散障碍物。

</div>

我们选取能代表真实环境的地形。如图 2 所示，我们通过程序生成五类地形，即平地、斜坡、随机粗糙地形、离散障碍物和楼梯。各块地形均为边长 8 m 的正方形，彼此拼接铺设。机器人从地形中心出发，接收随机生成的航向和速度指令，在指令的驱动下穿越地形。这些指令在整个回合中保持不变。斜坡和楼梯按金字塔形布置，以便机器人能沿任意方向通过。

以往研究已经表明，采用自动调整任务难度的课程有助于学习复杂的运动策略 [28, 29, 16]。同样，我们发现，先在较简单的地形上训练策略，再逐渐提高地形复杂度至关重要。我们的方案受文献 [16] 启发，用一种受游戏启发的新型自动课程替代了粒子滤波方法。每台机器人都被分配一种地形类型和一个表示该地形难度的等级。对于楼梯和随机障碍物，我们将高度从 5 cm 逐渐增加到 20 cm。对于斜坡，则将倾角从 0° 增加到 25°。

如果一台机器人成功越过所在区域的边界，其等级就会提高，下次重置时将从更困难的地形上出发。然而，如果回合结束时机器人的位移小于按目标速度应行进距离的一半，其等级就会再次降低。通过最高等级的机器人会被送回随机选取的等级，以增加多样性并避免灾难性遗忘。这样做的好处在于，无需任何外部调参，就能让机器人在与其表现相匹配的难度下训练。该方法分别调整每种地形的难度等级，并为我们提供有关训练进度的直观反馈和定量反馈。当机器人都已到达过最高等级，并在随机回到不同等级后均匀分布在所有地形上时，我们就可以认为它们已经完全学会完成这项任务。

<div class="paper-figure">

![自动课程训练中策略更新 500 次和 1,000 次后的机器人分布](base_loca_RL_figures/fig3.png)

**图 3**　4,000 台机器人按照自动课程在各块地形上逐级前进。上图和下图分别为策略更新 500 次和 1,000 次后的情形。机器人从第一排（最靠近相机的一排）开始训练，逐步进入更困难的地形。

</div>

所提出的课程结构非常适合大规模并行训练。有了数千台机器人，我们可以直接用它们在课程中的当前进度表示策略的性能分布，无需用生成器网络学习这一分布 [30]。此外，我们的方法无需调参，易于并行实现，处理开销接近于零。我们消除了粒子滤波方法中重新采样和重新生成地形的计算开销。

图 3 展示了两个不同训练阶段中机器人在各类地形上的进展。对于复杂地形，机器人需要更多次训练迭代才能达到最高等级。迭代 500 次后机器人的分布表明，虽然策略已能使机器人穿越斜坡并下楼梯，但上楼梯和跨越障碍物还需要更多训练。迭代 1,000 次后，机器人在所有地形类型上都已到达最困难的等级，并分散在整张地图上。我们总共训练 1,500 次迭代，使策略收敛到最佳性能。

### 3.2　观测、动作与奖励

策略接收机器人的本体感知测量值以及机身周围的地形信息。观测包括机身线速度和角速度、重力向量测量值、关节位置和速度、策略上一次选取的动作，以及在机身周围的网格上采样得到的 108 个地形测量值。每个测量值为地形表面与机器人机身之间的高度差。

总奖励由九项加权求和得到，详见补充材料。主要奖励项鼓励机器人跟踪速度指令，同时避免机身沿其他轴产生非期望速度。为了使运动更平滑、更自然，我们还对关节力矩、关节加速度、关节目标位置的变化和碰撞施加惩罚。膝部或小腿发生接触，以及足部与竖直表面接触，都视为碰撞。机身发生接触则视为撞地，并触发重置。最后，我们额外添加一项奖励，鼓励机器人迈出更大的步子，使其动作在视觉上更美观。我们对所有地形使用相同的奖励，只训练一个策略。

动作被解释为发送给电机的期望关节位置。电机端的 PD 控制器据此产生电机力矩。与其他工作 [16, 20] 不同，我们的奖励函数和动作空间均不含任何依赖特定步态的要素。

### 3.3　为从仿真迁移到实机所作的补充

为了使训练得到的策略适合迁移到实机，我们对地面摩擦系数进行随机化，向观测中添加噪声，并在回合中随机推搡机器人，让它们学会更稳定的站姿。每台机器人的摩擦系数均从 $[0.5,1.25]$ 中均匀采样。每隔 10 秒施加一次推力，使机器人机身在 $x$ 和 $y$ 两个方向上的速度变化可达 ±1 m/s。噪声大小依据机器人上的实测数据确定，详见补充材料。

ANYmal 机器人使用串联弹性执行器，其动力学相当复杂，难以在仿真中建模。因此，我们沿用以往工作 [1] 的方法，使用神经网络根据关节位置指令计算力矩。不过，我们简化了模型的输入。以往的做法是将固定时间步上的历史测量值拼接起来，将全部信息送入标准前馈网络。我们只将当前测量值提供给长短期记忆（LSTM）网络。这一设置的一个潜在缺点是，策略无法像以往工作中那样获得执行器的时序信息。我们尝试了多种通过策略的记忆机制提供这些信息的方法，但发现它们并不能改善最终性能。

## 4　结果

### 4.1　大规模并行的影响

本节研究并行机器人数量对策略最终性能的影响。为了用总奖励作为衡量性能的单一代表性指标，我们必须取消课程。否则，性能更好的策略会遇到难度更大的任务，总奖励反而随之降低。因此，我们降低了楼梯和障碍物的最大台阶高度以简化任务，直接在全部难度范围内训练机器人。

首先，我们设定基线，取 $n_{\mathrm{robots}}=20\,000$、$n_{\mathrm{steps}}=50$，对应的批大小为 100 万个样本。使用如此大的批次可以得到最好的策略，代价是训练时间相对较长。

随后，我们在保持批大小不变的同时增加机器人数量。这样，每次策略更新前每台机器人所执行的步数就会减少。在这种情况下，训练时间随机器人数量的增加而缩短，但如果机器人数量过多，策略性能就会下降。我们从 128 台机器人开始，这相当于以往 CPU 实现的并行度，然后逐渐增加到 16,384 台。这已接近我们在工作站的单块 GPU 上运行 Isaac Gym 时，能够在粗糙地形上仿真的最大机器人数量。

<div class="paper-figure">

![机器人数量、批大小、回合总奖励与训练时间之间的关系](base_loca_RL_figures/fig4.png)

**图 4**　（a）在不同机器人数量和 3 种批大小下，策略更新 1,500 次后，单个回合总奖励的均值和标准差（共运行 5 次）。红色表示使用 20,000 台机器人、批大小为 100 万个样本的理想情况。（b）相同实验的总训练时间。（c）奖励随总训练时间的变化。颜色表示机器人数量，形状表示批大小（圆形为 49,152，叉号为 98,304，三角形为 196,608）。图中左上方的点（以绿色突出显示）代表最理想的配置。

</div>

图 4 将这些结果与基线进行比较，使我们能在策略性能和训练时间之间选择最有利的折中方案。我们观察到两种有趣的现象。首先，机器人数量过多时，性能会急剧下降。这可以用每台机器人的采样时域过短来解释。正如预期的那样，增大批大小会提高总奖励，时域过短所产生的影响也会推迟出现。这意味着在性能下降之前，我们可以使用更多的机器人。

另一方面，当机器人数量低于某个阈值后，随着机器人数量减少，性能也会缓慢下降。我们认为，这是因为每台机器人执行的步数较多，而相邻时间步的间隔相对较短，因而样本非常相似。这意味着在样本数量相同的情况下，数据的多样性较低。换言之，机器人数量较少时，样本与独立同分布这一标准假设的偏差更大，这似乎对训练过程有明显影响。

就训练时间而言，在机器人数量增至 4,000 台之前，加速效果近乎线性，此后仿真吞吐量的增长开始放缓。由此可见，增加机器人数量既有利于提高最终性能，也有利于缩短训练时间。但机器人数量存在上限，超过该上限后，同策略算法就无法有效学习。将批大小增至远高于类似工作中的常用值似乎很有益处。遗憾的是，训练时间也会随之增加，因此必须在两者之间权衡。从第三幅图可以看出，对于这一特定任务，使用 2,048 至 4,096 台机器人，批大小取约 10 万或 20 万个样本，能达到最佳折中。

### 4.2　仿真

在仿真和部署实验中，我们使用的策略由 4,096 台机器人并行训练得到。训练时批大小为 98,304 个样本，在不到 20 分钟内完成了 1,500 次策略更新。² 我们首先在仿真中测量所训练策略的性能。为此，我们进行了鲁棒性和通行能力测试。对于每种地形，我们指令机器人以较高的前向速度穿越具有代表性难度的地形，并测量成功率。成功的定义是机器人能够穿越地形，且机身不发生任何接触。

<div class="paper-note">

² 训练硬件为 i9-11900K CPU 和 NVIDIA RTX A6000 GPU。显存需求见补充材料。

</div>

<div class="paper-figure">

![楼梯、离散障碍和斜坡难度增加时的通行成功率](base_loca_RL_figures/fig5.png)

**图 5**　随着地形复杂程度增加，受测策略的成功率。机器人从地形中心出发，前向速度指令为 0.75 m/s，侧向速度指令在 $[-0.1,0.1]$ m/s 范围内随机选取。（a）上楼梯、下楼梯和通过离散障碍物的成功率。（b）上坡和下坡的成功率。

</div>

图 5 给出了不同地形上的结果。对于楼梯，当台阶高度不超过 0.2 m 时，成功率接近 100%。这是我们训练时楼梯的最高难度，也接近机器人的运动学极限。随机障碍物似乎更具挑战性，成功率持续下降。需要指出的是，在这种情况下，由于相邻障碍物的高度可正可负，最大的台阶高差可达所报告高度的两倍。对于斜坡，我们观察到，当坡度超过 25° 时，机器人就无法再向上攀爬，但仍能学会向下滑行，成功率中等。

由于奖励和动作空间都比较简单，策略可以自由采用任何步态和行为。有趣的是，策略总会收敛到对角小跑步态，但行为中经常出现异常，例如拖着一条腿行走，或机身高度过高或过低。调整奖励权重后，我们能够得到满足所有约束且可迁移至真实机器人的策略。

为验证该方法的泛化能力，我们采用相同的设置为多种机器人训练策略。我们使用了装有固定机械臂的 ANYmal C 机器人，机械臂使其重量增加了约 20%。我们还使用了 ANYmal B 机器人，它的尺寸与前者相近，但运动学和动力学特性有所不同。在这两种情况下，无需修改奖励或算法超参数，就能重新训练出性能非常相近的策略。

接下来，我们使用宇树 A1 机器人。它的尺寸更小，重量仅为原来的四分之一，腿部构型也有所不同。此时，我们移除了 ANYdrive 电机的执行器模型，降低了 PD 增益并减小了力矩惩罚，同时修改了默认关节构型。尽管机器人的尺寸变小了，我们仍能训练出一种动态运动策略，使其学会通过相同的地形。

最后，我们将该方法用于 Agility Robotics 的双足机器人 Cassie。我们发现，要获得行走步态，必须增加一项鼓励单足站立的奖励。加入该项后，就能在与四足机器人相同的地形上训练 Cassie。图 6 展示了这些机器人。

<div class="paper-figure">

![仿真中的四种机器人](base_loca_RL_figures/fig6.png)

**图 6**　仿真中装有固定机械臂的 ANYmal C、ANYmal B、A1 和 Cassie。

</div>

### 4.3　从仿真迁移到实机

在真实机器人上，我们保持策略固定。我们根据机器人传感器的测量值计算观测，将其输入策略，再把策略产生的动作作为目标关节位置直接发送给电机。我们不做任何额外的滤波，也不检查是否满足约束。地形高度测量值通过查询高程图获得，该图由机器人根据激光雷达扫描数据构建。

遗憾的是，这张高程图远不够准确，导致策略从仿真迁移到实机后鲁棒性有所下降。我们观察到，这些问题主要出现在高速运动时，因此将部署在硬件上的策略所接收的最大线速度指令降至 0.6 m/s。机器人能够上下楼梯，并以动态方式应对障碍物。图 7 和补充视频展示了部分实验。为了克服地形建图不准确或状态估计漂移带来的问题，文献 [19] 的作者实现了一套教师–学生训练方案，即使在不利条件下也能表现出出色的鲁棒性。我们计划在未来的工作中将这两种方法结合起来。

<div class="paper-figure">

![运动策略在真实机器人上的部署](base_loca_RL_figures/fig7.png)

**图 7**　将训练用时不到 20 分钟的运动策略部署在真实机器人上。

</div>

## 5　结论

本文表明，使用同策略深度强化学习算法，可以在几分钟内完成一项复杂的真实机器人任务的训练。我们采用端到端的 GPU 计算流程，并行仿真数千台机器人，再结合所提出的课程结构，证明了与以往工作相比，训练时间可以缩短数个数量级。我们讨论了为有效利用大规模并行训练而需要对学习算法及标准超参数作出的多项调整。借助快速训练流程，我们进行了多次训练，简化了训练方案，只保留必要的组成部分。我们表明，使用简单的观测空间和动作空间，以及相对直接的奖励设计，无需鼓励特定步态或提供运动基元，就能完成该任务。

本研究的目的并非获得性能和鲁棒性都达到最高水平的策略。若要实现这一目标，还可以将许多其他技术融入训练流程。我们旨在证明，使用这一训练方案，能够在创纪录的短时间内训练出仍可在真实硬件上使用的策略。我们希望改变其他研究人员对真实应用所需训练时间的看法，也希望本工作能为今后的研究提供参考。我们预计许多其他任务也将受益于大规模并行训练。通过缩短未来这些机器人任务的训练时间，我们可以大幅加快这一领域的发展。

## 致谢

感谢 Mayank Mittal、Joonho Lee、Takahiro Miki 和 Peter Werner 提出的宝贵建议以及在硬件实验中给予的帮助，同时感谢 Isaac Gym 和 PhysX 团队一直以来的支持。

## 参考文献

<div class="paper-references">

[1] **学习足式机器人的敏捷动态运动技能**。J. Hwangbo, J. Lee, A. Dosovitskiy, D. Bellicoso, V. Tsounis, V. Koltun, and M. Hutter. Learning agile and dynamic motor skills for legged robots. Science Robotics, 4(26), 2019.

[2] **采用异步异策略更新的机器人操作深度强化学习**。S. Gu, E. Holly, T. Lillicrap, and S. Levine. Deep reinforcement learning for robotic manipulation with asynchronous off-policy updates. In IEEE International Conference on Robotics and Automation (ICRA), May 2017.

[3] **用于机器人导航的基于广义计算图的自监督深度强化学习**。G. Kahn, A. Villaflor, B. Ding, P. Abbeel, and S. Levine. Self-supervised deep reinforcement learning with generalized computation graphs for robot navigation. In IEEE International Conference on Robotics and Automation (ICRA), 2018.

[4] **用机械手解魔方**。OpenAI, I. Akkaya, M. Andrychowicz, M. Chociej, M. Litwin, B. McGrew, A. Petron, A. Paino, M. Plappert, G. Powell, R. Ribas, J. Schneider, N. Tezak, J. Tworek, P. Welinder, L. Weng, Q. Yuan, W. Zaremba, and L. Zhang. Solving rubik’s cube with a robot hand, 2019.

[5] **MuJoCo：面向基于模型控制的物理引擎**。E. Todorov, T. Erez, and Y. Tassa. Mujoco: A physics engine for model-based control. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2012.

[6] **PyBullet：面向游戏、机器人和机器学习物理仿真的 Python 模块**。E. Coumans and Y. Bai. Pybullet, a python module for physics simulation for games, robotics and machine learning. http://pybullet.org, 2016–2021.

[7] **求解接触动力学的逐接触点迭代方法**。J. Hwangbo, J. Lee, and M. Hutter. Per-contact iteration method for solving contact dynamics. IEEE Robotics and Automation Letters, 3(2), 2018. URL www.raisim.com.

[8] **Isaac Gym：面向机器人学习的高性能 GPU 物理仿真**。V. Makoviychuk, L. Wawrzyniak, Y. Guo, M. Lu, K. Storey, M. Macklin, D. Hoeller, N. Rudin, A. Allshire, A. Handa, and G. State. Isaac gym: High performance GPU based physics simulation for robot learning. In Conference on Neural Information Processing Systems (NeurIPS) Datasets and Benchmarks Track, 2021.

[9] **丰富环境中运动行为的涌现**。N. Heess, D. TB, S. Sriram, J. Lemmon, J. Merel, G. Wayne, Y. Tassa, T. Erez, Z. Wang, S. M. A. Eslami, M. A. Riedmiller, and D. Silver. Emergence of locomotion behaviours in rich environments. CoRR, abs/1707.02286, 2017.

[10] **深度强化学习加速方法**。A. Stooke and P. Abbeel. Accelerated methods for deep reinforcement learning. CoRR, abs/1803.02811, 2018.

[11] **面向深度强化学习的大批量仿真**。B. Shacklett, E. Wijmans, A. Petrenko, M. Savva, D. Batra, V. Koltun, and K. Fatahalian. Large batch simulation for deep reinforcement learning. In International Conference on Learning Representations (ICLR), 2021.

[12] **用于分布式强化学习的 GPU 加速机器人仿真**。J. Liang, V. Makoviychuk, A. Handa, N. Chentanez, M. Macklin, and D. Fox. Gpu-accelerated robotic simulation for distributed reinforcement learning. In Conference on Robot Learning (CoRL), 2018.

[13] **Brax：面向大规模刚体仿真的可微物理引擎**。C. D. Freeman, E. Frey, A. Raichuk, S. Girgin, I. Mordatch, and O. Bachem. Brax - a differentiable physics engine for large scale rigid body simulation. In 35th Conference on Neural Information Processing Systems (NeurIPS) Datasets and Benchmarks Track, 2021.

[14] **自主 Spot：利用足式运动在极端环境中进行长距离自主探索**。A. Bouman, M. F. Ginting, N. Alatur, M. Palieri, D. D. Fan, T. Touma, T. Pailevanian, S.K. Kim, K. Otsu, J. Burdick, and A.-a. Agha-Mohammadi. Autonomous spot: Long-range autonomous exploration of extreme environments with legged locomotion. In IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2020.

[15] **实地作业中的 ANYmal：使用四足机器人完成海上高压直流输电平台的工业巡检**。C. Gehring, P. Fankhauser, L. Isler, R. Diethelm, S. Bachmann, M. Potz, L. Gerstenberg, and M. Hutter. Anymal in the field: Solving industrial inspection of an offshore hvdc platform with a quadrupedal robot. In Field and Service Robotics, 2021.

[16] **学习在困难地形上的四足运动**。J. Lee, J. Hwangbo, L. Wellhausen, V. Koltun, and M. Hutter. Learning quadrupedal locomotion over challenging terrain. Science Robotics, 5(47), 2020.

[17] **DeepGait：利用深度强化学习进行四足步态规划与控制**。V. Tsounis, M. Alge, J. Lee, F. Farshidian, and M. Hutter. Deepgait: Planning and control of quadrupedal gaits using deep reinforcement learning. IEEE Robotics and Automation Letters, PP, 03 2020.

[18] **使用深度强化学习实现四足运动的实时轨迹适应**。S. Gangapurwala, M. Geisert, R. Orsolino, M. Fallon, and I. Havoutis. Real-time trajectory adaptation for quadrupedal locomotion using deep reinforcement learning. In IEEE International Conference on Robotics and Automation (ICRA), 2021.

[19] **野外的 ANYmal：鲁棒的零样本感知运动**。T. Miki, J. Lee, L. Wellhausen, V. Koltun, and M. Hutter. Wild anymal: Robust zero-shot perceptive locomotion. Submitted to Science Robotics, 2021.

[20] **利用从仿真到实机的强化学习实现双足机器人盲行通过楼梯**。J. Siekmann, K. Green, J. Warila, A. Fern, and J. W. Hurst. Blind bipedal stair traversal via sim-to-real reinforcement learning. CoRR, abs/2105.08328, 2021.

[21] **数据在哪里？为何不回答这个问题就无法比较 CPU 和 GPU 的性能**。C. Gregg and K. Hazelwood. Where is the data? why you cannot debate cpu vs. gpu performance without the answer. In IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2011.

[22] **近端策略优化算法**。J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov. Proximal policy optimization algorithms. CoRR, abs/1707.06347, 2017.

[23] **使用广义优势估计实现高维连续控制**。J. Schulman, P. Moritz, S. Levine, M. Jordan, and P. Abbeel. High-dimensional continuous control using generalized advantage estimation. In Proceedings of the International Conference on Learning Representations (ICLR), 2016.

[24] **强化学习中的时间限制**。F. Pardo, A. Tavakoli, V. Levdik, and P. Kormushev. Time limits in reinforcement learning. CoRR, abs/1712.00378, 2017.

[25] **OpenAI Gym**。G. Brockman, V. Cheung, L. Pettersson, J. Schneider, J. Schulman, J. Tang, and W. Zaremba. Openai gym, 2016.

[26] **Stable Baselines**。A. Hill, A. Raffin, M. Ernestus, A. Gleave, A. Kanervisto, R. Traore, P. Dhariwal, C. Hesse, O. Klimov, A. Nichol, M. Plappert, A. Radford, J. Schulman, S. Sidor, and Y. Wu. Stable baselines. https://github.com/hill-a/stable-baselines, 2018.

[27] **深度强化学习入门**。J. Achiam. Spinning up in deep reinforcement learning, 2018. URL https://spinningup.openai.com/en/latest/.

[28] **配对式开放探索者（POET）：持续生成日益复杂多样的学习环境及其解**。R. Wang, J. Lehman, J. Clune, and K. O. Stanley. Paired open-ended trailblazer (POET): endlessly generating increasingly complex and diverse learning environments and their solutions. CoRR, abs/1901.01753, 2019.

[29] **AllSteps：课程驱动的踏石行走技能学习**。Z. Xie, H. Y. Ling, N. H. Kim, and M. van de Panne. Allsteps: Curriculum-driven learning of stepping stone skills. Proceedings of ACM SIGGRAPH / Eurographics Symposium on Computer Animation, 2020.

[30] **为强化学习智能体自动生成目标**。C. Florensa, D. Held, X. Geng, and P. Abbeel. Automatic goal generation for reinforcement learning agents. In Proceedings of the 35th International Conference on Machine Learning (ICML), volume 80 of Proceedings of Machine Learning Research, 2018.

</div>

<a id="appendix"></a>

## 附录 A

### A.1　仿真吞吐量分析

<div class="paper-figure">

![环境单步及一次学习迭代各部分的计算耗时](base_loca_RL_figures/fig8.png)

**图 8**　（a）环境执行一步的计算耗时。（b）批大小为 $B=98\,304$ 个样本时，一次学习迭代的总耗时。

</div>

图 8 给出了环境执行一步时各部分的计算耗时，以及不同机器人数量下一次学习迭代所需的总时间。从图 8（a）可以看出，仿真是最耗时的步骤，其耗时随机器人数量的增加而缓慢增长。计算观测和奖励的耗时排在第二位，同样随机器人数量的增加而缓慢增长。策略网络和执行器网络的推理耗时则几乎保持不变。图 8（b）展示了采集固定数量的样本并更新策略所需的总时间。随着并行机器人数量增加，除学习步骤外，其他各部分的总耗时均有所减少。学习步骤的耗时与机器人数量无关。

图 9 考察了开启和关闭图形渲染时，训练不同数量的机器人所需的 GPU 显存。可以看到，开启渲染时，运行 4,096 台机器人需要 9 GB 显存。关闭图形输出时，6 GB 即可。在平坦地形上，这两个数值分别降至 7 GB 和 5 GB。

<div class="paper-figure">

![平坦地形与粗糙地形上训练不同数量机器人时的显存占用](base_loca_RL_figures/fig9.png)

**图 9**　在平坦地形和粗糙地形上，以 $B=98\,304$ 个样本为批大小训练不同数量的机器人时，GPU 显存的使用情况。

</div>

在第 A.1.1 节和第 A.1.2 节中，我们介绍用于优化仿真吞吐量的其他技术。

#### A.1.1　时间步长

为使吞吐量最大化，需要尽可能增大仿真时间步长。策略以 50 Hz 的频率运行。为了获得稳定的仿真结果，每执行一步策略，都需要执行多步执行器计算和仿真。由于计算量随这些额外步数成比例增加，我们希望尽可能减少这些步数。我们发现，不能使用小于 0.005 秒的时间步长。0.005 秒对应于每执行一步策略就执行四步仿真。这一限制源于执行器网络（近似离散时间 PD 控制器）变得不稳定，与仿真本身无关。

#### A.1.2　接触处理

仿真器的大量计算时间花在接触检测与处理上。减少潜在接触对的数量可以提高仿真吞吐量。我们对机器人模型进行了优化，仅保留必要的碰撞体，即足部、小腿、膝部和机身。

地形分辨率对接触处理的优化起着重要作用。高度场是一种非常常用的地形表示方法，它在均匀网格上定义高度。然而，这种表示有一个缺点，即无法生成竖直表面。要用陡坡近似竖直台阶，就需要很高的分辨率，这会降低仿真性能。为此，我们将低分辨率高度场转换成三角网格，并对竖直表面进行修正。

最后，在 PhysX（Isaac Gym 的物理引擎）中，尽管不同机器人之间的接触会被忽略，引擎仍会检测这些接触。因此，机器人在地形上的布置会影响计算负载。让机器人彼此离得更远非常有利。在本文介绍的课程中，训练开始时需要将许多机器人放在彼此相近的位置，但随着训练推进，它们很快就会分散开来。此外，一旦机器人学会避免撞地，机身和膝部发生接触的次数就会减少，代价高昂的重置操作也会随之减少。我们观察到，训练最初几分钟的仿真耗时与训练结束时相差约一倍。

### A.2　超时自举的影响

我们比较了对超时进行和不进行特殊处理时的总奖励及评论家网络损失，以分析第 2.2.2 节所述的超时奖励自举方法的影响。图 10 展示了平坦地形和粗糙地形两项任务的结果。可以看到，不使用自举时，评论家网络损失较高，相应的总奖励也较低。尽管不加入这一处理也可以成功学习，但加入后能大幅降低评论家网络损失，使两项任务的总奖励均提高约 10% 至 20%。

<div class="paper-figure">

![平坦地形和粗糙地形上有无超时自举的总奖励与评论家网络损失](base_loca_RL_figures/fig10.png)

**图 10**　训练时在超时处使用和不使用奖励自举的总奖励与评论家网络损失对比。

</div>

### A.3　奖励项

<div class="paper-table">

**表 1**　符号定义。

| 物理量 | 符号 |
|---|---|
| 关节位置 | $\mathbf q_j$ |
| 关节速度 | $\dot{\mathbf q}_j$ |
| 关节加速度 | $\ddot{\mathbf q}_j$ |
| 目标关节位置 | $\ddot{\mathbf q}_j^{*}$ |
| 关节力矩 | $\boldsymbol\tau_j$ |
| 机身线速度 | $\mathbf v_b$ |
| 机身角速度 | $\boldsymbol\omega_b$ |
| 机身线速度指令 | $\mathbf v_b^{*}$ |
| 机身角速度指令 | $\boldsymbol\omega_b^{*}$ |
| 碰撞次数 | $n_c$ |
| 足部腾空时间 | $\mathbf t_{\mathrm{air}}$ |
| 环境时间步长 | $dt$ |

</div>

<div class="paper-table">

**表 2**　奖励项定义。其中 $\phi(x):=\exp\!\left(-\frac{\lVert x\rVert^2}{0.25}\right)$，$z$ 轴与重力方向对齐。

| 奖励项 | 定义 | 权重 |
|---|---|---|
| 线速度跟踪 | $\phi(\mathbf v_{b,xy}^{*}-\mathbf v_{b,xy})$ | $1dt$ |
| 角速度跟踪 | $\phi(\omega_{b,z}^{*}-\omega_{b,z})$ | $0.5dt$ |
| 线速度惩罚 | $-v_{b,z}^2$ | $4dt$ |
| 角速度惩罚 | $-\lVert\boldsymbol\omega_{b,xy}\rVert^2$ | $0.05dt$ |
| 关节运动 | $-\lVert\ddot{\mathbf q}_j\rVert^2-\lVert\dot{\mathbf q}_j\rVert^2$ | $0.001dt$ |
| 关节力矩 | $-\lVert\boldsymbol\tau_j\rVert^2$ | $0.00002dt$ |
| 动作变化率 | $-\lVert\dot{\mathbf q}_j^{*}\rVert^2$ | $0.25dt$ |
| 碰撞 | $-n_{\mathrm{collision}}$ | $0.001dt$ |
| 足部腾空时间 | $\sum_{f=0}^{4}(t_{\mathrm{air},f}-0.5)$ | $2dt$ |

</div>

### A.4　PPO 超参数

<div class="paper-table">

**表 3**　训练受测策略所用的 PPO 超参数。与文献 [9] 类似，我们采用基于 KL 散度的自适应学习率（*），相应算法见算法 1。

| 超参数 | 取值 |
|---|---|
| 批大小 | 98,304（4,096 × 24） |
| 小批大小 | 24,576（4,096 × 6） |
| 训练轮数 | 5 |
| 裁剪范围 | 0.2 |
| 熵系数 | 0.01 |
| 折扣因子 | 0.99 |
| GAE 折扣因子 | 0.95 |
| 目标 KL 散度 $kl^{*}$ | 0.01 |
| 学习率 $\alpha$ | 自适应 $^{*}$ |

</div>

<div class="paper-algorithm">

**算法 1**　自适应学习率的计算

$kl \leftarrow \mathrm{KL}(\pi_{\mathrm{new}},\pi_{\mathrm{old}})$  
**若** $kl > 2kl^{*}$ **则**  
　　$\alpha \leftarrow \max(10^{-5},\alpha/1.5)$  
**否则**  
　　**若** $kl < 0.5kl^{*}$ **则**  
　　　　$\alpha \leftarrow \min(10^{-2},1.5\alpha)$  
　　**结束条件判断**  
**结束条件判断**

</div>

### A.5　观测中的噪声水平

<div class="paper-table">

**表 4**　观测中各分量的噪声尺度。对于每个元素，从给定尺度的均匀分布中采样一个噪声值，加到观测值上。

| 观测分量 | 噪声尺度 |
|---|---|
| 关节位置 | ±0.01 rad |
| 关节速度 | ±1.5 rad/s |
| 机身线速度 | ±0.01 m/s |
| 机身角速度 | ±0.2 rad/s |
| 投影重力 | ±0.05 rad/s² |
| 机身线速度指令 | 0 m/s |
| 机身角速度指令 | 0 rad/s |
| 测得的地形高度 | ±0.1 m |

</div>
