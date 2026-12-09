# Hi, I'm Haoyu Wang 👋

**Embodied AI · Reinforcement Learning · World Models · Autoresearch**

[🌐 Personal website](https://arc0127.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=9uCAKdgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/%E6%98%8A%E7%A6%B9-%E7%8E%8B-4b8a01431/) · [Email](mailto:create_arc@sjtu.edu.cn)

I'm a PhD student in Electronic Information at the [School of Automation and Intelligent Sensing](https://sais.sjtu.edu.cn/), Shanghai Jiao Tong University, advised by Prof. Jingcheng Wang.

I also work as an **Embodied AI Research Intern at Stellarnex Robotics（星际硅途）**, where I lead research on **vision-language-action (VLA) models and world models** (June 2026–present). My recent research focuses on embodied recursive self-improvement (RSI) and world models, alongside reinforcement learning, foundation models, and optimal control.

<details>
<summary>中文简介</summary>

我目前在上海交通大学自动化与感知学院攻读电子信息博士学位，导师为 Jingcheng Wang 教授。同时在星际硅途（Stellarnex Robotics）担任具身智能算法研究实习生，负责 VLA 模型与世界模型方向，自 2026 年 6 月至今。研究兴趣包括具身智能、强化学习、基础模型与最优化控制，近期聚焦具身 RSI 与世界模型。

</details>

## News

- **3 December 2026** — Our paper **[Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning](https://arxiv.org/abs/2612.05579)** is now available as an **arXiv preprint**. I am a **co-first author**. We start with a failed robot rollout, let an agent test a short correction in simulation, and return control to the original policy. In one example, a short push along the drawer rails let the policy resume and finish closing the drawer. The updated policy can run on its own at deployment. [Project page](https://agentic-ttpo.github.io/)
- **26 November 2026** — Our paper **[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)** is now available as an **arXiv preprint**. STAGE lets a learned robot policy and a code-based controller work toward the same goal within a task stage. The policy can grasp an object, for example, before code moves it to a computed pose. The system keeps relevant policy context during that handoff and reached 80% average task success on LIBERO-PRO Long. [Code](https://github.com/illimit3/stage-robotics)
- **2 November 2026** — Our survey **[From Prediction to Control: A Survey of Closed-Loop World Models for Robot Learning](https://www.preprints.org/manuscript/202611.0078)** is now available as a **preprint**. I am a **co-first author**. We trace five ways world-model predictions influence robot behavior, from generating training experience to correcting execution when observations diverge from predictions. The survey explains what each use requires from a model and how to evaluate its contribution on a real robot. Our companion repository organizes the papers by section. [Companion repository](https://github.com/aitofound/awesome-robot-world-model)
- **30 October 2026** — 🎉 Our paper **[Anchor-conditioned offline constrained reinforcement learning for energy-efficient operational intensification of BSM2 wastewater aeration control](https://doi.org/10.1016/j.psep.2026.109794)** was accepted in **Process Safety and Environmental Protection (IF: 7.9)** and is now online. We train aeration policies on fixed BSM2 data, then blend each policy with a reference controller that already meets the ammonia constraint. All 32 controllers selected under each reference had zero ammonia violations in the benchmark. The lower-cost reference gave a 5.50% lower mean operating cost index than the high-aeration reference.
- **October 2026** — Our new paper **[Directed Temporal Representations for Offline Visual Control](https://arxiv.org/abs/2610.08960)** is now on arXiv! A goal can look close in an image but still take several actions to reach. DTRC learns how long reaching a visual goal takes from offline trajectories and uses progress toward that goal to train a flow policy. The same policy architecture improved on PushT, TwoRoom, Reacher, and Cube with temporal supervision. [Project page](https://chenyang-yuan.github.io/dtrc-project/) · [Code](https://github.com/Chenyang-Yuan/DTRC)
- **September 2026** — 🎉 Our paper **[Fisher Decorator: Refining Flow Policy via a Local Transport Map](https://arxiv.org/abs/2604.17919)** was accepted at **NeurIPS 2026**! We use Fisher information to shape small corrections to a learned flow policy along different directions, while preserving the distinct behaviors in the offline data. The method achieved state-of-the-art results on OGBench and D4RL across locomotion and manipulation tasks. We also tested continued improvement through online fine-tuning.
- **September 2026** — ZIP-your-Research's final public snapshot, **v1.8.2**, brings literature review, experiment planning, proof checking, code, and figures into one autoresearch workflow. The project reached **82 stars** at archival. Following its acquisition, subsequent development is closed source.
- **June 2026** — I joined **Stellarnex Robotics** as an Embodied AI Research Intern, leading the VLA and world-model direction. My work looks at how robots turn visual and language inputs into actions, and how predictions about the environment can inform those decisions.

## Research

**[Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning](https://arxiv.org/abs/2612.05579)**  
arXiv preprint · 3 December 2026 · **Co-first author**  
Wenxuan Yuan\*, **Haoyu Wang\***, Yiming Yang, Xiaohang Tang, Zhuo Sun, Xiaoyuan Cheng.  
\* Equal contribution.

Must a robot reason at every step to benefit from a general-purpose agent's capabilities? We investigate a different paradigm: using agent computation to improve a robot policy rather than requiring the agent to control the robot at deployment. The central question is how external knowledge can become behavior that a foundation policy can execute on its own. We introduce Agentic Test-Time Policy Optimization for robot learning, which does policy improvement via a cycle of experience, imagination, and learning. The foundation policy provides a behavioral prior; an agent constructs a simulator through an agentic harness and searches for local corrections to policy failures; and a shared agentic rubric guides behavioral evaluation and policy refinement. Test-time compute scales through search depth: each iteration uses execution feedback to revise corrections and evaluate how the policy continues after intervention. This separates the computation used to discover better behavior from the computation required to execute it. Across multiple models, environments, benchmarks, and on a real robot, we study how deeper agent-guided search improves task execution and how subsequent learning improves policy performance. The results support a paradigm in which external agent capabilities contribute to policy improvement while deployment retains real-time control without online agent intervention.

<details>
<summary>中文摘要</summary>

机器人要利用通用智能体的能力，是否必须在每一步都进行推理？我们研究另一种方式，将智能体的计算用来改进机器人策略，使机器人能够在部署时直接运行该策略。我们关注的核心问题是，外部知识如何转化为基础策略能够独立执行的行为。

我们提出面向机器人学习的智能体测试时策略优化，通过经验、想象和学习反复改进策略。基础策略提供行为先验。智能体借助一套工具构建仿真环境，搜索失败行为的局部修正，再用同一套评价准则评估行为并指导策略更新。

测试时计算量可通过搜索深度调节。每轮迭代利用执行反馈修订修正方案，并评估干预后策略如何继续执行。这样，发现更好行为所需的计算与执行这些行为所需的计算可以分开。在不同模型、环境、基准和真实机器人上，我们研究了加深智能体引导的搜索如何改善任务执行，以及后续学习如何提高策略表现。

结果表明，外部智能体可以帮助改进策略，部署时则可保持实时控制，无需智能体在线干预。

</details>

[Preprint](https://arxiv.org/abs/2612.05579) · [Project page](https://agentic-ttpo.github.io/)

**[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)**  
arXiv preprint · 26 November 2026 · **Second author**  
Yuchen Sun, **Haoyu Wang**, Hang Zhang, Qihang Yan, Qi Jia, Guangtao Zhai.

Hierarchical embodied agents for long-horizon manipulation increasingly leverage vision-language models (VLMs) to coordinate pretrained vision-language-action (VLA) policies and Code-as-Policy programs. However, executor reassignment can be coupled with objective transitions, and execution context can become inconsistent across handoffs, limiting fine-grained collaboration within an unfinished objective. We introduce STAGE, an execution framework built on global-local coordination and selective context retention. The VLM planner specifies stages based on observed task progress, each defined by a fixed instruction and a completion criterion. It determines whether to continue the current stage, advance to a new stage, or initiate a recovery stage. Within each stage, the VLM planner coordinates interleaved VLA and code execution at a shared observation interval measured in action steps. STAGE preserves VLA context across executor handoffs within a stage and reinitializes it from the current observation at stage transitions. Experiments on RoboCasa365 and LIBERO-PRO demonstrate that STAGE combines the complementary strengths of VLA policies and code-as-policy programs, outperforming standalone executors and strong agentic baselines. STAGE also achieves performance competitive with recursive self-improvement methods without relying on prior target-task exploration or the resulting memory. Further analysis highlights its potential for coordinating execution across coupled goals.

<details>
<summary>中文摘要</summary>

在长时程操作任务中，分层具身智能体越来越多地使用视觉语言模型（VLM）协调预训练的视觉语言动作（VLA）策略与 Code-as-Policy 程序。但执行器的重新分配可能与目标切换绑定，交接时的执行上下文也可能不一致，使两个执行器难以在同一个尚未完成的目标下细粒度协作。

我们提出 STAGE，这是一种采用全局与局部协调和选择性上下文保留的执行框架。VLM 规划器根据观测到的任务进展划分阶段，每个阶段都有固定指令和完成条件。规划器决定继续当前阶段、进入下一阶段，或启动恢复阶段。在每个阶段内，规划器按以动作步数计量的统一观测间隔，协调 VLA 与代码交替执行。

STAGE 在同一阶段的执行器交接中保留 VLA 上下文，并在阶段切换时根据当前观测重新初始化。RoboCasa365 和 LIBERO-PRO 上的实验表明，STAGE 能结合 VLA 策略和 Code-as-Policy 程序的互补优势，表现优于单独运行的执行器和有竞争力的智能体基线。STAGE 无需预先探索目标任务或使用由此积累的记忆，也能达到与递归自我改进方法相当的表现。

进一步分析表明，该方法有潜力协调相互关联的多个目标。

</details>

[Preprint](https://arxiv.org/abs/2611.35981) · [Code](https://github.com/illimit3/stage-robotics)

**[From Prediction to Control: A Survey of Closed-Loop World Models for Robot Learning](https://www.preprints.org/manuscript/202611.0078)**  
Preprints.org · Review preprint · 2 November 2026 · **Co-first author**  
Hejia Geng\*, Junzhe Wang\*, Lingjun Cheng\*, **Haoyu Wang\***, Lei Zhang\*, Junfan Zhu\*, et al.  
\* Equal contribution. [Full author list](https://www.preprints.org/manuscript/202611.0078).

World models are now used throughout robot learning: to shape policy representations, generate training data, score behavior, plan actions and correct execution. Yet the field has not converged on what such a model should predict, what it should be conditioned on, what data it should learn from, or how it should compute. We argue that this lack of convergence is expected.

A world model helps a robot only through the component that uses its predictions, such as a learner, a planner, an evaluator or a controller, so the quality of a model is relative to that consumer: the same predictive error can be harmless when generating offline training data and decisive when a planner ranks actions under a control deadline. Starting from a first-order account of how model errors reach the robot’s real-world return, we organize the literature along the path from prediction to control.

On the model side, we characterize world models by four design dials (prediction space, conditioning, knowledge source and computation), each embodying a fundamental trade-off. On the consumer side, we identify five pathways through which predictions change behavior: as features, as generated experience, as scores, as decision-time futures of candidate actions, and as residuals between prediction and observation.

We then relate these pathways to the learning regimes and policies that consume them, to the requirements of different embodiments, and to evaluation protocols that measure utility on real robots. Finally, we review how deployment data close the outer loop by refitting models and policies, and we cast open problems as unresolved trade-offs on the design dials. We maintain a companion repository that organizes the surveyed works by section.

<details>
<summary>中文摘要</summary>

世界模型已应用于机器人学习的各个环节，包括塑造策略表征、生成训练数据、对行为评分、规划动作和纠正执行。对于模型应当预测什么、以什么为条件、从哪些数据学习，以及如何计算，领域内尚未形成共识。我们认为，这是可以预期的。

世界模型通过使用其预测的组件来帮助机器人，例如学习器、规划器、评估器或控制器。因此，模型质量取决于预测的使用方。同一种预测误差对离线训练数据生成可能无关紧要，却可能在规划器必须于控制时限内对动作排序时起决定作用。我们先用一阶分析说明模型误差如何影响机器人的真实回报，再沿着从预测到控制的路径梳理文献。

在模型端，我们用四个设计维度描述世界模型，即预测空间、条件信息、知识来源和计算方式。每个维度都对应一项基本权衡。在使用端，我们归纳了预测改变行为的五条路径，即作为特征、生成的经验、评分、决策时对候选动作未来结果的预测，以及预测与观测之间的残差。

随后，我们将这些路径与利用它们的学习范式和策略、不同机器人形态的要求，以及衡量真机效用的评估协议联系起来。最后，我们回顾如何利用部署数据重新拟合模型和策略，并将开放问题归纳为四个设计维度中尚未解决的权衡。配套仓库按章节整理了综述所覆盖的工作。

</details>

[Preprint](https://www.preprints.org/manuscript/202611.0078) · [Companion repository](https://github.com/aitofound/awesome-robot-world-model)

**[Anchor-conditioned offline constrained reinforcement learning for energy-efficient operational intensification of BSM2 wastewater aeration control](https://doi.org/10.1016/j.psep.2026.109794)**  
*Process Safety and Environmental Protection* · **IF: 7.9** · 109794 · **Accepted** · Online 30 October 2026 · **First author**  
**Haoyu Wang**, Jingcheng Wang, Daye Yang, Shunyu Wu, Jun Rao, Chengtian Cui.

Plant-wide aeration control cannot be treated as pure energy minimization: lower oxygen transfer can reduce aeration energy and the operational cost index, but can increase the effluent quality index and compromise effluent-ammonia compliance. In Benchmark Simulation Model No. 2, conventional controllers provide interpretable baselines for assessing ammonia feasibility under a long-horizon closed-loop protocol. We formulate selected-actuator control as a constrained Markov decision process and compare 4 offline reinforcement learning algorithms trained on fixed benchmark transitions, with KLa₃, KLa₄, and KLa₅ as manipulated variables. Results show that Conservative Q-Learning yields the most consistently feasible policies, but continued training still produces mixed outcomes. We therefore propose a mechanism-guided, anchor-conditioned finite-grid scheme using 2 feasible references representing lower-cost and conservative high-aeration operation. Each learned policy is interpolated separately with both anchors, and nonlinear benchmark rollouts select the lowest-cost controller satisfying the ammonia violation-time limit. Both anchor-conditioned maps yield zero ammonia violation for all 32 selected controllers. The Anchor-I-selected controllers have 5.50% lower mean operating cost index than the Anchor-II-selected controllers, while the latter have lower mean effluent quality index. These results show how anchor-conditioned selection can reduce aeration operating cost while satisfying the specified ammonia constraint in BSM2.

<details>
<summary>中文摘要</summary>

全厂曝气控制无法只从最小化能耗出发。降低氧传递可减少曝气能耗和运行成本指数，但可能提高出水水质指数，并影响出水氨氮达标。在基准仿真模型 2（BSM2）中，传统控制器提供了可解释的基线，用于在长时程闭环评估中判断是否满足氨氮约束。我们将选定执行器的控制建模为约束马尔可夫决策过程，以 KLa₃、KLa₄ 和 KLa₅ 为操纵变量，对比四种在固定基准转移数据上训练的离线强化学习算法。

结果显示，保守 Q 学习（CQL）得到的策略最稳定地满足约束，但继续训练的结果仍有好有坏。为此，我们提出一种由机理引导、基于锚点的有限网格选择方法，使用两种分别代表低成本运行和保守高曝气运行的可行参考控制器。将每个习得策略分别与两个锚点插值，通过非线性基准仿真选出满足氨氮超标时长限制且成本最低的控制器。

两种基于锚点的映射所选出的控制器都没有发生氨氮超标，各涉及 32 个控制器。以锚点 I 选出的控制器平均运行成本指数比锚点 II 低 5.50%，后者的平均出水水质指数更低。这些结果说明，在 BSM2 中，基于锚点的选择可以在满足给定氨氮约束的同时降低曝气运行成本。

</details>

[Paper](https://doi.org/10.1016/j.psep.2026.109794)

**[Directed Temporal Representations for Offline Visual Control](https://arxiv.org/abs/2610.08960)**  
arXiv, October 2026  
Chenyang Yuan, **Haoyu Wang**, Zhuo Sun, Xiaoyuan Cheng.

Predictive world models provide compact visual representations for control. Control requires a latent geometry aligned with temporal reachability rather than predictive similarity alone. We introduce Directed Temporal Representations for Control (DTRC), which learns such a geometry from offline visual trajectories on top of frozen LeWorldModel (LeWM) features. DTRC constructs a directed temporal quasimetric over the learned control representation. Short-range temporal offsets calibrate the distance scale. Bootstrapped targets extend temporal reachability across longer horizons. Action-conditioned consistency aligns the representation with local transition dynamics. The resulting distance estimates temporal reaching cost, and its change across a transition defines goal-relative temporal progress. We use this progress signal as a temporal critic for direct goal-conditioned policy learning. Model-assisted targets provide an additional training-time refinement under behavior-support and dynamics-agreement constraints. Across ten visual control tasks, DTRC achieves strong goal-conditioned control performance relative to planning and direct-policy baselines. Held-out diagnostics on the four LeWM tasks show consistent short-range temporal calibration, task-dependent long-range and directional structure, and positive transition-level progress. Temporal supervision improves the same flow-policy parameterization across all four LeWM tasks, while the resulting policy acts directly without iterative trajectory search at test time.

<details>
<summary>中文摘要</summary>

预测式世界模型为控制提供了紧凑的视觉表征。控制所需的潜空间几何结构应当与时间可达性一致，仅凭预测相似性难以得到这种结构。我们提出面向控制的有向时间表征（DTRC），在冻结的 LeWorldModel（LeWM）特征之上，从离线视觉轨迹中学习这种几何结构，并在所学控制表征上构建有向时间拟度量。

短程时间间隔用于标定距离尺度，自举目标将时间可达性扩展至更长时域，动作条件一致性使表征与局部转移动力学对齐。得到的距离估计到达目标的时间代价，而一次状态转移前后的距离变化定义了相对于目标的进展。我们用这一进展信号作为时间评价器，直接训练目标条件策略。模型辅助目标在训练阶段进一步改进策略，受到行为支持和动力学一致性的约束。

在十项视觉控制任务上，DTRC 的目标条件控制表现相对于规划和直接策略基线具有竞争力。在四项 LeWM 任务的留出数据诊断中，结果显示短程时间标定一致，长程和方向性结构随任务而异，转移层面的进展为正。时间监督在四项 LeWM 任务上均改善了相同参数化方式的流策略，所得策略可以直接执行，测试时无需迭代搜索轨迹。

</details>

[Paper](https://arxiv.org/abs/2610.08960) · [Code](https://github.com/Chenyang-Yuan/DTRC) · [Project page](https://chenyang-yuan.github.io/dtrc-project/)

**[Fisher Decorator: Refining Flow Policy via a Local Transport Map](https://arxiv.org/abs/2604.17919)**  
NeurIPS 2026 · **Co-first author**  
Xiaoyuan Cheng\*, **Haoyu Wang\***, Wenxuan Yuan, Ziyan Wang, Zonghao Chen, Li Zeng, Zhuo Sun.  
\* Equal contribution.

Recent advances in flow-based offline reinforcement learning (RL) have achieved strong performance by parameterizing policies via flow matching. However, they still face critical trade-offs among expressiveness, optimality, and efficiency. In particular, existing flow policies interpret the L₂ regularization as an upper bound of the 2-Wasserstein distance (W₂), which can be problematic in offline settings. This issue stems from a fundamental geometric mismatch: the behavioral policy manifold is inherently anisotropic, whereas the L₂ (or upper bound of W₂) regularization is isotropic and density-insensitive, leading to systematically misaligned optimization directions. To address this, we revisit offline RL from a geometric perspective and show that policy refinement can be formulated as a local transport map—an initial flow policy augmented by a residual displacement. By analyzing the induced density transformation, we derive a local quadratic approximation of the KL-constrained objective governed by the Fisher information matrix, enabling a tractable anisotropic optimization formulation. By leveraging the score function embedded in the flow velocity, we obtain a corresponding quadratic constraint for efficient optimization. Our results reveal that the optimality gap in prior methods arises from their isotropic approximation. In contrast, our framework achieves a controllable approximation error within a provable neighborhood of the optimal solution. Extensive experiments demonstrate state-of-the-art performance across diverse offline RL benchmarks.

<details>
<summary>中文摘要</summary>

近年来，基于流的离线强化学习（RL）通过流匹配对策略进行参数化，取得了较强的表现，但在表达能力、最优性与效率之间仍有重要权衡。现有流策略将 L₂ 正则项解释为二阶 Wasserstein 距离（W₂）的上界，这在离线设置中可能带来问题。行为策略流形本身具有各向异性，而 L₂ 正则项（或 W₂ 的上界）是各向同性的，且不感知密度，导致优化方向系统性偏离。

为解决这一问题，我们从几何角度重新审视离线强化学习，表明策略改进可以写成局部传输映射，即在初始流策略上叠加残差位移。通过分析由此产生的密度变换，我们导出受 Fisher 信息矩阵支配的 KL 约束目标的局部二次近似，从而得到可求解的各向异性优化形式。借助流速度所包含的得分函数，我们得到相应的二次约束，以提高优化效率。

结果表明，已有方法的最优性差距来自各向同性近似。我们的方法在最优解的一个可证明邻域内实现了可控的近似误差。大量实验显示，该方法在多个离线强化学习基准上取得了最先进的表现。

</details>

[Paper](https://arxiv.org/abs/2604.17919) · [Code](https://github.com/ARC0127/Fisher-Decorator) · [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Fisher-Decorator?style=flat&label=Stars)](https://github.com/ARC0127/Fisher-Decorator/stargazers)

**[GEM: Guided Expectation-Maximization for Behavior-Normalized Candidate Action Selection in Offline RL](https://arxiv.org/abs/2603.23232)**  
arXiv, March 2026 · **First author**  
**Haoyu Wang**, Jingcheng Wang, Shunyu Wu, Xinwei Xiao.

Offline reinforcement learning (RL) can fit strong value functions from fixed datasets, yet reliable deployment still hinges on the action selection interface used to query them. When the dataset induces a branched or multimodal action landscape, unimodal policy extraction can blur competing hypotheses and yield "in-between" actions that are weakly supported by data, making decisions brittle even with a strong critic. We introduce GEM (Guided Expectation-Maximization), an analytical framework that makes action selection both multimodal and explicitly controllable. GEM trains a Gaussian Mixture Model (GMM) actor via critic-guided, advantage-weighted EM-style updates that preserve distinct components while shifting probability mass toward high-value regions, and learns a tractable GMM behavior model to quantify support. During inference, GEM performs candidate-based selection: it generates a parallel candidate set and reranks actions using a conservative ensemble lower-confidence bound together with behavior-normalized support, where the behavior log-likelihood is standardized within each state's candidate set to yield stable, comparable control across states and candidate budgets. Empirically, GEM is competitive across D4RL benchmarks, and offers a simple inference-time budget knob (candidate count) that trades compute for decision quality without retraining.

<details>
<summary>中文摘要</summary>

离线强化学习（RL）可以用固定数据集拟合表现良好的价值函数，但部署是否可靠仍取决于如何调用价值函数来选择动作。当数据形成分支或多峰的动作分布时，单峰策略提取可能模糊不同的候选行为，得出数据支持较弱的折中动作。即使评价器表现良好，这也会让决策不够稳健。

我们提出 GEM（引导式期望最大化），一个支持多模态且可以显式调节动作选择的解析框架。GEM 用评价器引导、优势加权的 EM 式更新训练高斯混合模型（GMM）策略，在保留不同混合分量的同时将概率质量移向高价值区域，并学习一个易于计算的 GMM 行为模型来量化数据支持。

推理时，GEM 并行生成候选动作，结合保守的集成置信下界和经行为归一化的支持度重新排序。在每个状态的候选动作集合内，对行为对数似然做标准化，使控制在不同状态和候选预算下保持稳定、可比。实验表明，GEM 在 D4RL 各基准上表现具有竞争力，推理时可以通过调节候选动作数量权衡计算量和决策质量，无需重新训练。

</details>

<details>
<summary>Control and agricultural robotics — two journal papers</summary>

### 2026

**[Energy-efficient high-precision electric seed metering system: achieving high-speed, high-precision seeding with low energy consumption](https://doi.org/10.1016/j.compag.2026.112221)**  
*Computers and Electronics in Agriculture* · **IF 2025: 10.3** · 254, 112221 · November 2026 issue  
**Haoyu Wang**, Xiaoshuang Zhang, Li Yang, Dongxing Zhang, Tao Cui, Xiantao He, Jinsheng Mu, Lei Bao.

As electric-driven maize precision planters evolve toward higher operating speeds and multi-row configurations, the power demand of the electric drive system increases. How to maintain seeding accuracy under high-speed operation while mitigating the impacts of elevated energy consumption on machine endurance and operational reliability has become a critical bottleneck limiting performance improvements in seeding equipment. To address these challenges, this study developed an Energy-efficient High-Precision Electric Seed Metering System (EHPE-SMS). The core contribution of this study is the development of a coordinated control architecture integrating Linear Active Disturbance Rejection Control and Simplified Field-Oriented Control for a two-phase (LADRC–SFOC), four-wire hybrid stepper motor, which jointly optimizes the speed loop and current loop to improve disturbance rejection and energy utilization efficiency. To support practical deployment of this control framework, a machine-learning-based fitting and optimization method was further used to tune key LADRC parameters, and an integrated drive-and-monitoring circuit was developed to provide step-loss detection, seed blockage detection, and seeding quality monitoring. Bench tests show that, under a regulated 12 V supply, the proposed EHPE-SMS has the lowest calculated electrical input power among the tested motor-drive combinations, with reductions of 70.90%, 60.29%, and 53.39% relative to the tested brushed DC motor-drive, commercial closed-loop stepper motor-drive, and brushless DC motor-drive combinations, respectively. Under identical seeding protocols on the same hardware, LADRC-SFOC further reduced average operating power by 8.04% relative to conventional PID control. Across a speed range of 3–24 km/h, relative to conventional PID control, the proposed LADRC-SFOC strategy reduces the average coefficient of variation of motor speed by 3.92% under constant-speed conditions and shortens the average response time by 406.33 ms; under both constant-speed and noise-disturbance modes, it reduces the average coefficient of variation of seed spacing by 21.7 percentage points and lowers average power consumption by 8.04%. Field experiments further demonstrate that, over the same speed range, the system achieves an average seeding quality index (QI) of 95.04% and an average seed-spacing coefficient of variation (CV) of 24.54%. However, due to factors such as seed bounce under high-speed conditions, seed-spacing uniformity remained somewhat limited at speeds above 15 km/h. Moreover, the integrated monitoring module successfully detected and responded to the tested abnormal events, indicating its functional effectiveness in improving system safety. Overall, the proposed EHPE-SMS substantially reduces energy consumption while maintaining high-speed, high-precision seeding performance, and enhances system stability and intelligence, supporting efficient, clean, and sustainable precision seeding equipment.

<details>
<summary>中文摘要</summary>

随着电驱玉米精量播种机向更高作业速度和多行配置发展，电驱系统的功率需求随之增加。如何在高速作业下保持播种精度，同时减轻能耗增加对机具续航和运行可靠性的影响，已成为制约播种装备性能提升的关键问题。为此，本研究开发了节能高精度电驱排种系统（EHPE-SMS）。其主要贡献是针对两相四线混合式步进电机，构建融合线性自抗扰控制与简化磁场定向控制（LADRC–SFOC）的协同控制架构，联合优化转速环和电流环，以提高抗扰能力和能量利用效率。

为支持实际部署，本研究采用基于机器学习的拟合与优化方法整定 LADRC 关键参数，并开发集成驱动与监测电路，实现失步检测、堵种检测和播种质量监测。台架试验表明，在稳压 12 V 供电条件下，该系统的计算电输入功率在受测电机驱动组合中最低，分别比受测有刷直流电机、商用闭环步进电机和无刷直流电机的驱动组合低 70.90%、60.29% 和 53.39%。在相同硬件和播种试验规程下，与传统 PID 控制相比，LADRC–SFOC 使平均运行功率降低 8.04%。在 3–24 km/h 的速度范围内，与传统 PID 控制相比，该策略使匀速条件下的电机转速平均变异系数降低 3.92%，平均响应时间缩短 406.33 ms。在匀速和噪声扰动两种模式下，平均粒距变异系数降低 21.7 个百分点，平均功耗降低 8.04%。

田间试验表明，在相同速度范围内，系统的平均播种合格指数（QI）为 95.04%，平均粒距变异系数（CV）为 24.54%。受高速下种子弹跳等因素影响，速度超过 15 km/h 时，粒距均匀性仍有一定局限。集成监测模块成功检测并响应了试验中的异常事件，表明其有助于提升系统安全性。总体而言，EHPE-SMS 在保持高速高精度播种表现的同时显著降低能耗，并提升系统的稳定性和智能化水平，为高效、清洁、可持续的精量播种装备提供支持。

</details>

### 2024

**[Comparative investigation and evaluation of electric-drive seed-metering systems across diverse speed ranges for enhanced high-precision seeding applications](https://doi.org/10.1016/j.compag.2024.108976)**  
*Computers and Electronics in Agriculture* · **IF 2025: 10.3** · 222, 108976 · July 2024  
**Haoyu Wang**, Li Yang, Dongxing Zhang, Tao Cui, Xiantao He, Tainpu Xiao, Hongsheng Li, Zhaohui Du, Chunji Xie.

The Electric-drive Seed-metering System, crucial for precision seeding, has been enhanced by digital and electronic controls, improving efficiency and reducing seed waste. However, Electric-drive Seed-metering System’s research faces challenges like the absence of quantitative motor performance comparisons and outdated evaluation protocols. Despite advances beyond GNSS-based seeding to include techniques like Variable-Rate Seeding and Automatic Section Control, traditional tests fail to reflect actual seeding conditions accurately, making it challenging to precisely identify the issues present in the system, thereby creating obstacles for its optimization, making it hard to enhance seed utilization during the seeding process and improve the quality of it. In response to these issues, five commonly used motors with similar performance were selected to construct different ESS in combination with air-suction seed-metering device. A GNSS simulator was designed using the STM32F103C8T6 chip, capable of fully simulating different operational scenarios. The STM32F407ZGT6 was used in conjunction with a photoelectric seed sensor to design the main controller, allowing real-time monitoring of seeding status data via an LCD display. A torque sensor array was also incorporated to assess the seeding performance of different motors under various torque disturbances. Various experiment indices such as the quality index, seed-spacing coefficient of variation were employed for a comprehensive and systematic evaluation of the different ESS. And after the overall experiments, ANOVA and Tukey tests were employed to further quantify and validate the operational states of different motors under various modes and speeds. In fixed speed mode, at speeds up to 15 km·h⁻¹ , open-loop stepper motor ceased operation, while other motors averaged an 92.83 % quality index, led by closed-loop stepper motor at 95.37 %. Under speed with noise, closed-loop stepper motor’s quality index and seed-spacing coefficient of variation worsened by only 4.06 % and 10.66 %, outperforming others. In turn compensation mode, closed-loop brushed motor and BLDC with hall encoder recorded lower quality index of 85.18 % and 86.70 %, respectively, compared to BLDC with optical encoder’s 97.02 %. With Automatic Section Control active, closed-loop brushed motor showed a marked increase in seed errors at higher speeds, whereas closed-loop stepper motor maintained high accuracy with only 1 missed seed and 7 multiple seeds. The results indicate that brushed motors perform worse in high-speed response and low-speed stability compared to stepper motors. Open-loop stepper motors operate stably but are not suitable for high-speed seeding. BLDC motors are not the best choice for electric-drive seeding in terms of price and precision, and if the disturbance resistance of closed-loop stepper motors can be improved, these motors have the potential for widespread application in the future.

<details>
<summary>中文摘要</summary>

电驱排种系统（ESS）是精量播种的关键。数字和电子控制改善了其效率并减少了种子浪费，但相关研究仍缺少电机性能的定量比较，评价规程也较陈旧。尽管基于全球导航卫星系统（GNSS）的播种已扩展到变量播种和自动分段控制等技术，传统测试仍难以准确反映实际播种条件，导致系统问题难以精确定位，影响系统优化、种子利用率和播种质量的提升。

为解决这些问题，本研究选取五种性能相近的常用电机，分别配合气吸式排种装置构建不同的电驱排种系统。利用 STM32F103C8T6 设计能够模拟多种作业场景的 GNSS 模拟器，以 STM32F407ZGT6 和光电种子传感器设计主控制器，通过液晶显示屏实时监测播种状态。系统还集成了转矩传感器阵列，用于评估不同转矩扰动下各电机的播种性能。采用播种合格指数、粒距变异系数等指标系统评估不同的电驱排种系统。试验完成后，通过方差分析（ANOVA）和 Tukey 检验，进一步量化并验证各种模式和速度下不同电机的运行状态。

在匀速模式下，开环步进电机在速度达到 15 km·h⁻¹ 时停止工作，其余电机的平均合格指数为 92.83%，其中闭环步进电机最高，为 95.37%。在速度叠加噪声的条件下，闭环步进电机的合格指数和粒距变异系数仅恶化 4.06% 和 10.66%，优于其他电机。在转弯补偿模式下，闭环有刷电机和配霍尔编码器的无刷直流电机的合格指数分别为 85.18% 和 86.70%，低于配光学编码器的无刷直流电机的 97.02%。启用自动分段控制后，闭环有刷电机在高速下的播种误差明显增加，而闭环步进电机保持较高精度，仅出现 1 粒漏播和 7 粒重播。结果表明，有刷电机的高速响应和低速稳定性弱于步进电机。开环步进电机运行稳定，但不适合高速播种。综合价格和精度，无刷直流电机并非电驱排种的最佳选择。如果闭环步进电机的抗扰能力得到提升，未来有望得到广泛应用。

</details>

</details>

## Things I build

| Project | What it does |
| :-- | :-- |
| **[Robot World Model Atlas](https://github.com/aitofound/awesome-robot-world-model)** | *From Prediction to Control: An Atlas of Robot World Models.* A survey companion organizing models, methods, and resources around prediction, robot learning, planning, control, and evaluation. |
| **[ZIP-your-Research (ZYR)](https://arc0127.github.io/#projects)** | An **autoresearch** system connecting research questions with literature, experiments, proofs, code, writing, and figures. Final public snapshot: **v1.8.2 · 82 stars at archival**. Acquired; subsequent versions are closed source. |
| **[Claim](https://github.com/ARC0127/Claim)** | Tools for research reasoning, evidence, and claim checking. [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Claim?style=flat&label=Stars)](https://github.com/ARC0127/Claim/stargazers) |
| **[Easy-Plot](https://github.com/ARC0127/Easy-Plot)** | A simpler way to work with language models on plotting. [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Easy-Plot?style=flat&label=Stars)](https://github.com/ARC0127/Easy-Plot/stargazers) |

More research, project details, and updates → **[arc0127.github.io](https://arc0127.github.io/)**

