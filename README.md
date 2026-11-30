# Acoustic-Optical Fish Dataset

**声光鱼类数据集（预览版）**

> **Full dataset release policy / 全量数据集发布说明**
>
> This repository is a preview release and contains **one representative image per class**. The complete dataset will be made publicly available in this repository **after the associated paper is accepted**.
>
> 本仓库为预览版，**每个类别仅公开一张代表性图片**。完整数据集将在**相关论文录用后**于本仓库公开。目前不提供全量数据下载。

Maintainer: [@Arbitraryoxd](https://github.com/Arbitraryoxd)

## Dataset overview

| Component | Classes | Modalities and annotations | Full-dataset scale |
| --- | ---: | --- | --- |
| `MultiFish` | 4 | Forward-looking sonar video and underwater-camera video | 16 video clips |
| `Pomfret` | 1 (`fish`) | Sonar imagery with COCO-format bounding boxes | 8,499 images: 1,970 labeled and 7,113 unlabeled |

The complete dataset is approximately **1.4 GB**. It covers paired or class-specific acoustic and optical observations for fish detection, cross-modal learning, and fisheries computer vision research.

## Class previews

Each image below is a real sample from the dataset, not a synthetic illustration.

| Class | Representative preview |
| --- | --- |
| 大黑鲈鱼<br>Large black bass | <img src="previews/01-large-black-bass.jpg" width="520" alt="Large black bass underwater-camera sample"> |
| 金鲳鱼<br>Golden pompano | <img src="previews/02-golden-pompano.jpg" width="520" alt="Golden pompano sonar sample"> |
| 锦鲤<br>Koi carp | <img src="previews/03-koi-carp.jpg" width="520" alt="Koi carp sonar sample"> |
| 罗非鱼<br>Tilapia | <img src="previews/04-tilapia.jpg" width="520" alt="Tilapia underwater-camera sample"> |
| 鲳鱼<br>Pomfret | <img src="previews/05-pomfret.jpg" width="520" alt="Annotated pomfret sonar sample"> |

The pomfret preview includes COCO bounding-box overlays. Other previews are unaltered representative video frames.

## Full dataset contents

After paper acceptance, the public release is planned to include:

- Raw forward-looking sonar and underwater-camera videos for four `MultiFish` classes.
- Labeled and unlabeled pomfret sonar images.
- COCO-format annotation files for object detection.
- Split definitions and dataset documentation.

## Status

- [x] Dataset preview published
- [ ] Associated paper accepted
- [ ] Full dataset released

The publication link and citation information will be added when available. Please watch or star this repository for the full release.

## Usage and licensing

The preview images are provided for dataset illustration and scholarly reference. Reuse and licensing terms for the complete dataset will be announced with the full release.
