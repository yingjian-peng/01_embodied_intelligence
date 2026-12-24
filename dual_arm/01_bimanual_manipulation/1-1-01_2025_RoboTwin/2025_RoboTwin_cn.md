<link rel="stylesheet" href="pdf.css" media="print">

# RoboTwin：基于生成式数字孪生的双臂机器人基准

<div class="paper-meta">

RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins

Yao Mu¹˒³\*†　Tianxing Chen¹˒³˒⁴\*　Zanxin Chen²˒⁴\*　Shijia Peng²˒⁴\*　Zhiqian Lan¹  
Zeyu Gao⁵　Zhixuan Liang¹　Qiaojun Yu⁹　Yude Zou⁴　Mingkun Xu⁷  
Lunkai Lin²　Zhiqiang Xie²　Mingyu Ding⁶　Ping Luo¹˒⁸†

¹ 香港大学　² 松灵机器人　³ 上海人工智能实验室　⁴ 深圳大学　⁵ 中国科学院自动化研究所  
⁶ 北卡罗来纳大学教堂山分校　⁷ 广东省智能科学与技术研究院　⁸ 香港大学上海智能计算研究中心　⁹ 上海交通大学

\* 同等贡献　† 通信作者　　CVPR 2025，27649–27660　　[项目主页](https://robotwin-benchmark.github.io)

</div>

## 摘要

在迅速发展的机器人领域，双臂协调和复杂物体操作是开发先进自主系统所必需的能力。然而，多样化的高质量示范数据以及与真实世界相对应的评估基准十分匮乏，严重制约了这一发展。为此，我们提出 RoboTwin。该生成式数字孪生框架利用三维生成式基础模型和大语言模型生成多样化的专家数据集，并为双臂机器人任务提供与真实世界相对应的评估平台。

具体而言，RoboTwin 从单张二维图像出发，为物体创建多种数字孪生体，生成逼真且可交互的场景。我们还提出一种感知空间关系的代码生成框架，将物体标注与大语言模型相结合，分解任务、确定空间约束，并生成精确控制机器人运动的代码。我们的框架提供了一套涵盖仿真数据和真实数据的综合基准，支持标准化评估，使仿真训练与实机表现更为一致。

我们在开源的 COBOT Magic 机器人平台上验证了这一方法。与仅用真实数据训练的模型相比，先用 RoboTwin 生成的数据预训练、再用少量真实样本微调的策略，使单臂任务的成功率提高了 70% 以上，双臂任务的成功率提高了 40% 以上，展现出提升双臂机器人操作能力的巨大潜力。

<div class="paper-figure">

![RoboTwin 基准](RoboTwin_figures/fig1.png)

**图 1**　RoboTwin 基准。该框架利用生成式基础模型生成逼真且可交互的训练场景和多样化的专家示范，用于评测双臂机器人的操作能力。

</div>

## 1　引言

复杂物体操作离不开双臂配合精密、动作灵巧准确的机器人系统。这类系统能为医疗、制造、物流和家庭辅助等领域带来新的能力。然而，要构建满足这些需求、既鲁棒又通用的机器人系统，仍然面临挑战。其中一个主要瓶颈是缺少多样化的高质量训练数据，以及与真实世界相对应的综合评估基准。

传统的数据采集方法，尤其是人工遥操作 [4, 12, 16, 18, 20, 31]，能够产生高质量的示范，但在实际应用中存在明显局限。这些方法虽能提供可靠的训练数据，却往往成本过高、耗时过长，也难以覆盖机器人在实际部署中遇到的各种场景。为此，研究人员转而在仿真中使用基于算法的轨迹生成器 [15, 23, 34]。然而，这类方法往往需要针对具体任务进行设计，限制了泛化能力和可扩展性。近期，MimicGen [54] 和 RoboCaca [59] 等工作在利用少量人工示范生成大规模仿真专家数据方面取得了显著进展。但这些方法在固定的场景设置下运行，难以处理超出预设配置的任务变体，因而限制了向新场景泛化的能力。

现有基准的另一局限在于，它们主要关注单臂任务 [23, 55] 或由两条分离式机械臂执行的双臂任务 [22]，未能体现一体式双臂系统固有的复杂性与协调要求。HumanoidBench [64] 和 BiGym [13] 虽然探索了人形机器人双臂操作的评测基准，但固定的环境或对虚拟现实（VR）遥操作采集示范的依赖限制了其可扩展性。由此可见，亟须建立一套可扩展、标准化且具备高效数据采集流程的双臂协作基准。

为解决这些问题，我们提出了图 1 所示的 RoboTwin。这一生成式数字孪生框架由三维生成式基础模型和大语言模型（LLM）驱动，旨在生成多样化的专家数据集，并为双臂机器人任务提供与真实世界相对应的评估平台。我们从单张二维 RGB 图像出发，利用生成式基础模型进行三维建模和纹理生成，高效创建形状、尺寸和外观各异的物体实例。我们为每类物体添加空间标注，定义功能轴、接近轴、横向轴和接触点，并利用特征点匹配技术将标注应用于同类物体的不同实例。

基于这些带有空间信息的数字孪生体，RoboTwin 利用大语言模型理解复杂任务，将其分解为易于处理的子任务，并推断各子任务的终止状态约束。例如，在锤击任务中，锤头的功能点需要与目标物体的表面对齐。随后，RoboTwin 生成可执行代码，根据空间约束和物体属性计算关键位姿，并调用底层规划模块，生成完整、可行的执行轨迹。

在上述框架下，RoboTwin 涵盖多样化的双臂操作任务，将在一致环境和硬件配置下获得的仿真专家数据与真实遥操作数据集结合起来。随后，我们通过基准测试评估 RoboTwin 提升策略在真实场景中泛化能力的效果。实验表明，与仅使用 20 条真实样本训练的策略相比，先用 RoboTwin 生成的 300 条样本预训练、再用 20 条真实样本微调的策略，在锤击等单臂操作任务上的成功率提高了 70%，在扫球等双臂协调任务上的成功率提高了 40% 以上。

我们的主要贡献如下。

1. 建立了便捷的从现实到仿真的流程。借助三维生成式基础模型，仅需一张真实世界的 RGB 图像，即可生成目标物体的多种三维模型。
2. 构建了感知空间关系的代码生成框架，通过大语言模型和目标物体的空间标注，自动生成专家水平的示范数据。
3. 开发了双臂操作任务的标准基准，既包含真实遥操作数据，也包含为相应场景生成的高保真合成数据。

这些进展为双臂操作任务中多样化高质量训练数据的生成和策略评估提供了稳健的框架，有力地推动了能力更强、用途更广的机器人系统的发展。

## 2　相关工作

### 2.1　机器人数据集与评测基准

为机器人任务采集有效示范时，最常用的方法是人工遥操作，即由人手动引导机器人执行各种任务 [18, 31, 50, 51, 53, 57]。近期工作进一步扩展了这一方法，组织操作员团队长时间采集数据，构建大规模真实数据集 [2, 7, 18, 31]。另一种方法是在仿真器中使用基于算法的轨迹生成器 [15, 23, 30, 34, 74]。然而，这类方法通常需要针对每项任务进行人工设计。MimicGen [54] 和 RoboCaca [59] 等近期工作通过调整动作以适应新的物体位姿来生成仿真专家数据，但仍局限于固定场景和预设的任务配置。此外，对固定三维物体的依赖也限制了交互对象及其形状的多样性。ManiSkill [23, 69] 虽然提供了多样化的仿真场景，却缺少自动采集数据的机制。

相比之下，RoboTwin 利用三维生成式基础模型和大语言模型自主创建任务变体及相应的专家示范。它以三维资产为基础，通过空间推理生成任务场景和可执行代码，尽可能减少人工干预，同时支持外观多样的物体。

### 2.2　双臂操作

尽管单臂操作已取得显著进展，多臂协调操作仍有大量问题尚待探索。PerAct² [22] 为分离式双臂任务提供了基准，但其配置未能体现一体式双臂系统的复杂性。HumanoidBench [64] 在固定的强化学习基准中评估人形机器人的全身灵巧操作，BiGym [13] 则提供了依赖 VR 遥操作的双臂基准。这些条件限制了数据采集和评估规模的扩展。作为双臂任务基准，RoboTwin 能够大规模自动生成协调操作数据，并对策略进行全面评估。

### 2.3　机器人操作学习方法

利用人类示范教会机器人操作技能，是机器人操作学习中的常见方法 [5, 6, 11, 14, 19, 32, 48, 49, 66, 73]。其中，行为克隆是从示范中离线学习策略的代表性技术，通过复现精选数据集中观测到的动作来学习 [7, 15, 18, 31, 34, 52, 61, 75]。离线强化学习则利用大规模数据集，依据预先定义的奖励函数优化动作，从而改善策略学习 [8, 24, 36–39, 47]。

基于 Transformer 的动作分块技术（ACT）将基于 Transformer 的视觉运动策略与条件变分自编码器相结合，有组织地学习动作序列 [67, 70, 76]。扩散模型已被引入机器人模仿学习，凭借出色的生成能力逐渐成为主流方法 [3, 33, 43–45, 60]。近年来，扩散策略（Diffusion Policy）受到广泛关注。它采用条件去噪扩散过程表示视觉运动策略，有效减少了基于 Transformer 的视觉运动策略在生成轨迹时常见的误差累积 [14]。三维扩散策略 [73] 以点云作为环境观测，提高了空间信息的利用率，仅需少量示范即可在仿真和真实环境中执行多种机器人任务。

### 2.4　利用大语言模型生成机器人代码

凭借出色的自然语言理解和代码生成能力，大语言模型为人工智能的众多领域带来了变革。在机器人领域，这些模型在将自然语言指令转化为可执行的机器人动作方面表现出色 [9, 10, 17, 21, 25–29, 42, 46, 58, 65, 71]。Code as Policies [41] 和 RoboCodeX [10, 56] 表明，大语言模型能够有效地将高层任务描述转化为可用的机器人控制程序。ReKep [29] 推进了关键点之间的空间推理，但在处理功能轴约束时仍有局限，生成代码时也未考虑物体功能轴与桌面之间的空间关系。此外，现有代码生成方法大多关注单臂机器人，忽略了双臂协作和主动避碰策略等关键问题。

## 3　连接物理世界与数字世界，生成多样化的机器人行为

<div class="paper-figure">

![从现实迁移到仿真并生成专家数据](RoboTwin_figures/fig2.png)

**图 2**　从现实迁移到仿真并生成专家数据。我们首先利用三维生成式基础模型，从二维图像创建包含几何形状、法线和纹理的多样化三维资产。视觉语言模型生成物体描述的不同版本，帮助创建视觉上多样而功能一致的三维模型。随后，我们利用空间标注框架在三维资产上标出关键的功能点和接触点，以及功能轴、接近轴和横向轴。最后，大语言模型将任务分解为子任务，推断空间约束，并生成满足运动学要求且能避免碰撞的机器人行为代码，进而生成专家示范。

</div>

### 3.1　生成多样化的数字资产

我们使用 Deemos 的 [Rodin 平台](https://hyperhuman.deemos.com/rodin)，从简单的二维 RGB 图像创建三维模型。Rodin 是一款可根据文本或图像生成三维数字资产的模型。这一方法显著降低了对昂贵传感器的需求，同时能实现逼真的视觉效果并支持物理仿真。

流程从拍摄真实物体的照片开始。如图 2 所示，我们使用 GPT-4V [1] 分析图像并生成相应描述，再由语言模型自主修改这些描述，得到一系列彼此相似但在视觉上有所区别的物体描述。我们将这些描述输入 SDXL-Turbo [63]，生成一组展现同类物体不同外观的二维图像。随后，以图像为条件的三维生成模型处理这组图像，为同一类物体生成多种三维模型。最终，二维图像被转化为完整的三维模型，包含细致的几何形状、表面法线、线框和纹理。

我们采用两种互补的方法验证资产质量，利用 UCLIP-I [40] 相似度指标进行定量评估，并利用 GPT-4V 进行定性视觉验证。质量低于阈值的资产会被自动标记，以便重新生成。双重验证确保视觉和几何上的一致性，从而支持有效的仿真到现实迁移。为保证物理保真度，我们利用 GPT-4V 对物体材质进行分类，赋予相应的物理参数，并在 ±5% 的范围内随机扰动这些参数，以增强鲁棒性。

### 3.2　三维资产的空间标注框架

为提高所生成资产的结构完整性和普适性，我们采用系统化的方法标注工具上的关键点和轴，使大语言模型在为复杂任务生成代码时更容易理解和使用这些数据。如图 3 所示，标注集中于关键点和轴这两类基本元素。

<div class="paper-figure">

![空间标注示例](RoboTwin_figures/fig3.png)

**图 3**　空间标注示例。RoboTwin 以半自动方式提取功能点、接触点以及描述功能部件和接近方向的主轴，使机器人操作和代码生成能够利用空间与几何信息。

</div>

**关键点。** 关键点表示工具上与功能操作或使用者交互直接相关的特定位置。我们将其分为两类。

1. **功能点。** 标明工具的主要功能部位，例如锤子的敲击面。它定义工具的功能原点或作用点，直接对应工具在给定任务中的主要用途。
2. **接触点。** 标明工具与使用者或其他物体交互的区域。它代表抓握位置或接触区域，是人机交互的关键位置。标注这一点有助于理解工具的操作姿态。

**轴。** 轴用于描述工具执行任务时的空间方向，包括工具发挥功能的方向及其接近物体的方向。我们定义了三条主轴。

1. **功能轴。** 表示工具执行主要功能的方向，通常与工具的主要操作向量一致，有助于理解任务执行期间工具的预期用途和运动方式。
2. **接近轴。** 描述工具接近目标物体或作用于目标物体的方向。这条轴对理解工具与操作对象之间的空间关系至关重要。
3. **横向轴。** 同时垂直于功能轴和接近轴，与二者共同构成工具的三维坐标系。横向轴有助于描述使用过程中工具的朝向及其可能的旋转运动。

通过系统标注这些关键点和轴，我们为每件工具建立了完整的空间框架。这使大语言模型能够结合具体情境更准确地理解工具的功能，从而改善任务规划与执行。

同一类别的不同三维模型无需重复标注。为简化相似物体的不同三维模型的标注流程，我们采用基于 Stable Diffusion [62] 编码器的特征点匹配方法，在同类物体的不同三维模型之间迁移关键点。我们通过特征点匹配确定目标点。具体而言，在桌面俯视视角下，给定源图像 I<sub>s</sub>、目标图像 I<sub>t</sub> 和源点 p<sub>s</sub>，我们的目标是在目标图像中找到对应点 p<sub>t</sub>。按照文献 [35, 68] 中的方法，我们分别从两幅图像中提取扩散特征。由于这些特征与目标图像的各个像素一一对应，分析提取出的特征即可在 I<sub>t</sub> 中找到与 p<sub>s</sub> 相似度最高的像素。该技术可以在相似物体的不同三维模型间高效迁移关键点，省去重复标注，提高三维建模流程的整体效率。

### 3.3　专家数据生成

在空间标注框架和专家数据生成流程的基础上，我们提出一种系统化方法，生成满足空间约束且执行时不发生碰撞的机器人行为。框架的核心是一套具备三项关键能力的双臂操作系统。第一，通过螺旋运动插值配合夹爪的协调动作，实现双臂同步运动，确保稳定地操持物体。第二，支持两臂独立操作，适用于需要非对称运动的场景。第三，通过不断调整双臂之间的安全中间位置，实现动态避碰。

运动生成分为三个阶段。（1）推断空间约束，分析物体标注以确定几何关系。（2）利用大语言模型生成代码，借助 MPlib 轨迹优化库将约束转化为可执行代码。（3）验证执行结果，确保任务完成。我们引入了自我纠错机制，将执行错误反馈给语言模型，仅在复杂情况下需要少量人工监督。

综合运用上述能力，我们借助大语言模型和预定义的应用程序接口（API），系统地为多种机器人任务生成专家示范。具体步骤如下。

**1. 场景初始化。** 在任务环境中配置相关物体及其初始位姿。例如，锤击任务需要将锤子和目标物体放在各自的起始位置。

**2. 任务分解。** 根据人输入的任务描述，利用大语言模型将任务分解为子任务。例如，“钉钉子”可分为抓住锤子、将锤子移至钉子上方、敲击钉子和将锤子放回原位四步。

**3. 约束推断。** 对每个子任务，利用大语言模型通过分层约束分析，系统地推断空间和时间约束。首先识别物体关键点与轴之间的功能关系。对于抓取子任务，我们推导末端执行器位姿与物体上标注的接触点、接近轴之间的约束，确保抓取稳定有效。对于操作子任务，我们在工具的功能点与目标物体之间建立几何约束，涵盖位置对齐和方向要求。

**4. 机器人行为生成。** 根据推导出的空间约束，大语言模型调用相关 API，为每个子任务生成相应的行为代码（提示词和示例见附录 D）。执行时，系统依据这些空间约束精确计算末端执行器的位姿。首先确定物体的功能点在世界坐标系中的位置。世界坐标系是后续所有位姿计算的基本参考系。

在此基础上，系统采用两种方法确定最优目标位姿。第一种方法利用物体上预先标注的接触点生成抓取位姿，同时考虑物体的几何属性和机器人的运动学限制。对于更复杂的操作任务，第二种方法在满足特定方向约束的同时，将物体的功能点与指定目标点对齐，从而计算目标位姿。例如，在锤击任务中，系统将锤头对准钉子，同时计算能够有效敲击的合适朝向。

为每个子任务生成行为的核心是求解最优关节轨迹 θ(t) 的优化问题。系统使用螺旋运动规划器，在满足所有任务特定约束的同时，最小化代价函数 J(θ(t))。该优化问题可表示为

$$
\begin{aligned}
\min_{\theta(t)}\quad &J(\theta(t))\\
\mathrm{s.t.}\quad &
\begin{cases}
T_{\mathrm{ee}}=f_{\mathrm{FK}}(\theta(t)) & \text{（运动学约束）}\\
P_{\mathrm{ee}}=P_o-d\cdot\vec a_o & \text{（位置对齐）}\\
\vec n_{\mathrm{ee}}=\vec a_o & \text{（朝向对齐）}\\
\theta(t)\in\mathcal C,\quad\forall t\in[t_0,t_f] & \text{（避碰）}
\end{cases}
\end{aligned}
$$

其中，J(θ(t)) 表示代价函数，可考虑能量效率、执行时间和运动平滑性等因素。约束确保机器人的末端执行器位姿 T<sub>ee</sub> 与通过正运动学函数 f<sub>FK</sub>(θ(t)) 计算出的期望位姿一致，并使末端执行器与物体的接触点 P<sub>o</sub> 和接近轴 $\vec a_o$ 对齐，即实现位置和朝向对齐。最后，在整个时间区间 [t<sub>0</sub>, t<sub>f</sub>] 内，轨迹 θ(t) 必须始终位于无碰撞构型空间 $\mathcal C$ 内，以避免碰撞。通过这一综合优化框架，可以生成高效且满足空间约束的机器人行为，确保安全、无碰撞地执行锤击等复杂任务。

**5. 成功判定。** 我们制定判据，评估任务是否成功完成。例如，在锤击任务中，可以检查钉子是否已被敲入正确的深度。

**6. 迭代改进。** 系统从多个来源收集错误信息，包括运行时错误消息、轨迹规划中失败的步骤，以及物体最终状态与目标配置的偏差。为了重新生成改进后的代码，系统将收集到的错误信息、原始任务描述、物体标注和上一版代码一并作为输入。随后测试新生成的代码。如果问题仍然存在，就继续这一循环，直至达到预期性能。

## 4　评测基准

基于第 3 节介绍的方法，我们设计了一套名为 RoboTwin [57] 的综合基准，用于评估双臂机器人，共包含 15 项任务。底层物理引擎为 ManiSkill3 [69]。我们采用图 4 所示的开源 [COBOT Magic 平台](https://global.agilex.ai/products/cobot-magic)。该平台以 Tracer 底盘为基础，配有四条机械臂和四台英特尔 RealSense D435 RGB-D 相机。为获得开阔的视野，一台相机安装在支架高处，另有两台分别安装在机械臂腕部，还有一台安装在支架低处，可按需使用。前方、左侧和右侧的相机以 30 Hz 的频率同步采集数据。我们使用的 ManiSkill [69] 是基于 SAPIEN [72] 构建的开源仿真平台，支持 GPU 加速的数据采集。RoboTwin 各项任务的详情见附录 A。

<div class="paper-figure">

![支持遥操作与数据采集的机器人平台](RoboTwin_figures/fig4.png)

**图 4**　支持遥操作与数据采集的机器人平台。

</div>

在 RoboTwin 基准中，智能体需要根据目标物体与左右两臂的距离，选择合适的协作方式来完成任务。有些任务涉及双臂之间的交接，例如物体交接和将杯子放到杯垫上。另一些任务需要双臂避免相互干扰，例如摆鞋任务要求双臂相互配合，在鞋盒有限的空间内放好一双鞋。

在所有任务中，目标物体的初始位置和姿态均随机设置。加载场景前，系统会检查随机初始化场景在机械动力学上的可达性，确保任务可行。任务还包含不同形状和外观的物体。例如，双瓶抓取任务包括可乐瓶、雪碧瓶和矿泉水瓶等不同模型，它们均由真实的二维照片生成。环境中物体的尺寸也在一定范围内随机变化。针对每项任务，我们都提供了精心设计的脚本，用于在物体摆放方式和环境条件各异的场景中生成专家数据。图 5 还给出了采用第 3.3 节所述方法生成的代码的成功率。

<div class="paper-figure">

![RoboTwin 基准中生成代码的成功率](RoboTwin_figures/fig5.png)

**图 5**　RoboTwin 基准中生成代码的成功率。

</div>

我们为基准中的每项任务预先采集了 100 组仿真数据和 20 组真实数据。实机实验的硬件配置与仿真环境严格一致。在仿真和真实数据集中，每帧均包含三个相机视角的图像，每个视角提供一幅 RGB 图像和一幅深度图像。为评估不同类型的算法，我们还提供由深度图转换得到的点云，以及由 RGB 图像和深度图转换得到的彩色点云。此外，数据还包括左右两侧主臂和从臂的关节位姿与末端执行器位姿。

## 5　RoboTwin 基准实验

### 5.1　基线方法与实验设置

扩散策略是用于机器人模仿学习的生成模型，通过对可能的动作分布进行建模，生成多样而复杂的动作序列。根据输入维度，该方法发展出两种主要变体。二维扩散策略（DP）[14] 处理图像和视频帧等二维视觉信息，预测机器人操作任务中的动作。尽管这一方法在许多应用中行之有效，但在需要深度感知和空间推理的任务中可能存在局限。三维扩散策略（DP3）[73] 通过点云引入三维视觉表示，弥补上述不足。DP3 利用高效的点编码器构建紧凑的三维表示，增强了空间感知能力，在需要理解复杂空间关系的任务中表现更好。

如图 6 所示，我们在 14 项基准任务中评估了使用三维输入的模仿学习方法（DP3，分别使用带颜色和不带颜色的点云）以及使用二维输入的方法（DP）。我们根据各模型的特点设计评估方式，分别使用 20、50 和 100 条专家示范。成功判定要求任务执行完毕时满足目标位姿约束，且整个任务执行过程中轨迹无碰撞。

<div class="paper-figure">

![RoboTwin 基准中的任务执行示例](RoboTwin_figures/fig6.png)

**图 6**　RoboTwin 基准中的任务执行示例。左列从上至下为抓取多种瓶子、悬挂马克杯和摆放双鞋，右列为清扫方块、将苹果放入柜中和交接方块。

</div>

### 5.2　实验结果

如表 1 所示，不同模仿学习方法呈现出明显不同的性能变化规律。DP3 具有出色的小样本学习能力，仅用 20 条示范就能取得优异表现。然而，随着训练数据增加到 100 条样本，性能提升有限，甚至有所下降，表明其扩展能力受到限制。

相比之下，DP 算法在数据有限时初始表现较差，可能是由于缺少足够的几何先验。但随着训练样本增多，它表现出显著的可扩展性。使用 100 条示范时，DP 在多项任务中超过了 DP3。在双瓶抓取（简单）任务中，其成功率从 1.7% 大幅提高到 85.7%。这表明 DP 在较大数据集上具有更强的学习能力。

将 RGB 数据与点云表示结合所带来的收益并不一致，反映出现有双臂操作方法的一项根本局限。DP3（XYZ+RGB）在杂乱场景中抓取苹果等任务上表现大幅改善，但在放置容器等其他任务上性能反而下降。这表明需要开发更好的融合表示，将 RGB 语义信息与点云三维信息结合起来（更多结果见附录表 4）。

<div class="paper-table results">

**表 1**　D435 相机配置下双臂操作模仿学习算法的基准测试。我们在 14 项任务上分别使用 20、50 和 100 条专家示范，以 3 个随机种子测试 DP3（XYZ）、DP3（XYZ+RGB）和 DP，报告成功率（%）。

| 任务 | 方法 | 20 条示范 | 50 条示范 | 100 条示范 |
| :--- | :--- | :---: | :---: | :---: |
| 锤击方块 | DP3 (XYZ) | 55.7 ± 8.5 | 64.7 ± 10.1 | 55.7 ± 0.6 |
|  | DP3 (XYZ+RGB) | 47.7 ± 4.0 | 79.3 ± 3.8 | 82.0 ± 6.6 |
|  | DP | 0.0 ± 0.0 | 0.0 ± 0.0 | 0.0 ± 0.0 |
| 交接方块 | DP3 (XYZ) | 89.0 ± 2.6 | 84.3 ± 9.1 | 77.3 ± 11.6 |
|  | DP3 (XYZ+RGB) | 86.0 ± 1.0 | 94.0 ± 0.0 | 85.3 ± 14.5 |
|  | DP | 0.0 ± 0.0 | 12.0 ± 5.0 | 76.0 ± 16.1 |
| 调整瓶子 | DP3 (XYZ) | 64.7 ± 10.8 | 71.7 ± 13.8 | 73.3 ± 12.5 |
|  | DP3 (XYZ+RGB) | 25.0 ± 5.0 | 36.0 ± 8.5 | 42.0 ± 7.0 |
|  | DP | 6.3 ± 5.9 | 33.7 ± 9.0 | 35.7 ± 2.9 |
| 放置容器 | DP3 (XYZ) | 52.7 ± 5.0 | 77.7 ± 2.5 | 85.3 ± 3.2 |
|  | DP3 (XYZ+RGB) | 37.3 ± 2.1 | 51.3 ± 7.1 | 62.3 ± 6.8 |
|  | DP | 1.7 ± 0.6 | 8.0 ± 1.7 | 14.0 ± 6.9 |
| 放置空杯 | DP3 (XYZ) | 33.7 ± 4.2 | 71.3 ± 4.0 | 61.7 ± 13.1 |
|  | DP3 (XYZ+RGB) | 23.7 ± 5.5 | 68.0 ± 7.5 | 81.0 ± 2.6 |
|  | DP | 0.0 ± 0.0 | 25.0 ± 2.6 | 87.7 ± 0.6 |
| 挂杯（简单） | DP3 (XYZ) | 7.3 ± 3.2 | 14.0 ± 3.6 | 15.3 ± 4.0 |
|  | DP3 (XYZ+RGB) | 4.3 ± 3.1 | 1.7 ± 1.5 | 3.0 ± 1.0 |
|  | DP | 0.0 ± 0.0 | 0.0 ± 0.0 | 0.0 ± 0.0 |
| 挂杯（困难） | DP3 (XYZ) | 4.0 ± 1.7 | 10.7 ± 3.1 | 15.3 ± 5.5 |
|  | DP3 (XYZ+RGB) | 0.0 ± 0.0 | 1.7 ± 1.2 | 2.3 ± 2.5 |
|  | DP | 0.0 ± 0.0 | 0.0 ± 0.0 | 0.0 ± 0.0 |
| 杂物中取苹果 | DP3 (XYZ) | 4.0 ± 1.7 | 12.7 ± 5.5 | 9.7 ± 2.1 |
|  | DP3 (XYZ+RGB) | 6.0 ± 2.6 | 31.0 ± 7.5 | 54.0 ± 12.8 |
|  | DP | 5.3 ± 2.5 | 16.7 ± 1.5 | 29.3 ± 5.0 |
| 苹果入柜 | DP3 (XYZ) | 50.0 ± 38.2 | 73.3 ± 9.2 | 66.3 ± 22.3 |
|  | DP3 (XYZ+RGB) | 53.7 ± 14.2 | 54.3 ± 17.4 | 78.3 ± 3.8 |
|  | DP | 0.0 ± 0.0 | 0.0 ± 0.0 | 8.0 ± 12.2 |
| 双瓶抓取（简单） | DP3 (XYZ) | 40.3 ± 8.0 | 74.7 ± 2.9 | 55.3 ± 11.5 |
|  | DP3 (XYZ+RGB) | 36.7 ± 5.9 | 74.7 ± 5.5 | 75.7 ± 17 |
|  | DP | 1.7 ± 0.6 | 38.3 ± 6.7 | 85.7 ± 6.7 |
| 双瓶抓取（困难） | DP3 (XYZ) | 31.7 ± 9.0 | 48.0 ± 7.9 | 58.0 ± 3.0 |
|  | DP3 (XYZ+RGB) | 28.0 ± 4.4 | 47.3 ± 4.2 | 55.7 ± 4.9 |
|  | DP | 8.0 ± 2.0 | 39.3 ± 4.0 | 59.3 ± 5.5 |
| 抓取多种瓶子 | DP3 (XYZ) | 11.3 ± 2.1 | 32.3 ± 10.1 | 37.0 ± 10.0 |
|  | DP3 (XYZ+RGB) | 2.0 ± 1.0 | 7.7 ± 4.0 | 14.7 ± 4.7 |
|  | DP | 0.7 ± 0.6 | 0.3 ± 0.6 | 12.0 ± 5.3 |
| 摆放单鞋 | DP3 (XYZ) | 38.0 ± 11.5 | 59.3 ± 7.4 | 54.3 ± 0.6 |
|  | DP3 (XYZ+RGB) | 14.0 ± 2.6 | 44.3 ± 2.9 | 54.0 ± 11.5 |
|  | DP | 3.0 ± 1.2 | 4.3 ± 3.2 | 33.0 ± 15.8 |
| 摆放双鞋 | DP3 (XYZ) | 4.0 ± 1.0 | 7.7 ± 2.1 | 12.0 ± 1.7 |
|  | DP3 (XYZ+RGB) | 1.7 ± 1.5 | 3.3 ± 0.6 | 6.0 ± 1.0 |
|  | DP | 0.0 ± 0.0 | 1.7 ± 1.2 | 3.0 ± 1.0 |

</div>

实验结果表明，任务表现随协调复杂程度而显著变化。双瓶抓取等简单操作的成功率较高，使用 100 条示范时 DP 的成功率达到 85.7%。需要复杂双臂协调的任务，如摆放双鞋，各种方法的成功率都低于 15%。值得注意的是，在两臂可相对独立操作、主要根据与目标物体的距离选择机械臂的任务上，算法的表现明显优于需要复杂双臂协调的任务。这突出反映了当前模仿学习算法在双臂协调方面的局限。

<div class="paper-figure">

![增加真实数据和仿真数据规模时的效果对比](RoboTwin_figures/fig7.png)

**图 7**　增加真实数据和仿真数据规模时的效果对比。

</div>

### 5.3　实机实验

为验证 RoboTwin 生成的训练数据在策略实机部署中的有效性，我们针对单臂和双臂操作任务开展了全面实验，如图 8 所示。我们比较了两种策略，一种仅使用 20 组真实数据训练，另一种先使用 300 组仿真数据预训练，再使用 20 组真实数据微调（更多细节和结果见附录 B）。

<div class="paper-figure">

![真实场景与仿真场景的可视化对比](RoboTwin_figures/fig8.png)

**图 8**　真实场景与仿真场景的可视化对比。更多细节见附录图 9。

</div>

将仿真数据量这一超参数设为 300 组，依据的是图 7 所示的实验结果。通过逐步增加真实数据的规模，我们发现，无论是单臂抓瓶任务还是双臂放杯任务，将 300 组仿真数据与 20 组真实数据结合使用，都能取得与单独使用 300 组真实数据相当的表现。

为研究基线算法在单臂和双臂任务上的性能差异，我们对这两类任务都开展了从仿真到现实的迁移实验。每项任务进行 50 次测试，并在预定范围内随机设置初始条件，包括物体的位置、朝向和机械臂的摆放位置。

<div class="paper-table">

**表 2**　单臂实机评估。各项任务列出成功次数与测试次数之比。

| 任务 | 20 组真实数据 | 300 组仿真数据 + 20 组真实数据 |
| :--- | :---: | :---: |
| 抓取瓶子（简单） | 0/50 | 42/50 |
| 抓取瓶子（困难） | 0/50 | 16/50 |
| 放置容器 | 0/50 | 49/50 |
| 放置杯子 | 1/50 | 39/50 |
| 锤击 | 2/50 | 37/50 |
| **平均成功率** | **1.2%** | **72%** |

</div>

<div class="paper-table">

**表 3**　双臂实机评估。各项任务列出成功次数与测试次数之比。

| 任务 | 20 组真实数据 | 300 组仿真数据 + 20 组真实数据 |
| :--- | :---: | :---: |
| 双瓶抓取（简单） | 0/50 | 31/50 |
| 双瓶抓取（困难） | 0/50 | 11/50 |
| 放置容器 | 25/50 | 44/50 |
| 放置杯子 | 0/50 | 26/50 |
| 扫球 | 25/50 | 43/50 |
| **平均成功率** | **20%** | **62%** |

</div>

如表 2 和表 3 所示，采用混合数据集训练的策略在实机测试场景中的表现明显更好。具体而言，与仅使用真实数据训练的策略相比，加入仿真数据使单臂任务的成功率提高了 72%。对于更复杂的双臂任务，我们观察到成功率提高了 40% 以上。这些发现验证了我们的基准和数据生成方法在缩小仿真与现实差距方面的有效性，为开发更加鲁棒、泛化能力更强的双臂机器人操作策略提供了一个有前景的方向。

我们观察到单臂与双臂场景之间存在显著差异。在重新摆放瓶子的任务中，双臂操作面临的挑战大得多，主要原因在于目标瓶子的初始状态多样，可能直立，也可能平躺。尽管加入仿真数据后，策略的成功率不再为零，但整体表现仍不够理想。这表明，亟须为双臂协调任务专门开发更有效的模仿学习算法。

## 6　结论

本文介绍了 RoboTwin，一套融合真实数据与合成数据的双臂机器人操作综合基准。我们的框架基于 COBOT Magic 机器人平台，利用三维生成模型构建生成式数字孪生体，能够从单张 RGB 图像高效生成多样化的训练数据。此外，我们提出的空间感知代码生成框架将物体标注与大语言模型相结合，通过分解复杂任务和生成精确动作，自动生成专家示范。

实验表明，与仅在真实数据上训练的策略相比，使用 RoboTwin 仿真数据训练的策略能够用更少的真实数据取得更高的成功率。这些结果证实了我们的方法能够有效缩小仿真与现实之间的差距，同时也揭示了双臂协调任务中的局限。未来工作将聚焦于开发更先进的双臂协调算法，并扩展这一框架，使其能够处理更复杂的操作任务。

## 致谢

我们衷心感谢 D-Robotics 提供开展本研究所需的宝贵云计算资源。我们也诚挚感谢 Deeoms 提供关键的模型支持，这对顺利完成本研究至关重要。本文得到国家重点研发计划（编号 2022ZD0161000）和香港研究资助局优配研究金（编号 17200622 和 17209324）的部分资助。

<div class="note">

**译注**　本译文依据 CVPR 2025 公开版正文及参考文献。原文件未附补充材料，文中对附录 A、B、D、附录表 4 和图 9 的引用沿用原文。第 5.3 节“提高了 72%”为原文表述。按表 2 所列平均成功率计算，从 1.2% 上升至 72% 相差 70.8 个百分点。

</div>

## 参考文献

<div class="paper-references">

[1] Gpt-4v(ision) system card. 2023.

[2] Michael Ahn, Anthony Brohan, Noah Brown, Yevgen Chebotar, Omar Cortes, Byron David, Chelsea Finn, Keerthana Gopalakrishnan, Karol Hausman, Alex Herzog, et al. Do as i can, not as i say: Grounding language in robotic affordances. arXiv preprint arXiv:2204.01691, 2022.

[3] Anurag Ajay, Yilun Du, Abhi Gupta, Joshua B Tenenbaum, Tommi S Jaakkola, and Pulkit Agrawal. Is conditional generative modeling all you need for decision making? In The Eleventh International Conference on Learning Representations, 2023.

[4] Jorge Aldaco, Travis Armstrong, Robert Baruch, Jeff Bingham, Sanky Chan, Kenneth Draper, Debidatta Dwibedi, Chelsea Finn, Pete Florence, Spencer Goodrich, et al. Aloha 2: An enhanced low-cost hardware for bimanual teleoperation. arXiv preprint arXiv:2405.02292, 2024.

[5] Shikhar Bahl, Russell Mendonca, Lili Chen, Unnat Jain, and Deepak Pathak. Affordances from human videos as a versatile representation for robotics. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 13778–13790, 2023.

[6] Anthony Brohan, Noah Brown, Justice Carbajal, Yevgen Chebotar, Joseph Dabis, Chelsea Finn, Keerthana Gopalakrishnan, Karol Hausman, Alex Herzog, Jasmine Hsu, et al. Rt-1: Robotics transformer for real-world control at scale. arXiv preprint arXiv:2212.06817, 2022.

[7] Anthony Brohan, Noah Brown, Justice Carbajal, Yevgen Chebotar, Joseph Dabis, Chelsea Finn, Keerthana Gopalakrishnan, Karol Hausman, Alex Herzog, Jasmine Hsu, et al. RT-1: Robotics transformer for real-world control at scale. In arXiv preprint arXiv:2212.06817, 2022.

[8] Yevgen Chebotar, Quan Vuong, Karol Hausman, Fei Xia, Yao Lu, Alex Irpan, Aviral Kumar, Tianhe Yu, Alexander Herzog, Karl Pertsch, et al. Q-transformer: Scalable offline reinforcement learning via autoregressive q-functions. In Conference on Robot Learning, pages 3909–3928. PMLR, 2023.

[9] Guanyan Chen, Meiling Wang, Yao Mu Te Cui, Haoyang Lu, Tianxing Zhou, Zicai Peng, Mengxiao Hu, Haizhou Li, Yuan Li, Yi Yang, et al. Vlmimic: Vision language models are visual imitation learner for fine-grained actions. arXiv preprint arXiv:2410.20927, 2024.

[10] Junting Chen, Yao Mu, Qiaojun Yu, Tianming Wei, Silang Wu, Zhecheng Yuan, Zhixuan Liang, Chao Yang, Kaipeng Zhang, Wenqi Shao, et al. Roboscript: Code generation for free-form manipulation tasks across real and simulation. arXiv preprint arXiv:2402.14623, 2024.

[11] Tianxing Chen, Yao Mu, Zhixuan Liang, Zanxin Chen, Shijia Peng, Qiangyu Chen, Mingkun Xu, Ruizhen Hu, Hongyuan Zhang, Xuelong Li, et al. G3flow: Generative 3d semantic flow for pose-aware and generalizable object manipulation. arXiv preprint arXiv:2411.18369, 2024.

[12] Xuxin Cheng, Jialong Li, Shiqi Yang, Ge Yang, and Xiaolong Wang. Open-television: Teleoperation with immersive active visual feedback. arXiv preprint arXiv:2407.01512, 2024.

[13] Nikita Chernyadev, Nicholas Backshall, Xiao Ma, Yunfan Lu, Younggyo Seo, and Stephen James. Bigym: A demodriven mobile bi-manual manipulation benchmark. arXiv preprint arXiv:2407.07788, 2024.

[14] Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, and Shuran Song. Diffusion policy: Visuomotor policy learning via action diffusion. arXiv preprint arXiv:2303.04137, 2023.

[15] Murtaza Dalal, Ajay Mandlekar, Caelan Garrett, Ankur Handa, Ruslan Salakhutdinov, and Dieter Fox. Imitating task and motion planning with visuomotor transformers. arXiv preprint arXiv:2305.16309, 2023.

[16] Runyu Ding, Yuzhe Qin, Jiyue Zhu, Chengzhe Jia, Shiqi Yang, Ruihan Yang, Xiaojuan Qi, and Xiaolong Wang. Bunny-visionpro: Real-time bimanual dexterous teleoperation for imitation learning. arXiv preprint arXiv:2407.03162, 2024.

[17] Danny Driess, Fei Xia, Mehdi SM Sajjadi, Corey Lynch, Aakanksha Chowdhery, Brian Ichter, Ayzaan Wahid, Jonathan Tompson, Quan Vuong, Tianhe Yu, et al. Palm-e: An embodied multimodal language model. In International Conference on Machine Learning, pages 8469–8488. PMLR, 2023.

[18] Frederik Ebert, Yanlai Yang, Karl Schmeckpeper, Bernadette Bucher, Georgios Georgakis, Kostas Daniilidis, Chelsea Finn, and Sergey Levine. Bridge data: Boosting generalization of robotic skills with cross-domain datasets. arXiv preprint arXiv:2109.13396, 2021.

[19] Yankai Fu, Qiuxuan Feng, Ning Chen, Zichen Zhou, Mengzhen Liu, Mingdong Wu, Tianxing Chen, Shanyu Rong, Jiaming Liu, Hao Dong, and Shanghang Zhang. Cordvip: Correspondence-based visuomotor policy for dexterous manipulation in real-world, 2025.

[20] Zipeng Fu, Tony Z Zhao, and Chelsea Finn. Mobile aloha: Learning bimanual mobile manipulation with low-cost whole-body teleoperation. arXiv preprint arXiv:2401.02117, 2024.

[21] Zeyu Gao, Yao Mu, Jinye Qu, Mengkang Hu, Lingyue Guo, Ping Luo, and Yanfeng Lu. Dag-plan: Generating directed acyclic dependency graphs for dual-arm cooperative planning. arXiv preprint arXiv:2406.09953, 2024.

[22] Markus Grotz, Mohit Shridhar, Tamim Asfour, and Dieter Fox. Peract2: Benchmarking and learning for robotic bimanual manipulation tasks, 2024.

[23] Jiayuan Gu, Fanbo Xiang, Xuanlin Li, Zhan Ling, Xiqiang Liu, Tongzhou Mu, Yihe Tang, Stone Tao, Xinyue Wei, Yunchao Yao, et al. Maniskill2: A unified benchmark for generalizable manipulation skills. arXiv preprint arXiv:2302.04659, 2023.

[24] Nico Gürtler, Sebastian Blaes, Pavel Kolev, Felix Widmaier, Manuel Wüthrich, Stefan Bauer, Bernhard Schölkopf, and Georg Martius. Benchmarking offline reinforcement learning on real-robot hardware. arXiv preprint arXiv:2307.15690, 2023.

[25] Mengkang Hu, Yao Mu, Xinmiao Yu, Mingyu Ding, Shiguang Wu, Wenqi Shao, Qiguang Chen, Bin Wang, Yu Qiao, and Ping Luo. Tree-planner: Efficient close-loop task planning with large language models. arXiv preprint arXiv:2310.08582, 2023.

[26] Yingdong Hu, Fanqi Lin, Tong Zhang, Li Yi, and Yang Gao. Look before you leap: Unveiling the power of gpt- 4v in robotic vision-language planning. arXiv preprint arXiv:2311.17842, 2023.

[27] Haoxu Huang, Fanqi Lin, Yingdong Hu, Shengjie Wang, and Yang Gao. Copa: General robotic manipulation through spatial constraints of parts with foundation models. arXiv preprint arXiv:2403.08248, 2024.

[28] Wenlong Huang, Chen Wang, Ruohan Zhang, Yunzhu Li, Jiajun Wu, and Li Fei-Fei. Voxposer: Composable 3d value maps for robotic manipulation with language models. arXiv preprint arXiv:2307.05973, 2023.

[29] Wenlong Huang, Chen Wang, Yunzhu Li, Ruohan Zhang, and Li Fei-Fei. Rekep: Spatio-temporal reasoning of relational keypoint constraints for robotic manipulation. arXiv preprint arXiv:2409.01652, 2024.

[30] Stephen James, Zicong Ma, David Rovick Arrojo, and Andrew J Davison. Rlbench: The robot learning benchmark & learning environment. IEEE Robotics and Automation Letters, 5(2):3019–3026, 2020.

[31] Eric Jang, Alex Irpan, Mohi Khansari, Daniel Kappler, Frederik Ebert, Corey Lynch, Sergey Levine, and Chelsea Finn. Bc-z: Zero-shot task generalization with robotic imitation learning. In Conference on Robot Learning, 2021.

[32] Eric Jang, Alex Irpan, Mohi Khansari, Daniel Kappler, Frederik Ebert, Corey Lynch, Sergey Levine, and Chelsea Finn. Bc-z: Zero-shot task generalization with robotic imitation learning. In Conference on Robot Learning, pages 991– 1002. PMLR, 2022.

[33] Michael Janner, Yilun Du, Joshua B Tenenbaum, and Sergey Levine. Planning with diffusion for flexible behavior synthesis. arXiv preprint arXiv:2205.09991, 2022.

[34] Yunfan Jiang, Agrim Gupta, Zichen Zhang, Guanzhi Wang, Yongqiang Dou, Yanjun Chen, Li Fei-Fei, Anima Anandkumar, Yuke Zhu, and Linxi Fan. Vima: General robot manipulation with multimodal prompts. In International Conference on Machine Learning, 2023.

[35] Yuanchen Ju, Kaizhe Hu, Guowei Zhang, Gu Zhang, Mingrun Jiang, and Huazhe Xu. Robo-abc: Affordance generalization beyond categories via semantic correspondence for robot manipulation. arXiv preprint arXiv:2401.07487, 2024.

[36] Dmitry Kalashnikov, Jacob Varley, Yevgen Chebotar, Benjamin Swanson, Rico Jonschkowski, Chelsea Finn, Sergey Levine, and Karol Hausman. Mt-opt: Continuous multitask robotic reinforcement learning at scale. arXiv preprint arXiv:2104.08212, 2021.

[37] Aviral Kumar, Anikait Singh, Stephen Tian, Chelsea Finn, and Sergey Levine. A workflow for offline model-free robotic reinforcement learning. arXiv preprint arXiv:2109.10813, 2021.

[38] Aviral Kumar, Anikait Singh, Frederik Ebert, Mitsuhiko Nakamoto, Yanlai Yang, Chelsea Finn, and Sergey Levine. Pre-training for robots: Offline rl enables learning new tasks from a handful of trials. arXiv preprint arXiv:2210.05178, 2022.

[39] Sergey Levine, Aviral Kumar, George Tucker, and Justin Fu. Offline reinforcement learning: Tutorial, review, and perspectives on open problems. arXiv preprint arXiv:2005.01643, 2020.

[40] Gang Li, Gilles Baechler, Manuel Tragut, and Yang Li. Learning to denoise raw mobile ui layouts for improving datasets at scale. In Proceedings of the 2022 CHI Conference on Human Factors in Computing Systems, pages 1–13, 2022.

[41] Jacky Liang, Wenlong Huang, Fei Xia, Peng Xu, Karol Hausman, Brian Ichter, Pete Florence, and Andy Zeng. Code as policies: Language model programs for embodied control. In 2023 IEEE International Conference on Robotics and Automation (ICRA), pages 9493–9500. IEEE, 2023.

[42] Zhixuan Liang, Yao Mu, Yixiao Wang, Tianxing Chen, Wenqi Shao, Wei Zhan, Masayoshi Tomizuka, Ping Luo, and Mingyu Ding. Dexhanddiff: Interaction-aware diffusion planning for adaptive dexterous manipulation.

[43] Zhixuan Liang, Yao Mu, Mingyu Ding, Fei Ni, Masayoshi Tomizuka, and Ping Luo. Adaptdiffuser: Diffusion models as adaptive self-evolving planners. In International Conference on Machine Learning, pages 20725–20745. PMLR, 2023.

[44] Zhixuan Liang, Yao Mu, Hengbo Ma, Masayoshi Tomizuka, Mingyu Ding, and Ping Luo. Skilldiffuser: Interpretable hierarchical planning via skill abstractions in diffusion-based task execution. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 16467– 16476, 2024.

[45] Zhixuan Liang, Yao Mu, Yixiao Wang, Fei Ni, Tianxing Chen, Wenqi Shao, Wei Zhan, Masayoshi Tomizuka, Ping Luo, and Mingyu Ding. Dexdiffuser: Interaction-aware diffusion planning for adaptive dexterous manipulation. arXiv preprint arXiv:2411.18562, 2024.

[46] Fangchen Liu, Kuan Fang, Pieter Abbeel, and Sergey Levine. Moka: Open-vocabulary robotic manipulation through mark-based visual prompting. In First Workshop on Vision-Language Models for Navigation and Manipulation at ICRA 2024, 2024.

[47] Yushan Liu, Shilong Mu, Xintao Chao, Zizhen Li, Yao Mu, Tianxing Chen, Shoujie Li, Chuqiao Lyu, Xiao ping Zhang, and Wenbo Ding. Avr: Active vision-driven robotic precision manipulation with viewpoint and focal length optimization, 2025.

[48] Guanxing Lu, Zifeng Gao, Tianxing Chen, Wenxun Dai, Ziwei Wang, and Yansong Tang. Manicm: Real-time 3d diffusion policy via consistency model for robotic manipulation, 2024.

[49] Corey Lynch, Ayzaan Wahid, Jonathan Tompson, Tianli Ding, James Betker, Robert Baruch, Travis Armstrong, and Pete Florence. Interactive language: Talking to robots in real time. IEEE Robotics and Automation Letters, 2023.

[50] Ajay Mandlekar, Yuke Zhu, Animesh Garg, Jonathan Booher, Max Spero, Albert Tung, Julian Gao, John Emmons, Anchit Gupta, Emre Orbay, Silvio Savarese, and Li Fei-Fei. Roboturk: A crowdsourcing platform for robotic skill learning through imitation. In Conference on Robot Learning, 2018.

[51] Ajay Mandlekar, Jonathan Booher, Max Spero, Albert Tung, Anchit Gupta, Yuke Zhu, Animesh Garg, Silvio Savarese, and Li Fei-Fei. Scaling robot supervision to hundreds of hours with roboturk: Robotic manipulation dataset through human reasoning and dexterity. arXiv preprint arXiv:1911.04052, 2019.

[52] Ajay Mandlekar, Danfei Xu, Roberto Martín-Martín, Silvio Savarese, and Li Fei-Fei. Learning to generalize across long-horizon tasks from human demonstrations. In Robotics: Science and Systems (RSS), 2020.

[53] Ajay Mandlekar, Danfei Xu, Roberto Martín-Martín, Yuke Zhu, Li Fei-Fei, and Silvio Savarese. Human-in-the-loop imitation learning using remote teleoperation, 2020.

[54] Ajay Mandlekar, Soroush Nasiriany, Bowen Wen, Iretiayo Akinola, Yashraj Narang, Linxi Fan, Yuke Zhu, and Dieter Fox. Mimicgen: A data generation system for scalable robot learning using human demonstrations. arXiv preprint arXiv:2310.17596, 2023.

[55] Oier Mees, Lukas Hermann, Erick Rosete-Beas, and Wolfram Burgard. Calvin: A benchmark for languageconditioned policy learning for long-horizon robot manipulation tasks. IEEE Robotics and Automation Letters, 7(3): 7327–7334, 2022.

[56] Yao Mu, Junting Chen, Qing-Long Zhang, Shoufa Chen, Qiaojun Yu, GE Chongjian, Runjian Chen, Zhixuan Liang, Mengkang Hu, Chaofan Tao, et al. Robocodex: Multimodal code generation for robotic behavior synthesis. In Forty-first International Conference on Machine Learning, 2024.

[57] Yao Mu, Tianxing Chen, Shijia Peng, Zanxin Chen, Zeyu Gao, Yude Zou, Lunkai Lin, Zhiqiang Xie, and Ping Luo. Robotwin: Dual-arm robot benchmark with generative digital twins (early version). arXiv preprint arXiv:2409.02920, 2024.

[58] Yao Mu, Qinglong Zhang, Mengkang Hu, Wenhai Wang, Mingyu Ding, Jun Jin, Bin Wang, Jifeng Dai, Yu Qiao, and Ping Luo. Embodiedgpt: Vision-language pre-training via embodied chain of thought. Advances in Neural Information Processing Systems, 36, 2024.

[59] Soroush Nasiriany, Abhiram Maddukuri, Lance Zhang, Adeet Parikh, Aaron Lo, Abhishek Joshi, Ajay Mandlekar, and Yuke Zhu. Robocasa: Large-scale simulation of everyday tasks for generalist robots. arXiv preprint arXiv:2406.02523, 2024.

[60] Fei Ni, Jianye Hao, Yao Mu, Yifu Yuan, Yan Zheng, Bin Wang, and Zhixuan Liang. Metadiffuser: Diffusion model as conditional planner for offline meta-rl. In International Conference on Machine Learning, pages 26087–26105. PMLR, 2023.

[61] Dean A Pomerleau. Alvinn: An autonomous land vehicle in a neural network. In Advances in neural information processing systems, pages 305–313, 1989.

[62] Robin Rombach, Andreas Blattmann, Dominik Lorenz, Patrick Esser, and Björn Ommer. High-resolution image synthesis with latent diffusion models. In Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, pages 10684–10695, 2022.

[63] Axel Sauer, Dominik Lorenz, Andreas Blattmann, and Robin Rombach. Adversarial diffusion distillation. In European Conference on Computer Vision, pages 87–103. Springer, 2024.

[64] Carmelo Sferrazza, Dun-Ming Huang, Xingyu Lin, Youngwoon Lee, and Pieter Abbeel. Humanoidbench: Simulated humanoid benchmark for whole-body locomotion and manipulation. arXiv preprint arXiv:2403.10506, 2024.

[65] Hao Sha, Yao Mu, Yuxuan Jiang, Li Chen, Chenfeng Xu, Ping Luo, Shengbo Eben Li, Masayoshi Tomizuka, Wei Zhan, and Mingyu Ding. Languagempc: Large language models as decision makers for autonomous driving. arXiv preprint arXiv:2310.03026, 2023.

[66] Pratyusha Sharma, Lekha Mohan, Lerrel Pinto, and Abhinav Gupta. Multiple interactions made easy (mime): Large scale demonstrations data for imitation. In Conference on robot learning, pages 906–915. PMLR, 2018.

[67] Kihyuk Sohn, Honglak Lee, and Xinchen Yan. Learning structured output representation using deep conditional generative models. Advances in neural information processing systems, 28, 2015.

[68] Luming Tang, Menglin Jia, Qianqian Wang, Cheng Perng Phoo, and Bharath Hariharan. Emergent correspondence from image diffusion. In Thirty-seventh Conference on Neural Information Processing Systems, 2023.

[69] Stone Tao, Fanbo Xiang, Arth Shukla, Yuzhe Qin, Xander Hinrichsen, Xiaodi Yuan, Chen Bao, Xinsong Lin, Yulin Liu, Tse kai Chan, Yuan Gao, Xuanlin Li, Tongzhou Mu, Nan Xiao, Arnav Gurha, Zhiao Huang, Roberto Calandra, Rui Chen, Shan Luo, and Hao Su. Maniskill3: Gpu parallelized robotics simulation and rendering for generalizable embodied ai. arXiv preprint arXiv:2410.00425, 2024.

[70] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, and Illia Polosukhin. Attention is all you need. In Advances in Neural Information Processing Systems, 2017.

[71] Chengyue Wu, Yixiao Ge, Qiushan Guo, Jiahao Wang, Zhixuan Liang, Zeyu Lu, Ying Shan, and Ping Luo. Plot2code: A comprehensive benchmark for evaluating multi-modal large language models in code generation from scientific plots. arXiv preprint arXiv:2405.07990, 2024.

[72] Fanbo Xiang, He Wang, Yuzhe Qin, Austin Wang, Hejia Zhang, Yikuan Xia, Binbin Lin, Yuzhe Wu, Chengcheng Tang, Yixin Zhu, Li Yi, Leonidas J. Guibas, and Hao Su. Sapien: A simulated part-based interactive environment. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2020.

[73] Yanjie Ze, Gu Zhang, Kangning Zhang, Chenyuan Hu, Muhan Wang, and Huazhe Xu. 3d diffusion policy. arXiv preprint arXiv:2403.03954, 2024.

[74] Andy Zeng, Pete Florence, Jonathan Tompson, Stefan Welker, Jonathan Chien, Maria Attarian, Travis Armstrong, Ivan Krasin, Dan Duong, Vikas Sindhwani, and Johnny Lee. Transporter networks: Rearranging the visual world for robotic manipulation. In Conference on Robot Learning, 2020.

[75] Tianhao Zhang, Zoe McCarthy, Owen Jow, Dennis Lee, Xi Chen, Ken Goldberg, and Pieter Abbeel. Deep imitation learning for complex manipulation tasks from virtual reality teleoperation. In IEEE International Conference on Robotics and Automation (ICRA), 2018.

[76] Tony Z Zhao, Vikash Kumar, Sergey Levine, and Chelsea Finn. Learning fine-grained bimanual manipulation with low-cost hardware. arXiv preprint arXiv:2304.13705, 2023.

</div>
