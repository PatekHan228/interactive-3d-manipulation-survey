# 面向机器人操作的可交互三维生成

[English](README.md) · [简体中文](README.zh-CN.md)

机器人要抓起物体、装配两个零件或弯折软管，生成的三维模型分别需要保留哪些性质？这个索引按建模产物整理论文，也收录机器人如何利用模型选择动作、生成示范和评测策略的研究。

**建模方法** · [功能形状设计](#功能形状设计) · [部件与关节](#部件与关节) · [物理响应](#物理响应) · [场景与任务](#场景与任务)

**机器人应用** · [用于动作选择的世界模型](#用于动作选择的世界模型) · [示范生成与策略评测](#示范生成与策略评测)

## 建模方法

[![杯子的两张照片、带纹理的重建网格，以及同一杯柄在表面网格和凸包中的开口对比。](figures/mug-collision-geometry.png)](figures/mug-collision-geometry.png)

**碰撞几何如何影响操作（综述图 3）。** 直径 6 毫米的探针能穿过扫描网格上的杯柄。把碰撞模型换成单个凸包后，开口被填平，同一条路径就被挡住了。照片裁剪、网格渲染及间隙计算由本综述完成。原始照片与网格来自 Berk Calli 等人的 [YCB 数据集](https://ycb-benchmarks.s3.amazonaws.com/index.html)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。

### 功能形状设计

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [PhysiOpt](https://doi.org/10.1145/3757377.3763884)<br>SIGGRAPH Asia 2025 | 在给定材料、载荷和支撑条件下，用有限元分析计算梯度，调整生成物体的形状。 | [项目](https://physiopt.github.io/) · [代码](https://github.com/physiopt/physiopt) |
| [Fit2Form](https://proceedings.mlr.press/v155/ha21b.html)<br>CoRL 2020（2021 年出版） | 针对目标物体生成一对夹爪指，用仿真抓取试验训练的预测器评估设计。 | [项目](https://fit2form.cs.columbia.edu/) · [代码](https://github.com/real-stanford/fit2form) |
| [Physically-Aware Generative Network](https://openaccess.thecvf.com/content/CVPR2021/papers/Mezghanni_Physically-Aware_Generative_Network_for_3D_Shape_Modeling_CVPR_2021_paper.pdf)<br>CVPR 2021 | 把连通性和重力下的稳定性纳入训练目标，使隐式模型生成的物体连成一体且能稳稳放置。 | — |
| [AutoConnect](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/)<br>ACM TOG / SIGGRAPH Asia 2015 | 根据两个物体的形状和指定的相对位姿，分别设计夹持结构，再将两者组合为可打印的连接件。 | — |

[完整题名与阅读提示（英文）](methods/functional-shape.md)

### 部件与关节

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [EgoFun3D](https://arxiv.org/abs/2604.11038)<br>arXiv 2026 | 从第一视角视频恢复部件和关节，用功能模板描述部件之间的作用，例如旋钮转动如何改变炉头温度。 | [项目](https://3dlg-hcvc.github.io/EgoFun3D/) · [代码](https://github.com/3dlg-hcvc/EgoFun3D) |
| [FunREC](https://openaccess.thecvf.com/content/CVPR2026/html/Delitzas_FUN_REC__Reconstructing_Functional_3D_Scenes_from_Egocentric_Interaction_CVPR_2026_paper.html)<br>CVPR 2026 | 从第一视角 RGB-D 交互视频重建静态场景和活动部件，并估计各部件的关节参数与逐帧位姿。 | [项目](https://functionalscenes.github.io/) |
| [PhysX-Anything](https://arxiv.org/abs/2511.13648)<br>CVPR 2026 | 根据单张图像推断部件几何、关节结构和物理属性，生成可直接载入仿真器的物体模型。 | [项目](https://physx-anything.github.io/) · [代码](https://github.com/ziangcao0312/PhysX-Anything) |
| [URDF-Anything+](https://arxiv.org/abs/2603.14010v2)<br>arXiv 2026 | 逐个预测部件及其关节参数，最终生成仿真器可读取的 URDF 机构模型。 | [项目](https://urdf-anything-plus.github.io/) · [代码](https://github.com/URDF-Anything-plus/Code) |
| [Arti-PG](https://openaccess.thecvf.com/content/ICCV2025/html/Sun_Arti-PG_A_Toolbox_for_Procedurally_Synthesizing_Large-Scale_and_Diverse_Articulated_ICCV_2025_paper.html)<br>ICCV 2025 | 改变程序化设计中的参数，生成多种关节装配体，并自动标注部件及其可执行的交互。 | [代码](https://github.com/Analytic-Concept-Group/ArtiPG) |
| [Articulate-Anything](https://proceedings.iclr.cc/paper_files/paper/2025/hash/2c8047bf3ed8ef6905351608d641f02f-Abstract-Conference.html)<br>ICLR 2025 | 用视觉语言模型编写并反复修订代码，为物体网格中的部件建立关节连接。 | [项目](https://articulate-anything.github.io/) · [代码](https://github.com/vlongle/articulate-anything) |
| [Real2Code](https://proceedings.iclr.cc/paper_files/paper/2025/file/028fcbcf85435d39a40c4d61b42c99a4-Paper-Conference.pdf)<br>ICLR 2025 | 从多视图重建部件几何，再生成代码，将部件装配成关节可动的物体。 | [项目](https://real2code.github.io/) · [代码](https://github.com/MandiZhao/real2code) |
| [SINGAPO](https://proceedings.iclr.cc/paper_files/paper/2025/file/f2ba7d0d1394609d5ce11853cfd1c9bf-Paper-Conference.pdf)<br>ICLR 2025 | 从一张物体静止时的图像生成多种可能的部件布局、几何形状和关节运动方式。 | [项目](https://3dlg-hcvc.github.io/singapo/) · [代码](https://github.com/3dlg-hcvc/singapo) |
| [CAGE](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html)<br>CVPR 2024 | 给定物体类别和部件连接图，生成各部件的形状及相应的关节运动参数。 | [项目](https://3dlg-hcvc.github.io/cage/) · [代码](https://github.com/3dlg-hcvc/cage) |
| [URDFormer](https://www.roboticsproceedings.org/rss20/p124.html)<br>RSS 2024 | 从真实图像推断物体布局和关节结构，生成可供机器人交互的 URDF 仿真环境。 | [项目](https://urdformer.github.io/) · [代码](https://github.com/urdformer/urdformer) |
| [H-SAUR](https://doi.org/10.1109/ICRA48891.2023.10160575)<br>ICRA 2023 | 在不同关节假设下模拟探索动作，再根据物体实际发生的运动更新这些假设。 | — |
| [Ditto](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html)<br>CVPR 2022 | 比较交互前后的两帧点云，从部件的相对运动恢复其几何形状和关节模型。 | [项目](https://ut-austin-rpl.github.io/Ditto/) · [代码](https://github.com/UT-Austin-RPL/Ditto) |
| [SAGCI-System](https://arxiv.org/abs/2111.14693)<br>ICRA 2022 | 用腕部相机采集的点云构建 URDF，并在机器人持续与物体交互时修正模型。 | — |

[完整题名与阅读提示（英文）](methods/parts-joints.md)

### 物理响应

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [Real-to-Sim Robot Policy Evaluation](https://arxiv.org/abs/2511.04665)<br>ICRA 2026 | 从视频重建软体物体和机器人工作环境，回放相同轨迹以校准动力学，再比较策略在仿真和实物上的表现。 | [项目](https://real2sim-eval.github.io/) · [代码](https://github.com/kywind/real2sim-eval) |
| [PhysGen3D](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_PhysGen3D_Crafting_a_Miniature_Interactive_World_from_a_Single_Image_CVPR_2025_paper.pdf)<br>CVPR 2025 | 从单张图像构建三维场景，允许用户改变物体初速度或材料属性并重新仿真。 | [项目](https://by-luckk.github.io/PhysGen3D/) · [代码](https://github.com/by-luckk/PhysGen3D) |
| [PhysTwin](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html)<br>ICCV 2025 | 结合形状补全、弹簧质点动力学和高斯渲染，从多视角交互视频拟合可变形物体模型。 | [项目](https://jianghanxiao.github.io/phystwin-web/) · [代码](https://github.com/Jianghanxiao/PhysTwin) |
| [PhysDreamer](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00270.pdf)<br>ECCV 2024 | 利用视频生成模型预测的运动来估计弹性参数，使静态三维物体能够对外力作出响应。 | [项目](https://physdreamer.github.io/) · [代码](https://github.com/a1600012888/PhysDreamer) |
| [PhysGaussian](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_PhysGaussian_Physics-Integrated_3D_Gaussians_for_Generative_Dynamics_CVPR_2024_paper.html)<br>CVPR 2024 | 用同一组三维高斯表示连续介质的运动和外观，在给定材料本构关系下模拟并渲染形变。 | [项目](https://xpandora.github.io/PhysGaussian/) · [代码](https://github.com/XPandora/PhysGaussian) |
| [Physics3D](https://arxiv.org/abs/2406.04338)<br>arXiv 2024 | 利用视频扩散模型提供的运动先验来拟合材料参数，模拟三维高斯物体的弹塑性和黏弹性响应。 | [项目](https://liuff19.github.io/Physics3D/) · [代码](https://github.com/THU-SI/Physics3D) |
| [Spring-Gaus](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00271.pdf)<br>ECCV 2024 | 从多视角视频拟合弹簧质点模型和高斯外观，再模拟初始条件或边界条件变化后的运动。 | [项目](https://zlicheng.com/spring_gaus/) · [代码](https://github.com/Colmar-zlicheng/Spring-Gaus) |
| [PAC-NeRF](https://openreview.net/pdf?id=tVkrbkz42vc)<br>ICLR 2023 | 将辐射场与可微连续介质仿真器结合，根据多视角视频中的运动同时估计物体几何与材料参数。 | [项目](https://sites.google.com/view/PAC-NeRF) · [代码](https://github.com/xuan-li/PAC-NeRF) |

[完整题名与阅读提示（英文）](methods/physical-response.md)

### 场景与任务

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [RoboCousin](https://arxiv.org/abs/2609.08339)<br>arXiv 2026 | 把观测到的物体转换为带抓取标注的仿真模型，用来改变双臂操作任务的场景和示范轨迹。 | — |
| [SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)<br>CVPR 2026 | 按指定任务布置场景，在视觉和物理检查后反复调整物体位置，再生成机器人动作。 | [项目](https://research.nvidia.com/labs/cosmos-lab/sage/) |
| [SimFoundry](https://arxiv.org/abs/2606.28276)<br>arXiv 2026 | 从视频重建可交互场景，改变其中的物体、布局和任务，用于训练与评测操作策略。 | [代码](https://github.com/NVlabs/SimFoundry) |
| [ACDC](https://proceedings.mlr.press/v270/dai25a.html)<br>CoRL 2024（2025 年出版） | 为场景照片中的物体检索功能相近的三维模型，按原场景布局摆放，生成一组可用于训练的变体。 | [项目](https://digital-cousins.github.io/) · [代码](https://github.com/cremebrule/digital-cousins) |
| [DRAWER](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_DRAWER_Digital_Reconstruction_and_Articulation_With_Environment_Realism_CVPR_2025_paper.html)<br>CVPR 2025 | 从视频重建室内场景并推断活动部件和关节，让机器人能在仿真中操作场景里的设施。 | [项目](https://xiahongchi.github.io/DRAWER/) · [代码](https://github.com/xiahongchi/DRAWER) |
| [Holodeck](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Holodeck_Language_Guided_Generation_of_3D_Embodied_AI_Environments_CVPR_2024_paper.html)<br>CVPR 2024 | 将自然语言描述转为空间布局约束，再检索三维物体并布置房间。 | [代码](https://github.com/allenai/Holodeck) |
| [Infinigen Indoors](https://openaccess.thecvf.com/content/CVPR2024/papers/Raistrick_Infinigen_Indoors_Photorealistic_Indoor_Scenes_using_Procedural_Generation_CVPR_2024_paper.pdf)<br>CVPR 2024 | 以程序生成室内物体，再用约束语言描述布局要求，由求解器完成家具摆放。 | [代码](https://github.com/princeton-vl/infinigen) |
| [PhyScene](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html)<br>CVPR 2024 | 在扩散生成布局时加入碰撞、房间边界和可达性约束，再放置刚体或带关节的物体模型。 | [项目](https://physcene.github.io/) · [代码](https://github.com/PhyScene/PhyScene) |
| [RialTo](https://www.roboticsproceedings.org/rss20/p015.html)<br>RSS 2024 | 扫描并编辑真实场景，在重建的仿真环境中，用强化学习改进从真实示范学到的策略。 | [代码](https://github.com/real-to-sim-to-real/RialTo) |
| [RoboCasa](https://www.roboticsproceedings.org/rss20/p050.pdf)<br>RSS 2024 | 组合厨房布局、可操作的设施和日用物品，构造多种日常操作任务。 | [项目](https://robocasa.ai/) · [代码](https://github.com/robocasa/robocasa) |
| [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html)<br>ICML 2024 | 生成操作任务，布置所需物体，并为拆解后的子任务生成训练信号。 | [项目](https://generativesimulation.github.io/) |
| [ProcTHOR](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf)<br>NeurIPS 2022 | 以程序生成住宅平面图，再为各房间布置可交互物体，构造多样的训练环境。 | [项目](https://procthor.allenai.org/) |

[完整题名与阅读提示（英文）](methods/scenes-tasks.md)

## 机器人如何使用模型

[![四类建模产物如何用于策略学习和动作选择，以及如何在资产、交互和策略三个层面验证结果。](figures/survey-framework.png)](figures/survey-framework.png)

**从三维建模到机器人操作（综述图 1）。** 生成的模型可以为策略学习提供训练场景，也可以帮助机器人预测不同动作的后果。图的最后一行给出了资产、交互和策略三个层面的检验方式。局部示例取自 [PhysTwin 图 3](https://arxiv.org/abs/2503.17973)、[ACDC 图 9](https://proceedings.mlr.press/v270/dai25a.html) 和 [DINO-WM 图 8](https://proceedings.mlr.press/v267/zhou25t.html)。

### 用于动作选择的世界模型

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [3DPWM](https://arxiv.org/abs/2607.00148)<br>arXiv 2026 | 先补全局部点云，再预测候选动作下的点云运动，供规划器在三维空间中比较动作。 | [项目](https://pvskand.github.io/3dpwm/) · [代码](https://github.com/pvskand/3dpwm) |
| [PointWorld](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_PointWorld_Scaling_3D_World_Models_for_In-The-Wild_Robotic_Manipulation_CVPR_2026_paper.pdf)<br>CVPR 2026 | 根据机器人上各点的运动预测场景点的位移，供规划器选择能将指定表面点移向目标的动作。 | [项目](https://point-world.github.io/) · [代码](https://github.com/NVlabs/PointWorld) |
| [DINO-WM](https://proceedings.mlr.press/v267/zhou25t.html)<br>ICML 2025 | 预测不同动作下的图像块特征，搜索使最终特征接近目标图像特征的动作序列。 | [项目](https://dino-wm.github.io/) · [代码](https://github.com/gaoyuezhou/dino_wm) |

[完整题名与阅读提示（英文）](methods/world-models.md)

### 示范生成与策略评测

| 方法与论文 | 主要贡献 | 作者资源 |
| --- | --- | --- |
| [Verma et al.](https://arxiv.org/abs/2610.00731)<br>arXiv 2026 | 改变重建物体和场景的细节，测量这些变化如何影响仿真策略得分与实物得分的一致性。 | — |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html)<br>CoRL 2024（2025 年出版） | 在外观与真实场景匹配的仿真环境及其变体中运行固定策略，将其表现与实物评测结果对照。 | [项目](https://simpler-env.github.io/) · [代码](https://github.com/simpler-env/SimplerEnv) |
| [MimicGen](https://proceedings.mlr.press/v229/mandlekar23a.html)<br>CoRL 2023 | 按示范动作相对物体的位置关系，把轨迹片段迁移到新的场景配置，再执行这些动作以采集训练轨迹。 | [项目](https://mimicgen.github.io/) · [代码](https://github.com/NVlabs/mimicgen) |

[完整题名与阅读提示（英文）](methods/policy-evaluation.md)

## 文献与数据

- [完整参考文献（BibTeX）](references.bib)，可导入 Zotero、JabRef 或 LaTeX。
- [方法索引（CSV）](catalog.csv)，含类别、年份、论文链接、作者资源及 BibTeX 键。

各类内按所引版本的年份倒序排列。欢迎通过 Issue 或 Pull Request 提交勘误或补充作者资源，请附论文题目及一手来源。
