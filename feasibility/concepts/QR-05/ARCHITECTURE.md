# QR-05 — Mechanical Architecture

| Property | Value |
|---|---|
| Document ID | KMECH-ARCH-QR-05 |
| Repository | `KritvaOS/kritva-mechanical` |
| Document Type | Concept Architecture |
| Status | PROPOSED |
| Owner | Dinesh |
| Assigned Intern | INTERN-02 |
| Version | 0.2.0 |
| Last Updated | 2026-11-25 |
| Authority | Preliminary architecture assessment; subject to owner review |
| Related Documents | `README.md`, `REQUIREMENTS.md`, `MECHANICAL_ANALYSIS.md`, `ACTUATOR_ANALYSIS.md`, `MASS_BUDGET.md` |

Tags: **[Sheet]** printed on the artwork (CONCEPT_TARGET or illustrative, unapproved); **[Assumed]** intern assumption; **TBD** not given. The artwork is concept art (evidence C, L0), not CAD.

## 1. Configuration

- Concept ID/name: QR-05 — Modular Quadruped
- Mechanical family: Legged
- Overall configuration: A compact central body carrying four interchangeable leg modules on common mounting interfaces. Each module is 2 DOF (hip pitch, knee) or 3 DOF (adds hip abduction), so the robot has 8 or 12 actuators. Foot pads with an optional 6-axis force sensor, an electronics bay for Kritva Edge and power distribution, and an optional height-adjustable top sensor module. **[Sheet]**
- Complexity: High (relative category, not a validated assessment): the modular interface and two module types add work over a fixed-leg quadruped. **[Sheet]**
- Intended demonstration: Kritva platform; modularity, maintenance and upgrade paths; flat indoor and outdoor terrain. **[Sheet]**

| Item (CONCEPT_TARGET) | Value |
|---|---|
| Body L × W × H | 420 mm × 260 mm × 250 mm |
| Overall L × W (with leg extension) | 560 mm × 520 mm (length on the concept sheet only) |
| Target weight | 4 – 6 kg (est. with 12 DOF) |
| Target payload | 0.5 – 1.0 kg (est.) |

## 2. Mechanical Breakdown

| Assembly / subsystem | Function | Configuration | Status |
|---|---|---|---|
| Main structure | Carry legs, electronics and battery | Rigid chassis in aluminium or carbon with an electronics bay **[Sheet]** | Illustrative; panel thickness TBD |
| Leg-module interface | Join each module to the body | Common mounting interface; cross-section shows 4 × M5 holes and 2 × Ø5 mm dowels labelled "indicative concept" **[Sheet]**, not dimensioned | Illustrative; D6 open |
| Leg modules | Stand, walk, side-step (3 DOF) | 2-DOF and 3-DOF modules; hip, thigh and lower-leg links in aluminium (CNC) or 3D printed, carbon and aluminium on the cross-section **[Sheet]** | Illustrative; link lengths not printed |
| Joint assemblies | Drive and sense each joint | Housing, BLDC/PMSM, harmonic or planetary gearbox, output shaft with absolute or incremental encoder **[Sheet]** | Illustrative; S/M/L not mapped |
| Feet | Ground contact | Interchangeable rubber or TPU pad, spike or custom; optional 6-axis force sensor **[Sheet]** | Illustrative |
| Top sensor module | Carry sensors | Optional RGB-D camera and IMU on a height-adjustable mount (cross-section only) **[Sheet]** | Optional (D6) |
| Outboard offset | Reach the 520 mm overall width | For a 2-DOF module the leg plane would sit outboard of the body side; for a 3-DOF module the foot sits outboard through the abduction geometry **[Assumed]** | TBD |

## 3. DOF and Joint Arrangement

| Joint / mechanism | Count | DOF | Motion / range | Notes |
|---|---:|---:|---|---|
| Hip abduction/adduction | 4 (3-DOF modules only) | 4 | Abduction; range TBD | Configurable |
| Hip / thigh pitch | 4 | 4 | Flexion / extension; range TBD | Baseline |
| Knee | 4 | 4 | Flexion / extension; range TBD | Baseline |
| Foot pad | 4 | 0 | Passive | Optional force sensor |
| **Total** | 8 or 12 actuators | **8 or 12 DOF** | | D1 resolved: both module types shown |

