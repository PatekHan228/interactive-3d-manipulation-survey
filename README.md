# Interactive 3D Generation for Robotic Manipulation

[English](README.md) · [简体中文](README.zh-CN.md)

What must a generated 3D model preserve for a robot to grasp an object, assemble two parts, or bend a hose? This index groups papers by what they model and how robots use the result to choose actions, generate demonstrations, and evaluate policies.

**Modeling methods** · [Functional shape design](#functional-shape-design) · [Parts and joints](#parts-and-joints) · [Physical response](#physical-response) · [Scenes and tasks](#scenes-and-tasks)

**Robot applications** · [World models for action selection](#world-models-for-action-selection) · [Demonstrations and policy evaluation](#demonstrations-and-policy-evaluation)

## Modeling methods

[![Two photographs of a mug, its textured mesh, and the same handle opening on a surface mesh and a convex hull.](figures/mug-collision-geometry.png)](figures/mug-collision-geometry.png)

**Why collision geometry matters (survey Fig. 3).** A 6 mm probe passes through the handle of the scanned mug. Replacing the surface mesh with its convex hull closes that opening. We cropped the photographs, rendered the mesh, and computed the clearance. Photographs and mesh by Berk Calli et al. [YCB Object and Model Set](https://ycb-benchmarks.s3.amazonaws.com/index.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Functional shape design

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [PhysiOpt](https://doi.org/10.1145/3757377.3763884)<br>SIGGRAPH Asia 2025 | Uses finite-element gradients to reshape a generated object under specified loads, materials and support conditions. | [Project](https://physiopt.github.io/) · [Code](https://github.com/physiopt/physiopt) |
| [Fit2Form](https://proceedings.mlr.press/v155/ha21b.html)<br>CoRL 2020 (published 2021) | Generates two gripper fingers for a given object using a grasp-quality predictor trained on simulated trials. | [Project](https://fit2form.cs.columbia.edu/) · [Code](https://github.com/real-stanford/fit2form) |
| [Physically-Aware Generative Network](https://openaccess.thecvf.com/content/CVPR2021/papers/Mezghanni_Physically-Aware_Generative_Network_for_3D_Shape_Modeling_CVPR_2021_paper.pdf)<br>CVPR 2021 | Trains an implicit shape generator with objectives for producing a single connected object that stands stably under gravity. | — |
| [AutoConnect](https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/)<br>ACM TOG / SIGGRAPH Asia 2015 | Designs a printable connector by fitting a holder to each of two objects in a specified relative pose. | — |

[Full paper titles and reading notes](methods/functional-shape.md)

### Parts and joints

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [EgoFun3D](https://arxiv.org/abs/2604.11038)<br>arXiv 2026 | Reconstructs parts and joints from egocentric video and uses function templates to represent what operating a part changes. | [Project](https://3dlg-hcvc.github.io/EgoFun3D/) · [Code](https://github.com/3dlg-hcvc/EgoFun3D) |
| [FunREC](https://openaccess.thecvf.com/content/CVPR2026/html/Delitzas_FUN_REC__Reconstructing_Functional_3D_Scenes_from_Egocentric_Interaction_CVPR_2026_paper.html)<br>CVPR 2026 | Reconstructs the scene and its articulated parts from egocentric RGB-D video, including how each moving part changes pose. | [Project](https://functionalscenes.github.io/) |
| [PhysX-Anything](https://arxiv.org/abs/2511.13648)<br>CVPR 2026 | Infers part geometry, articulation and physical attributes from a single image to create an asset for simulation. | [Project](https://physx-anything.github.io/) · [Code](https://github.com/ziangcao0312/PhysX-Anything) |
| [URDF-Anything+](https://arxiv.org/abs/2603.14010v2)<br>arXiv 2026 | Generates an executable URDF by predicting each part and its joint parameters in sequence. | [Project](https://urdf-anything-plus.github.io/) · [Code](https://github.com/URDF-Anything-plus/Code) |
| [Arti-PG](https://openaccess.thecvf.com/content/ICCV2025/html/Sun_Arti-PG_A_Toolbox_for_Procedurally_Synthesizing_Large-Scale_and_Diverse_Articulated_ICCV_2025_paper.html)<br>ICCV 2025 | Varies procedural descriptions of articulated objects to produce new assemblies with part and affordance annotations. | [Code](https://github.com/Analytic-Concept-Group/ArtiPG) |
| [Articulate-Anything](https://proceedings.iclr.cc/paper_files/paper/2025/hash/2c8047bf3ed8ef6905351608d641f02f-Abstract-Conference.html)<br>ICLR 2025 | Uses a vision-language model to write and iteratively revise code that articulates object meshes. | [Project](https://articulate-anything.github.io/) · [Code](https://github.com/vlongle/articulate-anything) |
| [Real2Code](https://proceedings.iclr.cc/paper_files/paper/2025/file/028fcbcf85435d39a40c4d61b42c99a4-Paper-Conference.pdf)<br>ICLR 2025 | Reconstructs parts from multiple views and generates code that assembles them into an articulated object. | [Project](https://real2code.github.io/) · [Code](https://github.com/MandiZhao/real2code) |
| [SINGAPO](https://proceedings.iclr.cc/paper_files/paper/2025/file/f2ba7d0d1394609d5ce11853cfd1c9bf-Paper-Conference.pdf)<br>ICLR 2025 | Generates plausible part layouts, shapes and joint motions from one image of an object at rest. | [Project](https://3dlg-hcvc.github.io/singapo/) · [Code](https://github.com/3dlg-hcvc/singapo) |
| [CAGE](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_CAGE_Controllable_Articulation_GEneration_CVPR_2024_paper.html)<br>CVPR 2024 | Generates a part-level description of shape and joint motion conditioned on an object category and a connectivity graph. | [Project](https://3dlg-hcvc.github.io/cage/) · [Code](https://github.com/3dlg-hcvc/cage) |
| [URDFormer](https://www.roboticsproceedings.org/rss20/p124.html)<br>RSS 2024 | Infers the arrangement and articulation of objects in a real image to build a simulation environment in URDF. | [Project](https://urdformer.github.io/) · [Code](https://github.com/urdformer/urdformer) |
| [H-SAUR](https://doi.org/10.1109/ICRA48891.2023.10160575)<br>ICRA 2023 | Simulates exploratory actions under competing joint hypotheses and updates those hypotheses from observed motion. | — |
| [Ditto](https://openaccess.thecvf.com/content/CVPR2022/html/Jiang_Ditto_Building_Digital_Twins_of_Articulated_Objects_From_Interaction_CVPR_2022_paper.html)<br>CVPR 2022 | Uses point clouds taken before and after an interaction to recover part geometry and a joint model. | [Project](https://ut-austin-rpl.github.io/Ditto/) · [Code](https://github.com/UT-Austin-RPL/Ditto) |
| [SAGCI-System](https://arxiv.org/abs/2111.14693)<br>ICRA 2022 | Builds a URDF from wrist-camera point clouds and revises it as the robot interacts with the object. | — |

[Full paper titles and reading notes](methods/parts-joints.md)

### Physical response

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [Real-to-Sim Robot Policy Evaluation](https://arxiv.org/abs/2511.04665)<br>ICRA 2026 | Reconstructs robot workcells with soft-body twins, replays matched robot trajectories and compares simulated policy outcomes with physical trials. | [Project](https://real2sim-eval.github.io/) · [Code](https://github.com/kywind/real2sim-eval) |
| [PhysGen3D](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_PhysGen3D_Crafting_a_Miniature_Interactive_World_from_a_Single_Image_CVPR_2025_paper.pdf)<br>CVPR 2025 | Builds a 3D scene from one image and lets users change object velocities or material properties before resimulating it. | [Project](https://by-luckk.github.io/PhysGen3D/) · [Code](https://github.com/by-luckk/PhysGen3D) |
| [PhysTwin](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_PhysTwin_Physics-Informed_Reconstruction_and_Simulation_of_Deformable_Objects_from_Videos_ICCV_2025_paper.html)<br>ICCV 2025 | Fits deformable twins from multiview interaction videos by combining shape completion, spring–mass dynamics and Gaussian rendering. | [Project](https://jianghanxiao.github.io/phystwin-web/) · [Code](https://github.com/Jianghanxiao/PhysTwin) |
| [PhysDreamer](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00270.pdf)<br>ECCV 2024 | Distills motion from a video generation model into elastic properties that let a static 3D object respond to applied forces. | [Project](https://physdreamer.github.io/) · [Code](https://github.com/a1600012888/PhysDreamer) |
| [PhysGaussian](https://openaccess.thecvf.com/content/CVPR2024/html/Xie_PhysGaussian_Physics-Integrated_3D_Gaussians_for_Generative_Dynamics_CVPR_2024_paper.html)<br>CVPR 2024 | Uses the same 3D Gaussians to simulate continuum motion under a chosen material law and render the resulting deformation. | [Project](https://xpandora.github.io/PhysGaussian/) · [Code](https://github.com/XPandora/PhysGaussian) |
| [Physics3D](https://arxiv.org/abs/2406.04338)<br>arXiv 2024 | Uses a video diffusion prior to fit material parameters for simulating elastoplastic and viscoelastic responses of 3D Gaussian objects. | [Project](https://liuff19.github.io/Physics3D/) · [Code](https://github.com/THU-SI/Physics3D) |
| [Spring-Gaus](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00271.pdf)<br>ECCV 2024 | Fits a spring–mass model and Gaussian appearance to multiview video so that an elastic object can be simulated under changed initial or boundary conditions. | [Project](https://zlicheng.com/spring_gaus/) · [Code](https://github.com/Colmar-zlicheng/Spring-Gaus) |
| [PAC-NeRF](https://openreview.net/pdf?id=tVkrbkz42vc)<br>ICLR 2023 | Fits object geometry and material parameters to multiview motion by coupling a radiance field to a differentiable continuum simulator. | [Project](https://sites.google.com/view/PAC-NeRF) · [Code](https://github.com/xuan-li/PAC-NeRF) |

[Full paper titles and reading notes](methods/physical-response.md)

### Scenes and tasks

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [RoboCousin](https://arxiv.org/abs/2609.08339)<br>arXiv 2026 | Converts object observations into simulation assets with grasp annotations and uses them to vary scenes and demonstrations for bimanual tasks. | — |
| [SAGE](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)<br>CVPR 2026 | Builds scenes for specified tasks and iteratively revises placements using visual and physical checks before generating robot actions. | [Project](https://research.nvidia.com/labs/cosmos-lab/sage/) |
| [SimFoundry](https://arxiv.org/abs/2606.28276)<br>arXiv 2026 | Builds interactive scene twins from video and varies their objects, layouts and tasks for manipulation policy learning and evaluation. | [Code](https://github.com/NVlabs/SimFoundry) |
| [ACDC](https://proceedings.mlr.press/v270/dai25a.html)<br>CoRL 2024 (published 2025) | Matches objects in a real scene image to functionally similar library assets and places them to create alternative training environments. | [Project](https://digital-cousins.github.io/) · [Code](https://github.com/cremebrule/digital-cousins) |
| [DRAWER](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_DRAWER_Digital_Reconstruction_and_Articulation_With_Environment_Realism_CVPR_2025_paper.html)<br>CVPR 2025 | Reconstructs an indoor scene from video and infers movable parts and joints so that its fixtures can be operated in simulation. | [Project](https://xiahongchi.github.io/DRAWER/) · [Code](https://github.com/xiahongchi/DRAWER) |
| [Holodeck](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Holodeck_Language_Guided_Generation_of_3D_Embodied_AI_Environments_CVPR_2024_paper.html)<br>CVPR 2024 | Turns natural-language room descriptions into spatial constraints and populates the resulting layouts with retrieved 3D assets. | [Code](https://github.com/allenai/Holodeck) |
| [Infinigen Indoors](https://openaccess.thecvf.com/content/CVPR2024/papers/Raistrick_Infinigen_Indoors_Photorealistic_Indoor_Scenes_using_Procedural_Generation_CVPR_2024_paper.pdf)<br>CVPR 2024 | Generates indoor assets procedurally and uses a constraint language and solver to arrange them into furnished interiors. | [Code](https://github.com/princeton-vl/infinigen) |
| [PhyScene](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_PhyScene_Physically_Interactable_3D_Scene_Synthesis_for_Embodied_AI_CVPR_2024_paper.html)<br>CVPR 2024 | Guides layout diffusion with collision, room-boundary and reachability constraints before placing rigid or articulated assets. | [Project](https://physcene.github.io/) · [Code](https://github.com/PhyScene/PhyScene) |
| [RialTo](https://www.roboticsproceedings.org/rss20/p015.html)<br>RSS 2024 | Uses a scan-and-edit workflow to build a scene twin where policies initialized from real demonstrations can be refined through reinforcement learning. | [Code](https://github.com/real-to-sim-to-real/RialTo) |
| [RoboCasa](https://www.roboticsproceedings.org/rss20/p050.pdf)<br>RSS 2024 | Combines kitchen layouts, interactive fixtures and varied objects into everyday manipulation tasks. | [Project](https://robocasa.ai/) · [Code](https://github.com/robocasa/robocasa) |
| [RoboGen](https://proceedings.mlr.press/v235/wang24cc.html)<br>ICML 2024 | Proposes manipulation tasks, populates their simulated scenes and generates training supervision for the resulting subtasks. | [Project](https://generativesimulation.github.io/) |
| [ProcTHOR](https://proceedings.neurips.cc/paper_files/paper/2022/file/27c546ab1e4f1d7d638e6a8dfbad9a07-Paper-Conference.pdf)<br>NeurIPS 2022 | Procedurally generates house floor plans and furnishes the rooms with interactive assets to vary embodied training environments. | [Project](https://procthor.allenai.org/) |

[Full paper titles and reading notes](methods/scenes-tasks.md)

## How robots use the models

[![Four modeling targets linked to policy learning, action selection, and tests at the asset, interaction, and policy levels.](figures/survey-framework.png)](figures/survey-framework.png)

**From modeling to manipulation (survey Fig. 1).** A model can supply training scenes or predict what different actions will do. The last row shows how to test each claim at the level of an asset, an interaction, or a policy. Insets adapted from [PhysTwin, Fig. 3](https://arxiv.org/abs/2503.17973), [ACDC, Fig. 9](https://proceedings.mlr.press/v270/dai25a.html), and [DINO-WM, Fig. 8](https://proceedings.mlr.press/v267/zhou25t.html).

### World models for action selection

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [3DPWM](https://arxiv.org/abs/2607.00148)<br>arXiv 2026 | Completes a partial point cloud before predicting its action-conditioned dynamics, letting a planner score candidate motions in 3D. | [Project](https://pvskand.github.io/3dpwm/) · [Code](https://github.com/pvskand/3dpwm) |
| [PointWorld](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_PointWorld_Scaling_3D_World_Models_for_In-The-Wild_Robotic_Manipulation_CVPR_2026_paper.pdf)<br>CVPR 2026 | Conditions predicted 3D scene-point displacements on robot point motion so a planner can move selected surface points toward specified targets. | [Project](https://point-world.github.io/) · [Code](https://github.com/NVlabs/PointWorld) |
| [DINO-WM](https://proceedings.mlr.press/v267/zhou25t.html)<br>ICML 2025 | Predicts visual patch features under candidate actions and searches for a sequence whose final features match those of a goal image. | [Project](https://dino-wm.github.io/) · [Code](https://github.com/gaoyuezhou/dino_wm) |

[Full paper titles and reading notes](methods/world-models.md)

### Demonstrations and policy evaluation

| Method and paper | Contribution | Author resources |
| --- | --- | --- |
| [Verma et al.](https://arxiv.org/abs/2610.00731)<br>arXiv 2026 | Measures how changes to reconstructed assets and scenes affect agreement between simulated and physical policy scores. | — |
| [SIMPLER](https://proceedings.mlr.press/v270/li25c.html)<br>CoRL 2024 (published 2025) | Builds visually matched and varied simulation settings to compare the performance of frozen robot policies with their physical evaluations. | [Project](https://simpler-env.github.io/) · [Code](https://github.com/simpler-env/SimplerEnv) |
| [MimicGen](https://proceedings.mlr.press/v229/mandlekar23a.html)<br>CoRL 2023 | Retargets object-relative demonstration segments to new scene configurations and executes them to collect training trajectories. | [Project](https://mimicgen.github.io/) · [Code](https://github.com/NVlabs/mimicgen) |

[Full paper titles and reading notes](methods/policy-evaluation.md)

## Bibliography and data

- [Full survey bibliography (BibTeX)](references.bib) for citation managers and LaTeX.
- [Method catalog (CSV)](catalog.csv) with categories, publication details, resource links, and BibTeX keys.

Entries within each group are ordered by the year of the cited edition, newest first. To suggest a correction or an author resource, open an issue or pull request with the paper title and a primary source.
