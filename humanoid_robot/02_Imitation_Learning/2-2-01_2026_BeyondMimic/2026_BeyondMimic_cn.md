<link rel="stylesheet" href="pdf.css" media="print">

# BeyondMimic：通过引导扩散从运动跟踪迈向通用人形机器人控制

<div class="paper-meta">

Qiayuan Liao¹\*†，Takara E. Truong²†，Xiaoyu Huang¹†，Yuman Gao¹，  
Guy Tevet²，Koushil Sreenath¹‡，C. Karen Liu²‡

¹ 美国加利福尼亚大学伯克利分校，伯克利，CA 94720  
² 美国斯坦福大学，斯坦福，CA 94305

\* 通信作者，邮箱 [qiayuanl@berkeley.edu](mailto:qiayuanl@berkeley.edu)  
† 同等贡献，署名顺序由抛硬币决定。  
‡ 同等指导，署名顺序与抛硬币的结果相呼应，另一实验室的导师列在最后。

arXiv:2508.08241v4 [cs.RO]，2025 年 11 月 13 日

</div>

## 摘要

人形机器人有着与人相似的形态，这使其在获得人类运动技能所具有的敏捷性和多面性方面具备独特优势。从人类示范中学习为获得这些能力提供了一条可扩展的途径。然而，以往工作要么产生不自然的动作，要么依赖针对特定动作的调参才能达到令人满意的自然程度。此外，这些方法往往针对特定动作或目标，缺乏灵活组合多种技能的能力，在解决未见过的任务时尤其如此。

我们提出 BeyondMimic。这一框架既能扩展到多种动作，又能在应对未见过的下游任务时将它们无缝组合。其核心是一套简洁的运动跟踪方法。只用一套配置和一组共享超参数，就能掌握一系列极为敏捷的行为，包括腾空侧手翻、旋转踢、翻转踢和冲刺跑，同时在动作的类人程度上达到当前最先进水平。

为了超越对已有动作的简单模仿，我们提出统一的潜在扩散模型，使目标设定更加灵活，支持任务间无缝切换以及这些敏捷行为的动态组合。借助分类器引导这一扩散模型特有的、在测试时针对新目标进行优化的技术，我们的模型能够进一步解决训练中从未遇到的下游任务，包括运动补全、摇杆遥操作和避障，并将这些技能零样本迁移到真实硬件上。本工作拓展了从人体运动中大规模习得类人运动技能的能力边界，推进了无缝运动合成，使泛化能力和任务适应性超越训练时的设定，为人形机器人开辟了新的研究方向。

## 1　引言

人们长久以来一直憧憬这样的未来：人形机器人在日常环境中与我们共同生活和工作。它们能像《星际迷航：下一代》（1987—1994）中的 Data 一样，在为人类设计的环境中执行多种任务，像《阿童木》（2009）中的阿童木一样敏捷自如地穿行于复杂世界，也能像《超能陆战队》（2014）中的大白一样，通过自然、轻柔的互动与人协作。要实现这一愿景，就需要赋予人形机器人像我们一样运动和交互的智能，使它们能用肢体语言表达意图，在人类环境中流畅行动，在共同任务中默契配合。本工作朝这一愿景迈出了一步。

人形机器人的形态与人类相似，这为它们获得和我们一样的技能提供了有利条件。从人类示范中学习是一种可扩展的技能习得方式，能自然地捕捉人类水平的敏捷性和类人行为。然而，控制问题的高维性使协调数十个关节与执行器极具挑战。浮动基座又增加了一层复杂性，单是稳定地保持平衡就很困难，更不用说像人一样自然地运动。相比之下，人类不仅能习得体育运动和舞蹈等敏捷技能，还极为灵活多能。我们可以根据任务需要在众多运动技能间转换，也能通过组合已有技能解决简单的新任务。赋予机器人同样的敏捷性、自然性和多面性，仍是机器人学的一大挑战。

人形机器人控制历来主要沿着将简化动力学与分层控制相结合的模型驱动范式发展（1，2）。实际应用中，几个低频规划器针对质心（CoM）、动量、接触时序和落脚位置等粗粒度变量生成未来轨迹（1，3–8）。随后，高频底层控制器使用保真度更高的模型，仅着眼于近期，跟踪这些参考量（1，9–12）。这种分工使计算量可控，但简化也带来了局限。运动学和动力学近似模型常产生不自然的动作，例如质心高度恒定或膝盖始终弯曲（13–15），使机器人只能利用全部运动范围中的一小部分。通过设计动量代价来改善运动质量的尝试引入了一些摆臂和上身旋转，但仅限于局部风格调整，未能恢复整体的类人协调性（16，17）。此外，将整套控制系统迁移到现实世界后，高动态动作中还会出现显著的未建模动力学和建模误差（18）。对地面翻滚等接触丰富的技能，基于模型且显式描述接触的规划仍然很困难（19）。

为克服这些挑战，基于学习的方法，特别是强化学习（RL），已成为很有前景的选择。借助恰当的奖励塑形和仿真到现实迁移，经过 RL 训练的人形机器人如今能够在平地（20）和斜坡（21，22）上行走、爬楼梯（23，24）、跑步（25）、穿越踏脚石或窄梁等高难度地形（26，27），甚至实现基本的柔顺控制（28）。然而，这些成果依赖为特定任务手工设计和调节的奖励，每增加一种行为都必须重新设计，因而扩展到庞大技能库的成本高得难以承受。此外，由于“自然”和“像人”很难写成显式优化项，手工设计的目标常产生不停踏步、屈膝和冲击过大等不自然的动作。尽管已有通过质心动量优化改善摆臂等针对性方案（29），它们仍局限于特定情形，无法泛化到多种动作。

另一条很有前景的途径是利用大规模人体运动数据，直接学习人类水平的技能。在基于模型的方法中，人体运动轨迹库可为在线控制器提供有效的热启动，取得了令人鼓舞的结果（30，31）。但这些方法在实验室以外的环境中仍难以保证鲁棒性。相比之下，利用 RL 通过运动跟踪从人体运动中学习，已经产生了敏捷而自然的技能，但部署时的适应性有限。具体而言，采用 DeepMimic 式奖励设计（32）已能实现跳跃和转身（33）、单腿平衡（34），乃至连续的武术动作（35）。但这些策略依赖针对动作的调参，无法泛化到训练所见动作之外。作为改进，对抗运动先验（AMP）（36）为特定任务控制学习运动“风格”（37），能泛化到具体运动片段之外，但这类策略通常无法跨任务复用，需要从头训练。

为提高通用性，以往工作主要采取两条路线。第一条是分层控制，将与任务无关的运动跟踪器（38–41）与任务级运动规划器（42，43）结合。这样可以在新任务中复用所学技能，但通常会牺牲敏捷性和自然性，而且由于二者分开训练，会出现规划器与控制器不匹配的问题（44，45）。为避免这种不匹配，第二条路线用多任务生成模型直接学习运动分布。其中，基于变分自编码器（VAE）的模型已展现出敏捷性和技能组合能力（46，47）。然而，它们在训练时依赖显式目标条件，对避障或长时域导航等目标隐含或难以明确指定的任务泛化较差，会产生分布外的抖动动作，降低自然性（48），因而通用性仍然有限。

在此，我们提出可扩展的 BeyondMimic 框架。它从多样、无标注的人体运动中学习，并在推理时通过在线优化无缝合成这些动作，以解决现实世界中未见过的任务，使人形机器人获得人类水平的敏捷性、自然性和多面性。如图 1 和视频 S1 所示，我们的方法可在多种户外条件下部署，展示出超越以往人形机器人研究的敏捷而自然的动作。此外，我们首次在现实世界中部署了灵活的统一控制器，仅通过在线规划就能运用多种技能处理不同的下游任务，无需任何针对任务的训练、微调或策略优化。

<div class="paper-figure">

![图 1　框架概览](BeyondMimic_figures/fig1.png)

**图 1**　框架概览。**（A）** 通过运动跟踪，以可扩展且鲁棒的方式从人体运动中学习敏捷的类人行为。**（B）** 通过引导扩散，运用所学的多种运动技能，灵活控制机器人完成未见过的下游任务。

</div>

BeyondMimic 建立在两点关键认识上。第一，我们改变了为促进仿真到现实迁移而引入复杂 RL 设计的惯常做法。传统方案采用大幅度的域随机化、奖励正则化和复杂观测，补偿现实部署时仿真动力学过于理想化带来的偏差。然而，这往往会降低性能，迫使研究人员针对各个动作调参。我们表明，简洁且有原理依据的设计就能实现可扩展的高质量运动跟踪。为了让同一设计无需针对动作调参就能泛化，我们依据经典力学原理仔细建模机器人驱动系统，并确保系统实现得当，尽量减小延迟等部署差异。这种严谨的设计使我们只需对真正不确定的物理属性进行域随机化，就能保持鲁棒性，同时保留明确的控制目标。由此，除了能跨动作泛化的统一任务奖励外，奖励函数只需保留三个对保证行为符合物理规律至关重要的正则项。这套简洁高效的设计使 RL 训练变得直接。我们在多种技能和不同物理引擎中使用相同的模型参数、奖励函数和超参数，就能将类人行为零样本迁移到真实人形机器人上。

第二，通用性必须超越训练时的多样性。机器人部署后必须能够在测试时适应新目标。BeyondMimic 将 RL 训练出的原子技能合成为新序列，在测试时实现针对具体任务的零样本控制。关键在于，与 VAE 或 AMP 不同，扩散模型既能捕捉多种技能复杂的多模态分布，又支持在测试时针对新目标进行在线优化。具体来说，它们学习的是数据分布的梯度场（49），而非分布本身，因而能在测试时对任意可微目标进行基于梯度的优化，这一技术称为分类器引导。为利用这种能力，我们采用以预测控制方式运行的状态与动作联合扩散模型，允许同时针对未来状态和动作构造代价。这一独特的设计使单一的统一控制器能利用无标注数据解决航点导航、摇杆遥操作和避障等多种未见任务，同时保留原始人体运动的自然风格和动力学品质。

综上，BeyondMimic 提供了首个同时实现人类水平的敏捷性、类人行为和零样本多任务适应能力的统一框架。它将可扩展的人体运动学习与基于扩散的在线优化相结合，弥合了专用运动跟踪与通用任务适应之间的鸿沟，为人形机器人在日常人类环境中通过学习、适应和组合技能实现流畅运动与行动奠定了实践基础。


## 2　结果

我们的框架成功学会了控制人形机器人执行大量复杂的类人行为。我们分两部分介绍结果。首先，我们展示如何大规模学习多种人体运动，重点考察习得技能的多样性及其类人特质，包括敏捷性和自然性。其次，我们展示如何在推理时灵活组合这些技能并将其用于新用途。通过基于扩散的在线优化，我们的控制器能适应指令条件下的移动、场景感知导航和根据关键帧补全运动等未见过的新任务，还能在技能间平滑过渡，无需重新训练。

### 2.1　可扩展的人体运动学习

我们的框架展现了从多种人体运动中学习的可扩展性。通过运动跟踪，机器人只用一套问题表述和共享超参数，就成功学会了一系列敏捷、风格鲜明的类人技能，无需针对动作调参。

#### 2.1.1　多样化技能

我们总共使用约 2.5 小时的多样化人体运动进行训练，并在高保真仿真中成功验证了全部动作。为评估仿真到现实的迁移，我们在实体机器人上部署了 30 个代表性片段（共 15 分钟），表明在仿真中学到的技能能可靠地迁移到硬件上（图 2）。所展示的行为涵盖单腿站立、从不同姿势站起等静态或对平衡要求很高的动作，单腿跳、转身踢、向前跳并转体 180° 和 360°、侧手翻等高动态技能，以及老年人步态、连续舞蹈和体育动作等风格化或富有表现力的行为，都具有清晰可辨的类人特征。重要的是，许多具有挑战性的片段都与多项其他技能联合训练，整段参考运动超过 3 分钟。即便如此，策略仍能保留敏捷性和风格细节，说明统一的设计无需针对动作调参就能扩展到多种人体运动。视频 S2 列出了经过验证的动作。

<div class="paper-figure">

![图 2　在真实人形机器人上部署的多种运动跟踪策略](BeyondMimic_figures/fig2.png)

**图 2**　在真实人形机器人上部署的多种运动跟踪策略。从静态到高动态，从体育技巧到风格化动作，我们展示了对广泛动作的准确、鲁棒跟踪，体现了框架的可扩展性。共在硬件上部署 30 个不同的运动片段，限于篇幅，此处仅展示部分动作。完整动作集见视频 S2。

</div>

#### 2.1.2　人类水平的敏捷性

我们在有松软泥土、腐烂落叶和不平地面的户外环境中评估敏捷性，这些条件引入了训练中未出现过的可变形、不稳定接触。尽管面临这些新挑战，机器人仍完成了复杂的杂技组合和受武术启发的动作（图 3），包括腾空侧手翻。这项技能需要爆发式起跳、可控的空中旋转和准确落地，即使对受过训练的成年人也有难度。具体而言，腾空阶段机器人的峰值加速度达到 31 m/s²，骨盆角速度最高达 20 rad/s（平均 7.01 rad/s）。我们注意到，已有研究报道熟练的人类表演者在腾空动作中取得相近的数值（平均 7.75 rad/s）（50）。此外，落地干净利落，几乎无需恢复调整，表明空中姿态控制准确。这些结果表明，我们的框架在高动态动作中达到了人类水平的敏捷性。

我们的框架在接触丰富的控制中也表现出类人的敏捷性，包括连续两次侧手翻、贴地爬行和从地面跃起。它还复现了需要全身时序协调、富有表现力的体育动作，例如克里斯蒂亚诺·罗纳尔多的庆祝跳转，并能连续重复五次而不失稳定性或风格。相比之下，以往工作（33）仅报告了单次执行。

<div class="paper-figure">

![图 3　高动态杂技动作中展现的人类水平敏捷性](BeyondMimic_figures/fig3.png)

**图 3**　高动态杂技动作中展现的人类水平敏捷性。**（A）** 在真实森林环境中展示的一段连续动作，包括 180° 侧空翻（腾空侧手翻）、连续两次 180° 侧旋踢和一次 360° 翻转踢。**（B）** 机器人的姿态、线加速度和角速度，展示了运动的高动态特征。红、蓝、紫色阴影区间依次对应 180° 侧空翻、两次 180° 侧旋踢和 360° 翻转踢。

