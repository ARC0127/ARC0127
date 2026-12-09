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

- **3 December 2026** — Our paper **[Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning](https://arxiv.org/abs/2612.05579)** is now available as an **arXiv preprint**. I am a **co-first author**. [Project page](https://agentic-ttpo.github.io/)
- **26 November 2026** — Our paper **[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)** is now available as an **arXiv preprint**. [Code](https://github.com/illimit3/stage-robotics)
- **2 November 2026** — Our survey **[From Prediction to Control: A Survey of Closed-Loop World Models for Robot Learning](https://www.preprints.org/manuscript/202611.0078)** is now available as a **preprint**. I am a **co-first author**. [Companion repository](https://github.com/aitofound/awesome-robot-world-model)
- **30 October 2026** — 🎉 Our paper **[Anchor-conditioned offline constrained reinforcement learning for energy-efficient operational intensification of BSM2 wastewater aeration control](https://doi.org/10.1016/j.psep.2026.109794)** was accepted in **Process Safety and Environmental Protection (IF: 7.9)** and is now online.
- **October 2026** — Our new paper **[Directed Temporal Representations for Offline Visual Control](https://arxiv.org/abs/2610.08960)** is now on arXiv! DTRC learns directed temporal reaching costs from offline visual trajectories and uses goal-relative progress to train a policy that acts without test-time trajectory search. [Project page](https://chenyang-yuan.github.io/dtrc-project/) · [Code](https://github.com/Chenyang-Yuan/DTRC)
- **September 2026** — 🎉 Our paper **[Fisher Decorator: Refining Flow Policy via a Local Transport Map](https://arxiv.org/abs/2604.17919)** was accepted at **NeurIPS 2026**!
- **September 2026** — ZIP-your-Research's final public snapshot, **v1.8.2**, preserves our work on autoresearch. The project reached **82 stars** at archival; following its acquisition, subsequent development is closed source.
- **June 2026** — I joined **Stellarnex Robotics** as an Embodied AI Research Intern, leading the VLA and world-model direction.

## Research

**[Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning](https://arxiv.org/abs/2612.05579)**  
arXiv preprint · 3 December 2026 · **Co-first author**  
Wenxuan Yuan\*, **Haoyu Wang\***, Yiming Yang, Xiaohang Tang, Zhuo Sun, Xiaoyuan Cheng.  
\* Equal contribution.

This work uses agent-guided search to improve pretrained robot policies. An agent builds a simulator and uses execution feedback to search for local corrections to failed actions. A shared rubric guides evaluation and policy updates. We observe gains on LIBERO-Plus, RoboCasa, and RoboTwin 2.0, and on real-robot tasks. The updated policy runs independently at deployment.

<details>
<summary>中文介绍</summary>

arXiv 预印本 · 2026 年 12 月 3 日 · **共同第一作者**

这项工作利用智能体引导的搜索改进预训练机器人策略。智能体构建仿真环境，根据执行反馈搜索失败动作的局部修正，并用统一的评价准则评估修正、更新策略。我们在 LIBERO-Plus、RoboCasa、RoboTwin 2.0 和真机操作任务中观察到性能提升。更新后的策略可在部署时独立运行。

</details>

[Preprint](https://arxiv.org/abs/2612.05579) · [Project page](https://agentic-ttpo.github.io/)

**[Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2611.35981)**  
arXiv preprint · 26 November 2026 · **Second author**  
Yuchen Sun, **Haoyu Wang**, Hang Zhang, Qihang Yan, Qi Jia, Guangtao Zhai.

This work introduces STAGE, a framework for coordinating a vision-language-action (VLA) policy and Code-as-Policy programs on long-horizon manipulation tasks. A vision-language model plans the stages and switches executors as needed. STAGE retains VLA context across handoffs within a stage and initializes it from the current observation when a new stage begins. On RoboCasa365 and LIBERO-PRO, STAGE outperforms standalone executors and strong agentic baselines.

<details>
<summary>中文介绍</summary>

arXiv 预印本 · 2026 年 11 月 26 日 · **第二作者**

这项工作提出 STAGE，在长时程操作任务中协调视觉语言动作（VLA）策略与 Code-as-Policy 程序。视觉语言模型根据任务进展规划阶段，并按需切换执行器。STAGE 在同一阶段内切换执行器时保留 VLA 上下文，进入新阶段时根据当前观测重新初始化。在 RoboCasa365 和 LIBERO-PRO 上，STAGE 的表现优于单独运行的执行器和多种有竞争力的智能体基线。

</details>

[Preprint](https://arxiv.org/abs/2611.35981) · [Code](https://github.com/illimit3/stage-robotics)

**[From Prediction to Control: A Survey of Closed-Loop World Models for Robot Learning](https://www.preprints.org/manuscript/202611.0078)**  
Preprints.org · Review preprint · 2 November 2026 · **Co-first author**  
Hejia Geng\*, Junzhe Wang\*, Lingjun Cheng\*, **Haoyu Wang\***, Lei Zhang\*, Junfan Zhu\*, et al.  
\* Equal contribution. [Full author list](https://www.preprints.org/manuscript/202611.0078).

This survey asks what makes a world model useful to a robot: its predictions matter through the learner, planner, evaluator, or controller that uses them. We organize model design along four dimensions—prediction space, conditioning, knowledge source, and computation—and identify five ways predictions change behavior: policy features, generated experience, scores, simulated futures for action selection, and prediction–observation residuals for execution correction. The survey connects these choices to policy learning, robot embodiments, real-robot evaluation, and updates from deployment data. A companion repository organizes the surveyed literature by section.

[Preprint](https://www.preprints.org/manuscript/202611.0078) · [Companion repository](https://github.com/aitofound/awesome-robot-world-model)

**[Anchor-conditioned offline constrained reinforcement learning for energy-efficient operational intensification of BSM2 wastewater aeration control](https://doi.org/10.1016/j.psep.2026.109794)**  
*Process Safety and Environmental Protection* · **IF: 7.9** · 109794 · **Accepted** · Online 30 October 2026 · **First author**  
**Haoyu Wang**, Jingcheng Wang, Daye Yang, Shunyu Wu, Jun Rao, Chengtian Cui.

This work reduces the operating cost of wastewater aeration while enforcing an effluent-ammonia constraint in Benchmark Simulation Model No. 2 (BSM2). We train four offline RL methods on fixed simulation data to coordinate oxygen transfer in reactors 3–5, then interpolate each learned policy with two feasible reference controllers. A finite grid of complete controllers is evaluated in the nonlinear simulator, selecting the lowest operating cost among those meeting the ammonia violation-time limit. Under the paper's fixed evaluation protocol, both reference choices produce zero ammonia violation for all 32 selected controllers. The lower-cost reference yields a 5.50% lower mean operational cost index than the high-aeration reference, while the latter yields a lower effluent quality index.

[Paper](https://doi.org/10.1016/j.psep.2026.109794)

**[Directed Temporal Representations for Offline Visual Control](https://arxiv.org/abs/2610.08960)**  
arXiv, October 2026  
Chenyang Yuan, **Haoyu Wang**, Zhuo Sun, Xiaoyuan Cheng.

This work learns a control representation that captures how long reaching a visual goal takes. Starting from frozen LeWorldModel (LeWM) features, DTRC learns a directed temporal quasimetric from offline trajectories, allowing forward and reverse reaching costs to differ. Short-range trajectory offsets calibrate the distance, bootstrapped targets extend it to longer horizons, and action-conditioned consistency ties the representation to local transition dynamics.

A reduction in this distance measures progress toward the goal and supplies a temporal critic for training a goal-conditioned flow policy. Model-assisted refinement is constrained by behavior support and dynamics agreement. Across ten visual tasks spanning navigation, reaching, and manipulation, DTRC performs strongly against planning and direct-policy baselines. Temporal supervision improves the same flow-policy architecture on all four LeWM tasks—PushT, TwoRoom, Reacher, and Cube—while execution requires no iterative trajectory search.

[Paper](https://arxiv.org/abs/2610.08960) · [Code](https://github.com/Chenyang-Yuan/DTRC) · [Project page](https://chenyang-yuan.github.io/dtrc-project/)

**[Fisher Decorator: Refining Flow Policy via a Local Transport Map](https://arxiv.org/abs/2604.17919)**  
NeurIPS 2026 · **Co-first author**  
Xiaoyuan Cheng\*, **Haoyu Wang\***, Wenxuan Yuan, Ziyan Wang, Zonghao Chen, Li Zeng, Zhuo Sun.  
\* Equal contribution.

This work uses a Fisher-guided local transport map to refine flow policies while preserving multimodal behavior. It achieves state-of-the-art results on **OGBench and D4RL**, with simulated robot locomotion and manipulation tasks using state and visual inputs.

[Paper](https://arxiv.org/abs/2604.17919) · [Code](https://github.com/ARC0127/Fisher-Decorator) · [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Fisher-Decorator?style=flat&label=Stars)](https://github.com/ARC0127/Fisher-Decorator/stargazers)

**[GEM: Guided Expectation-Maximization for Behavior-Normalized Candidate Action Selection in Offline RL](https://arxiv.org/abs/2603.23232)**  
arXiv, March 2026 · **First author**  
**Haoyu Wang**, Jingcheng Wang, Shunyu Wu, Xinwei Xiao.

This work combines Gaussian-mixture policies, value estimates, and behavior support to select actions from multimodal offline data. Evaluated on **D4RL Locomotion, AntMaze, and Maze2D**, it lets inference compute be adjusted without retraining the policy.

<details>
<summary>Control and agricultural robotics — two journal papers</summary>

### 2026

**[Energy-efficient high-precision electric seed metering system: achieving high-speed, high-precision seeding with low energy consumption](https://doi.org/10.1016/j.compag.2026.112221)**  
*Computers and Electronics in Agriculture* · **IF 2025: 10.3** · 254, 112221 · November 2026 issue  
**Haoyu Wang**, Xiaoshuang Zhang, Li Yang, Dongxing Zhang, Tao Cui, Xiantao He, Jinsheng Mu, Lei Bao.

This work develops high-speed, high-precision motor control for electric seed metering, improving speed regulation and disturbance rejection while reducing energy use.

### 2024

**[Comparative investigation and evaluation of electric-drive seed-metering systems across diverse speed ranges for enhanced high-precision seeding applications](https://doi.org/10.1016/j.compag.2024.108976)**  
*Computers and Electronics in Agriculture* · **IF 2025: 10.3** · 222, 108976 · July 2024  
**Haoyu Wang**, Li Yang, Dongxing Zhang, Tao Cui, Xiantao He, Tainpu Xiao, Hongsheng Li, Zhaohui Du, Chunji Xie.

This work compares five motor configurations across operating conditions, providing experimental guidance for hardware selection in precision seeding and future agricultural automation.

</details>

## Things I build

| Project | What it does |
| :-- | :-- |
| **[Robot World Model Atlas](https://github.com/aitofound/awesome-robot-world-model)** | *From Prediction to Control: An Atlas of Robot World Models.* A survey companion organizing models, methods, and resources around prediction, robot learning, planning, control, and evaluation. |
| **[ZIP-your-Research (ZYR)](https://arc0127.github.io/#projects)** | An **autoresearch** system connecting research questions with literature, experiments, proofs, code, writing, and figures. Final public snapshot: **v1.8.2 · 82 stars at archival**. Acquired; subsequent versions are closed source. |
| **[Claim](https://github.com/ARC0127/Claim)** | Tools for research reasoning, evidence, and claim checking. [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Claim?style=flat&label=Stars)](https://github.com/ARC0127/Claim/stargazers) |
| **[Easy-Plot](https://github.com/ARC0127/Easy-Plot)** | A simpler way to work with language models on plotting. [![GitHub stars](https://img.shields.io/github/stars/ARC0127/Easy-Plot?style=flat&label=Stars)](https://github.com/ARC0127/Easy-Plot/stargazers) |

More research, project details, and updates → **[arc0127.github.io](https://arc0127.github.io/)**

