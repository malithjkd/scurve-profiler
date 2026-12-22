# Development Phases: `scurve-profiler` v0.1.0

This is a step-by-step implementation plan for Phase 1 of the
[Project Charter](PROJECT_CHARTER.md). Do the steps in order. Each step is small enough
to finish in 0.5–3 days, and each one ends with passing tests and a merge into `dev`.

For uv and tooling commands, see the [Developer Guide](DEVELOPER_GUIDE.md).

---

## Progress tracker

Tick each step off as you merge it into `dev`.

| Step | Title                                   | Branch                        | Charter milestone | Status |
|------|-----------------------------------------|-------------------------------|-------------------|--------|
| 0    | Repo hygiene and tool configuration     | `chore/00-setup`              | Week 1            | ☐      |
| 1    | Units and exceptions                    | `feature/01-units-exceptions` | Week 1            | ☐      |
| 2    | Profile data model and evaluation       | `feature/02-profile-model`    | M1                | ☐      |
| 3    | Acceleration-phase kinematics           | `feature/03-kinematics`       | M1                | ☐      |
| 4    | Forward solver (limits → time)          | `feature/04-forward-solver`   | M1                | ☐      |
| 5    | Validation against Ruckig               | `test/05-ruckig-validation`   | M1                | ☐      |
| 6    | Inverse solver: Ratio strategy          | `feature/06-ratio-strategy`   | M2                | ☐      |
| 7    | Inverse solver: Limit strategy          | `feature/07-limit-strategy`   | M2                | ☐      |
| 8    | Load, motor and current model           | `feature/08-dynamics`         | M3                | ☐      |
| 9    | Duty cycle, RMS and thermal check       | `feature/09-duty-cycle`       | M3                | ☐      |
| 10   | Inverse solver: MinCurrent strategy     | `feature/10-min-current`      | M2/M3             | ☐      |
| 11   | Plotting                                | `feature/11-plotting`         | M4                | ☐      |
| 12   | Public API, examples, docs, release     | `release/v0.1.0`              | M4/M5             | ☐      |

```mermaid
flowchart LR
    S0[0 Setup] --> S1[1 Units/Exceptions] --> S2[2 Profile model] --> S3[3 Kinematics] --> S4[4 Forward]
    S4 --> S5[5 Ruckig check]
    S4 --> S6[6 Ratio] --> S7[7 Limit]
    S2 --> S8[8 Dynamics] --> S9[9 Duty cycle]
    S7 --> S10[10 MinCurrent]
    S9 --> S10
    S9 --> S11[11 Plotting]
    S10 --> S12[12 Release]
    S11 --> S12
```

---

## Git workflow for every step

`main` holds released versions only. `dev` is the integration branch. Each step is done
on its own short-lived branch that starts from `dev`.

```powershell
# Start a step
git switch dev
git pull                                  # skip this if you have no remote yet
git switch -c feature/01-units-exceptions

# ...implement, test, commit in small pieces...
git add .
git commit -m "Add unit conversion helpers"

# Finish the step: check quality, then merge into dev
uv run ruff format . ; uv run ruff check . ; uv run mypy src ; uv run pytest
git switch dev
git merge --no-ff feature/01-units-exceptions -m "Merge step 1: units and exceptions"
git branch -d feature/01-units-exceptions
git push                                  # if you have a remote
```