</div>

#### 2.1.3　自然的类人行为

如图 4A、B 所示，我们的框架在行走和跑步等不同任务中展现出自然的类人行为。为评估生物力学相似性，我们使用测力跑台（51，52）比较机器人和人类的地面反作用力（GRF）曲线，并按各自的总重力归一化。如图 4C 所示，机器人的 GRF 曲线形状与人类相近。行走时呈双峰，足跟着地峰和蹬地推进峰清晰可辨，跑步时呈单峰，加载与蹬地时刻也相吻合。行走时机器人的力峰更尖锐，反映出柔顺性较低，腿部的弹簧效应较弱。我们将其归因于缺少足趾关节，这限制了支撑期足部的滚动和蹬地。跑步时这一局限不太明显，因为每步仅接触一次，且接触时间较短，对柔顺离地阶段的需求较低。

此外，为定量评估人们感知到的自然程度，我们开展了一项用户研究（$N=77$），将我们的动作与宇树原生控制器产生的动作进行比较。后者是这款机器人上当前最先进的控制器。参与者观看了 20 对时长 5 秒的行走和跑步视频片段，分别来自我们的框架和宇树原生控制器，并选择哪个动作看起来“更像人、更自然”。我们采用双侧二项检验考察总体偏好（$\alpha=.05$），对每种步态分别进行检验，并采用 Bonferroni 校正（$\alpha=.025$）。总体而言，参与者明显更偏好 BeyondMimic（70.8% 对 29.2%，$p<.001$，Cohen’s $h=0.859$）。行走（57.0% 对 43.0%，$p<.001$，$h=0.281$）和跑步（84.7% 对 15.3%，$p<.001$，$h=1.532$）中的偏好均显著。

最后，我们展示了受到外部扰动时的类人恢复行为（图 4F）。行走中的机器人被轻轻拉住时，会保持柔顺，暂停并在原地站稳，松开后平滑地恢复行走，避免僵硬或夸张的反应。

<div class="paper-figure">

![图 4　行走和跑步时的类人自然性](BeyondMimic_figures/fig4.png)

**图 4**　行走和跑步时的类人自然性。**（A、B）** 在运动场上自然地跑步和行走。**（C）** 人与人形机器人行走和跑步时按体重归一化的 GRF 曲线对比，两者形状、接触力和时序相近。**（D）** 用户研究所用视频片段示例。**（E）** 针对“哪个看起来更像人、更自然？”的用户研究结果。与宇树原生行走和跑步控制器相比，参与者显著更偏好我们的策略。误差棒表示 95% 置信区间。**（F）** 走向目标时对干扰的自然反应。

</div>

### 2.2　通用人形机器人控制

本框架的一个关键优势是在推理时通过扩散引导合成敏捷的类人技能，无需重新训练即可完成未见任务。图 5A 展示了这一预测控制过程。模型先预测未来状态和动作，再迭代改进预测，逐步收敛到使指定速度代价最小的轨迹。重要的是，这一方法有别于在线轨迹优化。由于模型已获得多样且可行的运动技能作为先验，简单的任务专用代价就足以为未见任务触发适当行为。这省去了基于模型或基于学习的方法所需的大量正则项和行为塑形项，提供了通用性高得多的解决方案。

实验从三个方面展示了这种通用性，即以速度和航点指令为条件的移动、利用关键帧补全运动以组合敏捷技能，以及灵活的任务组合（图 5、图 6 和视频 S5、S6）。

<div class="paper-figure">

![图 5　通过引导扩散实现指令条件下的移动](BeyondMimic_figures/fig5.png)

**图 5**　通过引导扩散实现指令条件下的移动。**（A）** 摇杆控制下的扩散过程可视化。从高斯噪声出发，分布逐渐收敛，以满足右转指令。**（B）** 航点导航。机器人从多个起点出发，通过向前或向后行走到达目标。**（C）** 摇杆遥操作。机器人跟踪摇杆速度指令，即使受到冲击扰动，也能迅速恢复并继续执行后退指令。**（D）** 潜在空间的 t-SNE 可视化，展示从行走到跑步的转换。**（E）** 实机在速度指令下从行走转换为跑步。

</div>

#### 2.2.1　指令条件下的移动

首先，我们使用期望速度或航点目标展示了零样本指令移动。在这项任务中，策略接收指定线速度和偏航角速度的摇杆指令，或指示期望位置的航点目标（图 5）。在航点导航中（图 5B），策略从不同初始位置生成平滑稳定的轨迹到达目标。在摇杆控制下（图 5C），机器人展现出平滑的全向行走能力，能可靠地跟踪指令方向。即使遭受踢踹等强烈外部扰动，控制器依然鲁棒，继续追求任务目标。在更长时域的评估中，机器人能在跑道上连续跑过 50 m，说明它在长距离运动中也能保持稳定控制。仿真评估中，我们记录的行走和跑步平均速度跟踪误差分别为 12.14% 和 13.65%。

策略还展示了多模态移动行为，在相似指令下产生不同步态。例如，低速指令既可能产生稳健的行走步态，也可能产生轻快的慢跑步态，两者都像人一样自然且具有动力学稳定性。此外，仅给定期望速度，策略就实现了从行走到跑步的平滑步态转换（图 5D、E）。值得注意的是，这些转换在运动数据中很少出现，也没有标注，但控制器能在任务需要时自然地推断并复现它们。这与人类依据情境和意图实现流畅的技能转换、无需明确指定技能的方式十分相似。

#### 2.2.2　运动补全与任务切换

我们已在速度指令和航点引导下实现多模态移动，但许多敏捷的杂技动作需要约束更强、具有时间结构的目标。因此，我们进一步采用运动补全，超越较弱的速度或位置提示。用一组稀疏的未来关键帧引导策略生成平滑的中间动作，就能在线插入、切换和组合敏捷运动技能。如图 6A 所示，从摇杆控制的行走开始，我们每隔 0.2 s 注入一个期望侧手翻关键帧。扩散策略由此驱动机器人平滑过渡到侧手翻，并将离散关键帧补全为时间上连贯、连续的轨迹。侧手翻完成后，控制器平滑地回到指令控制的行走状态。

采用相同的补全设置，扩散模型能准确展示通过人体运动跟踪学到的多种高难度动作，以及自发形成的进入这些动作的过渡过程。模型从指令控制的移动平滑过渡到各种复杂技能，包括从行走到躺下再敏捷起身站立等接触丰富的行为，以及旋转踢和翻转踢等高动态运动。

除了灵活组合敏捷动作，这一基于在线优化的独特框架还支持在不同任务描述之间灵活切换。如图 6A（iii）所示，我们展示了连续三次侧手翻，并在前后衔接行走和跑步。这一长时域执行过程既展示了模式切换的鲁棒性和平滑性，更重要的是展示了在速度跟随与运动补全等不同任务之间自由往返切换的能力。

<div class="paper-figure">

![图 6　任务切换与组合](BeyondMimic_figures/fig6.png)

**图 6**　任务切换与组合。**（A）** 利用未来关键帧补全运动。（i）间隔 0.2 s 的期望未来关键帧。（ii）机器人从行走开始，补全过渡动作及关键帧间的中间动作，平滑完成侧手翻。（iii）在长时域执行中，四次以关键帧为条件的侧手翻与速度控制的行走、跑步交织，实现不同任务和动作之间多轮平滑切换，展示了任务设定的灵活性。**（B）** 真实环境中的避障。通过组合航点和避障代价展示场景感知导航。给定正前方目标时，机器人成功绕过障碍物并到达目标。

</div>

> 译注：正文描述为连续三次侧手翻，图 6A（iii）图注写作四次，两处均依原文。

#### 2.2.3　任务组合

除了切换任务，我们的框架还展示了直观组合任务的能力，这对以往大多数以目标为条件的控制器都是一项挑战。困难主要来自需要枚举的目标组合数量呈组合式增长。此外，有些任务在训练时难以全面覆盖，却能在测试时高效评估。我们的方法允许在推理时评估并优化多个目标，无需枚举所有可能性，从而解决了这一问题。由于各项代价简单且针对具体任务，可以灵活相加而不会形成需要大量调参的复杂目标，框架由此能在无需重新训练的情况下解决未见任务的组合。

作为灵活组合任务的例子，我们将航点跟踪代价与避障代价相结合，实现了简单的场景感知导航（图 6B）。由有符号距离场（SDF）构造的避障代价在每个去噪步骤中为整个预测时域提供距离梯度，引导预测轨迹远离障碍物。机器人因此成功绕过障碍物，到达目标航点。将航点项替换为摇杆跟踪代价后，相同的代价组合方式依然有效，即使用户输入与目标有中等程度的偏差，系统也能减少碰撞。

## 3　讨论

上述结果显著推进了已发表的人形机器人控制研究的最高水平。BeyondMimic 是一套可扩展的流程，直接从人体运动中学习，复现敏捷、自然的行为，并将它们合成为指向任务目标的动作，全程无需针对任务调参。通过学习多样的人体运动数据，模型习得数百种技能，在展现人类水平敏捷性的同时保留风格和自然特征。此外，模型不仅能记住完整的运动序列，还能无缝组合原子行为，生成新轨迹。

在本工作之前，人形机器人控制领域普遍认为，要实现鲁棒的实机迁移，就必须采用大幅度域随机化、手动增益调节和精心设计的正则项，以抵消巨大的仿真与现实差距。这些工作常涉及随机力矩扰动、模拟延迟，或精细调节奖励塑形项以惩罚接触力、滑移和绊步。我们表明，如此繁多的启发式手段并非必需。凭借有原理依据的奖励设计、适度的域随机化和细致的系统实现，我们的框架用统一的 RL 表述和一组共享超参数就能学习数百种不同动作。同一策略无需针对动作或机器人调参，就能直接迁移到硬件上，并保留敏捷性和自然的外观表现。

更重要的是，BeyondMimic 超越了模仿。我们首次证明，从无标注人体运动中学习的统一模型能够将自身技能合成、组合为连贯的序列，直接解决新的下游任务。通过在去噪过程中进行引导，控制器能在推理时预测和调整未来轨迹，针对新目标进行优化，从而有效地将规划与控制结合在同一模型中。因此，能冲刺或侧手翻的同一个模型，也能自主绕障导航、跟随摇杆速度指令，或在外部扰动下暂停并恢复，同时保持流畅的类人行为。整个训练过程与任务无关，无需标注数据，为通用人形机器人控制提供了一条可扩展的路径。

这一设计支持持续扩展。新运动数据能扩充技能集，无需重新定义目标或为每个任务重新训练。BeyondMimic 开源后已得到广泛采用，成为 MJLab 和 Unitree RL Lab 等公开强化学习代码库的默认方法（53，54）。更广泛地说，本工作将人形机器人控制从手动调参、针对特定动作的策略拓展到具有预测和泛化能力的范式，将高质量类人行为与控制和规划统一起来。我们认为，这是迈向人形机器人行为基础模型的一步。这类模型直接从人类示范中学习，并能跨动作、环境和目标泛化。

### 3.1　局限与未来工作

我们的方法有几项局限，也为未来工作提供了机会。扩散模型的表现取决于底层状态估计系统的质量，本体感知误差会直接传播到生成轨迹中。虽然潜在扩散的设计对含噪观测具有一定鲁棒性，但通过传感器融合或学习得到的估计器改进状态估计，仍是提升性能的有前景方向。

除感知噪声外，预测能力也有提升空间。当前系统在 0.64 s 的时域内预测轨迹，足以应对反应式控制和局部避障，但无法满足长时域规划任务的需要，例如对远处目标进行推理，或提前预判障碍物。此外，纳入历史信息对稳定未来预测至关重要，却也可能使模型即便在引导生效时仍陷入重复的运动模式。为此，我们采用较大的引导权重，但这又可能在模式切换或高方差状态下使去噪过程不稳定。因此，在引导扩散下，机器人一旦建立步态周期轨道就能保持稳定，却容易在动作开始和结束时踉跄。未来可探索消除或减少对历史信息的依赖，以改善响应能力和瞬态行为。

最后，在任务层面，基于引导的优化适用于粗粒度目标，对细粒度目标效果较差，仍需少量调节引导权重。未来可探索已有的扩散模型细粒度控制方法，例如监督微调（55，56）和适配器式控制层（57–59）。这些方法已在视觉领域被证明非常有效，有望无需大量重新训练或手动调权就能实现细粒度、可组合的轨迹控制。


## 4　材料与方法

### 4.1　概述

我们模型的目标是在各种未见过的下游任务上实现通用人形机器人控制，合成多样的动作并持续保持敏捷性和类人的自然性。

第一阶段，我们重点通过基于 RL 的可扩展运动跟踪学习多种人体运动。以往工作要么训练单个多技能策略（39，42），虽然具有可扩展性，却因 RL 探索不足而产生不自然的行为，要么分别学习针对特定动作的策略（34，35），虽然动作自然，却需逐个动作调参。我们发现，通用、简洁而高效的 RL 流程就足以实现可扩展的运动跟踪。通过共享一组超参数，该流程既保留人类水平的敏捷性和自然性，又具备推广到多种动作所需的可扩展性与一致性。

第二阶段，我们训练一个整合多种动作的统一扩散模型，以预测控制的方式实现富有表现力的技能组合与在线任务优化。使用扩散模型的主要动机是，它们天然支持通过分类器引导进行预测控制。这一在线优化过程将无条件生成引向针对具体任务的条件生成。与以往仅生成动作的扩散策略（60，61）相比，实现这一能力的关键是采用潜在状态与动作联合扩散模型。该模型隐式捕捉动作如何影响未来状态，使推理具有前瞻性。这种预测结构通过无缝合成已学技能，在未见场景中实现灵活控制。

训练完全在仿真中进行，采用制造商给出的最准确参数，不做额外的系统辨识。训练结束后，各阶段均零样本部署到实体机器人上。实现这种迁移的关键之一是我们的部署框架。它完全用 C++ 开发，并针对实时执行进行优化。该框架保证控制稳定、低延迟，策略推理与硬件执行精确同步，从而解决了仿真与现实差距的一项关键来源。尽管仅运行在 CPU 和性能一般的移动 GPU 上，这一实现仍使两个阶段都取得了良好的仿真到现实迁移效果，无需针对动作或机器人调参。

