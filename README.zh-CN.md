<div align="center">
  <h1 align="center"><a href="#引言">面向机器人操作的可交互三维生成综述</a></h1>
  <p align="center">Patek Han · Philip Niu · Sylvie Pan · Yang Wang</p>
  <p align="center">
    <a href="references.bib"><img src="https://img.shields.io/badge/References-BibTeX-4c1" alt="Survey bibliography in BibTeX"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/commits/main/"><img src="https://img.shields.io/github/last-commit/PatekHan228/interactive-3d-manipulation-survey?color=4c1" alt="Last commit"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/pulls"><img src="https://img.shields.io/badge/PRs-welcome-orange" alt="Pull requests welcome"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/stargazers"><img src="https://img.shields.io/github/stars/PatekHan228/interactive-3d-manipulation-survey?style=social" alt="GitHub stars"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/forks"><img src="https://img.shields.io/github/forks/PatekHan228/interactive-3d-manipulation-survey?style=social" alt="GitHub forks"></a>
  </p>
</div>

这个仓库收录了**面向机器人操作的可交互三维生成**领域的论文与代码。内容涵盖面向抓取与装配的形状设计、可动部件与物理行为重建，以及场景与任务生成。我们也梳理了机器人如何用这些模型选择动作、采集示范和评测策略。

### ⭐ 给我们一颗星 ⭐

