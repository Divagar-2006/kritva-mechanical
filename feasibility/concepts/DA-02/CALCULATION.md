# DA-02 — Detailed Calculations (Joints, Arms, Payload, Stability)

| Property | Value |
|---|---|
| Document ID | KMECH-CALC-DA-02 |
| Repository | `KritvaOS/kritva-mechanical` |
| Document Type | Step-by-step calculation record (CALC-DA02-01 to -03) |
| Status | PROPOSED |
| Owner | Dinesh |
| Assigned Intern | INTERN-02 |
| Version | 0.1.0 |
| Last Updated | 2026-12-02 |
| Authority | Preliminary paper calculation; subject to owner review |
| Related Documents | `ACTUATOR_ANALYSIS.md` (A1–A14), `MECHANICAL_ANALYSIS.md`, `MASS_BUDGET.md`, `ARCHITECTURE.md`, `README.md` |
| Check script | `DA-02_calc/da02_calc.py` (reproduces every number in Sections 4–11) |

**Evidence labels.** CONCEPT_TARGET = printed on the concept sheet, unapproved. ASSUMED = intern assumption, not printed. ESTIMATE = calculated from those inputs. Evidence type C (paper). Nothing here is approved or validated, and no actuator has been selected or mapped to S/M/L. The elbow reference (24 V, 10 N·m continuous, 20 N·m peak) is **not** used anywhere.

---

## 1. Inputs

### 1.1 Printed values (CONCEPT_TARGET)

| Symbol | Item | Value |
|---|---|---|
| R | Arm reach, shoulder to gripper tip | 0.350 m |
| m_p | Payload per arm | 0.1 – 0.2 kg (est.) |
| M₀ | Total mass | ≈ 10.0 kg (README estimate; target 8 – 12 kg) |
| d_s | Shoulder-to-shoulder spacing | 0.600 m (D5, not verifiable) |
| Base | Base W × D | 0.300 × 0.250 m |

### 1.2 Assumed values (ASSUMED)

| ID | Item | Value |
|---|---|---|
| A1 | g | 9.81 m/s² |
| A3 | Link lengths: L₁ upper arm / L₂ forearm / L₃ wrist-to-tip | 0.175 / 0.100 / 0.075 m |
| A4 | Upper-arm link mass m_ua, CoM at L₁/2 | 0.15 kg |
| A5 | Elbow module m_el, at elbow axis | 0.35 kg |
| A6 | Forearm link mass m_fa, CoM at L₂/2 | 0.10 kg |
| A7 | Wrist module m_wr, at wrist axis | 0.20 kg |
| A8 | Gripper + mount m_gr, CoM 0.040 m beyond wrist | 0.15 kg |
| A9 | Payload m_p at tip | 0.2 kg worst, 0.1 kg low, 0 kg reference |
| A10 | Shoulder pitch module sits on the pitch axis (no static torque on itself) | – |
| A11 | Yaw and pitch axes intersect | – |
| A12 | Joint speed ω | 90 °/s = 1.57 rad/s |
| A13 | Angular acceleration α | 10 rad/s² |
| A14 | Planning factor k | 1.5 |
| B1 | Shoulder modules: yaw 0.40 kg, pitch 0.60 kg (MASS_BUDGET M5) | – |
| B2 | Shoulder height above base plate z_s | 0.280 m |
| B3 | Finger-pad friction coefficient μ (rubber/TPU) | 0.5 |
| B4 | Upper-arm section: aluminium tube 30 × 2 mm, E = 69 GPa | – |
| B5 | Accidental load for margin checks | 20 N |

Pose convention: θ₁ = upper arm angle above horizontal, θ₂ = elbow angle relative to the upper arm, θ₃ = wrist angle relative to the forearm. Worst case (A2) is θ₁ = θ₂ = θ₃ = 0 (arm fully extended horizontal).

### 1.3 Distances from each joint (extended pose)

| Mass | Mass (kg) | From shoulder (m) | From elbow (m) | From wrist (m) |
|---|---:|---:|---:|---:|
| Upper arm link | 0.15 | L₁/2 = 0.0875 | – | – |
| Elbow module | 0.35 | L₁ = 0.175 | 0 | – |
| Forearm link | 0.10 | L₁ + L₂/2 = 0.225 | L₂/2 = 0.050 | – |
| Wrist module | 0.20 | L₁ + L₂ = 0.275 | L₂ = 0.100 | 0 |
| Gripper + mount | 0.15 | 0.275 + 0.040 = 0.315 | 0.140 | 0.040 |
| Payload (tip) | m_p | 0.350 | 0.175 | 0.075 |

