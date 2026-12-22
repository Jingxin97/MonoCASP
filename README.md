# MonoCASP

**Center-Anchored Spatial Probing for Monocular 3D Object Detection**

## Overview

MonoCASP conditions Transformer object queries on their estimated 3D centers.
Spatial memory and in-place residual probing provide training supervision for
localization. On the KITTI test set, the Car-only model achieves **21.65% 3D AP**
and **27.07% BEV AP** at Moderate difficulty.
[Official KITTI Car-only results](https://cvlibs.net/datasets/kitti/eval_object_detail.php?result=3e91eb8f2c633706aa8f3bb1a662a3a660e97f85)

## Contents

- [Abstract](#abstract)
- [Release status](#release-status)
- [KITTI results](#kitti-results)
  - [KITTI Val Set](#kitti-val-set)
  - [KITTI Test Leaderboard](#kitti-test-leaderboard)
  - [Three-class test results](#three-class-test-results)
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

- [x] KITTI Car-only and three-class test results
- [x] KITTI Car training logs
- [ ] KITTI source code
- [ ] KITTI checkpoints

## KITTI results

All scores are percentages. KITTI uses 40 recall positions and IoU thresholds of
0.70 for Car and 0.50 for Pedestrian and Cyclist. E/M/H denotes Easy, Moderate and Hard.

### KITTI Val Set

| Setting | 3D AP (E/M/H) | BEV AP (E/M/H) | Checkpoint | Training log |
| --- | ---: | ---: | --- | --- |
| MonoCASP (Car) | 35.08 / 26.72 / 23.12 | 45.23 / 33.32 / 29.35 | — | [Log](assets/training/monocasp_kitti_val.log) |

The Val table reports the deployed model trained on the KITTI Train split.
The log includes per-epoch validation scores with spatial memory enabled for
checkpoint selection.

### KITTI Test Leaderboard

KITTI evaluated two MonoCASP models trained on TrainVal. The Car-only and
three-class rows come from separate submissions.

| Model | Class | 3D AP (E/M/H) | BEV AP (E/M/H) | KITTI Leaderboard | Checkpoint |
| --- | --- | ---: | ---: | :---: | :---: |
| Car-only | Car | 30.57 / 21.65 / 18.79 | 37.65 / 27.07 / 23.88 | [Link](https://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=3d) | — |
| Three-class | Car | 29.86 / 20.11 / 18.00 | 38.64 / 26.74 / 23.53 | — | — |
| Three-class | Pedestrian | 16.83 / 10.94 / 9.18 | 18.27 / 12.18 / 10.39 | — | — |
| Three-class | Cyclist | 9.58 / 5.83 / 5.25 | 11.53 / 7.02 / 6.71 | — | — |

#### Official KITTI screenshots (Car-only)

![KITTI 3D object detection leaderboard with the MonoCASP row highlighted](assets/kitti/kitti-test-leaderboard.png)

![Official KITTI Car test scores for 2D detection, orientation, 3D detection, and BEV](assets/kitti/kitti-test-details.png)

![KITTI Car test curves for 2D detection, orientation, 3D detection, and BEV](assets/kitti/kitti-test-curves.png)

### Three-class test results

The KITTI evaluation server reported the following scores for a single MonoCASP
model trained jointly on Car, Pedestrian and Cyclist. AOS measures average orientation similarity.

| Class | Metric | Easy | Moderate | Hard |
| --- | --- | ---: | ---: | ---: |
| Car | 2D AP | 94.26 | 91.28 | 83.75 |
| Car | Orientation (AOS) | 94.11 | 90.60 | 82.92 |
| Car | **3D AP** | 29.86 | 20.11 | 18.00 |
| Car | BEV AP | 38.64 | 26.74 | 23.53 |
| Pedestrian | 2D AP | 75.66 | 56.52 | 51.55 |
| Pedestrian | Orientation (AOS) | 67.51 | 49.76 | 45.02 |
| Pedestrian | **3D AP** | 16.83 | 10.94 | 9.18 |
| Pedestrian | BEV AP | 18.27 | 12.18 | 10.39 |
| Cyclist | 2D AP | 63.43 | 41.18 | 36.22 |
| Cyclist | Orientation (AOS) | 60.13 | 38.74 | 34.10 |
| Cyclist | **3D AP** | 9.58 | 5.83 | 5.25 |
| Cyclist | BEV AP | 11.53 | 7.02 | 6.71 |

## Acknowledgements

MonoCASP extends [MonoDGP](https://github.com/PuFanqi23/MonoDGP), uses pretrained [DINOv3](https://github.com/facebookresearch/dinov3) weights, and acknowledges the open-source contributions of [MonoCoP](https://github.com/alanzhangcs/MonoCoP), [DEVIANT](https://github.com/abhi1kumar/DEVIANT), [MonoDETR](https://github.com/ZrrSkywalker/MonoDETR), [DETR](https://github.com/facebookresearch/detr), and [Deformable DETR](https://github.com/fundamentalvision/Deformable-DETR). We thank the authors for making their work publicly available.