<div class="paper-figure">

![图 7　框架概览](BeyondMimic_figures/fig7.png)

**图 7**　框架概览。**（A）** 通过运动跟踪大规模学习多种人体运动。（i）以当前位姿为基准重新锚定目标运动，允许漂移和恢复，这对成功迁移到实机至关重要。（ii）通过 RL 用同一套方案和共享超参数跟踪多种动作，体现了对广泛技能的可扩展性。**（B）** 通过潜在状态与动作联合扩散模型实现通用控制。（i）阶段 1，通过 DAgger 训练 VAE，将多种运动跟踪策略压缩到平滑、有结构的潜在空间。（ii）阶段 2，用执行 VAE 产生的轨迹训练状态与潜变量联合扩散模型。推理时，从去噪后的潜变量解码出当前动作。**（C）** 借助测试时引导，在未见下游任务中零样本展现多种能力。

</div>

### 4.2　通过 RL 实现可扩展的人体运动跟踪

我们将可扩展的运动跟踪定义为一套适用于所有动作的框架。为每个动作单独训练一个策略，但共享问题表述和训练设置，在不牺牲运动质量的前提下尽可能减少新动作的调参工作。为此，我们提出一套有原理依据、与具体动作无关的流程，以类人的敏捷性和自然性跟踪人体运动。我们将运动跟踪表述为马尔可夫决策过程（MDP），使用 RL 求解，使该 MDP 下的期望累积奖励最大化。给定数分钟长的参考运动，流程对所有动作使用相同的 MDP 和超参数，生成可直接从仿真迁移到现实的运动跟踪策略。统一的设置使我们无需手动调参即可顺利扩展到数百种技能。

由于 MDP 的表述具有时间不变性，下文为清晰起见省略时间步 $t$。下标“ref”表示来自参考运动的量。除非另有说明，本节所有量均在世界坐标系中表示。

#### 4.2.1　跟踪目标

给定由人体运动重定向得到的参考运动，目标是在真实人形机器人上高保真地复现它，同时容许扰动和仿真与现实不匹配引起的全局漂移。我们从运动数据 $(\mathbf q^{\rm ref},\boldsymbol\nu^{\rm ref})$ 出发，每帧用广义位置和广义速度表示，即

$$
\begin{aligned}
\mathbf q^{\rm ref}&=(\mathbf p^{\rm ref},R^{\rm ref},\boldsymbol\theta^{\rm ref})\in\mathbb R^3\times SO(3)\times\mathbb R^{n_{\rm jnt}},\\
\boldsymbol\nu^{\rm ref}&=(\mathbf v^{\rm ref},\boldsymbol\omega^{\rm ref},\dot{\boldsymbol\theta}^{\rm ref})\in\mathbb R^3\times\mathbb R^3\times\mathbb R^{n_{\rm jnt}}.
\end{aligned}
$$

其中 $n_{\rm jnt}$ 是机器人关节数。通过正向运动学，对每个刚体连杆 $b\in\mathcal B$ 得到位姿 $T_b^{\rm ref}=(\mathbf p_b^{\rm ref},R_b^{\rm ref})$ 和速度旋量 $\mathcal V_b^{\rm ref}=(\mathbf v_b^{\rm ref},\boldsymbol\omega_b^{\rm ref})$，其中 $\mathcal B$ 为机器人全部刚体的集合。为避免间距很小的连杆造成冗余，我们选择一个精简的目标刚体集合 $\mathcal B_{\rm target}\subset\mathcal B$ 进行跟踪，其中包含末端执行器 $\mathcal B_{\rm ee}\subseteq\mathcal B_{\rm target}$。

训练中为提高鲁棒性而施加的扰动以及仿真与现实的差距，不可避免地导致全局漂移。为允许这种漂移并保留运动风格，策略应跟踪刚体的相对位姿而非全局位姿。如图 7A 所示，我们定义一个锚定刚体 $b_{\rm anchor}$（通常为根部或躯干），在以其为中心的坐标系中表示各刚体的期望位姿。锚定刚体本身直接跟随参考，即 $T_{\rm anchor}^{\rm des}=T_{\rm anchor}^{\rm ref}$。对任意非锚定刚体 $b\ne b_{\rm anchor}$，令

$$
T_b^{\rm des}=\mathcal A\left(T_b^{\rm ref},T_{\rm anchor}\right),
$$

其中 $\mathcal A(\cdot)$ 是对齐偏航角并保持高度的变换（见补充材料 S1），期望速度旋量保持不变，即 $\mathcal V_b^{\rm des}=\mathcal V_b^{\rm ref}$。由此得到运动跟踪目标

$$
\left(T_{\rm anchor}^{\rm des},\mathcal V_{\rm anchor}^{\rm des},\{T_b^{\rm des},\mathcal V_b^{\rm des}\}_{b\in\mathcal B_{\rm target}}\right).
$$

这一目标在保留运动风格的同时容许无害的全局漂移，改善了鲁棒性和仿真到现实的迁移效果。

#### 4.2.2　奖励

为尽可能提高跨动作迁移能力并减小特定动作带来的偏差，我们设计了简单且与具体动作无关的奖励，由统一的任务项和三个正则化惩罚项组成。

任务奖励在任务空间中采用统一表述和均匀权重，促进对所有目标刚体的准确跟踪。我们计算期望与实际位姿和速度旋量之间的位置、姿态、线速度和角速度跟踪误差 $\mathbf e_s$，其中 $s\in\{\mathbf p,R,\mathbf v,\boldsymbol\omega\}$。对每个 $s$，在所有目标刚体 $b\in\mathcal B_{\rm target}$ 上求均方误差 $\bar e_s$。每个 $\bar e_s$ 通过高斯形指数函数映射为 $r(\bar e_s,\sigma_s)=\exp(-\bar e_s/\sigma_s^2)$，各项的标称误差 $\sigma_s$ 根据经验确定。总任务奖励定义为

$$
r_{\rm task}=\sum_{s\in\{\mathbf p,R,\mathbf v,\boldsymbol\omega\}}r(\bar e_s,\sigma_s).
$$

还可选择加入锚定刚体的全局跟踪项，形式与 $r_{\rm task}$ 相同，但只使用位置和姿态误差 $\mathbf e_{\mathbf p,\rm anchor}$ 和 $\mathbf e_{R,\rm anchor}$。

以往工作使用许多为特定情形设计的正则项。我们只采用三个轻量、适用面广、能跨动作泛化的惩罚项，鼓励符合物理规律的行为。第一，关节限位惩罚 $r_{\rm limit}$ 鼓励关节位置保持在软限位内，避免损坏硬件。第二，动作变化率惩罚 $r_{\rm smooth}$ 促进相邻动作间的平滑过渡，防止策略产生过度抖动。第三，为惩罚自碰撞，我们在所有刚体 $b\notin\mathcal B_{\rm ee}$ 中统计自接触力超过预设阈值的刚体数量，合计为总接触惩罚 $r_{\rm contact}$。总奖励定义为

$$
r=r_{\rm task}-\lambda_l r_{\rm limit}-\lambda_s r_{\rm smooth}-\lambda_c r_{\rm contact},
$$

其中 $\lambda_l,\lambda_s,\lambda_c>0$ 为相应权重。权重与超参数详见 S1。

#### 4.2.3　观测与动作

我们采用连续、以机器人为中心且不堆叠历史帧的观测空间，简化训练并改善仿真到现实的迁移。策略输入的观测为

$$
\mathbf o=[\boldsymbol\psi,\mathbf e_{\rm anchor},\mathcal V_{\rm imu},\boldsymbol\theta-\boldsymbol\theta_0,\dot{\boldsymbol\theta},\mathbf a_{\rm last}],
$$

包括以下各项。

1. 参考运动的运动相位 $\boldsymbol\psi=[\boldsymbol\theta^{\rm ref},\dot{\boldsymbol\theta}^{\rm ref}]$，仅作为进度提示。策略的目的并非直接跟踪这些关节状态。
2. 锚定位姿误差 $\mathbf e_{\rm anchor}\in\mathbb R^9$，由位置误差 $\mathbf e_{\mathbf p,\rm anchor}$ 和六维姿态误差拼接而成。后者取自旋转误差矩阵 $R_{\rm anchor}^{\rm des}R_{\rm anchor}^{\top}$ 的前两列（Rot6D（62））。由于参考在全局坐标系中定义，该项提供保持平衡和校正漂移所需的最少全局提示。
3. 其他本体感知信息包括在 IMU 坐标系中表示的 IMU 速度旋量 $\mathcal V_{\rm imu}\in\mathbb R^6$，它有助于受推后的恢复、足部时序控制和稳定，还包括相对默认位置的关节位置 $\boldsymbol\theta-\boldsymbol\theta_0$、关节速度 $\dot{\boldsymbol\theta}$ 和上一动作 $\mathbf a_{\rm last}$。关节状态结合上一动作，可间接反映当前实际产生的关节力矩与接触情况。此外，上一动作配合动作平滑惩罚 $r_{\rm smooth}$ 有助于抑制高频抖动。

动作设计为归一化的关节位置设定值，即

$$
\boldsymbol\theta_{\rm sp}=\boldsymbol\theta_0+\boldsymbol\alpha\odot\mathbf a,
$$

其中 $\mathbf a\in\mathbb R^{n_{\rm jnt}}$ 是策略输出，$\boldsymbol\alpha$ 是逐关节动作缩放系数，$\odot$ 表示逐元素乘积。设定值作为位置 PD 控制器指令发送到底层电机驱动器以产生力矩。它们并非需要精确跟踪的位置目标或规划，而是用于塑造期望力矩的中间变量，因此我们有意不按关节运动学限位对其裁剪。

以往工作常用高关节阻抗（PD 增益）简化控制（32，33，39，63）。在自由空间中，高反馈增益抑制自然动力学并主导闭环动力学，使关节表现得像高刚度、高带宽的位置伺服器，跟踪近似于运动学回放。然而，这样的高阻抗设置在硬件上通常不实用。它会放大传感器噪声，降低吸收冲击所需的被动柔顺性，并掩盖当前关节状态与先前指令中隐含的力矩信息。补充材料 S1 详述了在高自由度人形系统上选择合理关节阻抗和动作缩放系数的启发式步骤。补充材料 S2 给出了关节阻抗调节的消融实验。

#### 4.2.4　域随机化

域随机化对成功实现仿真到现实迁移至关重要。但过度随机化会降低策略性能，使行为过于保守，无谓地增加训练难度。为在多种动作上实现可扩展训练并保持行为平滑自然，我们发现，保留少量域随机化项最为有效。实践中，我们对三类能很好地跨动作泛化的关键参数进行随机化，即地面摩擦系数与恢复系数、默认关节位置 $\boldsymbol\theta_0$（同时作用于动作和观测，以模拟关节零偏标定误差）以及躯干质心位置。此外，训练期间还施加随机速度扰动，提高对环境变化的鲁棒性。域随机化详见 S1。

#### 4.2.5　自适应采样

训练长运动序列的难点在于各片段的难度差异很大。以往工作（33，63）常对整条轨迹均匀采样，容易对简单部分过度采样，对困难部分采样不足，导致学习缓慢甚至无法收敛。为此，我们采用自适应采样策略，优先采样经验失败率较高的片段。当策略掌握困难片段、失败率下降后，采样器逐渐恢复均匀采样，保持对较简单区域的覆盖。


### 4.3　通过引导扩散实现通用人形机器人控制

实现通用控制的关键，是允许针对训练时未见的任务进行在线优化。扩散模型（64）除了捕捉多模态分布，还能通过梯度上升针对新目标优化输出，这一过程称为分类器引导。它最初用于图像生成（65），在 RL（66）和角色动画（67，68）中也已被证明有效。然而，利用这一能力并不容易，因为任务目标定义在状态空间中，典型策略却在动作空间中输出。一种办法是用正向动力学模型（69，70）弥合这一差距，但这类模型常受高维性和实时性要求的制约。受以往工作启发，我们在潜在扩散模型中联合建模状态和动作，并保持二者间的因果一致性，从而弥合差距。此外，模型会预测未来一小段时域内的轨迹，而非只建模下一步，使任务目标能够引导未来状态，进而以滚动时域控制的方式产生相应动作。

如图 7B 所示，潜在状态与动作联合扩散模型包括两部分。首先，我们利用多种运动跟踪策略训练变分自编码器（VAE），为扩散模型提供平滑的运动表示。其次，我们使用执行 VAE 时收集的潜变量训练状态与潜变量联合扩散模型。两部分都用无标注、与任务无关的数据训练。推理时，我们施加训练中未见的代价函数，引导状态与潜变量联合扩散模型朝期望轨迹演化，并用 VAE 解码器对输出的潜变量解码，产生关节级动作。

#### 4.3.1　潜在扩散模型

扩散模型是一类通过逆转渐进加噪过程来生成样本的生成模型（64）。在正向过程中，干净样本 $\mathbf x^0$ 被高斯噪声逐步扰乱。在反向过程中，使用随机朗之万动力学（71）对纯高斯噪声迭代去噪，产生干净样本。在此框架基础上，潜在扩散模型（LDM）（72）在较低维的潜在空间中执行扩散。该空间通常由 VAE 获得，其编码器 $\mathcal E$ 和解码器 $\mathcal D$ 通过 $\mathbf z=\mathcal E(\mathbf x)$ 和 $\hat{\mathbf x}=\mathcal D(\mathbf z)$ 在数据空间与潜在空间之间映射。通过最大化证据下界（ELBO）训练 VAE，对应的表达式为

$$
\mathcal L_{\rm VAE}=\mathbb E_{q_{\mathcal E}(\mathbf z\mid\mathbf x)}
[\|\mathbf x-\mathcal D(\mathbf z)\|^2]+\beta D_{\rm KL}
\left(q_{\mathcal E}(\mathbf z\mid\mathbf x)\,\|\,\mathcal N(\mathbf 0,\mathbf I)\right),
$$

其中 $D_{\rm KL}$ 表示 Kullback–Leibler 散度（73），$q_{\mathcal E}(\mathbf z\mid\mathbf x)$ 为编码器的后验分布。第一项促进准确重建，第二项由 $\beta$ 缩放，对潜在空间进行正则化。

