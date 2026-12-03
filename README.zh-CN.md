# 面向机器人操作的可交互三维生成

[English](README.md) · [简体中文](README.zh-CN.md)

机器人用三维模型来学习动作、预测接触结果，或判断策略在实物上能否成功。这个文献索引从建模产物出发，按功能形状、部件与关节、物理响应、场景与任务组织方法。每个条目列出工作贡献、原论文和已核实的作者资源。

## 四类建模方法

| 方法类别 | 建模产物 |
| --- | --- |
| [功能形状设计](methods/functional-shape.md) | 满足抓取、装配或承载要求的几何形状 |
| [部件与关节](methods/parts-joints.md) | 部件几何、关节轴、运动约束与可执行机构 |
| [物理响应](methods/physical-response.md) | 接触、载荷或边界条件变化下的形变与运动 |
| [场景与任务](methods/scenes-tasks.md) | 物体布局、场景变体与可执行任务实例 |

## 机器人如何使用模型

- [用于动作选择的世界模型](methods/world-models.md) — 以图像特征或三维点表示候选动作的后果.
- [示范生成与策略评测](methods/policy-evaluation.md) — 示范重定向、仿真对齐与策略评分.

## 文献与数据

- [完整参考文献（BibTeX）](references.bib)，可导入 Zotero、JabRef 或 LaTeX。
- [方法索引（CSV）](catalog.csv)，可按方法类别、发表年份或 BibTeX 键筛选。

条目按所引版本的年份排序。论文同时涉及多个方向时，按主要产物归类。欢迎通过 Issue 或 Pull Request 提交勘误或补充作者资源，请附论文题目、建议分类及一手来源。
