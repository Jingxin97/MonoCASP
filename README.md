# MonoCASP

**Center-Anchored Spatial Probing for Monocular 3D Object Detection**

MonoCASP encodes estimated 3D object centers in Transformer queries in camera
coordinates. During training, spatial memory and in-place residual probing
provide additional supervision for localization. At inference, the detector
keeps 3D center conditioning and removes both auxiliary modules. The KITTI
models use a frozen DINOv3-pretrained ConvNeXt-Small backbone, a single RGB image,
and camera calibration.

This repository currently provides KITTI Car benchmark results and training
records. Source code and checkpoints are planned for a later release.

## KITTI Car test results

The KITTI evaluation server scored the deployed Car detector trained on the
TrainVal split. Values are in percent. Detection AP uses the R40 protocol and
the Car IoU threshold of 0.70.

| Metric | Easy | Moderate | Hard |
| --- | ---: | ---: | ---: |
| 3D AP | 30.57 | **21.65** | 18.79 |
| BEV AP | 37.65 | **27.07** | 23.88 |
| 2D AP | 94.49 | 91.59 | 81.73 |
| AOS | 94.39 | 91.12 | 81.15 |

[Official KITTI results and curves](https://cvlibs.net/datasets/kitti/eval_object_detail.php?result=3e91eb8f2c633706aa8f3bb1a662a3a660e97f85) · [Results CSV](results/kitti_car_test.csv)

## KITTI Car training records

| Run | Sampled training loss | Validation AP by epoch |
| --- | --- | --- |
| MonoCASP, Train split | [Loss](assets/training/kitti_val_loss.csv) | [AP](assets/training/kitti_val_selection.csv) |
| Same-backbone MonoDGP control, Train split | — | [AP](assets/training/kitti_val_baseline.csv) |
| Base detector for validation, Train split | [Loss](assets/training/kitti_val_init_loss.csv) | [AP](assets/training/kitti_val_init.csv) |
| MonoCASP, TrainVal split | [Loss](assets/training/kitti_test_loss.csv) | — |
| Base detector for the test submission, TrainVal split | [Loss](assets/training/kitti_test_init_loss.csv) | — |

The CSV files preserve the recorded loss every 30 batches and the available
per-epoch validation scores. The MonoCASP validation curve was measured with
spatial memory enabled for checkpoint selection. TrainVal runs record training
loss and use the official test server for the final evaluation.