本工作使用的 LDM 遵循去噪扩散概率模型（DDPM）（64）。它定义了由系数 $\{\alpha_k,\gamma_k,\sigma_k\}_{k=1}^K$ 参数化的噪声调度，控制直至最大扩散步 $K$ 的信号保留程度和噪声幅度。用 $\mathbf z^k$ 表示扩散步 $k$ 的含噪潜变量。在正向扩散过程中，干净数据 $\mathbf x^0$ 首先被编码为潜在表示 $\mathbf z^0=\mathcal E(\mathbf x^0)$，再依照扩散后验分布加噪至第 $k$ 步，即

$$
q_{\rm forward}(\mathbf z^k\mid\mathbf z^0)=\mathcal N\left(\sqrt{\bar\alpha_k}\mathbf z^0,(1-\bar\alpha_k)\mathbf I\right),
$$

其中 $\bar\alpha_k=\prod_{i=1}^k\alpha_i$。随后，训练神经网络 $z_\phi(\mathbf z^k,k)$，从含噪输入预测干净潜变量，损失为

$$
\mathcal L_{\rm Diffusion}=\mathbb E[\|z_\phi(\mathbf z^k,k)-\mathbf z^0\|^2].
$$

推理期间，反向过程通过迭代去噪将高斯噪声还原为干净潜变量，即

$$
\mathbf z^{k-1}=\alpha_k\left(\mathbf z^k-\gamma_k\big(\mathbf z^k-z_\phi(\mathbf z^k,k)\big)\right)+\sigma_k\mathcal N(\mathbf 0,\mathbf I).
$$

最后，解码器 $\mathcal D$ 将恢复的潜变量 $\mathbf z^0$ 映射回数据空间，得到 $\hat{\mathbf x}^0=\mathcal D(\mathbf z^0)$。

#### 4.3.2　用 LDM 建模轨迹

在我们的设定中，实现类人行为的预测控制等价于学习能产生协调类人运动的轨迹分布。我们将其表述为轨迹建模问题，并使用 LDM 表示该分布。轨迹由运动跟踪策略生成，作为一般类人行为的样本。重要的是，轨迹只包含状态与动作对，排除一切参考信息，因为目标是建模类人行为的内在分布，而非跟踪过程本身。

为保证空间一致性，我们对状态空间采用结合角色中心与偏航中心坐标系的混合参数化方式。轨迹由过去 $N$ 个时间步、当前时间步和未来 $H$ 个时间步组成。对轨迹中的每个时间步 $n\in[-N,H]$，状态 $\mathbf s_{t+n}$ 包含相对于时刻 $t$ 的当前根坐标系表示的根位姿 $(\mathbf p_{\rm imu}^{t+n},\mathbf R_{\rm imu}^{t+n})$ 和速度旋量 $(\mathbf v_{\rm imu}^{t+n},\boldsymbol\omega_{\rm imu}^{t+n})$，以及相对于时刻 $t+n$ 的局部根坐标系表示的刚体 $b\in\mathcal B_{\rm target}$ 的位置 $\mathbf p_b^{t+n}$ 和速度 $\mathbf v_b^{t+n}$。动作空间与运动跟踪策略相同，对应阻抗控制器的目标输入。状态参数化详见 S2 节。

对于这一轨迹建模问题，选择 LDM 而非常规扩散模型有两方面原因。第一，作为阻抗控制器设定值的动作空间极不规则，存在尖锐的力矩峰值，使直接扩散学习不稳定，并违背扩散模型的平滑性假设。第二，准确建模轨迹所需的大型扩散网络会引入不可忽略的推理延迟，使生成动作滞后于最新状态。相比之下，具有平滑运动表示的潜在空间非常适合扩散建模，轻量解码器可以利用最新观测将这些表示转换为精确且符合动力学的动作。

从人体运动中学习 LDM 分为两个阶段。首先，我们通过模仿接收观测 $\mathbf o$ 并输出动作 $\mathbf a$ 的运动跟踪策略，在潜在空间中获得运动表示。受以往工作（74）启发，我们用条件 VAE 编码参考运动，取代用普通 VAE 编码原始 PD 动作的做法，因为运动状态比原始动作更有结构，也更容易编码。编码器只接收参考运动分量，产生捕捉运动意图的潜在表示 $\mathbf z=\mathcal E(\boldsymbol\psi,\mathbf e_{\rm anchor})$。解码器再将这一潜变量与其他本体感知输入结合，重建动作

$$
\hat{\mathbf a}=\mathcal D(\mathbf z,[\mathbf g,\mathcal V_{\rm imu},\boldsymbol\theta,\dot{\boldsymbol\theta},\mathbf a_{\rm last}]),
$$

其中 $\mathbf g$ 表示在根坐标系中表达的投影重力向量。随后，利用 DAgger（75）和修正的 ELBO 训练 VAE，即

$$
\begin{aligned}
\mathcal L_{\rm VAE}={}&\mathbb E_{q_{\mathcal E}(\mathbf z\mid[\mathbf c,\mathbf e_{\rm anchor}])}[\|\hat{\mathbf a}-\mathbf a\|^2]\\
&+\beta D_{\rm KL}\left(q_{\mathcal E}(\mathbf z\mid\boldsymbol\psi,\mathbf e_{\rm anchor})\,\|\,\mathcal N(\mathbf 0,\mathbf I)\right).
\end{aligned}
$$

其次，在人体运动上运行训练好的 VAE，收集轨迹并将每个动作编码成潜变量，得到用于 LDM 训练的状态与潜变量轨迹

$$
\tau=[\mathbf s_{t-N},\mathbf z_{t-N},\ldots,\mathbf s_t,\mathbf z_t,\ldots,\mathbf s_{t+H},\mathbf z_{t+H}].
$$

我们将前述 LDM 表述应用到这一轨迹上，对每个状态和潜变量分别指定去噪步

$$
\mathbf k=[k_{\mathbf s_{t-N}},k_{\mathbf z_{t-N}},\ldots,k_{\mathbf s_t},k_{\mathbf z_t},\ldots,k_{\mathbf s_{t+H}},k_{\mathbf z_{t+H}}],
$$

使时域内各处可具有不同的噪声水平，以便补全观测和未来姿态。

LDM 采用自监督训练。给定干净轨迹 $\tau$ 和均匀采样的去噪步 $k_{s_i},k_{z_i}\sim\mathcal U(0,K)$，通过最小化以下损失，训练去噪网络 $z_\phi(\tau^{\mathbf k},\mathbf k)$ 从含噪版本 $\tau^{\mathbf k}$ 重建干净轨迹：

$$
\mathcal L_{\rm Diffusion}=\mathbb E[\|z_\phi(\tau^{\mathbf k},\mathbf k)-\tau\|^2].
$$

推理时，从高斯噪声出发，按下式迭代去噪以生成轨迹：

$$
\tau^{\mathbf k-1}=\alpha_{\mathbf k}\left(\tau^{\mathbf k}-\gamma_{\mathbf k}\big(\tau^{\mathbf k}-z_\phi(\tau^{\mathbf k},\mathbf k)\big)\right)+\sigma_{\mathbf k}\mathcal N(\mathbf 0,\mathbf I).
$$

这样逐步将样本去噪为干净、时序一致的状态与潜变量轨迹。最后，利用最新观测，从当前去噪后的潜变量 $\mathbf z_t$ 解码出当前动作。LDM 的详细架构和超参数见 S3 节。

#### 4.3.3　通过引导进行在线优化

为在推理时将上述与任务无关的 LDM 用于特定任务，我们通过分类器引导进行在线优化。与 GAN 和 VAE 等学习显式数据分布的其他生成模型不同，扩散模型学习数据分布本身的梯度场，即得分函数 $\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau)$。基于这一性质，应用贝叶斯法则可将无条件得分函数转换为条件得分函数：

$$
\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau\mid\boldsymbol\tau^*)=\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau)+\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau^*\mid\boldsymbol\tau),
$$

其中 $\boldsymbol\tau^*$ 表示期望或最优轨迹。只要能将条件梯度项 $\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau^*\mid\boldsymbol\tau)$ 写成可计算的形式，就可完全在推理时进行基于梯度的优化，无需重新训练。

为此，我们用可微的任务专用代价函数 $G(\boldsymbol\tau)$ 近似条件似然，量化采样轨迹满足任务目标的程度。令似然与代价的关系为 $p(\boldsymbol\tau^*\mid\boldsymbol\tau)\propto\exp(-G(\boldsymbol\tau))$，则条件梯度简化为

$$
\nabla_{\boldsymbol\tau}\log p(\boldsymbol\tau^*\mid\boldsymbol\tau)=-\nabla_{\boldsymbol\tau}G(\boldsymbol\tau).
$$

这一实用的表述允许扩散过程纳入任意可微代价函数作为优化目标，从而在推理时无需训练即可灵活控制机器人完成摇杆控制、避障和运动补全等多种未见任务。各任务的具体代价函数详见 S3。

### 4.4　方法验证

我们通过消融研究说明关键设计决策的依据。对运动跟踪，我们考察（i）重要的 MDP 参数和（ii）重置时的自适应采样。

#### 4.4.1　MDP 设计与参数

我们系统评估不同 MDP 设计选择对仿真到现实迁移性能的影响。为使评估有足够的挑战性并揭示有意义的差异，我们选取图 8A（ii–iii）所示的武术动作，每项实验重复三次，并用运动捕捉系统记录真值轨迹。得到的局部和全局跟踪误差见图 8A。

首先，我们考察观测中旋转表示的影响。使用四元数的基线跟踪误差较高，使用轴角表示的基线失败一次。相比之下，Rot6D 等平滑连续的形式取得了明显更好的实机迁移表现。以往工作（62）证明了 Rot6D 在训练中的优势，我们的结果表明，同一性质对实机迁移也很重要。这可能是因为不连续的表示会引起不稳定映射，使模型过拟合仿真特有的相关性，无法在硬件上泛化。

接下来，我们评估将时间历史加入观测的影响。尽管以往工作发现这有益处（76），但在我们的设置中，纳入历史信息会降低性能。我们推测，这是因为所用的域随机化很少。额外历史可能鼓励策略记住仿真特有的状态与动作模式，导致现实动力学下更大的分布偏移。

我们进一步以折算转动惯量（armature）为例，分析仿真到现实迁移性能对仿真中机械参数的敏感性。一些实践者为了数值稳定性会修改折算惯量，但我们发现，使用不准确的参数会明显降低跟踪精度。特别是完全忽略折算惯量（设为零）会导致关节加速度过大，在动态动作中引发摆动过度和自碰撞。折算惯量计算详见 S1。

最后，我们研究部署流程中延迟的影响。通过人为注入延迟，我们发现，即使很小的延迟也会严重损害跟踪效果。2 ms 延迟会增大速度误差，5 ms 延迟导致一次失败，10 ms 延迟则使三次试验中有两次失败。训练时随机化延迟或许可以缓解这一问题，却也会加大学习难度。这些结果凸显了精心构建的实时部署框架对鲁棒的仿真到现实迁移的重要性。

#### 4.4.2　自适应采样

我们在训练中对自适应采样进行消融，以收敛速度为主要指标评估其有效性。如图 8B 所示，自适应采样对学习长运动序列中的困难片段至关重要。不使用它时，即便训练 3 万次迭代，四个动作中仍有三个在某些高难度片段上失败，例如动作 1 中的侧手翻（图 8C）。对于动作 4 等较简单的动作，自适应采样也将所需迭代次数减半（2 千次对 4 千次）。这些结果表明，自适应采样显著加快训练并提高鲁棒性。

为进一步说明其机制，我们在图 8D 中将采样过程可视化。训练以均匀采样分布开始，但随着困难片段（如动作 1 中的两次侧手翻）导致较高失败率，分布逐渐向这些片段倾斜。这种重新加权降低了策略梯度的方差，促进更快收敛。随着策略改进、这些片段的失败率下降，分布变得更平滑，在各片段间也更均衡。

<div class="paper-figure">

![图 8　消融研究](BeyondMimic_figures/fig8.png)

**图 8**　消融研究。**（A）** 对姿态表示、历史长度、折算惯量与延迟进行消融，比较运动跟踪误差。结果表明，在我们的设置中，连续的姿态表示、不使用历史观测、正确设置折算惯量和尽量减小部署延迟，对实机迁移至关重要。**（B）** 自适应采样（AS）的训练性能消融。（i）成功完成动作所需的迭代次数。不使用 AS 时，困难片段即使迭代 3 万次仍未解决。（ii）动作 1 的可视化，突出使基线失败的两个高难度侧手翻片段。（iii）采样分布演变，显示 AS 初期集中采样困难片段，随学习推进逐渐分散。

</div>

> 译注：本节沿用原文的图号。原图 8 仅标有 A 和 B，武术动作见图 3A，困难片段与采样分布见图 8B（ii、iii）。

#### 4.4.3　潜在扩散

为评估潜在空间设计的贡献，我们用侧手翻开展消融研究，这是一项需要精确时空协调的高难度体育动作。我们使用 MuJoCo（77）比较仿真到仿真迁移的成功率，将成功定义为完成整个侧手翻且不摔倒。不使用潜在编码的基线方法成功率仅为 5%，我们的潜在扩散模型在仿真中达到 95%。关键在于，这一高性能也迁移到了实体机器人上（图 6）。这种改进很可能源于对变化与噪声的鲁棒性增强，与以往使用潜在表示的研究（78）一致。


## 参考文献与注释

<div class="paper-references">

[1] S. Kuindersma, et al., Optimization-based locomotion planning, estimation, and control design for the atlas humanoid robot. Autonomous robots 40 (3), 429–455 (2016).

[2] P. M. Wensing, et al., Optimization-based control for dynamic legged robots. IEEE Transactions on Robotics 40, 43–63 (2023).

[3] S. Kajita, et al., Biped walking pattern generation by using preview control of zero-moment point, in 2003 IEEE international conference on robotics and automation (Cat. No. 03CH37422) (IEEE), vol. 2 (2003), pp. 1620–1626.

[4] J. Pratt, J. Carff, S. Drakunov, A. Goswami, Capture point: A step toward humanoid push recovery, in 2006 6th IEEE-RAS international conference on humanoid robots (Ieee) (2006), pp. 200–207.

[5] R. Deits, R. Tedrake, Footstep planning on uneven terrain with mixed-integer convex optimization, in 2014 IEEE-RAS international conference on humanoid robots (IEEE) (2014), pp.279–286.

