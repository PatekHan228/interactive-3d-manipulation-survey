# Interactive 3D Generation for Robotic Manipulation

[English](README.md) · [简体中文](README.zh-CN.md)

What does a generated 3D model need to preserve when a robot uses it to grasp, assemble, or deform an object? This literature index groups methods by what they produce. Each entry links the original paper, summarizes its contribution, and lists author project pages or code where available.

## Modeling methods

| Method family | What it produces |
| --- | --- |
| [Functional shape design](methods/functional-shape.md) | Geometry designed to grasp, join, or carry a load |
| [Parts and joints](methods/parts-joints.md) | Part geometry, joint axes, motion limits, and executable mechanisms |
| [Physical response](methods/physical-response.md) | Deformation and motion under contact, loading, or changed conditions |
| [Scenes and tasks](methods/scenes-tasks.md) | Object arrangements, scene variants, and executable task instances |

## How robots use the models

- [World models for action selection](methods/world-models.md) — Action-conditioned forecasts in image features or 3D points.
- [Demonstrations and policy evaluation](methods/policy-evaluation.md) — Demonstration retargeting, simulation matching, and policy scoring.

## Bibliography and data

- [Full survey bibliography (BibTeX)](references.bib) for citation managers and LaTeX.
- [Method catalog (CSV)](catalog.csv) with category, edition, paper URL, author resources, and BibTeX key.

Entries are ordered by the year of the cited edition within each family. A method spanning several areas appears under its primary output. To suggest a correction or an author resource, open an issue or pull request with the paper title, proposed category, and primary source.
