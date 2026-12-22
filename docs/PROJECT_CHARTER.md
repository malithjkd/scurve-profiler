# Project Charter: `scurve-profiler`

| Item              | Detail                                                        |
|-------------------|---------------------------------------------------------------|
| Project name      | scurve-profiler                                               |
| Organisation      | PBA Systems                                                   |
| Project owner     | MalithJKD                                                     |
| Related project   | Predictive Maintenance (PdM)                                  |
| Version / date    | v0.1 draft, 2026-12-22                                        |
| Status            | Draft, for review                                             |

---

## 1. Background

S-curve (jerk-limited) motion profiles are used in high-precision machines, such as
wafer-fabrication equipment, to reduce vibration and get smooth motion. Linear motor
manufactures build linear motors and builds machines using them. For them there can be two internal requiments for S-curve related calculations:

1. **Motor selection / application engineering.** Customers give a move distance and a
   required move time. To choose a suitable linear motor, engineers need the peak and
   RMS current the motor must supply to perform that motion.
2. **Predictive maintenance.** To study machine ageing and detect faults before they
   happen, the team needs motion profiles with a known motion time, so degradation data can be captured and compared over the machine's life.


Existing libraries like [Ruckig](https://github.com/pantor/ruckig) are designed for real-time robot trajectory generation. They have no motor current/thermal model and no"time in, parameters out" workflow. We will use them only as a reference for the maths and as a test oracle, not as a dependency.

## 2. Problem statement

Linear motor manufacures has no shared, validated tool that can:

- compute the motion time of a jerk-limited S-curve from given kinematic limits, and
- compute kinematic parameters (v, a, j) and the resulting motor current from a given
  distance, move time, settling time and moving mass.

## 3. Objectives

| #  | Objective                                                                                  | Measure of success                                                   |
|----|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| O1 | Forward calculation: limits → profile and total time                                        | Matches Ruckig / analytic reference within 1 µs for all test cases   |
| O2 | Inverse calculation: distance + time → v, a, j using selectable strategies                  | Hits the target move time within 1 µs, or reports infeasibility clearly |
| O3 | Motor force and current model with peak and RMS (thermal) check                             | Within ±10 % of measured current on at least one reference PBA axis  |
| O4 | Plotting of position, velocity, acceleration, jerk and current vs. time                     | One-line plot call from the API                                      |
| O5 | Installable internal Python package built with `uv`                                         | `uv add` from the internal Git repo works on a clean machine          |
| O6 | Fast enough for batch PdM studies                                                           | Forward solve < 1 ms per profile (excluding plotting)                 |

## 4. Scope

### 4.1 In scope (Phase 1, v0.1.0)

- **Profile type:** 7-segment, constant-jerk S-curve.
  - Asymmetric acceleration and deceleration (separate `a_max`, `d_max`; optionally
    separate jerk for the accel and decel sides).
  - All degenerate cases: max velocity not reached, max acceleration not reached, or
    both.
- **Boundary conditions:** point-to-point, starting and ending at rest
  (v0 = v1 = 0, a0 = a1 = 0).
- **Axes:** single axis.
- **Mode 1 (forward):** distance, v_max, a_max, d_max, jerk → segment durations, total
  move time, sampled trajectory.
- **Mode 2 (inverse):** distance, total time, settling time, moving mass → v, a, j,
  using three selectable strategies (section 6.3):
  1. ratio-based (closed form),
  2. limit-based (respect limits, minimum time or infeasible),
  3. optimisation (minimise peak or RMS current).
- **Dynamics and current model:**
  `F = m·a + F_coulomb·sgn(v) + c_viscous·v + m·g·sin(θ) + F_ext` and `I = F / Kf`.
  - Peak current, RMS current over the duty cycle (move + settle + dwell), and checks
    against the motor's continuous (Ic) and peak (Ip) ratings.
- **Interfaces:** Python API, plus plotting with matplotlib (optional extra).
- **Packaging:** `uv`-managed project, `src/` layout, distributed from a private PBA Git
  repo or internal package index.

### 4.2 Out of scope (Phase 1)

- Non-zero start/end velocity, blended or multi-segment move sequences
- Multi-axis synchronisation (gantries, XY stages)
- Voltage/back-EMF check, cogging, force ripple, cable-carrier forces
- Motor catalogue database and automatic motor selection (planned for **Phase 2**)
- CLI, GUI/web app, controller export formats, real-time control
- Public / open-source release

### 4.3 Future phases (indicative)

| Phase | Content                                                                                   |
|-------|-------------------------------------------------------------------------------------------|
| 2     | PBA motor catalogue (YAML/CSV) and motor recommendation based on peak/RMS current and margin |
| 3     | Voltage check (R, L, Ke, bus voltage), non-zero boundary velocities, move sequences       |
| 4     | Multi-axis time synchronisation, CLI / Streamlit app for sales and application engineers  |

## 5. Requirements

### 5.1 Functional

| ID   | Requirement                                                                                                   |
|------|----------------------------------------------------------------------------------------------------------------|
| F-01 | Given `distance, v_max, a_max, d_max, j_max` (optionally `j_dec`), return the 7 segment durations and total time. |
| F-02 | Detect and handle the "v_max not reached" and "a_max not reached" cases automatically.                          |
| F-03 | Evaluate position, velocity, acceleration and jerk at any time `t` (vectorised with NumPy).                     |
| F-04 | Given `distance, total_time, settle_time`, solve for v, a, j with a selectable strategy.                        |
| F-05 | Report infeasibility with a clear reason (e.g. "minimum achievable time 0.183 s > requested 0.150 s").          |
| F-06 | Compute force and current time series from a load model (mass, friction, incline, external force) and a motor model (Kf, Ic, Ip). |
| F-07 | Compute peak current, RMS current over a defined duty cycle, and a pass/fail check with a configurable safety factor. |
| F-08 | Plot kinematics and current in one figure with a single call.                                                    |
| F-09 | Export results as a dict or pandas DataFrame (pandas optional).                                                  |

### 5.2 Non-functional

| ID    | Requirement                                                                                   |
|-------|-----------------------------------------------------------------------------------------------|
| NF-01 | Python ≥ 3.10. Core dependencies limited to `numpy` and `scipy`. `matplotlib` is an optional extra. |
| NF-02 | SI units internally (m, s, kg, N, A), with documented helpers for mm and g.                    |
| NF-03 | Type-hinted public API (`py.typed`), immutable dataclasses for inputs and results.             |
| NF-04 | ≥ 90 % test coverage on `core/` and `dynamics/`, plus validation tests against a reference.     |
| NF-05 | Deterministic results, independent of plotting or sampling resolution.                         |
| NF-06 | Documented maths (derivations in `docs/theory/`) so results can be audited.                    |

## 6. Technical approach

### 6.1 Profile model (7 segments)

```
jerk   : +J  0  -J   0   -Jd  0  +Jd
segment: T1  T2  T3  T4   T5  T6  T7
         |--accel--| cruise |--decel--|
```

### 6.2 Mode 1: forward solve (limits → time)

Distance needed to accelerate from rest to velocity `v` with jerk `J` and max accel `A`:

```
if v >= A²/J  (A is reached):   t_j = A/J,         T_acc = v/A + A/J,   s_acc = v·T_acc / 2
else          (A not reached):  t_j = sqrt(v/J),   T_acc = 2·sqrt(v/J), s_acc = v·sqrt(v/J)
```

The decel side uses the same formulas with `D` and `Jd`.

- If `s_acc(V) + s_dec(V) <= distance`, the profile reaches `V`, and the cruise time is
  `(distance − s_acc − s_dec) / V`.
- Otherwise, solve `s_acc(Vp) + s_dec(Vp) = distance` for the peak velocity `Vp < V`.
  The function increases monotonically, so the root is unique: closed form in the
  symmetric case, Brent's method in the asymmetric case.

`T_move = T_acc + T_cruise + T_dec`, and `T_total = T_move + T_settle`.

### 6.3 Mode 2: inverse solve (time → parameters)

The move time is `T_move = T_total − T_settle`. Many (v, a, j) combinations satisfy
the same distance and time, so the user picks a strategy:

| Strategy                | Inputs                                                    | Method                                                                                                                                                                                                                       |
|-------------------------|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `RatioStrategy`         | accel fraction α, decel fraction δ, jerk fraction β        | Closed form: `T_acc = α·T`, `T_dec = δ·T`, `V = distance / (T − (T_acc+T_dec)/2)`, `t_j = β·T_acc`, `A = V / (T_acc − t_j)`, `J = A / t_j`.                                                                                     |
| `LimitStrategy`         | v_max, a_max, j_max limits                                | Forward-solve the minimum time. If it exceeds `T_move`, the move is infeasible. Otherwise, reduce the cruise velocity (root find) until the time matches exactly.                                                                |
| `MinCurrentStrategy`    | limits, load and motor model, objective (`peak` or `rms`) | `scipy.optimize` over (α, δ, β) subject to `T = T_move` and the limits.                                                                                                                                                      |

### 6.4 Dynamics and current

```
F(t)  = m·a(t) + Fc·sgn(v(t)) + c·v(t) + m·g·sin(θ) + F_ext
I(t)  = F(t) / Kf
I_pk  = max |I(t)|
I_rms = sqrt( (1/T_cycle) · ∫ I(t)² dt )     over move + settle + dwell
check : I_pk ≤ Ip / SF_peak   and   I_rms ≤ Ic / SF_cont
```

While settling and dwelling, the axis is stationary, so only the holding force
(gravity / external force) contributes.

### 6.5 Validation

1. **Analytic unit tests** for every case branch (symmetric, asymmetric, degenerate).
2. **Cross-check against Ruckig** (development dependency only) on random parameter sets.
3. **Measured data:** compare the predicted current with drive-logged current on at least
   one reference PBA axis (from the PdM test rig).

## 7. Deliverables

| #  | Deliverable                                               |
|----|-----------------------------------------------------------|
| D1 | `scurve_profiler` Python package v0.1.0 (wheel + sdist)   |
| D2 | API reference and user guide (`docs/`)                    |
| D3 | Theory document with derivations (`docs/theory/`)         |
| D4 | Example notebooks: motor sizing, PdM profile generation   |
| D5 | Validation report (Ruckig + measured data)                |

## 8. Milestones (solo, about 8 weeks)

| Week | Milestone                                                                                  |
|------|--------------------------------------------------------------------------------------------|
| 1    | Charter approved, repo scaffold with `uv`, CI/lint/test set up, theory draft               |
| 2–3  | **M1:** Forward solver with all cases, trajectory evaluation, unit tests                    |
| 4–5  | **M2:** Inverse solver with Ratio and Limit strategies, then MinCurrent strategy             |
| 6    | **M3:** Load and motor model, peak/RMS current, duty-cycle check                            |
| 7    | **M4:** Plotting, examples, docs                                                             |
| 8    | **M5:** Validation against Ruckig and measured data, v0.1.0 tagged and released internally   |

## 9. Stakeholders

| Role                          | Name / team                  | Interest                                  |
|-------------------------------|------------------------------|-------------------------------------------|
| Project owner / developer     | _<you>_                      | Delivery                                  |
| Sponsor                       | _<manager>_                  | Approval, resources                       |
| Predictive Maintenance team   | _<team>_                     | Defined profiles with known motion time   |
| Application / sales engineers | _<team>_                     | Fast motor sizing for customer enquiries  |
| Controls / firmware team      | _<team>_                     | Profile definition matches the drive      |

## 10. Assumptions and constraints

- Rigid-body model: no compliance or resonance modelling in Phase 1.
- Settling time is treated as a stationary dwell after the move.
- Motor parameters (Kf, Ic, Ip) come from PBA datasheets.
- The project is built by one developer alongside the PdM project.

## 11. Risks

| Risk                                                                                              | Impact | Mitigation                                                                  |
|---------------------------------------------------------------------------------------------------|--------|-----------------------------------------------------------------------------|
| The drive/controller uses a different S-curve definition (e.g. "smoothing time" instead of jerk)  | High   | Confirm the controller definition early; add an adapter if needed            |
| Friction parameters unknown or vary with machine age                                               | Medium | Make them inputs; use PdM data to identify them                              |
| Asymmetric inverse solve has numerical edge cases                                                  | Medium | Property-based tests (Hypothesis) and the Ruckig cross-check                 |
| Scope creep (GUI, motor selection, multi-axis)                                                     | Medium | Strict phase gating; log requests in the backlog                             |
| Limited time (shared with PdM)                                                                     | Medium | Phase 1 kept minimal; PdM is the first user, so the work pays off directly   |

## 12. Open questions

1. **Controller profile definition:** which drive/controller runs the PBA machines, and
   does it define the S-curve by jerk (m/s³), jerk time, or smoothing %? The generated
   profile must match it for the PdM data to be comparable.
2. **Settling time:** is a stationary dwell enough, or do we also need to estimate the
   settling time itself (e.g. from bandwidth)?
3. **Duty cycle for RMS:** single move + settle + dwell, or a back-and-forth cycle?
   Who supplies the dwell time?
4. **Discretisation:** should segment times be rounded to the controller servo cycle
   (e.g. 50 µs / 100 µs)?
5. **Preferred user-facing units:** mm, mm/s, m/s², or SI?
6. **Reference data:** which axis or machine can supply logged current for validation?

## 13. Approval

| Name | Role | Signature | Date |
|------|------|-----------|------|
|      |      |           |      |