[6] H. Dai, A. Valenzuela, R. Tedrake, Whole-body motion planning with centroidal dynamics and full kinematics, in 2014 IEEE-RAS International Conference on Humanoid Robots (IEEE) (2014), pp. 295–302.

[7] A. Hereid, C. M. Hubicki, E. A. Cousineau, J. W. Hurst, A. D. Ames, Hybrid zero dynamics based multiple shooting optimization with applications to robotic walking, in 2015 IEEE International Conference on Robotics and Automation (ICRA) (IEEE) (2015), pp. 5734–5740.

[8] J. Koenemann, et al., Whole-body model-predictive control applied to the HRP-2 humanoid, in 2015 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (IEEE) (2015), pp. 3346–3351.

[9] O. Khatib, A unified approach for motion and force control of robot manipulators: The operational space formulation. IEEE Journal on Robotics and Automation 3 (1), 43–53 (2003).

[10] A. Herzog, et al., Momentum control with hierarchical inverse dynamics on a torque-controlled humanoid. Autonomous Robots 40 (3), 473–491 (2016).

[11] P. M. Wensing, D. E. Orin, Generation of dynamic humanoid behaviors through task-space control with conic optimization, in 2013 IEEE International Conference on Robotics and Automation (IEEE) (2013), pp. 3103–3109.

[12] C. Khazoom, D. Gonzalez-Diaz, Y. Ding, S. Kim, Humanoid self-collision avoidance using whole-body control with control barrier functions, in 2022 IEEE-RAS 21st International Conference on Humanoid Robots (Humanoids) (IEEE) (2022), pp. 558–565.

[13] Z. Li, B. Vanderborght, N. G. Tsagarakis, D. G. Caldwell, Quasi-straightened knee walking for the humanoid robot, in Modeling, Simulation and Optimization of Bipedal Walking (Springer), pp. 117–130 (2013).

[14] J. Carpentier, R. Budhiraja, N. Mansard, Learning Feasibility Constraints for Multicontact Locomotion of Legged Robots., in Robotics: Science and Systems (Cambridge, MA) (2017), p. 9p.

[15] S. Fasano, J. Foster, S. Bertrand, C. DeBuys, R. Griffin, Efficient, Dynamic Locomotion through Step Placement with Straight Legs and Rolling Contacts, in 2024 IEEE International Conference on Robotics and Automation (ICRA) (IEEE) (2024), pp. 1143–1150.

[16] P. M. Wensing, D. E. Orin, Improved computation of the humanoid centroidal dynamics and application for whole-body control. International Journal of Humanoid Robotics 13 (01), 1550039 (2016).

[17] Y.-M. Chen, G. Nelson, R. Griffin, M. Posa, J. Pratt, Integrable whole-body orientation coordinates for legged robots, in 2023 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (IEEE) (2023), pp. 10440–10447.

[18] M. Chignoli, D. Kim, E. Stanger-Jones, S. Kim, The MIT humanoid robot: Design, motion planning, and control for acrobatic behaviors, in 2020 IEEE-RAS 20th International Conference on Humanoid Robots (Humanoids) (IEEE) (2021), pp. 1–8.

[19] R. Subburaman, N. G. Tsagarakis, J. Lee, Online rolling motion generation for humanoid falls based on active energy control concepts, in 2018 IEEE-RAS 18th International Conference on Humanoid Robots (Humanoids) (IEEE) (2018), pp. 1–7.

[20] I. Radosavovic, et al., Real-world humanoid locomotion with reinforcement learning. Science Robotics 9 (89), eadi9579 (2024).

[21] I. Radosavovic, S. Kamat, T. Darrell, J. Malik, Learning humanoid locomotion over challenging terrain. arXiv preprint arXiv:2410.03654 (2024).

[22] Q. Liao, et al., Berkeley humanoid: A research platform for learning-based control, in 2025 IEEE International Conference on Robotics and Automation (ICRA) (IEEE) (2025), pp. 2897–2904.

[23] J. Long, et al., Learning humanoid locomotion with perceptive internal model, in 2025 IEEE International Conference on Robotics and Automation (ICRA) (IEEE) (2025), pp. 9997–10003.

[24] J. Siekmann, K. Green, J. Warila, A. Fern, J. Hurst, Blind Bipedal Stair Traversal via Sim-to-Real Reinforcement Learning. Robotics: Science and Systems XVII (2021).

[25] Z. Olkin, K. Li, W. D. Compton, A. D. Ames, Chasing Stability: Humanoid Running via Control Lyapunov Function Guided Reinforcement Learning. arXiv preprint arXiv:2509.19573 (2025).

[26] J. He, et al., Attention-based map encoding for learning generalized legged locomotion. Science Robotics 10 (105), eadv3604 (2025).

[27] H. Wang, et al., Beamdojo: Learning agile humanoid locomotion on sparse footholds. arXiv preprint arXiv:2502.10363 (2025).

[28] P. Zhi, P. Li, J. Yin, B. Jia, S. Huang, Learning a Unified Policy for Position and Force Control in Legged Loco-Manipulation, in Conference on Robot Learning (PMLR) (2025), pp. 652–669.

[29] H. J. Lee, S. H. Jeon, S. Kim, Learning Humanoid Arm Motion via Centroidal Momentum Regularized Multi-Agent Reinforcement Learning. IEEE Robotics and Automation Letters (2025).

[30] P. Varin, Estimation and planning for dynamic robot behaviors (Harvard University) (2021).

[31] R. Deits, et al., Robot movement and online trajectory optimization (2023), uS Patent 11,833,680.

[32] X. B. Peng, P. Abbeel, S. Levine, M. van de Panne, DeepMimic: Example-guided Deep Reinforcement Learning of Physics-based Character Skills. ACM Trans. Graph. 37 (4), 143:1–143:14 (2018), doi:10.1145/3197517.3201311, <http://doi.acm.org/10.1145/3197517.3201311>.

[33] T. He, et al., Asap: Aligning simulation and real-world physics for learning agile humanoid whole-body skills. arXiv preprint arXiv:2502.01143 (2025).

[34] T. Zhang, et al., HuB: Learning Extreme Humanoid Balance. arXiv preprint arXiv:2505.07294 (2025).

[35] W. Xie, et al., KungfuBot: Physics-Based Humanoid Whole-Body Control for Learning Highly-Dynamic Skills. arXiv preprint arXiv:2506.12851 (2025).

[36] X. B. Peng, Z. Ma, P. Abbeel, S. Levine, A. Kanazawa, AMP: adversarial motion priors for stylized physics-based character control. ACM Trans. Graph. 40 (4) (2021), doi:10.1145/3450626.3459670, <https://doi.org/10.1145/3450626.3459670>.

[37] H. Wang, et al., PhysHSI: Towards a Real-World Generalizable and Natural Humanoid-Scene Interaction System. arXiv preprint arXiv:2510.11072 (2025).

[38] M. Ji, et al., Exbody2: Advanced expressive humanoid whole-body control. arXiv preprint arXiv:2412.13196 (2024).

[39] Y. Ze, et al., TWIST: Teleoperated Whole-Body Imitation System. arXiv preprint arXiv:2505.02833 (2025).

[40] Y. Li, et al., CLONE: Closed-Loop Whole-Body Humanoid Teleoperation for Long-Horizon Tasks. arXiv preprint arXiv:2506.08931 (2025).

[41] K. Yin, et al., UniTracker: Learning Universal Whole-Body Motion Tracker for Humanoid Robots. arXiv preprint arXiv:2507.07356 (2025).

[42] T. He, et al., OmniH2O: Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning, in Conference on Robot Learning (PMLR) (2025), pp. 1516–1540.

[43] Z. Fu, Q. Zhao, Q. Wu, G. Wetzstein, C. Finn, Humanplus: Humanoid shadowing and imitation from humans. arXiv preprint arXiv:2406.10454 (2024).

[44] M. Xu, Y. Shi, K. Yin, X. B. Peng, Parc: Physics-based augmentation with reinforcement learning for character controllers, in Proceedings of the Special Interest Group on Computer Graphics and Interactive Techniques Conference Conference Papers (2025), pp. 1–11.

[45] X. Huang, et al., Diffuse-CLoC: Guided Diffusion for Physics-based Character Look-ahead Control (2025), <https://arxiv.org/abs/2503.11801>.

[46] W. Zeng, et al., Behavior Foundation Model for Humanoid Robots. arXiv preprint arXiv:2509.13780 (2025).

[47] Y. Shao, et al., LangWBC: Language-directed Humanoid Whole-Body Control via End-to-end Learning. arXiv preprint arXiv:2504.21738 (2025).

[48] Y. Wu, K. Karunratanakul, Z. Luo, S. Tang, UniPhys: Unified Planner and Controller with Diffusion for Flexible Physics-Based Character Control. arXiv preprint arXiv:2504.12540 (2025).

[49] Y. Song, et al., Score-Based Generative Modeling through Stochastic Differential Equations, in International Conference on Learning Representations (2021).

[50] C. Walker, J. Warmenhoven, P. J. Sinclair, S. Cobley, The application of inertial measurement units and functional principal component analysis to evaluate movement in the forward 31/2 pike somersault springboard dive. Sports Biomechanics 18 (2), 146–162 (2019).

[51] R. Fukuchi, C. Fukuchi, M. Duarte, A public data set of running biomechanics and the effects of running speed on lower extremity kinematics and kinetics (2017), doi: 10.6084/m9.figshare.4543435.v5, <https://figshare.com/articles/dataset/A_comprehensive_public_data_set_of_running_biomechanics_and_the_effects_of_running_speed_on_lower_extremity_kinematics_and_kinetics/4543435>.

[52] B. Horsak, et al., GaitRec, a large-scale ground reaction force dataset of healthy and impaired gait. Scientific data 7 (1), 143 (2020).

[53] K. Zakka, B. Yi, Q. Liao, L. Le Lay, MJLab: Isaac Lab API, powered by MuJoCo-Warp, for RL and robotics research. (2025), <https://github.com/mujocolab/mjlab>.

[54] Unitree, Unitree RL Lab: Reinforcement learning implementation for Unitree robots, based on IsaacLab. (2025), <https://github.com/unitreerobotics/unitree_rl_lab>.

[55] N. Ruiz, et al., Dreambooth: Fine tuning text-to-image diffusion models for subject-driven generation, in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition (2023), pp. 22500–22510.

[56] T. Brooks, A. Holynski, A. A. Efros, Instructpix2pix: Learning to follow image editing instructions, in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition (2023), pp. 18392–18402.

[57] A. Hertz, et al., Prompt-to-Prompt Image Editing with Cross-Attention Control, in The Eleventh International Conference on Learning Representations.

[58] L. Zhang, A. Rao, M. Agrawala, Adding conditional control to text-to-image diffusion models, in Proceedings of the IEEE/CVF international conference on computer vision (2023), pp.3836–3847.

[59] C. Mou, et al., T2i-adapter: Learning adapters to dig out more controllable ability for text-to-image diffusion models, in Proceedings of the AAAI conference on artificial intelligence, vol. 38 (2024), pp. 4296–4304.

[60] Y. Wang, et al., HDC: Humanoid Diffusion Controller, <https://humanoid-diffusion-controller.github.io/> (2025), project website with draft manuscript.

[61] X. Huang, et al., DiffuseLoco: Real-Time Legged Locomotion Control with Diffusion from Offline Datasets, in 8th Annual Conference on Robot Learning (2024), <https://openreview.net/forum?id=nVJm2RdPDu>.

[62] Y. Zhou, C. Barnes, J. Lu, J. Yang, H. Li, On the continuity of rotation representations in neural networks, in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition (2019), pp. 5745–5753.

[63] Z. Luo, J. Cao, A. Winkler, K. Kitani, W. Xu, Perpetual Humanoid Control for Real-time Simulated Avatars, in 2023 IEEE/CVF International Conference on Computer Vision (ICCV) (2023), pp. 10861–10870, doi:10.1109/ICCV51070.2023.01000.

[64] J. Ho, A. Jain, P. Abbeel, Denoising diffusion probabilistic models. Advances in neural information processing systems 33, 6840–6851 (2020).

[65] A. Nichol, et al., Glide: Towards photorealistic image generation and editing with text-guided diffusion models. arXiv preprint arXiv:2112.10741 (2021).

[66] M. Janner, Y. Du, J. B. Tenenbaum, S. Levine, Planning with diffusion for flexible behavior synthesis. arXiv preprint arXiv:2205.09991 (2022).

[67] K. Karunratanakul, K. Preechakul, S. Suwajanakorn, S. Tang, Guided motion diffusion for controllable human motion synthesis, in Proceedings of the IEEE/CVF International Conference on Computer Vision (2023), pp. 2151–2162.

[68] S. Cohan, G. Tevet, D. Reda, X. B. Peng, M. van de Panne, Flexible motion in-betweening with diffusion models, in ACM SIGGRAPH 2024 Conference Papers (2024), pp. 1–9.

[69] H. Xue, C. Pan, Z. Yi, G. Qu, G. Shi, Full-order sampling-based mpc for torque-level locomotion control via diffusion-style annealing, in 2025 IEEE International Conference on Robotics and Automation (ICRA) (IEEE) (2025), pp. 4974–4981.

[70] P. Roth, J. Frey, C. Cadena, M. Hutter, Learned Perceptive Forward Dynamics Model for Safe and Platform-aware Robotic Navigation. arXiv preprint arXiv:2504.19322 (2025).

[71] M. Welling, Y. W. Teh, Bayesian learning via stochastic gradient Langevin dynamics, in Proceedings of the 28th international conference on machine learning (ICML-11) (2011), pp.681–688.

[72] R. Rombach, A. Blattmann, D. Lorenz, P. Esser, B. Ommer, High-resolution image synthesis with latent diffusion models, in Proceedings of the IEEE/CVF conference on computer vision and pattern recognition (2022), pp. 10684–10695.

[73] S. Kullback, R. A. Leibler, On information and sufficiency. The annals of mathematical statistics 22 (1), 79–86 (1951).

[74] Z. Luo, et al., Universal Humanoid Motion Representations for Physics-Based Control, in The Twelfth International Conference on Learning Representations.

[75] S. Ross, G. Gordon, D. Bagnell, A reduction of imitation learning and structured prediction to no-regret online learning, in Proceedings of the fourteenth international conference on artificial intelligence and statistics (JMLR Workshop and Conference Proceedings) (2011), pp. 627–635.

