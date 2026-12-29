# POSE_Lift3D_SimpleBaseline

**PAI-SG Phase 11 `3D lifting baseline (Martinez)` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| 3D lifting baseline (Martinez) | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.445 | 5 / 5 |

## Method

Single-frame residual MLP. Reference: the mean 3D pose; minimum 0.30.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Martinez et al., A simple yet effective baseline for 3D human pose estimation, ICCV 2017

## Results

Data: SYNTHETIC 3D joint-angle sequences seen by a pinhole camera: 9 noisy 2D frames to the root-relative 3D pose of the centre frame; 8,192 fixed test sequences. No motion-capture data.

Value: skill = 1 - MPJPE / MPJPE of the mean pose.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_martinez` | 0.445 | 0.000 | 0.300 | 0.211 -> 0.123 | pass |
| 778 | `po_martinez_s778` | 0.444 | 0.000 | 0.300 | 0.205 -> 0.123 | pass |
| 779 | `po_martinez_s779` | 0.445 | 0.000 | 0.300 | 0.210 -> 0.123 | pass |
| 780 | `po_martinez_s780` | 0.445 | 0.000 | 0.300 | 0.205 -> 0.123 | pass |
| 781 | `po_martinez_s781` | 0.445 | 0.000 | 0.300 | 0.206 -> 0.123 | pass |

All 5 finished seeds: mean 0.445, range 0.444 - 0.445 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1102887 |
| bs | 256 |
| train_min | 0.3 |
| mpjpe_m | 0.121 |
| mpjpe_mean_pose_m | 0.218 |
| peak_vram_gb | 0.06 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_martinez_model.pth` (4.4 MB), SHA-256 `4234630c5ea48d337d51340ba9af56ba5d8e3eef871616a8df1b4f4e5cec1951`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model martinez --name po_martinez
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
