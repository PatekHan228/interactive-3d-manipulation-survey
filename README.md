<div align="center">
  <h1 align="center"><a href="#introduction">Interactive 3D Generation for Robotic Manipulation</a></h1>
  <p align="center">Patek Han · Philip Niu · Sylvie Pan · Yang Wang</p>
  <p align="center">
    <a href="references.bib"><img src="https://img.shields.io/badge/References-BibTeX-4c1" alt="Survey bibliography in BibTeX"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/commits/main/"><img src="https://img.shields.io/github/last-commit/PatekHan228/interactive-3d-manipulation-survey?color=4c1" alt="Last commit"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/pulls"><img src="https://img.shields.io/badge/PRs-welcome-orange" alt="Pull requests welcome"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/stargazers"><img src="https://img.shields.io/github/stars/PatekHan228/interactive-3d-manipulation-survey?style=social" alt="GitHub stars"></a>
    <a href="https://github.com/PatekHan228/interactive-3d-manipulation-survey/forks"><img src="https://img.shields.io/github/forks/PatekHan228/interactive-3d-manipulation-survey?style=social" alt="GitHub forks"></a>
  </p>
</div>

This repository accompanies our survey on **interactive 3D generation for robotic manipulation**. It covers the design of functional shapes, the reconstruction of articulated parts and physical behavior, and the generation of scenes and tasks. We also examine how robots use these models to select actions, collect demonstrations, and evaluate policies.

### ⭐ Share us a ⭐