[76] J. Hwangbo, et al., Learning agile and dynamic motor skills for legged robots. Science Robotics 4 (26), eaau5872 (2019).

[77] E. Todorov, T. Erez, Y. Tassa, MuJoCo: A physics engine for model-based control, in 2012 IEEE/RSJ International Conference on Intelligent Robots and Systems (2012), pp. 5026–5033, doi:10.1109/IROS.2012.6386109.

[78] A. Serifi, R. Grandia, E. Knoop, M. Gross, M. Bächer, VMP: Versatile Motion Priors for Robustly Tracking Motion on Physical Characters. Computer Graphics Forum 43 (8), e15175 (2024), doi:<https://doi.org/10.1111/cgf.15175>.

[79] Q. Liao, Dataset - BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion (2025), doi:10.5281/zenodo.17529720, <https://doi.org/10.5281/zenodo.17529720>.

[80] V. B. Zordan, J. K. Hodgins, Motion capture-driven simulations that hit and react, in Proceedings of the 2002 ACM SIGGRAPH/Eurographics symposium on Computer animation (2002), pp. 89–96.

[81] V. B. Zordan, A. Majkowska, B. Chiu, M. Fast, Dynamic response for motion capture animation. ACM Transactions on Graphics (TOG) 24 (3), 697–701 (2005).

[82] M. Raibert, F. Farshidian, Workshop on Whole-body Control and Bimanual Manipulation: Applications in Humanoids and Beyond (2025), presented at the Workshop on Whole-body Control and Bimanual Manipulation: Applications in Humanoids and Beyond, Robotics: Science and Systems (RSS) 2025.

[83] F. G. Harvey, M. Yurick, D. Nowrouzezahrai, C. Pal, Robust Motion In-Betweening, in ACM Transactions on Graphics (Proceedings of ACM SIGGRAPH) (ACM), vol. 39 (2020).

[84] K. Karunratanakul, K. Preechakul, S. Suwajanakorn, S. Tang, Guided Motion Diffusion for Controllable Human Motion Synthesis, in 2023 IEEE/CVF International Conference on Computer Vision (ICCV) (IEEE Computer Society) (2023), pp. 2151–2162, doi: 10.1109/ICCV51070.2023.00205, <https://doi.ieeecomputersociety.org/10.1109/ICCV51070.2023.00205>.

[85] T. E. Truong, M. Piseno, Z. Xie, C. K. Liu, PDP: Physics-Based Character Animation via Diffusion Policy, in SIGGRAPH Asia 2024 Conference Papers, SA ’24 (ACM) (2024), p. 1–10, doi:10.1145/3680528.3687683, <http://dx.doi.org/10.1145/3680528.3687683>.

[86] G. E. Uhlenbeck, L. S. Ornstein, On the Theory of the Brownian Motion. Phys. Rev. 36, 823–841 (1930), doi:10.1103/PhysRev.36.823, <https://link.aps.org/doi/10.1103/PhysRev.36.823>.

[87] R. Grandia, F. Farshidian, R. Ranftl, M. Hutter, Feedback MPC for Torque-Controlled Legged Robots (2019), <https://arxiv.org/abs/1905.06144>.

[88] J. Schulman, F. Wolski, P. Dhariwal, A. Radford, O. Klimov, Proximal policy optimization algorithms. arXiv preprint arXiv:1707.06347 (2017).

[89] T. Flayols, et al., Experimental evaluation of simple estimators for humanoid robots, in 2017 IEEE-RAS 17th International Conference on Humanoid Robotics (Humanoids) (IEEE) (2017), pp. 889–895.

[90] K. Koide, M. Yokozuka, S. Oishi, A. Banno, GLIM: 3D range-inertial localization and mapping with GPU-accelerated scan matching factors. Robotics and Autonomous Systems 179, 104750 (2024).

[91] O. R. developers, ONNX Runtime, <https://onnxruntime.ai/> (2021), version: x.y.z.

[92] A. Vaswani, et al., Attention is all you need. Advances in neural information processing systems 30 (2017).

[93] Z. Su, et al., Leveraging symmetry in rl-based legged locomotion control, in 2024 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (IEEE) (2024), pp. 6899–6906.

[94] B. M. Bell, CppAD: A package for C++ Algorithmic Differentiation, <https://github.com/coin-or/CppAD/tree/stable/20190200> (2019), version 20190200.5, commit 6d82707ef4.

</div>

## 致谢

感谢 Amazon 允许我们使用其场地。感谢 Pieter Abbeel、Kevin Zakka、Bike Zhang、Junfeng Long 和 Zhongyu Li 富有启发性的讨论，也感谢 Sangli Teng、Zhi Su 和 Yiyang Shao 在实验中提供帮助。

**经费支持。** 本工作部分由美国国家科学基金会（NSF）CMMI-1944722、机器人与人工智能研究院（The Robotics and AI Institute）、BAIR 人形智能中心、“可鲁棒实现的自主智能机器设计（TIAMAT）”计划、美国国防高级研究计划局项目 HR00112490425 资助，另有部分支持来自斯坦福以人为本人工智能研究院、吴蔡人类表现联盟和 NSF FRR-2153854。

**作者贡献。** Q.L.、T.E.T. 和 X.H. 牵头本项目，参与算法、软件设计、实验、数据分析和论文撰写。Y.G. 参与实验、数据分析和论文撰写。G.T. 参与论文撰写、项目指导和讨论。K.S. 和 C.K.L. 担任项目顾问并指导研究。

**利益冲突。** 无需声明的利益冲突。

**数据与材料的可获得性。** 评估论文结论所需的全部数据均见于论文、补充材料及在线数据集（79）。

**补充材料。** 补充章节 S1 至 S4，图 S1 至 S2，表 S1 至 S6，参考文献（33、34、45、83–94），视频 S1 至 S6。

## 补充材料

<div class="paper-meta">

**BeyondMimic：通过引导扩散从运动跟踪迈向通用人形机器人控制**

Qiayuan Liao¹\*†，Takara E. Truong²†，Xiaoyu Huang¹†，Yuman Gao¹，  
Guy Tevet²，Koushil Sreenath¹‡，C. Karen Liu²‡

¹ 美国加利福尼亚大学伯克利分校，伯克利，CA 94720  
² 美国斯坦福大学，斯坦福，CA 94305

\* 通信作者，邮箱 [qiayuanl@berkeley.edu](mailto:qiayuanl@berkeley.edu)  
† 同等贡献，署名顺序由抛硬币决定。  
‡ 同等指导，署名顺序与抛硬币的结果相呼应，另一实验室的导师列在最后。

arXiv:2508.08241v4 [cs.RO]，2025 年 11 月 13 日

</div>

**本 PDF 包含** 补充章节 S1 至 S4、图 S1 至 S2、表 S1 至 S6、参考文献（33、34、45、83–94）。

**本论文的其他补充材料** 包括视频 S1 至 S6 和数据集（79）。

> 译注：原文两处目录均列至表 S6，文末实际还附有表 S7 和 S8，以下全部保留。

## S1　运动跟踪问题的表述

### S1.1　折算转动惯量

在带减速器的执行器中，电机的一部分力矩用于加速电机和传动机构自身，其余力矩通过齿轮系传递到关节。从关节侧看，电机转子惯量表现为关节处的附加惯量，等于转子惯量乘以传动比的平方。这里的传动比定义为关节每转一圈时电机转过的圈数。许多仿真器将这一折算量称为 armature。关键在于，它对关节惯量有真实的物理贡献，并非调节数值稳定性的旋钮。设置不当改变的是机器人的表观惯量和动力学响应，影响并不限于仿真器的积分器行为。下文详述如何为四台宇树 G1 机器人计算折算惯量。

如表 S3 所示，宇树 G1 使用四种两级行星齿轮执行器。为完整起见，我们把各级惯量都纳入计算，但它们只贡献很小的余量。在所有情况下，转子折算惯量都主导执行器的折算惯量。

在表 S3 基础上，我们将各执行器的折算惯量映射到表 S4 汇总的各关节。大多数关节由单个执行器驱动，因此关节折算惯量等于执行器折算惯量。例外是踝部横滚与俯仰关节以及腰部横滚与俯仰关节，它们通过空间连杆机构由双执行器驱动。在标称姿态下，该机构的传动比实际上为 1∶1，因此我们将这些关节的折算惯量建模为执行器值的两倍。表 S4 表明，在标称姿态下，折算惯量在有效轴惯量中占很大比例，常常占主导，越靠近肢体远端越是如此。这意味着在实际应用中，这些关节的控制器带宽和增益选择主要受到执行器折算惯量的制约，而非连杆子树惯量的制约。

### S1.2　锚定

对于非锚定刚体 $b\in\mathcal B\setminus\{b_{\rm anchor}\}$，期望位姿 $T_b^{\rm des}=(\mathbf p_b^{\rm des},R_b^{\rm des})=\mathcal A(T_b^{\rm ref},T_{\rm anchor})$ 的计算方式为

$$
\begin{aligned}
R_b^{\rm des}&=R_\Delta R_b^{\rm ref},\\
\mathbf p_b^{\rm des}&=\mathbf p_\Delta+R_\Delta(\mathbf p_b^{\rm ref}-\mathbf p_{\rm anchor}^{\rm ref}),\\
\mathbf p_\Delta&=[p_{{\rm anchor}.x},p_{{\rm anchor}.y},p_{{\rm anchor}.z}^{\rm ref}],\\
R_\Delta&=R_z\big(\operatorname{yaw}(R_{\rm anchor}(R_{\rm anchor}^{\rm ref})^\top)\big).
\end{aligned}
$$

此变换保持高度、对齐偏航角，并将 $xy$ 原点平移到机器人下方，从而把运动转到机器人的局部坐标系中。

### S1.3　奖励

为计算平均跟踪误差，对每个刚体 $b\in\mathcal B_{\rm target}$，假设姿态误差很小，按下式计算期望与实际位姿和速度旋量之间的位置、姿态、线速度及角速度跟踪误差：

$$
\begin{aligned}
\mathbf e_{p,b}&=\mathbf p_b^{\rm des}-\mathbf p_b,&
\mathbf e_{R,b}&=\log(R_b^{\rm des}R_b^\top),\\
\mathbf e_{v,b}&=\mathbf v_b^{\rm des}-\mathbf v_b,&
\mathbf e_{\omega,b}&\approx\boldsymbol\omega_b^{\rm des}-\boldsymbol\omega_b.
\end{aligned}
$$

随后，在全部目标刚体上求均方误差

$$
\bar e_s=\frac{1}{|\mathcal B_{\rm target}|}\sum_{b\in\mathcal B_{\rm target}}\|\mathbf e_{s,b}\|^2,\qquad s\in\{\mathbf p,R,\mathbf v,\boldsymbol\omega\}.
$$

再通过高斯形指数函数 $r(\bar e_s,\sigma_s)=\exp(-\bar e_s/\sigma_s^2)$ 对误差归一化。各项的 $\sigma$ 可以看作其容差尺度，我们选用适合大多数动作的数值。各跟踪项的标称误差分别为位置 $\sigma_p=0.3$、姿态 $\sigma_R=0.4$、线速度 $\sigma_v=1.0$、角速度 $\sigma_\omega=3.14$。

正则项的形式如下。$r_{\rm smooth}=\|\mathbf a_t-\mathbf a_{t-1}\|^2$ 惩罚相邻动作的突变。关节限位项

$$
r_{\rm limit}=\sum_{j=1}^{N_j}[\max(l_j-\theta_j,0)+\max(\theta_j-u_j,0)]
$$

惩罚关节位置 $\theta_j$ 超出软限位 $[l_j,u_j]$ 的情况，软限位设为机械关节限位的 0.9 倍。自接触项

$$
r_{\rm contact}=\sum_{b\notin\mathcal B_{\rm ee}}\mathbf 1[\|\mathbf f_b^{\rm self}\|>f_{\rm th}]
$$

惩罚过大的自接触力，其中 $f_{\rm th}=1\,\mathrm N$。各项权重设为 $\lambda_l=-10.0$，$\lambda_s=\lambda_c=-0.1$。若纳入全局跟踪项 $r_g$，则权重为 $\lambda_g=0.5$。奖励项汇总见表 S1。

> 译注：正文总奖励公式采用减去惩罚项的写法，并规定权重为正。补充材料此处和表 S1 列出的是带负号的权重，均按原文保留。

### S1.4　观测

无需补偿位置漂移或无法获得可靠状态估计时，可以省略线性分量，即 $\mathbf e_{\rm anchor}$ 的平移部分和 $\mathcal V_{\rm root}$ 的线速度部分。我们采用非对称的演员–评论家架构提高训练效率。除策略观测外，评论家还接收各刚体相对于锚定刚体的位姿 $T_{\rm anchor}^{-1}T_b,\ \forall b\in\mathcal B$，使它能直接在笛卡尔空间中估计逐刚体的跟踪误差。

<div class="paper-figure">

![图 S1　运动跟踪概览](BeyondMimic_figures/figS1.png)

**图 S1**　运动跟踪概览。图示为运动跟踪的演员–评论家架构。演员网络的观测包括运动相位 $\boldsymbol\psi$、锚定位姿误差 $\mathbf e_{\rm anchor}$、IMU 速度旋量 $\mathcal V_{\rm imu}$、相对关节位置 $\boldsymbol\theta-\boldsymbol\theta_0$、关节速度 $\dot{\boldsymbol\theta}$ 和上一动作 $\mathbf a_{\rm last}$。评论家除上述观测外，还接收指定集合中各刚体 $b\in\mathcal B_{\rm target}$ 相对于锚定刚体的位姿 $T_b$。我们根据期望与实际位姿和速度旋量计算位置 $\mathbf p$、姿态 $R$、线速度 $\mathbf v$ 和角速度 $\boldsymbol\omega$ 的跟踪奖励，另加三个正则项。仅对接触系数、关节零偏和躯干质心进行域随机化。

</div>

### S1.5　启发式参数设计

我们按下式启发式地设定每个关节 $j$ 的刚度和阻尼：

$$
k_{{\rm p},j}=I_j\omega^2,\qquad k_{{\rm d},j}=2I_j\zeta\omega,
$$