如果这份综述帮你找到了论文，或方便了你比较方法，欢迎为仓库点一颗星。也欢迎通过 [GitHub Issues](https://github.com/PatekHan228/interactive-3d-manipulation-survey/issues) 推荐论文或提交勘误。

[English](README.md) · [简体中文](README.zh-CN.md) · [浏览方法](#建模方法)

## 动态

**2026-12-03** · 公开了可下载的[方法索引](catalog.csv)与[综述参考文献](references.bib)。

## 引言

设计夹爪手指时，模型需要刻画手指会在哪里接触物体。换成柔性工具，模型还需要预测机器人推拉时工具怎样变形。本综述从这类操作需求出发，比较四类三维建模产物，梳理它们支持哪些动作，以及怎样通过实验检验模型的作用。

[![综述框架展示功能形状、部件与关节、物理响应、场景与任务这四类产物，以及它们如何用于机器人操作与评测。](figures/survey-framework.png)](figures/survey-framework.png)

**图 1　从三维生成到机器人操作。** 从上到下依次看哪些模型性质会影响交互、机器人在何时使用模型，以及模型的效果可以在哪个层面验证。

## 目录

- [方法时间线（2015–2026）](#方法时间线)
- [建模方法](#建模方法)
  - [功能形状设计](#功能形状设计)
  - [部件与关节](#部件与关节)
  - [物理响应](#物理响应)
  - [场景与任务](#场景与任务)
- [机器人如何使用模型](#机器人如何使用模型)
  - [用于动作选择的世界模型](#用于动作选择的世界模型)
  - [示范生成与策略评测](#示范生成与策略评测)
- [文献与数据](#文献与数据)

## 方法时间线

[![2015 至 2026 年交互式三维建模方法的双行横向时间线，按方法生成的主要产物标记。](figures/method-timeline.png)](figures/method-timeline.png)

**图 2　面向操作的交互式三维建模，2015–2026。** 上下两行分别从左向右阅读，颜色和符号表示建模产物的类别。图底部比较三种世界模型在动作规划中预测的对象。

## 建模方法

### 功能形状设计

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [PhysiOpt](https://doi.org/10.1145/3757377.3763884) | 按载荷与支撑条件优化物体形状 | SIGGRAPH Asia | 2025 | [项目](https://physiopt.github.io/) · [代码](https://github.com/physiopt/physiopt) |
| [Fit2Form](https://proceedings.mlr.press/v155/ha21b.html) | 为目标物体设计成对夹指 | CoRL 2020 | 2021 | [项目](https://fit2form.cs.columbia.edu/) · [代码](https://github.com/real-stanford/fit2form) |
| [Physically-Aware Generative Network](https://openaccess.thecvf.com/content/CVPR2021/papers/Mezghanni_Physically-Aware_Generative_Network_for_3D_Shape_Modeling_CVPR_2021_paper.pdf) | 生成连通且可平稳放置的形状 | CVPR | 2021 | — |
| [AutoConnect](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/) | 为两个物体定制可打印连接件 | ACM TOG / SIGGRAPH Asia | 2015 | — |

[完整题名与阅读提示（英文）](methods/functional-shape.md)

### 部件与关节

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [EgoFun3D](https://arxiv.org/abs/2604.11038) | 从第一视角视频恢复部件、关节及操作效果 | arXiv | 2026 | [项目](https://3dlg-hcvc.github.io/EgoFun3D/) · [代码](https://github.com/3dlg-hcvc/EgoFun3D) |
| [FunREC](https://openaccess.thecvf.com/content/CVPR2026/html/Delitzas_FUN_REC__Reconstructing_Functional_3D_Scenes_from_Egocentric_Interaction_CVPR_2026_paper.html) | 从 RGB-D 视频恢复场景几何与活动部件位姿 | CVPR | 2026 | [项目](https://functionalscenes.github.io/) |
| [PhysX-Anything](https://arxiv.org/abs/2511.13648) | 从单图推断部件几何、关节与物理属性 | CVPR | 2026 | [项目](https://physx-anything.github.io/) · [代码](https://github.com/ziangcao0312/PhysX-Anything) |
| [URDF-Anything+](https://arxiv.org/abs/2603.14010v2) | 逐个预测部件与关节，生成可执行的 URDF | arXiv | 2026 | [项目](https://urdf-anything-plus.github.io/) · [代码](https://github.com/URDF-Anything-plus/Code) |
| [Arti-PG](https://openaccess.thecvf.com/content/ICCV2025/html/Sun_Arti-PG_A_Toolbox_for_Procedurally_Synthesizing_Large-Scale_and_Diverse_Articulated_ICCV_2025_paper.html) | 程序化生成带部件与可供性标注的关节物体 | ICCV | 2025 | [代码](https://github.com/Analytic-Concept-Group/ArtiPG) |
| [Articulate-Anything](https://proceedings.iclr.cc/paper_files/paper/2025/hash/2c8047bf3ed8ef6905351608d641f02f-Abstract-Conference.html) | 生成代码，为物体网格添加关节 | ICLR | 2025 | [项目](https://articulate-anything.github.io/) · [代码](https://github.com/vlongle/articulate-anything) |
| [Real2Code](https://proceedings.iclr.cc/paper_files/paper/2025/file/028fcbcf85435d39a40c4d61b42c99a4-Paper-Conference.pdf) | 为多视图重建的部件生成关节装配代码 | ICLR | 2025 | [项目](https://real2code.github.io/) · [代码](https://github.com/MandiZhao/real2code) |
| [SINGAPO](https://proceedings.iclr.cc/paper_files/paper/2025/file/f2ba7d0d1394609d5ce11853cfd1c9bf-Paper-Conference.pdf) | 从单图生成部件形状、布局与关节运动 | ICLR | 2025 | [项目](https://3dlg-hcvc.github.io/singapo/) · [代码](https://github.com/3dlg-hcvc/singapo) |
| [CAGE](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html) | 按连接图生成部件几何与关节 | CVPR | 2024 | [项目](https://3dlg-hcvc.github.io/cage/) · [代码](https://github.com/3dlg-hcvc/cage) |
| [URDFormer](https://www.roboticsproceedings.org/rss20/p124.html) | 从实拍图像生成含布局与关节的 URDF 场景 | RSS | 2024 | [项目](https://urdformer.github.io/) · [代码](https://github.com/urdformer/urdformer) |
| [H-SAUR](https://doi.org/10.1109/ICRA48891.2023.10160575) | 用探索动作检验并更新关节假设 | ICRA | 2023 | — |
| [Ditto](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html) | 用交互前后的点云恢复部件几何与关节 | CVPR | 2022 | [项目](https://ut-austin-rpl.github.io/Ditto/) · [代码](https://github.com/UT-Austin-RPL/Ditto) |
| [SAGCI-System](https://arxiv.org/abs/2111.14693) | 用腕部相机点云在交互中修正 URDF | ICRA | 2022 | — |

[完整题名与阅读提示（英文）](methods/parts-joints.md)

### 物理响应

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [Real-to-Sim Robot Policy Evaluation](https://arxiv.org/abs/2511.04665) | 重建含软体物体的工作站，回放机器人轨迹 | ICRA | 2026 | [项目](https://real2sim-eval.github.io/) · [代码](https://github.com/kywind/real2sim-eval) |
| [PhysGen3D](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_PhysGen3D_Crafting_a_Miniature_Interactive_World_from_a_Single_Image_CVPR_2025_paper.pdf) | 从单图构建可调整材质与初速度的场景 | CVPR | 2025 | [项目](https://by-luckk.github.io/PhysGen3D/) · [代码](https://github.com/by-luckk/PhysGen3D) |
| [PhysTwin](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html) | 从多视角交互视频拟合弹簧质点形变模型 | ICCV | 2025 | [项目](https://jianghanxiao.github.io/phystwin-web/) · [代码](https://github.com/Jianghanxiao/PhysTwin) |
| [PhysDreamer](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00270.pdf) | 用视频模型预测的运动估计弹性参数 | ECCV | 2024 | [项目](https://physdreamer.github.io/) · [代码](https://github.com/a1600012888/PhysDreamer) |
| [PhysGaussian](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_PhysGaussian_Physics-Integrated_3D_Gaussians_for_Generative_Dynamics_CVPR_2024_paper.html) | 用三维高斯模拟并渲染连续介质形变 | CVPR | 2024 | [项目](https://xpandora.github.io/PhysGaussian/) · [代码](https://github.com/XPandora/PhysGaussian) |
| [Physics3D](https://arxiv.org/abs/2406.04338) | 用视频扩散先验拟合弹塑性与黏弹性参数 | arXiv | 2024 | [项目](https://liuff19.github.io/Physics3D/) · [代码](https://github.com/THU-SI/Physics3D) |
| [Spring-Gaus](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00271.pdf) | 用视频拟合弹簧质点与高斯外观，模拟新边界条件 | ECCV | 2024 | [项目](https://zlicheng.com/spring_gaus/) · [代码](https://github.com/Colmar-zlicheng/Spring-Gaus) |
| [PAC-NeRF](https://openreview.net/pdf?id=tVkrbkz42vc) | 从多视角运动估计几何与材料参数 | ICLR | 2023 | [项目](https://sites.google.com/view/PAC-NeRF) · [代码](https://github.com/xuan-li/PAC-NeRF) |

[完整题名与阅读提示（英文）](methods/physical-response.md)

### 场景与任务

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [RoboCousin](https://arxiv.org/abs/2609.08339) | 用带抓取标注的物体生成双臂示范变体 | arXiv | 2026 | — |
| [SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) | 按任务布置场景，用视觉与物理检查调整摆放 | CVPR | 2026 | [项目](https://research.nvidia.com/labs/cosmos-lab/sage/) |
| [SimFoundry](https://arxiv.org/abs/2606.28276) | 从视频重建场景并变换物体、布局与任务 | arXiv | 2026 | [代码](https://github.com/NVlabs/SimFoundry) |
| [ACDC](https://proceedings.mlr.press/v270/dai25a.html) | 用功能相近的物体构建场景变体 | CoRL 2024 | 2025 | [项目](https://digital-cousins.github.io/) · [代码](https://github.com/cremebrule/digital-cousins) |
| [DRAWER](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_DRAWER_Digital_Reconstruction_and_Articulation_With_Environment_Realism_CVPR_2025_paper.html) | 从视频重建含可动设施的室内场景 | CVPR | 2025 | [项目](https://xiahongchi.github.io/DRAWER/) · [代码](https://github.com/xiahongchi/DRAWER) |
| [Holodeck](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Holodeck_Language_Guided_Generation_of_3D_Embodied_AI_Environments_CVPR_2024_paper.html) | 根据语言描述生成家具布局 | CVPR | 2024 | [代码](https://github.com/allenai/Holodeck) |
| [Infinigen Indoors](https://openaccess.thecvf.com/content/CVPR2024/papers/Raistrick_Infinigen_Indoors_Photorealistic_Indoor_Scenes_using_Procedural_Generation_CVPR_2024_paper.pdf) | 用约束求解器布置程序化生成的家具 | CVPR | 2024 | [代码](https://github.com/princeton-vl/infinigen) |
| [PhyScene](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html) | 按碰撞、边界与可达性约束生成布局 | CVPR | 2024 | [项目](https://physcene.github.io/) · [代码](https://github.com/PhyScene/PhyScene) |
| [RialTo](https://www.roboticsproceedings.org/rss20/p015.html) | 从扫描构建场景孪生，用强化学习改进策略 | RSS | 2024 | [代码](https://github.com/real-to-sim-to-real/RialTo) |
| [RoboCasa](https://www.roboticsproceedings.org/rss20/p050.pdf) | 组合厨房设施与物体，生成操作任务 | RSS | 2024 | [项目](https://robocasa.ai/) · [代码](https://github.com/robocasa/robocasa) |
| [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html) | 生成任务、仿真场景与子任务训练信号 | ICML | 2024 | [项目](https://generativesimulation.github.io/) |
| [ProcTHOR](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf) | 程序化生成住宅布局并放置可交互物体 | NeurIPS | 2022 | [项目](https://procthor.allenai.org/) |

[完整题名与阅读提示（英文）](methods/scenes-tasks.md)

## 机器人如何使用模型

### 用于动作选择的世界模型

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [3DPWM](https://arxiv.org/abs/2607.00148) | 补全点云并预测候选动作下的运动 | arXiv | 2026 | [项目](https://pvskand.github.io/3dpwm/) · [代码](https://github.com/pvskand/3dpwm) |
| [PointWorld](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_PointWorld_Scaling_3D_World_Models_for_In-The-Wild_Robotic_Manipulation_CVPR_2026_paper.pdf) | 根据机器人点的运动预测三维场景点位移 | CVPR | 2026 | [项目](https://point-world.github.io/) · [代码](https://github.com/NVlabs/PointWorld) |
| [DINO-WM](https://proceedings.mlr.press/v267/zhou25t.html) | 预测图像块特征，规划到达目标图像的动作 | ICML | 2025 | [项目](https://dino-wm.github.io/) · [代码](https://github.com/gaoyuezhou/dino_wm) |

[完整题名与阅读提示（英文）](methods/world-models.md)

### 示范生成与策略评测

| 方法 | 建模产物 / 用途 | 发表渠道 | 年份 | 资源 |
| --- | --- | --- | --- | --- |
| [Verma et al.](https://arxiv.org/abs/2610.00731) | 改变场景重建细节，比较仿真与实物评分的一致性 | arXiv | 2026 | — |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | 在视觉匹配的仿真场景中评测固定策略 | CoRL 2024 | 2025 | [项目](https://simpler-env.github.io/) · [代码](https://github.com/simpler-env/SimplerEnv) |
| [MimicGen](https://proceedings.mlr.press/v229/mandlekar23a.html) | 将示范轨迹迁移到新的物体位姿 | CoRL | 2023 | [项目](https://mimicgen.github.io/) · [代码](https://github.com/NVlabs/mimicgen) |

[完整题名与阅读提示（英文）](methods/policy-evaluation.md)

## 文献与数据

- [完整参考文献（BibTeX）](references.bib)，可导入 Zotero、JabRef 或 LaTeX。
- [方法索引（CSV）](catalog.csv)，含类别、年份、论文链接、作者资源及 BibTeX 键。

各类内按所引版本的年份倒序排列。欢迎通过 Issue 或 Pull Request 提交勘误或补充作者资源，请附论文题目及一手来源。

<details>
<summary>插图素材来源</summary>

**图 1** 的局部示例取自 [PhysTwin 图 3](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html)、[ACDC 图 9](https://proceedings.mlr.press/v270/dai25a.html)、[DINO-WM 图 8](https://proceedings.mlr.press/v267/zhou25t.html)。

**图 2** 的局部示例取自 [AutoConnect 图 1a](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/)、[Fit2Form 图 2c](https://proceedings.mlr.press/v155/ha21b.html)、[Ditto 图 4](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html)、[ProcTHOR 图 11](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf)、[PAC-NeRF 图 4](https://openreview.net/pdf?id=tVkrbkz42vc)、[CAGE 图 4](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html)、[PhyScene 图 1](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html)、[PhysTwin 图 4](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html)、[SAGE 图 6](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)、[SimFoundry 图 F.3b](https://arxiv.org/abs/2606.28276)。其中 CAGE 小图裁自 Jiayi Liu、Hou In Ivan Tam、Ali Mahdavi-Amiri 和 Manolis Savva 的[项目原图](https://3dlg-hcvc.github.io/cage/static/images/cond_graph_subset.png)，裁剪部分按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供。

</details>