---

## 2. Method and Formulas

1. **Static (holding) torque** about a joint axis: **T_s = g · Σ mᵢ·dᵢ**, dᵢ = horizontal distance from the axis to mass i. For any pose: dᵢ = xᵢ − x_joint (horizontal coordinates).
2. **Point-mass inertia:** **I = Σ mᵢ·dᵢ²**. Link self-inertia (m·L²/12) is checked in 5.1 and neglected.
3. **Dynamic torque:** **T_d = I·α**.
4. **Peak torque (conservative, gravity and acceleration in the same direction):** **T_pk = T_s + I·α**.
5. **Required torque with planning factor:** **T_req = k · T_pk** (peak) and **k · T_s** (continuous), k = 1.5.
6. **Output mechanical power:** **P = T_pk · ω**, before gearbox and motor efficiency.
7. **Payload sensitivity:** ∂T_s/∂m_p = g · d_tip.
8. **Reflection to the motor (for later, when ratings exist):** T_motor = T_out / (N·η), ω_motor = N·ω_out. Not evaluated: no gearbox or motor data.

---

## 3. Mass and Moment Summary (per arm)

| Item | Value | Step |
|---|---:|---|
| Arm mass without payload | 0.15 + 0.35 + 0.10 + 0.20 + 0.15 = **0.95 kg** | sum of A4–A8 |
| Arm + 0.2 kg payload | **1.15 kg** | 0.95 + 0.20 |
| Mass beyond the elbow axis (incl. elbow module) | 0.35 + 0.10 + 0.20 + 0.15 + 0.20 = **1.00 kg** | for 5.2 |
| Shoulder modules (yaw + pitch) | 0.40 + 0.60 = **1.00 kg** | B1 |
| Arm assembly incl. shoulder modules (no payload) | **1.95 kg** | 0.95 + 1.00 |
| Both arm assemblies | ≈ 3.9 kg of the ≈ 10.0 kg total | 2 × 1.95 |

---

## 4. Joint Calculations at the Worst-Case Pose (extended, 0.2 kg payload)

### 4.1 Shoulder pitch (CALC-DA02-01 §1)

Step 1 — list each mass × distance from the shoulder pitch axis:

| Item | m (kg) | d (m) | m·d (kg·m) | m·d² (kg·m²) |
|---|---:|---:|---:|---:|
| Upper arm | 0.15 | 0.0875 | 0.01313 | 0.001148 |
| Elbow module | 0.35 | 0.175 | 0.06125 | 0.010719 |
| Forearm | 0.10 | 0.225 | 0.02250 | 0.005063 |
| Wrist module | 0.20 | 0.275 | 0.05500 | 0.015125 |
| Gripper | 0.15 | 0.315 | 0.04725 | 0.014884 |
| Payload | 0.20 | 0.350 | 0.07000 | 0.024500 |
| **Σ** | | | **0.2691** | **0.07144** |

Step 2 — static torque: T_s = 9.81 × 0.2691 = **2.64 N·m**

Step 3 — dynamic torque: T_d = 0.07144 × 10 = **0.714 N·m**

Step 4 — peak: T_pk = 2.64 + 0.714 = **3.355 N·m**

Step 5 — with planning factor: continuous 1.5 × 2.64 = **3.96 N·m**; peak 1.5 × 3.355 = **5.03 N·m**

Step 6 — power: P = 3.355 × 1.57 = **5.3 W**

### 4.2 Elbow pitch (CALC-DA02-01 §2)

| Item | m (kg) | d (m) | m·d | m·d² |
|---|---:|---:|---:|---:|
| Forearm | 0.10 | 0.050 | 0.00500 | 0.000250 |
| Wrist module | 0.20 | 0.100 | 0.02000 | 0.002000 |
| Gripper | 0.15 | 0.140 | 0.02100 | 0.002940 |
| Payload | 0.20 | 0.175 | 0.03500 | 0.006125 |
| **Σ** | | | **0.0810** | **0.011315** |

