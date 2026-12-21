# MonoCASP

**Center-Anchored Spatial Probing for Monocular 3D Object Detection**

## Overview

MonoCASP conditions Transformer object queries on their estimated 3D centers.
Spatial memory and in-place residual probing provide training supervision for
localization. On the KITTI Car test set, MonoCASP achieves **21.65% 3D AP**
and **27.07% BEV AP** at Moderate difficulty.
[Official KITTI results](https://cvlibs.net/datasets/kitti/eval_object_detail.php?result=3e91eb8f2c633706aa8f3bb1a662a3a660e97f85)

## Contents

- [Abstract](#abstract)
- [Release status](#release-status)
- [KITTI results](#kitti-results)
- [Acknowledgements](#acknowledgements)

## Abstract

Monocular 3D object detection is challenging because points at different depths
along the same viewing ray project to the same image location. A 2D reference
position therefore provides no explicit information about a query's current
depth estimate. We propose MonoCASP, a monocular detector that back-projects
each query's reference center into camera coordinates and updates its 3D center
encoding across decoder layers. During training, the decoder reads local depth
candidates and a global scene summary separately from spatial memory. At the
final predicted center, an in-place probing head uses local image features and
the shared memory reader to predict the remaining image-plane center offset
and relative depth error. Inference retains 3D center conditioning and removes
the memory and probing modules. On KITTI, MonoCASP improves 3D detection AP over
the same-backbone MonoDGP baseline on the validation split with a small increase
in deployed parameters.

## Release status

- [x] KITTI Car test results
- [x] KITTI Car training logs
- [ ] KITTI source code
- [ ] KITTI checkpoints

## KITTI results

AP values are percentages under KITTI R40 at IoU 0.70.
Scores are ordered by Easy / Moderate / Hard.

### KITTI Val Set

| Setting | 3D AP (E/M/H) | BEV AP (E/M/H) | Training log |
| --- | ---: | ---: | --- |
| MonoCASP (Car) | 35.08 / 26.72 / 23.12 | 45.23 / 33.32 / 29.35 | [Log](assets/training/monocasp_kitti_val.log) |

The Val table reports the deployed model trained on the KITTI Train split.
The log includes per-epoch validation scores with spatial memory enabled for
checkpoint selection.

### KITTI Test Leaderboard

| Setting | 3D AP (E/M/H) | BEV AP (E/M/H) | KITTI Leaderboard | Training log |
| --- | ---: | ---: | --- | --- |
| MonoCASP (Car) | 30.57 / 21.65 / 18.79 | 37.65 / 27.07 / 23.88 | [Link](https://cvlibs.net/datasets/kitti/eval_object_detail.php?result=3e91eb8f2c633706aa8f3bb1a662a3a660e97f85) | [Log](assets/training/monocasp_kitti_test.log) |

The official test submission uses the deployed model trained on KITTI TrainVal.

#### Official KITTI screenshots

![KITTI 3D object detection leaderboard with the MonoCASP row highlighted](assets/kitti/kitti-test-leaderboard.png)

![Official KITTI Car test scores for 2D detection, orientation, 3D detection, and BEV](assets/kitti/kitti-test-details.png)

![KITTI Car test curves for 2D detection, orientation, 3D detection, and BEV](assets/kitti/kitti-test-curves.png)

## Acknowledgements

MonoCASP extends [MonoDGP](https://github.com/PuFanqi23/MonoDGP), uses pretrained [DINOv3](https://github.com/facebookresearch/dinov3) weights, and acknowledges the open-source contributions of [MonoCoP](https://github.com/alanzhangcs/MonoCoP), [DEVIANT](https://github.com/abhi1kumar/DEVIANT), [MonoDETR](https://github.com/ZrrSkywalker/MonoDETR), [DETR](https://github.com/facebookresearch/detr), and [Deformable DETR](https://github.com/fundamentalvision/Deformable-DETR). We thank the authors for making their work publicly available.
