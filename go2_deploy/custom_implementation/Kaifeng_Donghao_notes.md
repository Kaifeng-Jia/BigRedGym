# Kaifeng Jia (kj366), Donghao Hong (dh787): robot test notes

Please use this branch: the checkpoint needs our training code
(`learning/algorithms/ppo2_sym.py`). `go2_deploy` is unchanged.

- Task: `go2gaitdeploy_emamix`
- CustomConfig: `go2_deploy/custom_implementation/Kaifeng_Donghao.py`
- Training log folder: `logs/go2gaitdeploy_emamix/Nov30_19-17-10_gdmix_none_s1/`
  (`model_1500.pt`, snapshot in `files/`; the task is defined in
  `files/gym/envs/go2/go2gaitdeploy.py` and `go2gaitdeploy_config.py`)
- Exported bundle: `logs/policies/kaifeng_donghao_gait/`

```
uv run --frozen python scripts/export_go2_policy.py --task go2gaitdeploy_emamix --name kaifeng_donghao_gait
uv run --frozen python scripts/deploy_go2_remote.py --bundle logs/policies/kaifeng_donghao_gait --host unitree@192.168.123.18
```

## Settings

- Deploy defaults: Kp 30, Kd 2, 100 Hz. Works with the action smoothing on
  (default) or off; we suggest on.
- Joystick: vx, vy, yaw. Fixed commands: trot, 2 Hz, body height 0.28 m,
  foot lift 0.08 m. Please start at 0.5 m/s or below.

## Customizations

- Extra observations: gait offsets (3), gait frequency (1), body height
  command (1), foot lift command (1), per-foot clock (8).
- Action scale 0.125 (hip), 0.25 (thigh, calf) rad. Default joint angles
  0.0, 0.8, -1.5 rad.
- Training only: action smoothing on in half of the episodes, 0-20 ms random
  action delay, joint targets clipped to the joint limits.

## Simulation check (24 runs each, flat ground)

| Smoothing | Command | Survived | Speed | Foot contacts on schedule |
|---|---|---|---|---|
| on | 0.5 m/s | 24/24 | 0.47 m/s | 97% |
| on | 1.0 m/s | 24/24 | 0.82 m/s | 95% |
| off | 0.5 m/s | 24/24 | 0.57 m/s | 92% |
| off | 1.0 m/s | 24/24 | 0.91 m/s | 85% |

With smoothing off, joint torque briefly reaches its limit; with it on, the
peak stays at 70-86% of the limit.