T_s = 9.81 × 0.0810 = **0.795 N·m**; T_d = 0.011315 × 10 = **0.113 N·m**; T_pk = **0.908 N·m**; 1.5 × T_s = **1.19 N·m**; 1.5 × T_pk = **1.36 N·m**; P = 0.908 × 1.57 = **1.4 W**.

(The elbow module itself sits on the elbow axis, so it adds nothing to the elbow torque. It only loads the shoulder.)

### 4.3 Wrist pitch (CALC-DA02-01 §3)

| Item | m (kg) | d (m) | m·d | m·d² |
|---|---:|---:|---:|---:|
| Gripper | 0.15 | 0.040 | 0.00600 | 0.000240 |
| Payload | 0.20 | 0.075 | 0.01500 | 0.001125 |
| **Σ** | | | **0.0210** | **0.001365** |

T_s = 9.81 × 0.0210 = **0.206 N·m**; T_d = 0.001365 × 10 = **0.014 N·m**; T_pk = **0.220 N·m**; 1.5 × T_s = **0.31 N·m**; 1.5 × T_pk = **0.33 N·m**; P = 0.220 × 1.57 = **0.35 W**.

### 4.4 Shoulder yaw (CALC-DA02-01 §4)

- The yaw axis is vertical, so gravity gives **no holding torque** in any pose (A11: no axis offset). An offset e would add T = m_total·g·e; UNKNOWN, not calculated.
- Inertia about the vertical axis, arm extended, is the same point-mass sum as the shoulder pitch: I = **0.0714 kg·m²** (payload at 0.350 m).
- T_d = I·α = 0.0714 × 10 = **0.714 N·m** = T_pk (inertial only).
- 1.5 × T_pk = **1.07 N·m**; P = 0.714 × 1.57 = **1.1 W**.
- Bearing loads on the yaw joint (reaction, not torque): axial load = (arm 0.95 + payload 0.20) × g = **11.3 N**; adding the pitch module (0.60 kg × 9.81 = 5.9 N) gives **17.2 N**. Moment on the yaw bearing = the pitch reaction = **2.64 N·m** (extended pose).
- Friction and cable torque: TBD (covered only by the 1.5× factor).

### 4.5 Gripper (CALC-DA02-02 §1)

Two-finger parallel grip, friction only. Total friction 2·μ·N must carry the payload weight.

- Formula: **N = m_p·g / (2μ)** per finger (static).
- 0.1 kg: N = 0.1 × 9.81 / (2 × 0.5) = **0.98 N**; 0.2 kg: N = **1.96 N**.
- While moving, the tip accelerates at a_tip = α·R = 10 × 0.35 = 3.5 m/s². With a safety factor SF = 2: **N = SF · m_p·(g + a_tip) / (2μ)**.
- 0.1 kg: 2 × 0.1 × (9.81 + 3.5) / 1.0 = **2.66 N**; 0.2 kg: **5.32 N** per finger.
- Gripper actuation (powered or passive) is undecided, so no gripper torque or power is sized. Pad friction (μ = 0.5) is ASSUMED.

---

## 5. Link and Mount Checks (CALC-DA02-02)

### 5.1 Link self-inertia (justification for neglecting it)

Slender rod about its end: I_link = m·L²/12 about its centre.
- Upper arm: 0.15 × 0.175² / 12 = **0.00038 kg·m²** (0.5 % of 0.0714).
- Forearm: 0.10 × 0.100² / 12 = **0.000083 kg·m²** (0.7 % of 0.0113).
Negligible against the point-mass terms.

### 5.2 Upper-arm bending (tube 30 × 2 mm, aluminium; B4)

- Second moment of area: I = π/64 · (D⁴ − d⁴) = π/64 · (30⁴ − 26⁴) = π/64 × 353 024 = **17 329 mm⁴**.
- Tip deflection with the whole mass beyond the elbow (1.00 kg, F = 9.81 N) at L₁ = 175 mm: **δ = F·L³ / (3·E·I)** = 9.81 × 175³ / (3 × 69 000 × 17 329) = **0.015 mm**.
- Root bending stress at the shoulder pitch moment M = 2.64 N·m = 2640 N·mm: **σ = M·c / I** = 2640 × 15 / 17 329 = **2.3 MPa**.
- With the 20 N accidental load at the tip (M = 20 × 0.35 = 7.0 N·m): σ = 7000 × 15 / 17 329 = **6.1 MPa**.
- A typical 6061-T6 yield strength is about 240 MPa (reference value, to be confirmed), so link strength is not the limiting item. **Joint, bearing and bolt compliance are not calculated** and are expected to dominate stiffness.

