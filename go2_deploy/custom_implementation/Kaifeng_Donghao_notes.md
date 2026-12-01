# Robot test notes: Kaifeng Jia (kj366), Donghao Hong (dh787)

One policy: a gait-conditioned Go2 policy (Walk These Ways style), trained
under the `go2_deploy/deploy_config.py` defaults. Nothing in `go2_deploy`
was changed; please use this branch, because loading the checkpoint needs
our training code (`learning/algorithms/ppo2_sym.py`; the symmetry option is
off for this policy).

| What | Where |
|---|---|
| Task name | `go2gaitdeploy_emamix` |
| CustomConfig | `go2_deploy/custom_implementation/Kaifeng_Donghao.py` (`KaifengDonghao`) |
| Training log folder | `logs/go2gaitdeploy_emamix/Nov30_19-17-10_gdmix_none_s1/` (`model_1500.pt`, `files/` snapshot) |
| Exported bundle | `logs/policies/kaifeng_donghao_gait/` (`policy.pt`, `deploy_meta.json`) |
| Env code | `gym/envs/go2/go2gaitdeploy.py`, `go2gaitdeploy_config.py` (built on `go2gait.py`) |

To export the bundle again:
```
uv run --frozen python scripts/export_go2_policy.py --task go2gaitdeploy_emamix \
  --run_name Nov30_19-17-10_gdmix_none_s1 --name kaifeng_donghao_gait
```

## On the robot

- Default settings work: Kp 30, Kd 2, 100 Hz, action smoothing on.
  The smoothing can also be turned off (see the tests below).
- The joystick sets vx, vy and yaw. The other commands are fixed in
  `KaifengDonghao`: trot, 2 Hz, body height 0.28 m, foot lift 0.08 m.
- Please start at 0.5 m/s or below. In simulation it tracks well up to
  1.0 m/s.

## What differs from go2trot

- Extra observations: gait offsets (3), gait frequency (1), body height
  command (1), foot lift command (1), and a clock for each foot (8: sin and
  cos). `KaifengDonghao` builds them; the phase advances by 2π · 2 Hz · dt.
- Action scale 0.125 rad (hip) and 0.25 rad (thigh, calf); default joint
  angles 0.0, 0.8, -1.5 rad.
- Training only: the action smoothing was on in half of the episodes and off
  in the others (so the policy works either way), 0-20 ms of random action
  delay, and joint targets clipped to the joint limits.

## Simulation tests of this policy

24 runs per row (3 seeds x 8 robots), 6 s each, trot at 2 Hz. "Peak torque"
is the highest torque on any joint divided by its limit; 1.00 means a joint
briefly reached its limit.

Flat ground:

| Smoothing | Command (m/s) | Survived | Speed (m/s) | Foot contacts match schedule | Action content above 5 Hz | Peak torque |
|---|---|---|---|---|---|---|
| on | 0.5 | 24/24 | 0.47 | 97% | 6% | 0.70 |
| on | 1.0 | 24/24 | 0.82 | 95% | 6% | 0.86 |
| off | 0.5 | 24/24 | 0.57 | 92% | 18% | 1.00 |
| off | 1.0 | 24/24 | 0.91 | 85% | 20% | 1.00 |

With friction 0.4-1.0, link mass +-15%, PD gains +-20% and a push every
5 s:

| Smoothing | Command (m/s) | Survived | Speed (m/s) |
|---|---|---|---|
| on | 0.5 / 1.0 / 1.5 | 23/24, 22/24, 24/24 | 0.45, 0.73, 0.89 |
| off | 0.5 / 1.0 / 1.5 | 24/24, 24/24, 24/24 | 0.53, 0.87, 1.08 |

## Checks

`tests/unit_tests/test_go2gait_deploy.py`: the training gains, posture and
control rate equal the deploy values; the smoothing follows
`main_controller.py`; the deployment observation built from a simulated
state equals the simulator's; the action scale matches; and the values
copied into `Kaifeng_Donghao.py` match the training code.