其中 $\omega$ 为固有频率，$\zeta$ 为阻尼比，$I_j=k_{{\rm g},j}^2I_{{\rm rotor},j}$ 为关节的折算惯量。这里 $I_{{\rm rotor},j}$ 为转子惯量，$k_{\rm g}$ 为传动比。我们只考虑折算惯量，是因为子树惯量会随构型变化，我们无需依赖启发式方法为它求取合理数值，此处也不要求精确无误。注意，MuJoCo 和 IsaacSim 等仿真器为保证求解器稳定性内置了这类启发式规则，已有工作也采用了它们（80–82）。由于仅考虑电机折算惯量而忽略连杆表观惯量通常会低估惯量，我们选择阻尼比 $\zeta=2$（过阻尼）。固有频率设为较低的 10 Hz，以适中的增益提高柔顺性。

我们采用 $\boldsymbol\alpha=0.25\,\boldsymbol\tau_{\max}/k_{{\rm p},j}$，其中 $\tau_{j,\max}$ 表示关节 $j$ 的最大允许关节力矩。这一启发式规则假定接触通常发生在 $\boldsymbol\theta_0$ 附近，并且机器人硬件设计保证最大关节力矩与预期负载成正比。

### S1.6　域随机化

这里给出域随机化参数。除非另有说明，下列所有范围均表示在每个训练回合开始时独立进行的均匀采样。我们对机器人所有刚体的接触摩擦和恢复系数进行随机化，采样静摩擦系数 $\mu_{\rm static}\sim\mathcal U(0.3,1.6)$、动摩擦系数 $\mu_{\rm dynamic}\sim\mathcal U(0.3,1.2)$ 和恢复系数 $e_{\rm rest}\sim\mathcal U(0.0,0.5)$。为模拟同时影响动作与观测的关节标定偏差，在默认关节位置上叠加扰动。多数关节采用 $\Delta\theta_{0j}\sim\mathcal U(-0.01,0.01)$ rad，踝关节采用更大的范围 $\Delta\theta_{0j}\sim\mathcal U(-0.1,0.1)$ rad，以反映更大的标定误差。

躯干质心沿三个轴随机化，分别为 $\Delta x\sim\mathcal U(-0.025,0.025)$、$\Delta y\sim\mathcal U(-0.05,0.05)$ 和 $\Delta z\sim\mathcal U(-0.05,0.05)$（原文此处单位写作 ref，表 S2 标为 m）。为进一步提高对外部扰动的鲁棒性，在训练期间周期性地施加随机速度扰动，间隔 $\Delta t\sim\mathcal U(1.0,3.0)$ s。平移速度扰动沿 $(x,y,z)$ 分别在 $[-0.5,0.5]$、$[-0.5,0.5]$、$[-0.2,0.2]$ m/s 内均匀采样，旋转速度扰动沿横滚、俯仰、偏航方向分别在 $[-0.52,0.52]$、$[-0.52,0.52]$、$[-0.78,0.78]$ rad/s 内均匀采样。域随机化各项汇总见表 S2。

### S1.7　终止与自适应采样

当跟踪误差大到无法恢复时，回合终止。位置和姿态误差定义为 $\mathbf e_{p,b}=\mathbf p_b^d-\mathbf p_b$ 和 $\mathbf e_{R,b}=\log(R_b^dR_b^\top)$。若锚定刚体 $b_{\rm anchor}$ 或任一末端刚体 $b\in\mathcal B_{\rm ee}=\{\text{左踝、右踝、左手、右手}\}$ 偏离参考过多，即 $|e_{p,z,b}|>0.25$ m 或 $\|\mathbf e_{R,\rm anchor}\|>0.8$ rad，就终止回合。

每次重置回合时，我们从参考轨迹中自适应采样运动相位，平衡难度不同的片段之间的学习。将参考运动划分成 $S$ 个时长 1 秒的区间，采用指数移动平均更新各区间失败率 $\bar f_s\leftarrow0.999\bar f_s+0.001f_s$，其中 $\bar f_s$ 为平滑后的失败率，以减轻短期波动。给所得失败率加上一个很小的均匀基值 $\bar f_s=\bar f_s+0.1/S$，这样当所有区间的失败率都同样低时，采样器会自然恢复均匀采样。

由于失败更可能由终止前不久采取的次优动作导致，我们采用非因果卷积，指数衰减核为 $k(u)=\rho^u$，其中 $\rho=0.8$，回溯窗口为 $u\in\{0,1,2\}$。用该卷积核计算各区间 $s$ 的采样概率为

$$
p_s=\frac{\sum_{u=0}^{K-1}\rho^u\bar f_{s+u}}{\sum_{j=1}^S\sum_{u=0}^{K-1}\rho^u\bar f_{j+u}}.
$$

随后按 $\hat p_s=p_s/\sum_{j=1}^S p_j$ 归一化概率。最后，从 $\operatorname{Multinomial}(\hat p_1,\ldots,\hat p_S)$ 中抽取起始相位所在区间。机器人被初始化为所采相位对应的参考构型与速度，并叠加小幅随机扰动，以应对长时域执行中的累积误差。具体而言，位姿扰动采样范围为 $x,y\in[-0.05,0.05]$ m、$z\in[-0.01,0.01]$ m、横滚和俯仰角在 $[-0.1,0.1]$ rad 内、偏航角在 $[-0.2,0.2]$ rad 内。速度扰动范围与域随机化设置相同。

## S2　运动跟踪结果

### S2.1　经验证动作的完整列表

我们使用多个数据集展示框架的广泛适用性，包括以往工作的数据集（33，34）、由宇树重定向的 LAFAN1（83）以及在线动画数据¹。在仿真和硬件上验证的完整动作列表见表 S8。