### 5.3 Shoulder mount root (arm + modules on the torso)

Assumption: the torso is 0.300 m wide and the shoulders are 0.600 m apart, so each shoulder sits 0.150 m outboard of the torso face (D5 geometry).

- Weight of arm + payload + shoulder modules: (1.15 + 1.00) × 9.81 = **21.1 N**.
- Moment from that weight about the torso face: M_w = 21.1 × 0.15 = **3.16 N·m**.
- Pitch reaction (extended pose): **2.64 N·m**.
- Resultant (perpendicular components): M_root = √(3.16² + 2.64²) = **4.12 N·m**.
- If the shoulder were directly at the torso face (offset 0): M_root = **2.64 N·m**.
- 20 N at the tip: 20 × 0.35 = **7.0 N·m** from the load alone (arm self-weight excluded).

This shows the shoulder mount is sensitive to D5 (OQ-001).

---

## 6. Payload Cases and Sensitivity (CALC-DA02-03)

### 6.1 Payload cases, extended pose

| Joint | 0 kg | 0.1 kg | 0.2 kg |
|---|---:|---:|---:|
| Shoulder pitch static T_s (N·m) | 1.953 | 2.297 | 2.640 |
| Elbow static (N·m) | 0.451 | 0.623 | 0.795 |
| Wrist static (N·m) | 0.059 | 0.132 | 0.206 |
| Shoulder inertia I·α (N·m) | 0.469 | 0.592 | 0.714 |
| Elbow I·α (N·m) | 0.052 | 0.083 | 0.113 |
| Wrist I·α (N·m) | 0.002 | 0.008 | 0.014 |
| Shoulder peak (N·m) | 2.423 | 2.889 | 3.355 |
| Elbow peak (N·m) | 0.503 | 0.705 | 0.908 |
| Wrist peak (N·m) | 0.061 | 0.140 | 0.220 |
| Yaw peak = I·α (N·m) | 0.469 | 0.592 | 0.714 |
| Yaw ×1.5 peak (N·m) | 0.70 | 0.89 | 1.07 |
| Shoulder pitch ×1.5 peak (N·m) | 3.63 | 4.33 | 5.03 |
| Elbow ×1.5 peak (N·m) | 0.76 | 1.06 | 1.36 |
| Wrist ×1.5 peak (N·m) | 0.09 | 0.21 | 0.33 |

Note on yaw: the yaw inertia equals the shoulder inertia, so yaw peak = shoulder I·α (no gravity torque about the vertical axis).

### 6.2 Payload sweep (static torque, extended pose)

Formula: T_s(m_p) = T_s(0) + m_p · g · d_tip, with slopes 9.81 × 0.350 = **3.43 N·m/kg** (shoulder), 9.81 × 0.175 = **1.72** (elbow), 9.81 × 0.075 = **0.74** (wrist).

| Payload (kg) | Shoulder (N·m) | Elbow (N·m) | Wrist (N·m) |
|---:|---:|---:|---:|
| 0 | 1.953 | 0.451 | 0.059 |
| 0.1 | 2.297 | 0.623 | 0.132 |
| 0.2 | 2.640 | 0.795 | 0.206 |
| 0.3 | 2.983 | 0.966 | 0.280 |
| 0.5 | 3.670 | 1.310 | 0.427 |
| 1.0 | 5.387 | 2.168 | 0.795 |

Inverse form (for use when a joint rating T_rated exists): **m_p,max = (T_rated/(k·g) − Σ m·d₍no payload₎) / d_tip**, with Σ m·d₍no payload₎ = 0.1991 (shoulder), 0.046 (elbow), 0.006 (wrist) kg·m. Not evaluated: no rating supplied.

Note that the arm itself accounts for 74 % of shoulder static torque at 0.2 kg (1.953 / 2.640). Payload is the smaller share; module mass is the larger lever (see 12.2).

### 6.3 Payload held beyond the tip (long object)

