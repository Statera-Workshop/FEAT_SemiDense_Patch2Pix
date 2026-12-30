# FEAT_SemiDense_Patch2Pix

**PAI-SG Phase 11 `Patch2Pix` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Patch2Pix | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.988 | 5 / 5 |

## Method

Match proposals refined by a mid-level and a fine-level patch regressor (supervised by the homography, not by epipolar geometry). Reference: assuming no motion; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zhou, Sattler & Leal-Taixe, Patch2Pix: Epipolar-guided pixel-level correspondences, CVPR 2021

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: share of all co-visible 8x8 cells matched within 3 px.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_patch2pix` | 0.988 | 0.044 | 0.244 | 2.635 -> 0.807 | pass |
| 778 | `fm_patch2pix_s778` | 0.987 | 0.044 | 0.244 | 2.659 -> 0.802 | pass |
| 779 | `fm_patch2pix_s779` | 0.988 | 0.044 | 0.244 | 2.620 -> 0.794 | pass |
| 780 | `fm_patch2pix_s780` | 0.988 | 0.044 | 0.244 | 2.676 -> 0.798 | pass |
| 781 | `fm_patch2pix_s781` | 0.987 | 0.044 | 0.244 | 2.626 -> 0.818 | pass |

All 5 finished seeds: mean 0.988, range 0.987 - 0.988 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2125749 |
| bs | 8 |
| simple_reference | 0.0438 |
| train_min | 5.4 |
| peak_vram_gb | 0.75 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_patch2pix_model.pth` (8.5 MB), SHA-256 `18acfd48d64cfb9ea497c76326ade472bbe69cabc67926f6291e8670bfb72333`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model patch2pix --name fm_patch2pix
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
