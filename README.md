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
- [KITTI test results](#kitti-test-results)
- [Training logs](#training-logs)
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

## KITTI test results

The KITTI evaluation server scored the Car model trained on the TrainVal split.
The detector uses a single RGB image and camera calibration, with a frozen
DINOv3-pretrained ConvNeXt-Small backbone. Scores are percentages under the
KITTI R40 protocol. The Car IoU threshold is 0.70.

| Metric | Easy | Moderate | Hard |
| --- | ---: | ---: | ---: |
| 3D AP | 30.57 | **21.65** | 18.79 |
| BEV AP | 37.65 | **27.07** | 23.88 |
| 2D AP | 94.49 | 91.59 | 81.73 |
| AOS | 94.39 | 91.12 | 81.15 |

[Detailed results and curves on KITTI](https://cvlibs.net/datasets/kitti/eval_object_detail.php?result=3e91eb8f2c633706aa8f3bb1a662a3a660e97f85) · [Results CSV](results/kitti_car_test.csv)

## Training logs

| Run | KITTI training split | Training loss | Validation AP |
| --- | --- | --- | --- |
| MonoCASP | Train | [CSV](assets/training/kitti_val_loss.csv) | [CSV](assets/training/kitti_val_selection.csv) |
| Same-backbone MonoDGP control | Train | — | [CSV](assets/training/kitti_val_baseline.csv) |
| Base detector used to initialize validation experiments | Train | [CSV](assets/training/kitti_val_init_loss.csv) | [CSV](assets/training/kitti_val_init.csv) |
| MonoCASP for the test submission | TrainVal | [CSV](assets/training/kitti_test_loss.csv) | — |
| Base detector used to initialize the test model | TrainVal | [CSV](assets/training/kitti_test_init_loss.csv) | — |

Loss was recorded every 30 batches. The MonoCASP validation AP log records
checkpoint selection with spatial memory enabled. The test row above reports
the deployed model with spatial memory and residual probing removed.

## Acknowledgements

MonoCASP extends [MonoDGP](https://github.com/PuFanqi23/MonoDGP), uses pretrained [DINOv3](https://github.com/facebookresearch/dinov3) weights, and acknowledges the open-source contributions of [MonoCoP](https://github.com/alanzhangcs/MonoCoP), [DEVIANT](https://github.com/abhi1kumar/DEVIANT), [MonoDETR](https://github.com/ZrrSkywalker/MonoDETR), [DETR](https://github.com/facebookresearch/detr), and [Deformable DETR](https://github.com/fundamentalvision/Deformable-DETR). We thank the authors for making their work publicly available.
