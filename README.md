# S-Curve Profiler

**Jerk-limited S-curve motion profile and linear motor current calculator.**

`scurve-profiler` is a Python package for **simulating and sizing** point-to-point
linear motor moves that use 7-segment, jerk-limited (S-curve) motion profiles. It
answers two questions that come up again and again in high-precision machine design
(for example, wafer-fabrication equipment):

1. **How long does this move take?** Given the distance, velocity, acceleration,
   deceleration and jerk limits, it calculates the exact move time and trajectory.
2. **What does it take to make this move in time?** Given the distance, move time,
   settling time and moving mass, it calculates the velocity, acceleration and jerk, and
   the **peak and RMS motor current** needed.

> [!NOTE]
> This is a **calculation and simulation tool**, not a real-time motion controller.
> For online robot trajectory generation, see [Ruckig](https://github.com/pantor/ruckig).

> [!IMPORTANT]
> **Status: in development (pre-0.1.0).** The API shown below is the *planned* v0.1.0
> interface. See [DEVELOPMENT_PHASES.md](docs/DEVELOPMENT_PHASES.md) for progress.

---

## Why this project?

At **PBA Systems** we build linear motors and the machines that use them. Two needs
drive this package:

- **Motor selection.** Customers give a move distance and a required move time. Picking
  the right motor needs the peak and RMS current for that move, together with a thermal
  check.
- **Predictive maintenance.** Studying machine ageing needs repeatable, well-defined
  motion profiles with a known motion time, so that degradation data can be captured and
  compared over the machine's life.

Today these calculations are done by hand or in ad-hoc spreadsheets. `scurve-profiler`
provides one validated, documented and tested implementation.

## Features (v0.1.0 scope)

- **7-segment constant-jerk S-curve** with **asymmetric** accel/decel (separate `a_max`,
  `d_max` and jerk values).
- Automatic handling of every case: v_max not reached, a_max not reached, or both.
- **Forward solve (limits → time):** exact segment durations, move time, and a sampled
  trajectory (position, velocity, acceleration, jerk).
- **Inverse solve (time → v, a, j)** with selectable strategies:
  - `RatioStrategy`: fixed accel/decel/jerk time fractions (closed form).
  - `LimitStrategy`: respects the given limits and hits the target time exactly, or
    reports that it is infeasible together with the minimum achievable time.
  - `MinCurrentStrategy`: optimises for the lowest peak or RMS current.
- **Force and current model:** inertia, Coulomb and viscous friction, incline/gravity
  and external force, using `I = F / Kf`.
- **Duty-cycle analysis:** peak and RMS current over move + settle + dwell (optionally
  with a return move), checked against the motor's `Ip` and `Ic`.
- **Plotting** of kinematics and current (optional `plot` extra).

**Not in v0.1.0:** multi-axis synchronisation, non-zero start/end velocity, voltage or
back-EMF checks, and the motor catalogue with automatic selection (planned for later
phases, see the [charter](docs/PROJECT_CHARTER.md#43-future-phases-indicative)).

---

## Installation

The package is distributed **internally at PBA** and requires Python ≥ 3.12.

```powershell
# With uv (recommended)
uv add "scurve-profiler @ git+https://<pba-git-server>/scurve-profiler.git" --tag v0.1.0

# With the plotting extra
uv add "scurve-profiler[plot] @ git+https://<pba-git-server>/scurve-profiler.git" --tag v0.1.0

# With pip
pip install "scurve-profiler[plot] @ git+https://<pba-git-server>/scurve-profiler.git@v0.1.0"
```

---

## Quick start (planned API)

All values are in **SI units** (m, s, kg, N, A). Helpers in `scurve_profiler.units`
convert from mm, ms and g.

### 1. Forward: limits → move time

```python
from scurve_profiler import MotionLimits, solve_forward

limits = MotionLimits(v_max=1.0, a_max=10.0, j_max=1000.0)   # m/s, m/s², m/s³
profile = solve_forward(distance=0.1, limits=limits)          # 100 mm move

print(profile.move_time)       # 0.21025 s
print(profile.peak_velocity)   # 0.9512 m/s  (v_max not reached)
traj = profile.sample(dt=1e-4) # arrays: traj.t, traj.p, traj.v, traj.a, traj.j
```

### 2. Inverse: distance + time → parameters and current

```python
from scurve_profiler import (
    MoveSpec, LimitStrategy, MotionLimits, solve_inverse,
    Load, Motor, DutyCycle, evaluate_duty_cycle,
)
from scurve_profiler.units import mm, ms

spec = MoveSpec(distance=mm(50), total_time=ms(150), settle_time=ms(20))
profile = solve_inverse(spec, LimitStrategy(MotionLimits(v_max=2.0, a_max=30.0, j_max=3000.0)))

load = Load(moving_mass=3.5, coulomb_friction=5.0)
motor = Motor(name="PBA-LM-example", force_constant=40.0,
              continuous_current=4.0, peak_current=12.0)

report = evaluate_duty_cycle(DutyCycle(profile, settle_time=ms(20), dwell_time=ms(100)),
                             load, motor, sf_peak=1.2, sf_cont=1.2)
print(report.peak_current, report.rms_current, report.peak_ok, report.rms_ok)
```

### 3. Plot

```python
from scurve_profiler import plot_profile

fig = plot_profile(profile, load=load, motor=motor, units="mm")
fig.savefig("profile.png")
```

---

## How it works

The profile has 7 segments of constant jerk:

```
jerk   : +Ja   0   -Ja    0    -Jd    0   +Jd
segment:  T1   T2   T3    T4    T5    T6   T7
         |---- accel ----| cruise |---- decel ----|
```

- **Forward:** each ramp (from rest to `v`) has a closed-form duration and distance. If
  `v_max` cannot be reached, the peak velocity is found with a guaranteed-convergent root
  search, using a closed form in the symmetric case.
- **Inverse:** many (v, a, j) combinations fit the same distance and time, so the
  strategy decides which one to use.
- **Current:** `F = m·a + Fc·sgn(v) + c·v + m·g·sin(θ) + F_ext`, `I = F/Kf`, and
  `I_rms = sqrt(1/T_cycle · ∫ I² dt)`.

Full derivations will be added in [`docs/theory/`](docs/theory/).

---

## Project structure

```
scurve-profiler/
├── src/scurve_profiler/
│   ├── units.py, exceptions.py, plotting.py
│   ├── core/          # profile model, ramp kinematics, forward & inverse solvers
│   ├── strategies/    # Ratio, Limit, MinCurrent
│   └── dynamics/      # load, motor, current, duty cycle
├── tests/             # unit/, validation/, data/
├── examples/          # Jupyter notebooks
├── scripts/           # one-off analysis scripts
└── docs/              # charter, developer guide, development phases, theory
```

## Development

```powershell
git clone https://<pba-git-server>/scurve-profiler.git
cd scurve-profiler
uv sync --all-extras
uv run pytest
```

| Document | Purpose |
|----------|---------|
| [PROJECT_CHARTER.md](docs/PROJECT_CHARTER.md) | Goals, scope, requirements, milestones |
| [DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) | uv workflow: setup, dependencies, testing, release |
| [DEVELOPMENT_PHASES.md](docs/DEVELOPMENT_PHASES.md) | Step-by-step implementation plan and progress |
| [CHANGELOG.md](CHANGELOG.md) | Release history |

**Before committing:**
`uv run ruff format . ; uv run ruff check . ; uv run mypy src ; uv run pytest`

## Roadmap

| Phase | Content |
|-------|---------|
| 1 (v0.1.0) | Forward/inverse S-curve solver, current model, duty cycle, plotting |
| 2 | PBA motor catalogue and automatic motor recommendation |
| 3 | Voltage/back-EMF check, non-zero boundary velocities, move sequences |
| 4 | Multi-axis synchronisation, CLI / web app |

## License

Proprietary. Internal use at PBA Systems only.

## Contact

Maintainer: malithjkd (malithjayawardhana@gmail.com)
