# Neural Tesla: PPO-Based Continuous Control for Procedural 2D Racing

**Kaivalya Singh** — Evergreen Valley High School

Paper: [`Neural_Tesla_Paper.pdf`](Neural_Tesla_Paper.pdf) (converted from
`Neural_Tesla_Research_Paper_v3_IEEE_ArXiv.docx`)

## Summary

This paper documents a complete reinforcement learning pipeline for autonomous 2D racing, built
from scratch inside this repository. The agent commands continuous steering and throttle and
trains with Proximal Policy Optimization. It sees a compact 20-dimensional observation — 16
normalized raycasts plus velocity, heading, angular velocity and a centre distance — and drives
procedurally generated tracks built from Catmull-Rom splines, so every episode is a new layout
and the policy has to generalise instead of memorising one circuit. A smoothstep curriculum
raises track difficulty as the rolling return improves. All numbers in the paper come from the
experiment CSVs in `experiments/`, averaged over three seeds per variant.

## Headline numbers

| Result | Value |
|---|---|
| Final 10-episode reward, no curriculum, single env | **382.2 ± 43.3** |
| Final 10-episode reward, curriculum, vectorized | **162.2 ± 122.7** |
| Final 10-episode reward, curriculum, single env | 59.8 ± 16.4 |
| Curriculum single env reaches difficulty 1.0 | at **224.3 ± 57.8** episodes |
| Observation / action | 20 dims (16 raycasts + 4 kinematics) · 2 continuous |
| Network | policy and value MLP, 20‑256‑256‑128 |
| Design | 1000 episodes per variant, 3 seeds per variant |

## Reproduce

```bash
pip3 install torch numpy pygame pyyaml tensorboard matplotlib pandas

python3 main.py --mode train        # train (configs/hyperparameters.yaml)
python3 main.py --mode evaluate     # deterministic policy, live render
python3 main.py --mode tune         # grid search over configs/tune.yaml
```

Per-run reward, episode length, crash rate and curriculum level are written to
`logs/metrics.csv` and TensorBoard. The three-seed ablations behind the paper's tables are
`experiments/20260311_230833/` (`summary.csv`, `variant_summary.csv`,
`curriculum_thresholds_summary.csv`) and `experiments/20260311_225305/`.

## What is in here

- `rl_car_rl/` — the simulator and agent: `env/` (physics, sensors, Catmull-Rom tracks, vector env),
  `agent/` (PPO policy and value MLPs), `training/` (PPO loop, curriculum, tuner), `utils/`
- `experiments/` — recorded ablations and the CSVs the paper cites
- `figures/` — the paper figures
- `portal/`, `visualization/` — dashboards and renderers

## Licence

MIT — see [`LICENSE`](LICENSE).
