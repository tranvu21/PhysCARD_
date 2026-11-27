# PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology Simulation in Cardiac Digital Twins

Official repository of **PhysCARD**, a physics-grounded neural simulator for **fast, long-horizon cardiac
electrophysiology (EP) simulation** on patient-specific, scarred biventricular meshes.
**The source code will be released upon acceptance.**

## Overview

Cardiac digital twins need EP simulations that are both faithful and fast, but numerical solvers take tens of
minutes per heartbeat, and neural surrogates tend to drift over long autoregressive rollouts.
PhysCARD addresses this by building the **reaction–diffusion structure of the monodomain equation into the
network itself**, rather than adding physics only as a loss term. Following operator splitting, it advances
each 1 ms frame with two modules:

- a **rest-anchored reaction module** for cellular kinetics, which keeps the resting state a fixed point;
- a **physics-encoded conductance diffusion module** for tissue propagation, whose conductances are symmetric,
  non-negative, zero across scar and row-capped, so that the update conserves charge.

A **three-stage learning strategy** pretrains the reaction on single-cell dynamics, trains the diffusion with
a physics teacher on the model's own rollout states, and finally fine-tunes both modules together.

### Framework

<p align="center"><img src="assets/fig_framework.gif" width="90%" alt="PhysCARD framework"></p>

## Highlights

- **Stable over the whole heartbeat**: rollout $V_m$ RMSE of **4.52 mV**, 73% lower than our preliminary
  PI-GNN, over an autoregressive rollout of the whole heartbeat.
- **Faithful activation and repolarization**: activation-time error of **1.23 ms**, repolarization-time error
  of **3.71 ms**, and **no spurious re-excitation**.
- **Fast**: **up to 168× faster than openCARP** on the same GPU. A 600 ms heartbeat takes about 4 s instead
  of 12 min at 1000 µm.
- **Resolution-transferable**: accurate on an **unseen 500 µm resolution with about 1.4 million nodes**,
  without retraining.

## Results

### 3D qualitative results

<p align="center"><img src="assets/fig_3D_qualitative.gif" width="100%" alt="3D rollout of PhysCARD and baselines on an unseen patient"></p>

Free rollout over a full heartbeat on an unseen patient heart with scar. Top: predicted transmembrane
potential $V_m$; bottom: absolute error against the openCARP ground truth, for PhyMPGN, MeshGraphNet, PI-GNN
and PhysCARD. The error of PhysCARD stays confined to thin bands at the activation and repolarization fronts,
whereas the baselines drift during repolarization and MeshGraphNet and PI-GNN repolarize in fragmented patches.

### Comparison with neural surrogates

Unseen patients of the in-distribution test set (20 trajectories at 1000 and 800 µm). Rollout: autoregressive
prediction from frame 10 to the end of the heartbeat. Mean over trajectories; standard deviations are given
in the paper.

| Method | $V_m$ RMSE 1-step (mV) ↓ | $V_m$ RMSE rollout (mV) ↓ | $V_m$ PCC rollout ↑ | $v$ NRMSE rollout (%) ↓ | LAT MAE (ms) ↓ | RT MAE (ms) ↓ | APD MAE (ms) ↓ |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| GINO | 5.55 | 45.7 | −.018 | 24.7 | 40.5 | – | – |
| AGATA | 2.26 | 39.2 | .158 | 22.6 | 24.0 | – | – |
| PhyMPGN | .575 | 17.6 | .640 | 12.1 | 1.38 | 28.0 | 28.4 |
| MeshGraphNet | .413 | 23.3 | .524 | 9.88 | 19.9 | 27.9 | 25.5 |
| PI-GNN w/o physics loss | .402 | 20.9 | .554 | 9.73 | 15.7 | 30.6 | 19.3 |
| PI-GNN (preliminary study) | .371 | 16.1 | .720 | 8.89 | 8.23 | 24.3 | 23.8 |
| **PhysCARD (ours)** | **.338** | **4.52** | **.955** | **1.73** | **1.23** | **3.71** | **3.36** |

All graph-based methods reach sub-millivolt one-step errors, yet their rollout errors differ by a factor
of up to five: small one-step errors accumulate over hundreds of steps. PhysCARD keeps its rollout error low and
reduces the repolarization-time and APD errors of PI-GNN by 86%.

### Electrophysiology fidelity

<p align="center"><img src="assets/fig_ep_fidelity.png" width="100%" alt="Local activation time and repolarization time maps"></p>

(a) Local activation time (LAT) and repolarization time (RT) maps on an unseen trajectory, with error maps.
(b) Predicted versus ground-truth LAT and RT over the 20 test trajectories. PhysCARD follows the identity line
for both markers, with a total-activation-time error of 2.2 ms and a LAT-map correlation of ρ = 0.999.
The activation errors of MeshGraphNet and PI-GNN grow with distance from the stimulus, and both show spurious
re-excitation in 39% and 32% of the nodes, which never happens in the ground truth.

### Cross-resolution scalability and efficiency

Runtime per 1 ms frame, with openCARP using its GPU linear solver and PhysCARD on the same NVIDIA RTX 6000D GPU.
500 µm is not seen in training.

| Resolution | Nodes | openCARP (s / frame) | PhysCARD (ms / frame) | Speed-up | $V_m$ RMSE (mV) | LAT MAE (ms) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 1000 µm | 148K | 1.21 | 7.20 | 168× | 2.57 | 1.12 |
| 800 µm | 312K | 1.71 | 14.7 | 116× | 6.47 | 1.35 |
| 500 µm (unseen) | 1.40M | 4.96 | 46.7 | 106× | 7.20 | 2.36 |

## Code availability

The source code, trained checkpoints and evaluation scripts will be released upon acceptance.

## Citation

If you find this work useful, please cite:

```bibtex
@article{tran2026physcard,
  title   = {PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology
             Simulation in Cardiac Digital Twins},
  author  = {Tran, Anh Vu and others},
  journal = {Medical Image Analysis},
  year    = {2026},
  note    = {Under review}
}
```