If the survey helps you find a paper or compare methods, give the repository a star. You can also suggest a paper or submit a correction through [GitHub Issues](https://github.com/PatekHan228/interactive-3d-manipulation-survey/issues).

[English](README.md) · [简体中文](README.zh-CN.md) · [Browse methods](#modeling-methods)

## News

**2026-12-03** · Released the [method catalog](catalog.csv) and [survey bibliography](references.bib).

## Introduction

A model of a gripper finger must capture where it touches the object. A model of a flexible tool must also predict how its shape changes when the robot pushes or pulls it. This survey connects four kinds of 3D modeling output to the actions they support and the experiments that test them.

[![Survey framework linking functional shape, parts and joints, physical response, and scenes and tasks to robot use and evaluation.](figures/survey-framework.png)](figures/survey-framework.png)

**Figure 1. From 3D generation to robot manipulation.** Read from top to bottom to see which properties affect interaction, when a robot uses the model, and how the resulting claim can be tested.

## Table of Contents

- [Method timeline, 2015–2026](#method-timeline)
- [Modeling methods](#modeling-methods)
  - [Functional shape design](#functional-shape-design)
  - [Parts and joints](#parts-and-joints)
  - [Physical response](#physical-response)
  - [Scenes and tasks](#scenes-and-tasks)
- [How robots use the models](#how-robots-use-the-models)
  - [World models for action selection](#world-models-for-action-selection)
  - [Demonstrations and policy evaluation](#demonstrations-and-policy-evaluation)
- [Bibliography and data](#bibliography-and-data)

## Method timeline

[![Two-row timeline of interactive 3D modeling methods from 2015 to 2026, grouped by the kind of model each method produces.](figures/method-timeline.png)](figures/method-timeline.png)

**Figure 2. Interactive 3D modeling for manipulation, 2015–2026.** Read each row from left to right. Colors and symbols identify modeling outputs. The bottom strip compares what three world models predict for action planning.

## Modeling methods

### Functional shape design

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [PhysiOpt](https://doi.org/10.1145/3757377.3763884) | Shapes optimized for specified loads and supports | SIGGRAPH Asia | 2025 | [Project](https://physiopt.github.io/) · [Code](https://github.com/physiopt/physiopt) |
| [Fit2Form](https://proceedings.mlr.press/v155/ha21b.html) | Paired gripper fingers shaped for a target object | CoRL 2020 | 2021 | [Project](https://fit2form.cs.columbia.edu/) · [Code](https://github.com/real-stanford/fit2form) |
| [Physically-Aware Generative Network](https://openaccess.thecvf.com/content/CVPR2021/papers/Mezghanni_Physically-Aware_Generative_Network_for_3D_Shape_Modeling_CVPR_2021_paper.pdf) | Connected shapes that stand stably under gravity | CVPR | 2021 | — |
| [AutoConnect](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/) | Printable connectors fitted to two objects | ACM TOG / SIGGRAPH Asia | 2015 | — |

[Full paper titles and reading notes](methods/functional-shape.md)

### Parts and joints

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [EgoFun3D](https://arxiv.org/abs/2604.11038) | Parts, joints and functional effects from egocentric video | arXiv | 2026 | [Project](https://3dlg-hcvc.github.io/EgoFun3D/) · [Code](https://github.com/3dlg-hcvc/EgoFun3D) |
| [FunREC](https://openaccess.thecvf.com/content/CVPR2026/html/Delitzas_FUN_REC__Reconstructing_Functional_3D_Scenes_from_Egocentric_Interaction_CVPR_2026_paper.html) | Scene geometry and moving-part poses from RGB-D video | CVPR | 2026 | [Project](https://functionalscenes.github.io/) |
| [PhysX-Anything](https://arxiv.org/abs/2511.13648) | Part geometry, joints and physical attributes from one image | CVPR | 2026 | [Project](https://physx-anything.github.io/) · [Code](https://github.com/ziangcao0312/PhysX-Anything) |
| [URDF-Anything+](https://arxiv.org/abs/2603.14010v2) | Executable URDF from sequential part and joint predictions | arXiv | 2026 | [Project](https://urdf-anything-plus.github.io/) · [Code](https://github.com/URDF-Anything-plus/Code) |
| [Arti-PG](https://openaccess.thecvf.com/content/ICCV2025/html/Sun_Arti-PG_A_Toolbox_for_Procedurally_Synthesizing_Large-Scale_and_Diverse_Articulated_ICCV_2025_paper.html) | Procedural articulated objects with part and affordance annotations | ICCV | 2025 | [Code](https://github.com/Analytic-Concept-Group/ArtiPG) |
| [Articulate-Anything](https://proceedings.iclr.cc/paper_files/paper/2025/hash/2c8047bf3ed8ef6905351608d641f02f-Abstract-Conference.html) | Model-generated code for articulating object meshes | ICLR | 2025 | [Project](https://articulate-anything.github.io/) · [Code](https://github.com/vlongle/articulate-anything) |
| [Real2Code](https://proceedings.iclr.cc/paper_files/paper/2025/file/028fcbcf85435d39a40c4d61b42c99a4-Paper-Conference.pdf) | Articulation code for parts reconstructed from multiple views | ICLR | 2025 | [Project](https://real2code.github.io/) · [Code](https://github.com/MandiZhao/real2code) |
| [SINGAPO](https://proceedings.iclr.cc/paper_files/paper/2025/file/f2ba7d0d1394609d5ce11853cfd1c9bf-Paper-Conference.pdf) | Part shapes, layouts and joint motions from one image | ICLR | 2025 | [Project](https://3dlg-hcvc.github.io/singapo/) · [Code](https://github.com/3dlg-hcvc/singapo) |
| [CAGE](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html) | Part geometry and joints conditioned on a connectivity graph | CVPR | 2024 | [Project](https://3dlg-hcvc.github.io/cage/) · [Code](https://github.com/3dlg-hcvc/cage) |
| [URDFormer](https://www.roboticsproceedings.org/rss20/p124.html) | URDF scene layouts and articulation from real images | RSS | 2024 | [Project](https://urdformer.github.io/) · [Code](https://github.com/urdformer/urdformer) |
| [H-SAUR](https://doi.org/10.1109/ICRA48891.2023.10160575) | Joint hypotheses updated through exploratory actions | ICRA | 2023 | — |
| [Ditto](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html) | Part geometry and joints from paired interaction point clouds | CVPR | 2022 | [Project](https://ut-austin-rpl.github.io/Ditto/) · [Code](https://github.com/UT-Austin-RPL/Ditto) |
| [SAGCI-System](https://arxiv.org/abs/2111.14693) | URDF refined through interaction using wrist-camera point clouds | ICRA | 2022 | — |

[Full paper titles and reading notes](methods/parts-joints.md)

### Physical response

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [Real-to-Sim Robot Policy Evaluation](https://arxiv.org/abs/2511.04665) | Soft-body workcell twins for replaying robot trajectories | ICRA | 2026 | [Project](https://real2sim-eval.github.io/) · [Code](https://github.com/kywind/real2sim-eval) |
| [PhysGen3D](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_PhysGen3D_Crafting_a_Miniature_Interactive_World_from_a_Single_Image_CVPR_2025_paper.pdf) | Single-image scenes with editable materials and initial velocities | CVPR | 2025 | [Project](https://by-luckk.github.io/PhysGen3D/) · [Code](https://github.com/by-luckk/PhysGen3D) |
| [PhysTwin](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html) | Deformable spring–mass twins fitted to multiview interaction videos | ICCV | 2025 | [Project](https://jianghanxiao.github.io/phystwin-web/) · [Code](https://github.com/Jianghanxiao/PhysTwin) |
| [PhysDreamer](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00270.pdf) | Elastic properties inferred from video-model motion predictions | ECCV | 2024 | [Project](https://physdreamer.github.io/) · [Code](https://github.com/a1600012888/PhysDreamer) |
| [PhysGaussian](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_PhysGaussian_Physics-Integrated_3D_Gaussians_for_Generative_Dynamics_CVPR_2024_paper.html) | 3D Gaussians for simulating and rendering continuum deformation | CVPR | 2024 | [Project](https://xpandora.github.io/PhysGaussian/) · [Code](https://github.com/XPandora/PhysGaussian) |
| [Physics3D](https://arxiv.org/abs/2406.04338) | Elastoplastic and viscoelastic parameters from video diffusion priors | arXiv | 2024 | [Project](https://liuff19.github.io/Physics3D/) · [Code](https://github.com/THU-SI/Physics3D) |
| [Spring-Gaus](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00271.pdf) | Video-fitted spring–mass Gaussians under new boundary conditions | ECCV | 2024 | [Project](https://zlicheng.com/spring_gaus/) · [Code](https://github.com/Colmar-zlicheng/Spring-Gaus) |
| [PAC-NeRF](https://openreview.net/pdf?id=tVkrbkz42vc) | Geometry and material parameters inferred from multiview motion | ICLR | 2023 | [Project](https://sites.google.com/view/PAC-NeRF) · [Code](https://github.com/xuan-li/PAC-NeRF) |

[Full paper titles and reading notes](methods/physical-response.md)

### Scenes and tasks

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [RoboCousin](https://arxiv.org/abs/2609.08339) | Grasp-annotated assets for varying bimanual demonstrations | arXiv | 2026 | — |
| [SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) | Task-specific scenes with visually and physically checked placements | CVPR | 2026 | [Project](https://research.nvidia.com/labs/cosmos-lab/sage/) |
| [SimFoundry](https://arxiv.org/abs/2606.28276) | Video-derived scene twins with varied objects, layouts and tasks | arXiv | 2026 | [Code](https://github.com/NVlabs/SimFoundry) |
| [ACDC](https://proceedings.mlr.press/v270/dai25a.html) | Scene variants assembled from functionally similar object assets | CoRL 2024 | 2025 | [Project](https://digital-cousins.github.io/) · [Code](https://github.com/cremebrule/digital-cousins) |
| [DRAWER](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_DRAWER_Digital_Reconstruction_and_Articulation_With_Environment_Realism_CVPR_2025_paper.html) | Video-reconstructed interiors with articulated fixtures | CVPR | 2025 | [Project](https://xiahongchi.github.io/DRAWER/) · [Code](https://github.com/xiahongchi/DRAWER) |
| [Holodeck](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Holodeck_Language_Guided_Generation_of_3D_Embodied_AI_Environments_CVPR_2024_paper.html) | Furnished room layouts generated from language descriptions | CVPR | 2024 | [Code](https://github.com/allenai/Holodeck) |
| [Infinigen Indoors](https://openaccess.thecvf.com/content/CVPR2024/papers/Raistrick_Infinigen_Indoors_Photorealistic_Indoor_Scenes_using_Procedural_Generation_CVPR_2024_paper.pdf) | Procedural furniture arranged by a constraint solver | CVPR | 2024 | [Code](https://github.com/princeton-vl/infinigen) |
| [PhyScene](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html) | Scene layouts constrained by collisions, boundaries and reachability | CVPR | 2024 | [Project](https://physcene.github.io/) · [Code](https://github.com/PhyScene/PhyScene) |
| [RialTo](https://www.roboticsproceedings.org/rss20/p015.html) | Scanned scene twins for reinforcement learning | RSS | 2024 | [Code](https://github.com/real-to-sim-to-real/RialTo) |
| [RoboCasa](https://www.roboticsproceedings.org/rss20/p050.pdf) | Kitchen manipulation tasks with varied fixtures and objects | RSS | 2024 | [Project](https://robocasa.ai/) · [Code](https://github.com/robocasa/robocasa) |
| [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html) | Generated tasks, simulation scenes and subtask supervision | ICML | 2024 | [Project](https://generativesimulation.github.io/) |
| [ProcTHOR](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf) | Procedural house layouts furnished with interactive objects | NeurIPS | 2022 | [Project](https://procthor.allenai.org/) |

[Full paper titles and reading notes](methods/scenes-tasks.md)

## How robots use the models

### World models for action selection

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [3DPWM](https://arxiv.org/abs/2607.00148) | Action-conditioned motion predictions for completed point clouds | arXiv | 2026 | [Project](https://pvskand.github.io/3dpwm/) · [Code](https://github.com/pvskand/3dpwm) |
| [PointWorld](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_PointWorld_Scaling_3D_World_Models_for_In-The-Wild_Robotic_Manipulation_CVPR_2026_paper.pdf) | 3D scene-point displacements conditioned on robot point motion | CVPR | 2026 | [Project](https://point-world.github.io/) · [Code](https://github.com/NVlabs/PointWorld) |
| [DINO-WM](https://proceedings.mlr.press/v267/zhou25t.html) | Predicted patch features for planning toward goal images | ICML | 2025 | [Project](https://dino-wm.github.io/) · [Code](https://github.com/gaoyuezhou/dino_wm) |

[Full paper titles and reading notes](methods/world-models.md)

### Demonstrations and policy evaluation

| Method | Modeling output / role | Venue | Year | Resources |
| --- | --- | --- | --- | --- |
| [Verma et al.](https://arxiv.org/abs/2610.00731) | Sim-to-real score agreement under changes to scene reconstruction | arXiv | 2026 | — |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html) | Frozen policy evaluation in visually matched simulated scenes | CoRL 2024 | 2025 | [Project](https://simpler-env.github.io/) · [Code](https://github.com/simpler-env/SimplerEnv) |
| [MimicGen](https://proceedings.mlr.press/v229/mandlekar23a.html) | Demonstration trajectories retargeted to new object poses | CoRL | 2023 | [Project](https://mimicgen.github.io/) · [Code](https://github.com/NVlabs/mimicgen) |

[Full paper titles and reading notes](methods/policy-evaluation.md)

## Bibliography and data

- [Full survey bibliography (BibTeX)](references.bib) for citation managers and LaTeX.
- [Method catalog (CSV)](catalog.csv) with categories, publication details, resource links, and BibTeX keys.

Entries within each group are ordered by the year of the cited edition, newest first. To suggest a correction or an author resource, open an issue or pull request with the paper title and a primary source.

<details>
<summary>Figure sources and credits</summary>

**Figure 1** includes details from [PhysTwin Fig. 3](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html), [ACDC Fig. 9](https://proceedings.mlr.press/v270/dai25a.html), [DINO-WM Fig. 8](https://proceedings.mlr.press/v267/zhou25t.html).

**Figure 2** includes details from [AutoConnect Fig. 1a](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/), [Fit2Form Fig. 2c](https://proceedings.mlr.press/v155/ha21b.html), [Ditto Fig. 4](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html), [ProcTHOR Fig. 11](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf), [PAC-NeRF Fig. 4](https://openreview.net/pdf?id=tVkrbkz42vc), [CAGE Fig. 4](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html), [PhyScene Fig. 1](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html), [PhysTwin Fig. 4](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html), [SAGE Fig. 6](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html), [SimFoundry Fig. F.3b](https://arxiv.org/abs/2606.28276). The CAGE inset is a crop of [project artwork](https://3dlg-hcvc.github.io/cage/static/images/cond_graph_subset.png) by Jiayi Liu, Hou In Ivan Tam, Ali Mahdavi-Amiri and Manolis Savva. The crop is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

</details>
