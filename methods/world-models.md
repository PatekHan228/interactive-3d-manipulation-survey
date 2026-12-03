# World models for action selection

[Index](../README.md) · [中文导航](../README.zh-CN.md) · [BibTeX](../references.bib)

**What future state does the planner compare with its goal?** DINO-WM scores predicted visual features against a goal image. PointWorld lets a planner specify targets for selected surface points. Read each representation together with the objective that consumes it.

| Method and paper | Edition | Contribution | Author resources |
| --- | --- | --- | --- |
| **3DPWM**<br>[3D Point World Models: Point Completion Enables More Accurate Dynamics Learning](<https://arxiv.org/abs/2607.00148>) | arXiv 2026 | Completes a partial point cloud before predicting its action-conditioned dynamics, letting a planner score candidate motions in 3D. | [Project](<https://pvskand.github.io/3dpwm/>) · [Code](<https://github.com/pvskand/3dpwm>) |
| **PointWorld**<br>[PointWorld: Scaling 3D World Models for In-The-Wild Robotic Manipulation](<https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_PointWorld_Scaling_3D_World_Models_for_In-The-Wild_Robotic_Manipulation_CVPR_2026_paper.pdf>) | CVPR 2026 | Conditions predicted 3D scene-point displacements on robot point motion so a planner can move selected surface points toward specified targets. | [Project](<https://point-world.github.io/>) · [Code](<https://github.com/NVlabs/PointWorld>) |
| **DINO-WM**<br>[DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](<https://proceedings.mlr.press/v267/zhou25t.html>) | ICML 2025 | Predicts visual patch features under candidate actions and searches for a sequence whose final features match those of a goal image. | [Project](<https://dino-wm.github.io/>) · [Code](<https://github.com/gaoyuezhou/dino_wm>) |
