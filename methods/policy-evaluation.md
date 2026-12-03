# Demonstrations and policy evaluation

[Index](../README.md) · [中文导航](../README.zh-CN.md) · [BibTeX](../references.bib)

**Does the generated environment supply training experience or measure a policy?** For training, compare the resulting policies on a common task. For evaluation, keep the policy fixed and compare its scores in the simulated and physical setups.

| Method and paper | Edition | Contribution | Author resources |
| --- | --- | --- | --- |
| **Verma et al.**<br>[Measuring Asset and Scene Reconstruction Effects in Real-to-Sim Robot Evaluation](<https://arxiv.org/abs/2610.00731>) | arXiv 2026 | Measures how changes to reconstructed assets and scenes affect agreement between simulated and physical policy scores. | — |
| **SIMPLER**<br>[Evaluating Real-World Robot Manipulation Policies in Simulation](<https://proceedings.mlr.press/v270/li25c.html>) | CoRL 2024 (proceedings 2025) | Builds visually matched and varied simulation settings to compare the performance of frozen robot policies with their physical evaluations. | [Project](<https://simpler-env.github.io/>) · [Code](<https://github.com/simpler-env/SimplerEnv>) |
| **MimicGen**<br>[MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations](<https://proceedings.mlr.press/v229/mandlekar23a.html>) | Proceedings of the 7th Conference on Robot Learning 2023 | Retargets object-relative demonstration segments to new scene configurations and executes them to collect training trajectories. | [Project](<https://mimicgen.github.io/>) · [Code](<https://github.com/NVlabs/mimicgen>) |