Axis directions are taken from sheet labels. With 2-DOF modules all legs move in parallel vertical planes and the body cannot be stepped or shifted sideways; the abduction joint of the 3-DOF module removes this limit.

## 4. Interfaces and Packaging

- **Kritva Edge reservation:** In the body **[Sheet]** (Edge only, D4 resolved); dimensions TBD; fit not assessed.
- **Power distribution:** 24 V in with 5 V and 12 V rails **[Sheet]**. 24 V is a concept-level indication, not a confirmed interface. A battery space is mentioned on the concept sheet but no battery is drawn on the cross-section; capacity, placement, protection and charging TBD.
- **Sensors and mounting:** Optional top module with RGB-D camera and IMU, USB / MIPI interface **[Sheet]**; sensor selection TBD.
- **Actuator/controller interfaces:** Motor driver stack for four legs **[Sheet]**, which must handle 8 or 12 drivers; driver selection TBD; whether S/M/L modules integrate drivers UNKNOWN.
- **EtherCAT-related provisions:** Not shown on either sheet. TBD.
- **Leg-module interface:** Torque path, locating features, connector for power and signal, and the swap between module types are not defined. An interface that must carry the abduction reaction of a 3-DOF module but also accept a 2-DOF module is a design question. TBD.
- **Cable routing and service access:** Cables pass through the hip, thigh and lower-leg links and body channels **[Sheet]**. A connector at each hip must survive repeated mating and hip loads. Service access and module swap procedure not shown. TBD.
- **Cooling:** Not drawn; thermal design UNKNOWN. **Emergency stop:** Not shown. TBD.

## 5. Architecture Assumptions and Risks

**Assumptions [Assumed]**
- Thigh 160 mm and shank 180 mm; knee pointing backward; hip height 260 mm standing; hips at ±130 mm × ±150 mm.
- Nominal feet at ±250 mm × ±240 mm; abduction axis at the body side, giving a 120 mm lateral arm to the foot.
- Interface pattern 50 mm × 50 mm for the 4 × M5 holes.
- Baseline for analysis is 12 DOF (as the printed weight states), with 8 DOF shown alongside; top sensor module and foot force sensors excluded until the owner decides.

**Unknowns:** interface definition (D6); weight and payload targets; link lengths; joint ranges; battery capacity and placement; cooling; S/M/L mapping; baseline module type.

**Architecture risks**
1. The modular claim rests on an undefined interface (mounting, connector, torque path, swap).
2. Each hip interface adds mass, tolerance and stiffness loss; two module types double the qualification effort.
3. Actuators dominate the mass (about 44% for 12 DOF) and torque and mass depend on each other.
4. The 120 mm lateral foot arm loads the abduction joint heavily; the stance width is a trade between size and torque.
5. Body packaging of Kritva Edge, up to 12 drivers, battery and cooling in 420 × 260 × 250 mm is not checked.
6. Power-off collapse, falls and no emergency stop shown.
7. Printed weight and payload targets have no stated basis.

**Alternatives considered:** only printed options are recorded: aluminium or carbon chassis; CNC or printed links; harmonic or planetary gearbox; rubber, TPU, spike or custom feet; force sensor; fixed or height-adjustable sensor module; 2-DOF or 3-DOF module. None is selected.

## 6. References and Evidence

| Ref | Item | Evidence type |
|---|---|---|
| R1 | `docs/images/KMECH-CONCEPT-QR-05.png` | C (concept artwork, L0) |
| R2 | `docs/images/KMECH-CROSS-SECTION-QR-05.png` | C (concept artwork, L0) |
| R3 | `docs/images/ARTWORK_MANIFEST.json` (concept REVIEWED, cross-section REVIEWED_WITH_ISSUES; not design approval) | Record |
| R4 | `README.md` v0.3.0 | Summary of R1, R2 |
| R5 | `ACTUATOR_ANALYSIS.md`, `MASS_BUDGET.md`, `MECHANICAL_ANALYSIS.md` | C (paper calculations) |

Planned sketches in `sketches/`: leg-module interface; kinematics of both module types; body layout; connector and cable path.

## 7. HOLD D-003

Architecture documentation and conceptual sketches only. CAD, final BOM, quotations, procurement, fabrication, assembly and physical testing remain NOT STARTED and require explicit owner decision. This template does not authorize implementation.
