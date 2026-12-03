# Functional shape design

[Index](../README.md) · [中文导航](../README.zh-CN.md) · [BibTeX](../references.bib)

**Which contact surfaces or load cases determine the shape?** Fit2Form generates the fingers of a gripper for a given object. When comparing finger designs, distinguish lifting an object from retaining it during a disturbance.

| Method and paper | Edition | Contribution | Author resources |
| --- | --- | --- | --- |
| **PhysiOpt**<br>[PhysiOpt: Physics-Driven Shape Optimization for 3D Generative Models](<https://doi.org/10.1145/3757377.3763884>) | SIGGRAPH Asia 2025 | Uses finite-element gradients to reshape a generated object under specified loads, materials and support conditions. | [Project](<https://physiopt.github.io/>) · [Code](<https://github.com/physiopt/physiopt>) |
| **Fit2Form**<br>[Fit2Form: 3D Generative Model for Robot Gripper Form Design](<https://proceedings.mlr.press/v155/ha21b.html>) | CoRL 2020 (proceedings 2021) | Generates two gripper fingers for a given object using a grasp-quality predictor trained on simulated trials. | [Project](<https://fit2form.cs.columbia.edu/>) · [Code](<https://github.com/real-stanford/fit2form>) |
| **Physically-Aware Generative Network**<br>[Physically-Aware Generative Network for 3D Shape Modeling](<https://openaccess.thecvf.com/content/CVPR2021/papers/Mezghanni_Physically-Aware_Generative_Network_for_3D_Shape_Modeling_CVPR_2021_paper.pdf>) | CVPR 2021 | Trains an implicit shape generator with objectives for producing a single connected object that stands stably under gravity. | — |
| **AutoConnect**<br>[AutoConnect: Computational Design of 3D-Printable Connectors](<https://studios.disneyresearch.com/2015/11/04/autoconnect-computational-design-of-3d-printable-connectors/>) | ACM TOG / SIGGRAPH Asia 2015 | Designs a printable connector by fitting a holder to each of two objects in a specified relative pose. | — |