Payload centre at 0.350 + δ from the shoulder: T = g · (Σ m·d₍no payload₎ + 0.2 · (d_tip + δ)).

| Offset δ (m) | Shoulder (N·m) | Elbow (N·m) | Wrist (N·m) |
|---:|---:|---:|---:|
| 0 | 2.640 | 0.795 | 0.206 |
| 0.025 | 2.689 | 0.844 | 0.255 |
| 0.050 | 2.738 | 0.893 | 0.304 |

---

## 7. Multi-Pose Sweep (0.2 kg payload, static torque)

Method: for each pose, compute horizontal coordinates of every mass (link CoMs at mid-length), then T = g·Σ m·(x − x_joint).

| Pose | θ₁ / θ₂ / θ₃ | Shoulder (N·m) | Elbow (N·m) | Wrist (N·m) | Tip (x, z) m |
|---|---|---:|---:|---:|---|
| P1 extended horizontal | 0 / 0 / 0 | 2.640 | 0.795 | 0.206 | 0.350, 0.000 |
| P2 arm raised 45° | 45 / 0 / 0 | 1.867 | 0.562 | 0.146 | 0.247, 0.247 |
| P3 forearm down | 0 / −90 / 0 | 1.846 | 0.000 | 0.000 | 0.175, −0.175 |
| P4 gripper down | 0 / 0 / −90 | 2.434 | 0.589 | 0.000 | 0.275, −0.075 |
| P5 arm up (stow) | 90 / 0 / 0 | 0.000 | 0.000 | 0.000 | 0.000, 0.350 |

Check of P2: 2.640 × cos 45° = 1.867 N·m. P1 is the governing case for all three pitch joints. P5 shows the stowed pose carries no gravity torque, which matters for power-off and holding strategy (OQ-006).

---

## 8. Required Torque Summary (per joint, one arm, ESTIMATE)

| Joint | Static @0.2 kg | Peak @0.2 kg | ×1.5 continuous | ×1.5 peak | Static @0.1 kg | ×1.5 peak @0.1 kg |
|---|---:|---:|---:|---:|---:|---:|
| Shoulder yaw | ≈ 0 | 0.71 | friction TBD | 1.07 | ≈ 0 | 0.89 |
| Shoulder pitch | 2.64 | 3.36 | 3.96 | 5.03 | 2.30 | 4.33 |
| Elbow pitch | 0.80 | 0.91 | 1.19 | 1.36 | 0.62 | 1.06 |
| Wrist pitch | 0.21 | 0.22 | 0.31 | 0.33 | 0.13 | 0.21 |

These agree with `ACTUATOR_ANALYSIS.md` Section 2 and 2.1. S/M/L mapping and margin remain TBD until `kritva-actuator` data is supplied.

---

## 9. Output Power (extended pose, 0.2 kg, ω = 1.57 rad/s)

| Joint | T_pk (N·m) | P = T·ω (W) |
|---|---:|---:|
| Shoulder yaw | 0.714 | 1.1 |
| Shoulder pitch | 3.355 | 5.3 |
| Elbow pitch | 0.908 | 1.4 |
| Wrist pitch | 0.220 | 0.35 |
| **One arm (all peaks at once, upper bound)** | | **8.2** |
| **Both arms (upper bound)** | | **16.3** |

Mechanical output only. Gearbox, motor and driver losses, holding current and the 24 V supply are not assessed.

---

## 10. Base Stability (CALC-DA02-03)

### 10.1 Forward tipping, both arms extended with payload

Assumptions: shoulders above the base centre line; the ≈ 10.02 kg total includes the arms at the shoulder line; both arms extended forward with 0.2 kg each; base depth 0.250 m, so the front edge is 0.125 m from the centre.

1. Total mass: M = 10.02 + 2 × 0.20 = **10.42 kg**; weight W = 10.42 × 9.81 = **102.2 N**.
2. Forward moment of the extended arms about the shoulder line: 2 × (0.1991 + 0.20 × 0.35) = 2 × 0.2691 = **0.538 kg·m**.
3. CoM shift forward: x_cm = 0.538 / 10.42 = **0.052 m**.
4. Restoring moment about the front edge: M_r = W · (0.125 − 0.052) = 102.2 × 0.0734 = **7.5 N·m**.
5. Extra downward tip load that tips the unit (applied at the tip, 0.350 − 0.125 = 0.225 m ahead of the edge): F = 7.5 / 0.225 = **33 N**. Against the 20 N accidental load: ratio **1.67**.
6. Horizontal 20 N push at shoulder height (0.280 m): overturning = 20 × 0.28 = 5.6 N·m; ratio 7.5 / 5.6 = **1.34**.

