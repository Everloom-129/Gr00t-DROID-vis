# GR00T N1.6 × DROID — Evaluation Rollout Visualizer

A GitHub Pages site for visualizing evaluation rollouts of **NVIDIA Isaac GR00T N1.6** on the [DROID](https://droid-dataset.github.io/) large-scale in-the-wild robot manipulation benchmark.

**Live site:** https://everloom-129.github.io/Gr00t-DROID-vis/

---

## Background

### GR00T N1.6

[NVIDIA Isaac GR00T N1.6](https://research.nvidia.com/labs/gear/gr00t-n1_6/) is a foundation model for generalist humanoid robots. Key characteristics:

- **Vision-Language-Action (VLA)** architecture — Cosmos-2B VLM backbone + 32-layer diffusion transformer
- Pretrained on diverse teleoperation data including DROID, GR-1, G1, YAM arms, and AgiBot
- Predicts state-relative action chunks enabling smooth, adaptive manipulation
- Evaluated on real-world bimanual and loco-manipulation tasks

### DROID Dataset

[DROID](https://droid-dataset.github.io/) (Distributed Robot Interaction Dataset) is a large-scale, in-the-wild robot manipulation dataset:

- **76,000** teleoperated demonstration trajectories
- **350 hours** of interaction data
- **564** unique real-world scenes across NA, Asia, and Europe
- **86** distinct manipulation tasks

---

## Evaluated Tasks

| # | Instruction | Video |
|---|-------------|-------|
| T1 | Press down the stapler | `videos/success/stapler.mp4` |
| T2 | Pick up the box (and put into the bowl) | `videos/success/box_grasping.mp4` |
| T3 | Close the box lid | `videos/success/box_closing.mp4` |
| T4 | Close the microwave door | `videos/success/microwave.mp4` |
| T5 | Close the toilet lid | `videos/success/toilet.mp4` |
| T6 | Close the laptop | `videos/success/laptop.mp4` |
| T7 | Close the drawer of the cabinet | `videos/success/drawer.mp4` |
| T8 | Close the trashcan lid | `videos/success/trashcan.mp4` (Attempt 1) |
| T8 | Close the trashcan lid | `videos/success/trashcan_succeed.mp4` (Attempt 2) |

---

## Repository Structure

```
Gr00t-DROID-vis/
├── index.html              # GitHub Pages visualization site
├── README.md
├── .gitignore
└── videos/
    ├── success/            # Successful rollout videos (MP4)
    │   ├── stapler.mp4
    │   ├── box_grasping.mp4
    │   ├── box_closing.mp4
    │   ├── microwave.mp4
    │   ├── toilet.mp4
    │   ├── laptop.mp4
    │   ├── drawer.mp4
    │   ├── trashcan.mp4
    │   └── trashcan_succeed.mp4
    └── failure/            # Failure rollout videos (TBD)
```

---

## Adding Failure Rollouts

When failure rollouts are available:

1. Place MP4 files in `videos/failure/`
2. In `index.html`, add cards to the `#tab-failure` panel following the same card structure as success rollouts — use `class="task-badge failure"` on the badge and `class="status-badge failure"` on the status label
3. Update the failure tab count badge from `—` to the new count
4. Commit and push — GitHub Pages deploys automatically

---

## GitHub Pages Setup

This site is deployed via **GitHub Pages** from the `main` branch root.

To enable: **Settings → Pages → Source: Deploy from branch → Branch: main / (root)**

---

## Links

- [GR00T N1.6 Research Page](https://research.nvidia.com/labs/gear/gr00t-n1_6/)
- [NVIDIA Isaac GR00T GitHub](https://github.com/NVIDIA/Isaac-GR00T)
- [DROID Dataset](https://droid-dataset.github.io/)
- [GR00T N1 Paper (arXiv)](https://arxiv.org/abs/2503.14734)