¹ 动作来源为 Reallusion 的 [“MD Panther Lady” 动作包](https://www.reallusion.com/ContentStore/iClone/3d-animation/panther-lady/default.html) 和 [“Martial Arts – Taekwondo” 动作包](https://actorcore.reallusion.com/3d-motion/pack/martial-arts-taekwondo)。

### S2.2　PD 增益的补充消融实验

我们对阻抗控制器的 PD 增益进行消融。如前文所述，增益以固有频率 $\omega$ 参数化，$\omega$ 越大，响应刚度越高。我们评估了多个 $\omega$ 值，并与 ASAP（33）采用的增益比较。如图 S2 所示，$\omega=10$ Hz 取得最佳全局跟踪性能，局部跟踪也优于 $\omega=5$ Hz 和 ASAP。虽然 $\omega=25$ Hz 时局部位姿误差略低，但较高的刚度使执行器齿轮箱产生明显的高频振荡和很大的噪声，这很可能源于高增益下的大幅力矩超调。因此，为平衡性能与硬件寿命，我们在所有实验中均采用 $\omega=10$ Hz。

<div class="paper-figure">

![图 S2　PD 增益的补充消融实验](BeyondMimic_figures/figS2.png)

**图 S2**　PD 增益的补充消融实验。对 PD 增益进行消融后，我们发现按启发式公式采用适中的固有频率能获得最佳全局跟踪性能，优于以往工作（33）手动调节的增益。虽然增大固有频率能进一步降低局部跟踪误差，但也会导致显著的力矩超调，使抖动产生可听见的噪声，并可能增加硬件负担。

</div>


## S3　扩散问题的表述

### S3.1　扩散状态

我们使用角色坐标系对状态进行归一化，保证轨迹之间的一致性。每个时间步 $t'$ 的角色坐标系 $\mathcal C_{t'}$ 由根位置 $\mathbf p_{\rm root}^{t'}$ 和偏航旋转 $\mathbf R_{\rm yaw}^{t'}$ 定义（去除俯仰和横滚）。因此，所有在 $\mathcal C_{t'}$ 中表示的量对全局平移和偏航旋转均具有不变性。在当前时间步 $t$，我们将 $\mathcal C_t$ 定义为用于轨迹归一化的当前角色坐标系。

在历史与预测时域内的每个时间步 $t+n$（$n\in[-N,H]$），状态 $\mathbf s_{t+n}$ 由根部特征和刚体特征组成。$\mathbf s_{t+n}$ 的根部特征相对于当前坐标系 $\mathcal C_t$ 表示，即根位姿和速度旋量计算如下：

$$
\begin{aligned}
\mathbf p_{\rm root}^{\rm rel}(t+n)&=(\mathbf R_{\rm yaw}^t)^\top(\mathbf p_{\rm root}^{t+n}-\mathbf p_{\rm root}^t),\\
\mathbf R_{\rm root}^{\rm rel}(t+n)&=(\mathbf R_{\rm yaw}^t)^\top\mathbf R_{\rm root}^{t+n}.
\end{aligned}\tag{S1}
$$

$$
\begin{aligned}
\mathbf v_{\rm root}^{\rm rel}(t+n)&=(\mathbf R_{\rm yaw}^t)^\top(\mathbf v_{\rm root}^{t+n}-\mathbf v_{\rm root}^t),\\
\boldsymbol\omega_{\rm root}^{\rm rel}(t+n)&=(\mathbf R_{\rm yaw}^t)^\top\boldsymbol\omega_{\rm root}^{t+n}.
\end{aligned}\tag{S2}
$$

状态 $\mathbf s_{t+n}$ 的刚体特征则在各自的局部根坐标系 $\mathcal C_{t+n}$ 中表示。对每个刚体 $b\in\mathcal B_{\rm target}$，局部位置和速度按下式计算：

$$
\begin{aligned}
\mathbf p_b^{\rm local}(t+n)&=(\mathbf R_{\rm yaw}^{t+n})^\top(\mathbf p_b^{t+n}-\mathbf p_{\rm root}^{t+n}),\\
\mathbf v_b^{\rm local}(t+n)&=(\mathbf R_{\rm yaw}^{t+n})^\top(\mathbf v_b^{t+n}-\mathbf v_{\rm root}^{t+n}).
\end{aligned}\tag{S3}
$$

这种混合轨迹表示在当前角色偏航坐标系中表示根部运动，在瞬时局部坐标系中表示刚体运动，既编码了对全局平移和偏航不变的时间信息，又保留了便于模型学习的细致局部结构。

为增强状态表示中的时间信息，我们引入重点投影（45，84）。投影矩阵定义为 $\mathbf P=[\mathbf A\mathbf B\ \mathbf I]^\top$，其中 $\mathbf A$ 是元素满足 $A_{ij}\sim\mathcal N(0,1)$ 的高斯随机矩阵，$\mathbf B$ 为对角矩阵，与根位姿和速度旋量对应的维度上的元素设为 $c=6$。该表述同样将含时间信息的根部特征与局部刚体特征联合编码，投影重点强化前者。变换后输入潜在扩散模型的量为 $\mathbf s'=\mathbf P\mathbf s$。LDM 在投影空间中预测出下一状态 $\hat{\mathbf s}'$ 后，通过逆变换 $\hat{\mathbf s}=\mathbf P^{-1}\hat{\mathbf s}'$ 恢复原空间中的对应状态，其中 $\mathbf P^{-1}$ 通过伪逆计算。

### S3.2　扩散数据集的采集

由于扩散模型完全使用离线数据训练，只使用无扰动的 VAE 执行轨迹常导致执行期间出现分布外行为。为提高鲁棒性，我们遵循 PDP（85），通过策略扰动增强轨迹，形成误差带，使模型在部署时能从偏差中恢复。具体而言，我们运行加入动作噪声的 VAE 策略，同时记录原始状态和潜变量。

以往工作（45，85）在每一步加入独立同分布的高斯动作噪声，但过阻尼 PD 增益会抑制这类高频扰动，限制状态多样性。我们改用 Ornstein–Uhlenbeck（OU）噪声（86），产生在时间上相关的动作扰动：

$$
\eta_{t+1}=\eta_t+\theta(\mu-\eta_t)\Delta t+\sigma\sqrt{\Delta t}\,\varepsilon_t,\qquad
\varepsilon_t\sim\mathcal N(0,I).\tag{S4}
$$

其中 $\theta=0.8$ 控制均值回归速率，$\mu=0$ 是长期均值，$\Delta t=1.0$。各关节的噪声尺度设为 $\sigma=0.1$。再按 $a_t\leftarrow a_t+\eta_t$ 扰动动作，形成持续的误差带，策略由此学会在部署时从偏差中恢复。

采集回合时，使轨迹中的每个样本在整个数据集中大约出现 100 次。每次采集执行策略 2.5 秒，但让运动持续到 5 秒，以验证稳定性。如果机器人在 5 秒前失败，则丢弃该回合，不纳入数据集。

### S3.3　任务代价

我们以摇杆操控、航点导航和避障为例说明任务专用代价函数。对于摇杆操控，我们将代价函数定义为预测状态与摇杆输入之差的平方和的一半：

$$
G_{\rm js}(\hat\tau_t)=\frac12\sum_{i=0}^H\|V_{xy,i}(\hat\tau_t)-\mathbf g_v\|^2.\tag{S5}
$$

其中 $V_{xy,i}(\hat\tau_t)$ 提取预测时域第 $i$ 步的根部平面预测速度，$\mathbf g_v\in\mathbb R^2$ 为指令速度。

对于航点导航，接近目标时代价从跟踪位置过渡到尽量减小速度：

$$
G_{\rm wp}(\hat\tau_t)=\sum_{i=0}^H\left[(1-e^{-2d_i})\|P_{xy,i}(\hat\tau_t)-\mathbf g_p\|^2+e^{-2d_i}\|V_{xy,i}(\hat\tau_t)\|^2\right].\tag{S6}
$$

其中 $P_{xy,i}(\hat\tau_t)$ 提取预测时域第 $i$ 步的根部平面位置，$d_i=\|P_{xy,i}(\hat\tau_t)-\mathbf g_p\|$ 为到目标 $\mathbf g_p\in\mathbb R^2$ 的距离。

对于避障，我们将有符号距离场（SDF）与障碍函数结合使用：

$$
G_{\rm sdf}(\hat\tau_t)=\sum_{i=0}^H\sum_{b\in\mathcal B}B(\operatorname{SDF}(P_{b,i}(\hat\tau_t))-r_b,\delta).\tag{S7}
$$

其中 $P_{b,i}(\hat\tau_t)$ 为刚体 $b$ 在预测时域第 $i$ 步的位置，$r_b$ 为其碰撞半径，$B(x,\delta)$ 为松弛障碍函数（87）：

$$
B(x,\delta)=
\begin{cases}
-\ln(x),&x\ge\delta,\\[3pt]
-\ln(\delta)+\dfrac12\left[\left(\dfrac{x-2\delta}{\delta}\right)^2-1\right],&x<\delta.
\end{cases}\tag{S8}
$$

<a id="app-s4"></a>

## S4　实现细节

### S4.1　运动跟踪

我们采用多层感知机（MLP）作为策略网络，以 PPO（88）为 RL 算法。策略以 50 Hz 运行。表 S5 给出了运动跟踪的架构和训练细节。

我们将用所提方法训练的运动跟踪策略部署在宇树 G1 人形机器人上。所有部署代码均用 C++ 编写，并针对实时执行进行优化。通过将底层广义动量观测器与卡尔曼滤波器（89）结合，以 500 Hz 提供全状态估计。值得注意的是，跟踪过程中没有使用外部运动捕捉系统。

对于从地面起身等极端且接触丰富的行为，我们要么引入激光雷达惯性里程计（LIO）（90）校正位置，要么完全排除依赖状态估计的观测。所有策略均使用 ONNX Runtime（91）在机器人的机载 CPU 上执行。每次推理耗时不到 1.0 ms，可无缝集成到实时估计与控制循环中。

### S4.2　扩散

VAE 编码器和解码器网络采用 MLP，扩散主干网络采用 Transformer（92）编码器。Transformer 的参数量约为 1,980 万。为给扩散模型推理留出充足时间，我们沿用前述完全相同的问题表述，将跟踪策略的训练和部署频率从 50 Hz 改为 25 Hz。表 S6 和表 S7 分别给出 VAE 和扩散模型的架构与训练细节。

此外，从运动跟踪策略中学习时，我们利用矢状面的形态对称性进行数据增强。遵循以往工作（93）的表述，我们使用两份数据训练 VAE 和扩散模型，即原始状态与动作对，以及它们关于矢状面对称的对应数据。这样只需极少的额外工作就能有效地将技能库扩大一倍。

测试时，扩散策略在配备 NVIDIA RTX 4060 Mobile GPU 的机载便携式迷你电脑上运行。我们使用 TensorRT 加速推理。考虑到延迟，扩散模型在独立线程中异步推理，使用 20 个去噪步时每次推理约耗时 20 ms。轻量 VAE 解码器则在 CPU 上同步推理。每次去噪迭代中，使用 CppAD（94）自动计算引导代价的梯度。

对于摇杆指令和运动补全任务，我们使用本体感知状态估计提供机体位姿和速度。对于航点导航和避障任务，使用运动捕捉数据提供计算代价所需的环境信息，并改善定位以完成任务。

<div class="paper-table t1">

**表 S1**　采用高斯形跟踪评分的统一奖励设计。

| 奖励项 | 公式 | 权重 |
| --- | --- | --- |
| **任务（跟踪）** |  |  |
| 刚体位置 | $\exp\!\left(-\frac{1}{\lvert\mathcal B_{\rm target}\rvert}\sum_{b\in\mathcal B_{\rm target}}\lVert \mathbf p_b^{\rm des}-\mathbf p_b\rVert^2/0.3^2\right)$ | 1.0 |
| 刚体姿态 | $\exp\!\left(-\frac{1}{\lvert\mathcal B_{\rm target}\rvert}\sum_{b\in\mathcal B_{\rm target}}\lVert \log(R_b^{\rm des}R_b^\top)\rVert^2/0.4^2\right)$ | 1.0 |
| 刚体线速度 | $\exp\!\left(-\frac{1}{\lvert\mathcal B_{\rm target}\rvert}\sum_{b\in\mathcal B_{\rm target}}\lVert \mathbf v_b^{\rm des}-\mathbf v_b\rVert^2/1.0^2\right)$ | 1.0 |
| 刚体角速度 | $\exp\!\left(-\frac{1}{\lvert\mathcal B_{\rm target}\rvert}\sum_{b\in\mathcal B_{\rm target}}\lVert \boldsymbol\omega_b^{\rm des}-\boldsymbol\omega_b\rVert^2/3.14^2\right)$ | 1.0 |
| 锚定位置（可选） | $\exp(-\lVert\mathbf p_{\rm anchor}^{\rm des}-\mathbf p_{\rm anchor}\rVert^2/0.3^2)$ | 0.5 |
| 锚定姿态（可选） | $\exp(-\lVert\log(R_{\rm anchor}^{\rm des}R_{\rm anchor}^\top)\rVert^2/0.4^2)$ | 0.5 |
| **正则化** |  |  |
| 动作平滑性 | $\lVert\mathbf a_t-\mathbf a_{t-1}\rVert^2$ | −0.1 |
| 关节位置限位 | $\sum_{j=1}^N[\max(l_j-\theta_j,0)+\max(\theta_j-u_j,0)]$ | −10.0 |
| 非期望自接触 | $\sum_{b\notin\mathcal B_{\rm ee}}\mathbf1[\lVert f_b^{\rm self}\rVert>1\,\mathrm N]$ | −0.1 |

</div>

<div class="paper-table t2">

**表 S2**　域随机化参数。$\mathcal U[\cdot]$ 表示均匀分布。

| 域随机化项 | 采样分布 |
| --- | --- |
| **物理参数** |  |
| 静摩擦系数 | $\mu_{\rm static}\sim\mathcal U[0.3,1.6]$ |
| 动摩擦系数 | $\mu_{\rm dynamic}\sim\mathcal U[0.3,1.2]$ |
| 恢复系数 | $e_{\rm rest}\sim\mathcal U[0,0.5]$ |
| 默认关节位置（rad） | $\Delta\theta_{0j}\sim\mathcal U[-0.01,0.01]$ |
| 躯干质心偏移（m） | $\Delta x\sim\mathcal U[-0.025,0.025]$，$\Delta y\sim\mathcal U[-0.05,0.05]$，$\Delta z\sim\mathcal U[-0.05,0.05]$ |
| **根部速度扰动** |  |
| 根部线速度（m/s） | $v_x\sim\mathcal U[-0.5,0.5]$，$v_y\sim\mathcal U[-0.5,0.5]$，$v_z\sim\mathcal U[-0.2,0.2]$ |
| 推扰持续时间（s） | $\Delta t\sim\mathcal U[1.0,3.0]$ |
| 根部角速度（rad/s） | $\omega_x,\omega_y\sim\mathcal U[-0.52,0.52]$，$\omega_z\sim\mathcal U[-0.78,0.78]$ |

</div>

<div class="paper-table t3">

**表 S3**　执行器折算惯量。总量 $J_{\rm arm}=J_r(g_1g_2)^2+J_1g_2^2+J_2$，单位为 kg·m²。接近零的项以“–”表示。

| 执行器 | $g_1$ | $g_2$ | $J_r$ | $J_1$ | $J_2$ | $J_r(g_1g_2)^2$ | $J_1g_2^2$ | 总量 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5020-16 | 3.56 | 4.5 | 1.390e-05 | 1.700e-06 | 1.690e-05 | 3.558e-03 | 3.443e-05 | 3.610e-03 |
| 7520-14.3 | 4.5 | 3.18 | 4.890e-05 | 9.800e-06 | 5.330e-05 | 1.003e-02 | 9.921e-05 | 1.018e-02 |
| 7520-22.5 | 4.5 | 5 | 4.890e-05 | 1.090e-05 | 7.380e-05 | 2.476e-02 | 2.725e-04 | 2.510e-02 |
| 4010-25 | 5 | 5 | 6.800e-06 | – | – | 4.250e-03 | – | 4.250e-03 |

</div>

<div class="paper-table t4">

**表 S4**　左臂与左腿的关节轴惯量。各列依次为绕关节轴的子树惯量、电机与齿轮折算惯量、有效惯量 $I_{\rm axis}^{\rm eff}=I_{\rm axis}^{\rm subtree}+I_{\rm armature}$ 及折算惯量占有效惯量的百分比。惯量单位均为 kg·m²。

| 关节 | $I_{\rm axis}^{\rm subtree}$ | $I_{\rm armature}$ | $I_{\rm axis}^{\rm eff}$ | 折算惯量占比 |
| --- | --- | --- | --- | --- |
| **左臂** |  |  |  |  |
| 左肩俯仰 | 1.748e-01 | 3.610e-03 | 1.785e-01 | 2.0% |
| 左肩横滚 | 1.324e-01 | 3.610e-03 | 1.360e-01 | 2.7% |
| 左肩偏航 | 2.742e-02 | 3.610e-03 | 3.103e-02 | 11.6% |
| 左肘 | 3.445e-02 | 3.610e-03 | 3.806e-02 | 9.5% |
| 左腕横滚 | 3.664e-04 | 3.610e-03 | 3.976e-03 | 90.8% |
| 左腕俯仰 | 4.804e-03 | 4.250e-03 | 9.054e-03 | 46.9% |
| 左腕偏航 | 1.837e-03 | 4.250e-03 | 6.087e-03 | 69.8% |
| **左腿** |  |  |  |  |
| 左髋俯仰 | 8.543e-01 | 1.018e-02 | 8.644e-01 | 1.2% |
| 左髋横滚 | 6.398e-01 | 2.510e-02 | 6.649e-01 | 3.8% |
| 左髋偏航 | 1.296e-01 | 1.018e-02 | 1.398e-01 | 7.3% |
| 左膝 | 1.115e-01 | 2.510e-02 | 1.366e-01 | 18.4% |
| 左踝俯仰 | 2.777e-03 | 7.219e-03 | 9.997e-03 | 72.2% |
| 左踝横滚 | 3.871e-04 | 7.219e-03 | 7.607e-03 | 94.9% |

</div>

<div class="paper-table t5">

**表 S5**　运动跟踪 超参数。

| 超参数 | 取值 |
| --- | --- |
| **架构** |  |
| 演员 MLP 隐藏层维度 | [512, 256, 128] |
| 评论家 MLP 隐藏层维度 | [512, 256, 128] |
| 激活函数 | ELU |
| **训练** |  |
| 每个环境的步数 | 24 |
| 最大迭代次数 | 30,000 |
| 学习率 | $1\times10^{-3}$ |
| 裁剪参数 | 0.2 |
| 熵系数 | 0.005 |
| 价值损失系数 | 1.0 |
| 折扣因子 $\gamma$ | 0.99 |
| GAE 的 $\lambda$ | 0.95 |
| 期望 KL 散度 | 0.01 |
| 学习轮数 | 5 |
| 小批次数 | 4 |

</div>

<div class="paper-table t6">

**表 S6**　VAE 超参数。

| 超参数 | 取值 |
| --- | --- |
| **架构** |  |
| 潜变量维度 | 32 |
| 学生编码器 MLP 隐藏层维度 | [2048, 1024, 512] |
| 学生解码器 MLP 隐藏层维度 | [2048, 1024, 512] |
| 教师 MLP 隐藏层维度 | [512, 256, 128] |
| 激活函数 | ELU |
| **训练** |  |
| 学习率 | $5\times10^{-4}$ |
| 梯度累积步数 | 15 |
| KL 损失系数 | 0.01 |

</div>

<div class="paper-table t7">

**表 S7**　扩散策略 超参数。

| 超参数 | 取值 |
| --- | --- |
| **架构** |  |
| 预测时域步数 | 16 |
| 历史观测步数 | 4 |
| 嵌入维度 | 512 |
| 注意力头数 | 8 |
| Transformer 层数 | 6 |
| 去噪步数 | 20 |
| **训练** |  |
| 批大小 | 512 |
| 训练轮数 | 1000 |
| 学习率 | $1\times10^{-4}$ |
| 权重衰减 | 0.001 |
| 学习率调度 | 余弦 |
| 学习率预热梯度步数 | 10,000 |
| EMA 幂指数 | 0.75 |
| EMA 最大值 | 0.9999 |

</div>

<div class="paper-table t8">

**表 S8**　在仿真与实机中测试的运动片段。

| 名称 | 仿真 | 实机区间（s） |
| --- | --- | --- |
| **短序列** |  |  |
| 克里斯蒂亚诺·罗纳尔多（33） | 全段 | 全段 |
| 侧踢（35） | 全段 | 全段 |
| 单腿平衡（34） | 全段 | 全段 |
| 燕式平衡（34） | 全段 | 全段 |
| 腾空侧手翻 | 全段 | 全段 |
| 双连踢 1 | 全段 | 全段 |
| 双连踢 2 | 全段 | 全段 |
| **LAFAN1（83）** | 每段约 3 分钟 |  |
| walk1 subject1 | 全段 | [0.0, 33.0], [81.2, 86.7] |
| walk1 subject2 | 全段 | – |
| walk1 subject5 | 全段 | [146.7, 159.0], [206.7, 263.7] |
| walk2 subject1 | 全段 | – |
| walk2 subject3 | 全段 | [42.7, 75.7], [217.6, 230.6] |
| walk2 subject4 | 全段 | [154.4, 164.4], [218.6, 238.6] |
| dance1 subject1 | 全段 | [0.0, 118.0] |
| dance1 subject2 | 全段 | 全段 |
| dance1 subject3 | 全段 | – |
| dance2 subject1 | 全段 | – |
| dance2 subject2 | 全段 | – |
| dance2 subject3 | 全段 | [43.1, 163.1], [164.3, 184.3] |
| dance2 subject4 | 全段 | [156.3, 结束] |
| dance2 subject4 | 全段 | – |
| fallAndGetUp1 subject4 | 全段 | – |
| fallAndGetUp2 subject2 | 全段 | [0.0, 21.0], [74.0, 91.2], [94.0, 109.0] |
| fallAndGetUp2 subject3 | 全段 | [26.5, 46.5] |
| run1 subject2 | 全段 | [0.0, 50.0] |
| run1 subject4 | 全段 | – |
| run1 subject5 | 全段 | – |
| run2 subject1 | 全段 | [0.0, 11.0], [167.4, 204.4] |
| jumps1 subject1 | 全段 | [24.3, 42.3], [71.6, 81.6], [205.5, 226.5] |
| jumps1 subject2 | 全段 | – |
| jumps1 subject5 | 全段 | – |
| fightAndSports1 subject1 | 全段 | [16.8, 25.4], [201.6, 结束] |
| fightAndSports1 subject4 | 全段 | – |
| fight1 subject2 | 全段 | – |
| fight1 subject3 | 全段 | – |
| fight1 subject5 | 全段 | – |

</div>