### 10.2 Sideways tipping, one arm extended outward (rough)

Assumptions: arm mass already at the shoulder (symmetric), only the extension adds a moment; base half-width 0.150 m.

1. M = 10.02 + 0.20 = 10.22 kg; W = **100.3 N**.
2. Shift: 0.2691 / 10.22 = **0.026 m**.
3. M_r = 100.3 × (0.150 − 0.026) = **12.4 N·m**.
4. Tip load lever to the side edge: 0.300 + 0.350 − 0.150 = 0.500 m, so F = 12.4 / 0.5 = **24.8 N**; ratio against 20 N: **1.24**.

### 10.3 Reading

- Margins are thin (1.2 to 1.7) and depend on the 10.0 kg mass estimate, the base footprint and unresolved D5. If the shoulders are 0.6 m apart on a 0.3 m base, they sit outside the footprint, so the arm weight itself shifts the CoM and the 10.2 result is optimistic.
- Fixing the base plate to a surface is the open owner decision (OQ-005, CREQ-013); this is a paper margin, not a safety conclusion.

---

## 11. Reach, Workspace and Arm Overlap (geometry)

1. Shoulder height above base z_s = 0.280 m (B2).
2. Maximum straight-arm reach to the table plane: x = √(R² − z_s²) = √(0.350² − 0.280²) = **0.210 m** ahead of the shoulder.
3. Gripper pointing down (75 mm drop), reach with the two main links only (0.275 m): x = √(0.275² − (0.280 − 0.075)²) = **0.183 m**.
4. Overlap of the two reach spheres: lens width = 2R − d_s. For d_s = 0.600 m: **0.100 m** wide and 2·√(R² − (d_s/2)²) = **0.361 m** long. For d_s = 0.300 m (torso width): 0.400 m wide, 0.632 m long.
5. Reading: at 0.6 m spacing the common workspace is only a 100 mm lens, which is thin for two-arm pick-and-place and is another reason D5 needs an owner answer.

---

## 12. Findings

### 12.1 Key results (ESTIMATE)

- Shoulder pitch governs: **2.64 N·m holding, 3.36 N·m peak, 5.0 N·m with 1.5×** at 0.2 kg.
- Elbow ≈ 0.8 / 0.9 / 1.4 N·m; wrist ≈ 0.21 / 0.22 / 0.33 N·m; yaw ≈ 0.7 N·m peak (1.07 with 1.5×).
- Payload adds about 3.43, 1.72 and 0.74 N·m per kg at shoulder, elbow and wrist.
- Stow pose (arm up) has zero gravity torque.

### 12.2 Dominant sensitivities

1. **Joint module mass** (A5, A7). One kg at the elbow adds 9.81 × 0.175 = 1.72 N·m to the shoulder. Example: elbow module 1.0 kg instead of 0.35 kg gives +0.65 × 0.175 × 9.81 = **+1.1 N·m** (about 40 %).
2. **Reach.** Torque is linear in distance, and inertia grows with distance squared, so a longer arm costs more than proportionally in dynamics.
3. **Payload** is a smaller contributor at 0.1 – 0.2 kg (26 % of shoulder static torque at 0.2 kg).

### 12.3 Not calculated / open

- Actuator mapping, margins, gearbox ratio and thermal limits (no `kritva-actuator` data).
- Joint ranges, duty cycle and speed (A12, A13 assumed).
- Yaw/pitch axis offset (A11), D5 spacing, torso and shoulder heights (B2).
- Bearing, bolt and joint compliance; end-effector deflection; vibration.
- Friction, cable drag and gearbox efficiency (only inside the 1.5× factor).
- Head pan (camera mass and neck geometry TBD) and gripper actuator.
- Dynamic base reaction and lateral tipping with both arms moving.

---

## 13. HOLD D-003

Paper calculations only. No actuator purchase, detailed CAD, final BOM, quotation, fabrication, assembly or physical testing. No cost values appear in this document. All of those need explicit owner decision under HOLD D-003.