**Commit message style:** use the imperative mood ("Add forward solver", "Fix decel
case"). Keep one logical change per commit.

## Definition of Done (applies to every step)

- [ ] Public functions and classes have type hints and a docstring stating the units.
- [ ] Unit tests are written and pass (`uv run pytest`).
- [ ] `uv run ruff check .` and `uv run mypy src` are clean.
- [ ] Coverage on the new module is ≥ 90 %.
- [ ] `CHANGELOG.md` has an entry under "Unreleased".
- [ ] The branch is merged into `dev` with `--no-ff`.

---

## Conventions (decide once, use everywhere)

| Topic          | Convention                                                                                   |
|----------------|----------------------------------------------------------------------------------------------|
| Units          | **SI internally**: m, s, kg, N, A, m/s, m/s², m/s³. Conversions happen only in `units.py`.     |
| Signs          | `distance > 0` in Phase 1. All limits are positive magnitudes. Decel is a positive number.     |
| Data classes   | `@dataclass(frozen=True, slots=True)` for inputs and results (immutable, fast).                |
| Arrays         | Time-series functions accept a scalar or `np.ndarray` and return the same shape.               |
| Errors         | Bad input raises `InvalidParameterError`. A physically impossible target raises `InfeasibleProfileError`. |
| Tolerances     | Time accuracy 1e-9 s. Use `pytest.approx(..., abs=1e-9)` or `rel=1e-9`.                        |

---

## Step 0: Repo hygiene and tool configuration

**Goal:** a clean, consistently configured repository before any real code is written.

**Tasks**

1. Confirm `.gitignore` exists. It is already created.
2. In `pyproject.toml`:
   - Replace `description` with "Jerk-limited S-curve motion profile and linear motor current calculator."
   - Add the tool configuration from section 6 of the [Developer Guide](DEVELOPER_GUIDE.md)
     (pytest, coverage, ruff, mypy).
3. Create the folder skeleton with empty `__init__.py` files:
   ```
   src/scurve_profiler/core/__init__.py
   src/scurve_profiler/strategies/__init__.py
   src/scurve_profiler/dynamics/__init__.py
   tests/__init__.py
   tests/unit/
   tests/validation/
   tests/data/
   docs/theory/
   scripts/
   ```
4. Create `CHANGELOG.md` with an `## [Unreleased]` section.
5. `README.md`: write a short project overview (purpose, install, a 5-line usage example
   to be filled in later). Move the folder tree to the Developer Guide if you prefer.
6. Remove the `hello()` placeholder from `__init__.py` and set `__version__`:
   ```python
   from importlib.metadata import version
   __version__ = version("scurve-profiler")
   ```
7. Add a smoke test, `tests/unit/test_import.py`:
   ```python
   import scurve_profiler
   def test_version() -> None:
       assert scurve_profiler.__version__ == "0.1.0"
   ```

**Done when:** `uv run pytest`, `uv run ruff check .` and `uv run mypy src` all pass on an
almost empty package.

---

## Step 1: Units and exceptions

**Files:** `src/scurve_profiler/units.py`, `src/scurve_profiler/exceptions.py`,
`tests/unit/test_units.py`

### `exceptions.py`

```python
class SCurveError(Exception):
    """Base class for all scurve_profiler errors."""

class InvalidParameterError(SCurveError, ValueError):
    """An input is out of range (e.g. negative distance, zero jerk)."""

class InfeasibleProfileError(SCurveError):
    """The requested motion cannot be achieved within the given limits/time."""
    def __init__(self, message: str, *, min_time: float | None = None) -> None: ...
```

`min_time` is important: callers can tell the user "the fastest possible move is X s".

### `units.py`

- Constant: `G = 9.80665` (m/s²).
- Helpers: `mm(x)`, `mm_s(x)`, `mm_s2(x)`, `mm_s3(x)` (mm → m), `g(x)` (multiples of g → m/s²),
  `ms(x)` (milliseconds → s), plus the reverse conversions `to_mm(x)`, `to_ms(x)`.
- A shared validator, `require_positive(name: str, value: float) -> float`, which raises
  `InvalidParameterError` with a clear message.

**Tests:** round-trip conversions; `require_positive("v_max", -1)` raises an error whose
message contains `"v_max"`.

---

## Step 2: Profile data model and evaluation

**Files:** `src/scurve_profiler/core/profile.py`, `tests/unit/test_profile.py`

This is the central result object that every solver returns. Build it **before** the
solvers so you can test them through it.

### Model

The profile has 7 segments, each with a duration `T[i]` and a constant jerk `J[i]`:

```
segment : 1     2    3     4      5      6    7
jerk    : +Ja   0   -Ja    0     -Jd     0   +Jd
phase   : |---- accel ----| cruise |---- decel ----|
```

```python
@dataclass(frozen=True, slots=True)
class SCurveProfile:
    durations: tuple[float, ...]   # 7 segment durations [s], each >= 0
    jerks: tuple[float, ...]       # 7 signed jerk values [m/s^3]
    distance: float                # target distance [m]

    @property
    def move_time(self) -> float: ...        # sum(durations)
    @property
    def boundaries(self) -> np.ndarray: ...  # (8,) cumulative times
    def states_at_boundaries(self) -> np.ndarray: ...  # (8, 3): p, v, a at each boundary
    def evaluate(self, t: float | np.ndarray) -> Trajectory: ...
    def sample(self, dt: float = 1e-4) -> Trajectory: ...  # evenly spaced, includes the end point
    @property
    def peak_velocity(self) -> float: ...
    @property
    def peak_acceleration(self) -> float: ...
    @property
    def peak_deceleration(self) -> float: ...

@dataclass(frozen=True, slots=True)
class Trajectory:
    t: np.ndarray; p: np.ndarray; v: np.ndarray; a: np.ndarray; j: np.ndarray
```

### Maths: exact integration inside one segment

Within a segment of constant jerk `j`, starting from the state `(p0, v0, a0)` at local time
`τ`:

```
a(τ) = a0 + j·τ
v(τ) = v0 + a0·τ + j·τ²/2
p(τ) = p0 + v0·τ + a0·τ²/2 + j·τ³/6
```

**Implementation tips**

- Compute the boundary states once, chaining the segments from `(0, 0, 0)`.
- In `evaluate`, use `idx = np.searchsorted(boundaries, t, side="right") - 1`, clipped to
  `0..6`, then `τ = t - boundaries[idx]`, and apply the formulas above, vectorised.
- For `t < 0`, return the start state. For `t > move_time`, hold the final state
  (`p = distance`, `v = a = j = 0`).
- Add a `classmethod from_phases(...)` later if it helps. Keep the core simple for now.

**Tests** (build profiles by hand, without a solver):

- A hand-made symmetric profile. For example, `Ja = Jd = 1000`, `durations = (0.01, 0.09,
  0.01, 0.39, 0.01, 0.09, 0.01)`, which gives v = 1 m/s and a = 10 m/s². Check the final
  position (≈ 0.5 m), and that the final velocity and acceleration are ≈ 0.
- Continuity: `p`, `v` and `a` are continuous across each boundary (evaluate at `b ± 1e-12`).
- `evaluate` on an array returns arrays of the same shape.
- Zero-length segments (`T[i] = 0`) don't break anything.

---

## Step 3: Acceleration-phase kinematics

**Files:** `src/scurve_profiler/core/kinematics.py`, `tests/unit/test_kinematics.py`

These are pure functions for one ramp, from rest up to velocity `v`, using the limits
`a_max` and `j`. The same functions are reused for the decel side with `d_max` and `j_dec`.

```python
@dataclass(frozen=True, slots=True)
class RampPhase:
    t_jerk: float        # duration of each jerk segment (segments 1 & 3)
    t_const: float       # duration of the constant-acceleration segment (segment 2)
    duration: float      # 2*t_jerk + t_const
    distance: float      # distance covered during the ramp
    peak_accel: float    # acceleration actually reached

def ramp(v: float, a_max: float, j: float) -> RampPhase: ...
def ramp_distance(v: float, a_max: float, j: float) -> float: ...   # fast path for root finding
```

### Maths

```
If v >= a_max²/j   (a_max is reached):
    t_jerk = a_max / j
    t_const = v / a_max - a_max / j
    duration = v / a_max + a_max / j
Else              (a_max not reached, triangular acceleration):
    t_jerk = sqrt(v / j)
    t_const = 0
    duration = 2·sqrt(v / j)
peak_accel = j · t_jerk
distance   = v · duration / 2        (true in both cases; the ramp is point-symmetric)
```

**Tests**

- `ramp(1.0, 10, 1000)` gives `t_jerk = 0.01`, `t_const = 0.09`, `duration = 0.11`, `distance = 0.055`.
- `ramp(0.05, 10, 1000)`: a_max is not reached (because 0.05 < 0.1), so `t_jerk = sqrt(5e-5)` and `peak_accel < 10`.
- Exactly at the switch point (`v = a_max²/j`), both branches give the same result.
- `ramp_distance` increases monotonically with `v`. Check this with a Hypothesis property test.

---

## Step 4: Forward solver (limits → time) ⭐ Core feature 1

**Files:** `src/scurve_profiler/core/forward.py`, `tests/unit/test_forward.py`

```python
@dataclass(frozen=True, slots=True)
class MotionLimits:
    v_max: float
    a_max: float
    j_max: float
    d_max: float | None = None   # defaults to a_max
    j_dec: float | None = None   # defaults to j_max
    # __post_init__: validate positivity; resolve the defaults (use object.__setattr__ in frozen dataclasses)

def solve_forward(distance: float, limits: MotionLimits) -> SCurveProfile: ...
def min_move_time(distance: float, limits: MotionLimits) -> float: ...   # convenience wrapper
```

### Algorithm

```
1. acc = ramp(v_max, a_max, j_max);  dec = ramp(v_max, d_max, j_dec)
2. if acc.distance + dec.distance <= distance:          # v_max is reached
       t_cruise = (distance - acc.distance - dec.distance) / v_max
       v_peak = v_max
   else:                                                # v_max is not reached
       v_peak = root of f(v) = ramp_distance(v, a_max, j_max)
                              + ramp_distance(v, d_max, j_dec) - distance
                on (0, v_max)  -> scipy.optimize.brentq(xtol=1e-15, rtol=1e-15)
       t_cruise = 0
       recompute acc, dec with v_peak
3. Build the SCurveProfile:
       durations = (acc.t_jerk, acc.t_const, acc.t_jerk, t_cruise,
                    dec.t_jerk, dec.t_const, dec.t_jerk)
       jerks     = (+j_max, 0, -j_max, 0, -j_dec, 0, +j_dec)
```

`f(v)` increases monotonically, with `f(0) = -distance < 0` and `f(v_max) > 0`, so the
root is unique and `brentq` always converges.

**Optional:** in the symmetric case, compute `v_peak` in closed form (faster, and a useful
test oracle):

- When a_max is reached: \( v = \tfrac{A}{2}\left(-\tfrac{A}{J} + \sqrt{(A/J)^2 + 4d/A}\right) \)
- When a_max is not reached: \( v = \left(d\sqrt{J}/2\right)^{2/3} \)

### Reference test cases (symmetric, `A = 10 m/s²`, `J = 1000 m/s³`, `v_max = 1 m/s`)

| distance [m] | case                         | v_peak [m/s]       | move time [s]        |
|--------------|------------------------------|--------------------|----------------------|
| 0.5          | v and a reached (cruise)     | 1.0                | 0.61                 |
| 0.1          | v not reached, a reached     | 0.9512492197250393 | 0.21024984394500784  |
| 0.001        | neither v nor a reached      | 0.0629960524947437 | 0.03174802103936399  |

**More tests**

- `profile.evaluate(profile.move_time).p == distance` (to 1e-12 m), with final `v` and `a` = 0.
- The peak velocity, acceleration and deceleration never exceed their limits (+1e-12).
- **Asymmetric case** (`d_max = 5`, `a_max = 10`): decel takes longer than accel, and the distance is still exact.
- Hypothesis: random `distance ∈ [1e-6, 2]` and random limits always give a valid profile.
- Invalid input (`distance <= 0`, `j_max = 0`) raises `InvalidParameterError`.

---

## Step 5: Validation against Ruckig

**Files:** `tests/validation/test_ruckig_forward.py`

```powershell
uv add --dev ruckig
```

- For random **symmetric** limits, compare `min_move_time()` with Ruckig's duration for
  the move from rest to rest (`current_*` = 0, `target_position = distance`). They should
  agree within 1e-6 s. Ruckig uses one jerk value and supports separate min/max
  acceleration, so restrict the asymmetric tests to cases Ruckig can express.
- Mark these tests with `@pytest.mark.validation`, and register the marker in
  `pyproject.toml`. This lets you run them separately: `uv run pytest -m validation`.
- If you can't install Ruckig (e.g. behind a proxy), skip with
  `pytest.importorskip("ruckig")`.

**Done when:** at least 500 random cases match. ✅ This completes **Milestone M1**.

---

## Step 6: Inverse solver: Ratio strategy ⭐ Core feature 2 (part 1)

**Files:** `src/scurve_profiler/strategies/base.py`, `strategies/ratio.py`,
`core/inverse.py`, `tests/unit/test_ratio.py`

### Shared interface

```python
@dataclass(frozen=True, slots=True)
class MoveSpec:
    distance: float          # [m]
    total_time: float        # move + settle [s]
    settle_time: float = 0.0 # [s]
    @property
    def move_time(self) -> float: ...   # total_time - settle_time, must be > 0

class InverseStrategy(Protocol):
    def solve(self, spec: MoveSpec) -> SCurveProfile: ...

def solve_inverse(spec: MoveSpec, strategy: InverseStrategy) -> SCurveProfile: ...
```

### Ratio strategy

The user gives:

- **α** = accel time / move time
- **δ** = decel time / move time
- **β_a, β_d** = jerk time / ramp time, in (0, 0.5]. A value of 0.5 means there is no
  constant-acceleration segment.

```
T     = move_time
T_acc = α·T,  T_dec = δ·T                (require α, δ > 0 and α + δ <= 1)
V     = d / (T - (T_acc + T_dec)/2)      (the average velocity in a ramp is V/2)
t_ja  = β_a·T_acc  ->  A = V / (T_acc - t_ja),  Ja = A / t_ja
t_jd  = β_d·T_dec  ->  D = V / (T_dec - t_jd),  Jd = D / t_jd
t_cruise = T - T_acc - T_dec
```

Defaults: `α = δ = 1/3` (the classic "1/3 rule"), `β = 0.25`.

**Tests**

- The resulting profile has `move_time == T` and final `p == d`.
- Round-trip check: feed the resulting `V, A, Ja` into `solve_forward` and get back the
  same move time. This only holds when the ratios produce a profile that reaches V.
- `α + δ = 1` gives no cruise segment. `β = 0.5` gives triangular acceleration.
- Invalid ratios raise `InvalidParameterError`.

---

## Step 7: Inverse solver: Limit strategy

**Files:** `strategies/limits.py`, `tests/unit/test_limit_strategy.py`

**Goal:** respect the user's limits (v_max, a_max, j_max, …). Make the move last exactly
the target time by lowering the cruise velocity.

```
1. T_min = min_move_time(d, limits)
2. if T_min > T:  raise InfeasibleProfileError(..., min_time=T_min)
3. Otherwise, find v in (0, v_max] such that
       move_time(solve_forward(d, limits with v_max=v)) == T
   using brentq. Move time decreases monotonically in v, and goes to ∞ as v → 0,
   so the solution exists and is unique.
4. Return that profile (it never exceeds the original limits).
```

**Tests**

- Feasible case: `move_time == T` within 1e-9, and every peak ≤ its limit.
- `T == T_min` exactly returns the minimum-time profile.
- An infeasible case raises the error, and `err.min_time ≈ T_min`.
- Very long `T` (e.g. 100× `T_min`) still converges.

✅ This completes **Milestone M2** for the strategies that don't depend on current
(MinCurrent comes in step 10).

---

## Step 8: Load, motor and current model

**Files:** `dynamics/load.py`, `dynamics/motor.py`, `dynamics/current.py`,
`tests/unit/test_current.py`

```python
@dataclass(frozen=True, slots=True)
class Load:
    moving_mass: float              # [kg] payload + forcer + carriage
    coulomb_friction: float = 0.0   # [N]
    viscous_friction: float = 0.0   # [N·s/m]
    incline_deg: float = 0.0        # 0 = horizontal, 90 = vertical axis
    external_force: float = 0.0     # [N] constant process force

@dataclass(frozen=True, slots=True)
class Motor:
    name: str
    force_constant: float           # Kf [N/A]
    continuous_current: float       # Ic [A rms]
    peak_current: float             # Ip [A]
    # (Phase 2 adds: continuous/peak force, resistance, Ke, etc.)

def force(traj: Trajectory, load: Load) -> np.ndarray: ...
def current(traj: Trajectory, load: Load, motor: Motor) -> np.ndarray: ...
```

### Maths

```
F(t) = m·a(t) + Fc·sign(v(t)) + c·v(t) + m·g·sin(θ) + F_ext
I(t) = F(t) / Kf
```

`np.sign(0) = 0`, so a stationary axis has no Coulomb friction. Static friction
(stiction) is out of scope for Phase 1, so document this choice.

**Tests**

- Pure inertia (no friction, horizontal): `F == m·a` everywhere.
- Vertical axis at rest: `F == m·G`.
- Coulomb friction flips sign with the velocity direction (once direction support is added).
- `I == F / Kf`.

---

## Step 9: Duty cycle, RMS and thermal check

**Files:** `dynamics/duty_cycle.py`, `tests/unit/test_duty_cycle.py`

```python
@dataclass(frozen=True, slots=True)
class DutyCycle:
    profile: SCurveProfile
    settle_time: float = 0.0
    dwell_time: float = 0.0
    return_move: bool = False   # True: move out, settle, dwell, move back, settle, dwell

@dataclass(frozen=True, slots=True)
class CurrentReport:
    peak_current: float
    rms_current: float
    cycle_time: float
    peak_ok: bool
    rms_ok: bool
    peak_margin: float          # Ip/SF - I_peak
    rms_margin: float

def evaluate_duty_cycle(cycle: DutyCycle, load: Load, motor: Motor,
                        sf_peak: float = 1.0, sf_cont: float = 1.0,
                        dt: float = 1e-5) -> CurrentReport: ...
```

### Maths

```
I_rms = sqrt( (1/T_cycle) · ∫ I(t)² dt )
```

- **During the move:** sample with `dt` and integrate with `scipy.integrate.trapezoid`.
- **During settle and dwell:** the current is constant (holding force only), so add
  `I_hold² · (t_settle + t_dwell)` analytically.
- **With a return move:** the profile is mirrored (negative direction). Gravity does NOT
  flip, so the RMS current differs from simply doubling the outbound move.

**Tests**

- Analytic check for pure inertia and a triangular acceleration profile. For one jerk
  segment from 0 to A over `t_j`, `∫a² dt = A²·t_j/3`. Compare the numerical RMS current
  against the closed form within 0.1 %.
- A higher dwell time lowers the RMS current. The peak current is independent of dwell.
- `peak_ok` / `rms_ok` flip at the expected threshold.

✅ This completes **Milestone M3**.

---

## Step 10: Inverse solver: MinCurrent strategy

**Files:** `strategies/min_current.py`, `tests/unit/test_min_current.py`

**Goal:** among all profiles with `move_time == T`, find the one that minimises the
**RMS** or **peak** current, subject to the optional limits.

```
Decision variables x = (α, δ, β_a, β_d)
Build the profile with the RatioStrategy maths (step 6)  -> move time is exactly T by construction
Objective : I_rms(x) or I_peak(x)          (use evaluate_duty_cycle from step 9)
Bounds    : α, δ ∈ [0.01, 0.99];  β ∈ [0.01, 0.5]
Constraint: α + δ <= 1;  V <= v_max, A <= a_max, J <= j_max (if given)
Solver    : scipy.optimize.minimize(method="SLSQP"), starting from x0 = (1/3, 1/3, 0.25, 0.25)
```

**Tips**

- Use a coarse `dt` inside the optimiser for speed. Re-evaluate the final result with a fine `dt`.
- For pure inertia and RMS, the known optimum is close to a "bang-bang" profile with
  α ≈ δ ≈ 1/2 and no cruise. Use this as a sanity check.
- If the optimiser fails (`res.success is False`), raise `InfeasibleProfileError`
  including `res.message`.

**Tests**

- The result has `move_time == T` and respects every limit.
- `I_rms(result) <= I_rms(RatioStrategy default)` for the same move.
- It is deterministic (same input gives the same output).

---

## Step 11: Plotting

**Files:** `src/scurve_profiler/plotting.py`, `tests/unit/test_plotting.py`

```python
def plot_profile(profile: SCurveProfile, *, load: Load | None = None,
                 motor: Motor | None = None, units: Literal["SI", "mm"] = "mm",
                 dt: float = 1e-4, ax=None) -> "matplotlib.figure.Figure": ...
```

- Import matplotlib **lazily inside the function**. If it isn't installed, raise an
  `ImportError` with the hint `uv add "scurve-profiler[plot]"`.
- Use stacked subplots sharing the time axis: position, velocity, acceleration, jerk, and
  current (if a motor is given, with dashed lines at ±Ip and Ic).
- Mark the segment boundaries with faint vertical lines.
- **Tests:** use `matplotlib.use("Agg")`. Check that a figure is returned with the
  expected number of axes. Don't compare images.

✅ This completes **Milestone M4**.

---

## Step 12: Public API, examples, docs and release

**Tasks**

1. **Public API** in `__init__.py`. Users should only need:
   ```python
   from scurve_profiler import (
       MotionLimits, MoveSpec, SCurveProfile, solve_forward, min_move_time, solve_inverse,
       RatioStrategy, LimitStrategy, MinCurrentStrategy,
       Load, Motor, DutyCycle, evaluate_duty_cycle, plot_profile,
       InfeasibleProfileError, InvalidParameterError,
   )
   ```
   Define `__all__`.
2. **Example notebooks** in `examples/`:
   - `01_forward_time.ipynb`: limits → move time, plus a plot.
   - `02_inverse_motor_sizing.ipynb`: a customer enquiry (distance + time) → current → pass/fail.
   - `03_pdm_profile_generation.ipynb`: a batch of profiles for degradation tests.
3. **Theory docs** in `docs/theory/`: the derivations from steps 2–4 and 6–9.
4. **Validation report** in `docs/validation.md`: the Ruckig comparison, plus measured
   versus predicted current on one PBA axis (charter O3: ±10 %).
5. **Release** (see section 8 of the Developer Guide):
   ```powershell
   git switch dev ; git switch -c release/v0.1.0
   # final fixes, CHANGELOG: move "Unreleased" to "[0.1.0] - <date>"
   uv run pytest ; uv build --no-sources
   git switch main ; git merge --no-ff release/v0.1.0 -m "Release v0.1.0"
   git tag v0.1.0 ; git switch dev ; git merge main
   ```

✅ This completes **Milestone M5**: v0.1.0 is released internally.

---

## Open items to resolve during development

| When           | Question                                                                        | Affects    |
|----------------|---------------------------------------------------------------------------------|------------|
| Before step 4  | Does the drive define the S-curve by jerk, jerk time, or smoothing %?            | Steps 4, 6 |
| Before step 9  | Duty-cycle definition: single move, or back-and-forth?                           | Step 9     |
| Before step 4  | Round segment times to the servo cycle (50 / 100 µs)?                             | Steps 2, 4 |
| Before step 12 | Which axis provides the measured current data for validation?                     | Step 12    |
