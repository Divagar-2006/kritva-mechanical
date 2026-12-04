# DA-02 Humanoid Torso Dual-Arm - Calculations

| Property | Value |
|---|---|
| Document ID | KMECH-CALC-DA-02 |
| Repository | `KritvaOS/kritva-mechanical` |
| Document Type | Step-by-step calculation record, DA-02 |
| Status | PROPOSED |
| Owner | Dinesh |
| Assigned Intern | INTERN-02 |
| Version | 0.1.0 |
| Last Updated | 2026-12-04 |
| Authority | Preliminary paper calculation; subject to owner review |
| Related Documents | Each concept's `ACTUATOR_ANALYSIS.md`, `MECHANICAL_ANALYSIS.md`, `MASS_BUDGET.md`; `CALCULATIONS.md` (DA-02 detail); `DA-02_Calculation_Workbook.xlsx` |

**Evidence labels.** CONCEPT_TARGET = printed on the concept sheet, unapproved. ASSUMED = intern assumption, not printed. ESTIMATE = calculated from those inputs. Evidence type C (paper). Nothing here is approved or validated, no cost values appear, and the elbow reference (24 V, 10 N·m continuous, 20 N·m peak) is **not** used anywhere. No `kritva-actuator` data has been supplied, so no joint is mapped to S, M or L. Section 3 compares the results with commercial stand-in actuators used for the low-cost budget only.

**HOLD D-003.** Paper calculations only. No actuator purchase, detailed CAD, final BOM, fabrication, assembly or testing without an explicit owner decision.

---

## 1. Common Method and Formulas

| # | Quantity | Formula |
|---|---|---|
| F1 | Weight | W = m·g, g = 9.81 m/s² |
| F2 | Static (holding) torque of an arm joint | T_s = g·Σ(mᵢ·dᵢ), dᵢ = horizontal distance from the joint axis |
| F3 | Point-mass inertia | I = Σ(mᵢ·dᵢ²) |
| F4 | Dynamic torque | T_d = I·α |
| F5 | Arm peak torque | T_pk = T_s + T_d |
| F6 | Leg foot load, 4-leg stance | F = W/4 |
| F7 | Leg foot load, two-foot support (bounding trot or worst crawl) | F = W/2 |
| F8 | Leg joint static torque | T = F·a, a = horizontal distance from the joint to the foot (hip: foot offset s; knee: knee-to-foot distance) |
| F9 | Leg peak torque | T_pk = 2 × T (dynamic allowance, no impact modelled) |
| F10 | Required torque | T_req = k·T, k = 1.5 planning factor (not a validated margin) |
| F11 | Output power | P = T·ω |
| F12 | Battery runtime | t = E_nominal × 0.8 / P_avg |
| F13 | Restoring moment about a tipping edge | M_r = W·(d_edge − x_cm) |
| F14 | Tipping margin | extra tip load = M_r / lever; ratio = M_r / (F_applied·lever) |

---

---

## 2. DA-02 Humanoid Torso Dual-Arm (full steps also in `CALCULATIONS.md`)

### 2.1 Inputs

CONCEPT_TARGET: reach 350 mm, payload 0.1 – 0.2 kg per arm, mass 8 – 12 kg, base and torso 300 × 250 mm, shoulder spacing 600 mm (D5, unresolved).
ASSUMED: link split L1/L2/L3 = 175/100/75 mm; masses upper arm 0.15 kg (at 87.5 mm), elbow module 0.35 kg (175 mm), forearm 0.10 kg, wrist module 0.20 kg, gripper 0.15 kg (40 mm beyond wrist), payload 0.2 kg at the tip; ω = 1.57 rad/s (90 °/s); α = 10 rad/s²; k = 1.5. Mass estimate 10.02 kg; shoulder height 280 mm.

### 2.2 Joint torques, extended pose, 0.2 kg payload

| Joint | Σ m·d (kg·m) | T_s (N·m) | I (kg·m²) | T_d (N·m) | T_pk (N·m) | k·T_s | k·T_pk | P (W) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Shoulder pitch | 0.15(0.0875)+0.35(0.175)+0.10(0.225)+0.20(0.275)+0.15(0.315)+0.20(0.350) = 0.2691 | 2.64 | 0.0714 | 0.714 | 3.355 | 3.96 | 5.03 | 5.3 |
| Elbow | 0.10(0.05)+0.20(0.10)+0.15(0.14)+0.20(0.175) = 0.0810 | 0.795 | 0.01132 | 0.113 | 0.908 | 1.19 | 1.36 | 1.4 |
| Wrist | 0.15(0.04)+0.20(0.075) = 0.0210 | 0.206 | 0.001365 | 0.014 | 0.220 | 0.31 | 0.33 | 0.35 |
| Shoulder yaw | vertical axis, no gravity torque | 0 | 0.0714 | 0.714 | 0.714 | 0 | 1.07 | 1.1 |

Payload sensitivity (extended pose): +3.43 N·m/kg at the shoulder (g × 0.350), +1.72 at the elbow (g × 0.175), +0.74 at the wrist (g × 0.075). At 0 / 0.1 / 0.2 kg the shoulder static torque is 1.95 / 2.30 / 2.64 N·m.

### 2.3 Other checks

- **Gripper (friction, μ = 0.5):** N = m·g/(2μ) = 0.2 × 9.81 / 1.0 = **1.96 N per finger**; with safety factor 2 and tip acceleration a = α·R = 3.5 m/s²: N = 2 × 0.2 × (9.81 + 3.5) / 1.0 = **5.3 N**.
- **Upper-arm tube (30 × 2 mm aluminium, E = 69 GPa):** I = π/64·(30⁴ − 26⁴) = 17,329 mm⁴; deflection δ = F·L³/(3EI) = 9.81 × 175³ / (3 × 69,000 × 17,329) = **0.015 mm**; root stress σ = M·c/I = 2,640 × 15 / 17,329 = **2.3 MPa**.
- **Shoulder mount root:** weight (1.15 + 1.00 kg) × 9.81 = 21.1 N at 150 mm offset → 3.16 N·m; resultant with the 2.64 N·m pitch reaction = √(3.16² + 2.64²) = **4.12 N·m**.
- **Tipping, both arms forward:** M = 10.42 kg, W = 102.2 N; arms moment 2 × 0.2691 = 0.538 kg·m; x_cm = 0.052 m; M_r = 102.2 × (0.125 − 0.052) = **7.5 N·m**; extra tip load = 7.5 / 0.225 = **33 N** (ratio 1.67 vs 20 N); 20 N push at 0.28 m: ratio **1.34**. Sideways, one arm out: ratio **1.24** (optimistic while shoulders sit outside the base footprint).
- **Reach and overlap:** straight-arm reach to table level = √(0.35² − 0.28²) = **0.21 m**; two 350 mm reach discs at 600 mm spacing overlap in a lens **100 mm wide** (2R − d_s), 361 mm long.
- **Pose sweep (static, 0.2 kg):** extended 2.64 / 0.80 / 0.21 N·m; arm raised 45° 1.87 / 0.56 / 0.15; forearm down 1.85 / 0 / 0; stow (arm up) 0 / 0 / 0.

---

---

## 3. Required Torque vs Stand-In Actuators (for the low-cost budget)

Stand-in ratings are vendor list data, not validated. Margin = rating / required, planning factor 1.5 applied to required values. Below 1.0 means the stand-in misses the planning value.

| Concept / joint | Required (cont. / peak, N·m) | Stand-in | Rated / peak (N·m) | Peak margin | Rated margin |
|---|---|---|---|---:|---:|
| DA-02 shoulder pitch | 3.96 / 5.03 | RobStride 00 | 5 / 14 | 2.8 | 1.26 |
| DA-02 elbow | 1.19 / 1.36 | Feetech STS3250 | 1.57 / 4.9 | 3.6 | 1.32 |
| DA-02 shoulder yaw | – / 1.07 | Feetech STS3215 | 0.98 / 2.94 | 2.7 | – |
| DA-02 wrist | 0.31 / 0.33 | Feetech STS3215 | 0.98 / 2.94 | 8.9 | 3.2 |

---

## 4. Not Calculated / Open Items

- Joint ranges, duty cycle and gait; thermal limits, gearbox ratio, efficiency, friction and cable drag (covered only by the 1.5× factor).
- Actuator mapping to S/M/L and real module masses (a heavier module raises torques; see each sensitivity line).
- DA-02 and DA-03 shoulder spacing and width (D5), shoulder height and axis offset; DA-02 sideways tipping with shoulders outside the base.
- DA-03 axles, bearings, belts, mast and dynamic or sloped stability; battery protection and charging.
- Quadruped impact loads, gait dynamics and dynamic balance; foot slip.
- These calculations use assumed masses and dimensions; re-run with CAD mass properties once detailed CAD is authorised.


## 5. HOLD D-003

Paper calculations and compatibility assessment only. No actuator purchase, detailed CAD, final BOM, fabrication, assembly or physical testing without an explicit owner decision. No cost values are included in this document.
