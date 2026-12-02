# QR-05 — Requirements

| Property | Value |
|---|---|
| Document ID | KMECH-REQ-QR-05 |
| Repository | `KritvaOS/kritva-mechanical` |
| Document Type | Concept Requirements |
| Status | PROPOSED |
| Owner | Dinesh |
| Assigned Intern | INTERN-02 |
| Version | 0.2.0 |
| Last Updated | 2026-11-25 |
| Authority | Proposed concept requirements; subject to owner review |
| Related Documents | `README.md`, `ARCHITECTURE.md`, `MECHANICAL_ANALYSIS.md`, `ACTUATOR_ANALYSIS.md`, `MASS_BUDGET.md`, `feasibility/REQUIREMENTS_REGISTER.md` |

These are **proposed** concept requirements drafted from the QR-05 artwork and the preliminary paper work. None is approved. Printed values are CONCEPT_TARGET (not requirements); unresolved values stay `UNKNOWN` or `TBD`.

## 1. Scope

Concept ID/name: QR-05 — Modular Quadruped

Intended application and demonstration objective: Modular quadruped platform for research and development and Kritva platform demonstration, studying modularity, maintenance and upgrade paths on indoor and outdoor flat terrain (concept sheet).

## 2. Requirements Register

Priority is the intern's proposal. Evidence type C = paper calculation, comparison or sketch.

| ID | Requirement | Source | Priority | Verification method | Evidence type | Status | Notes |
|---|---|---|---|---|---|---|---|
| CREQ-001 | The concept shall be a quadruped with a central body and four interchangeable leg modules on common mounting interfaces. | Both sheets; `README.md` | High | Review | C | PROPOSED | |
| CREQ-002 | Each leg module shall be either 2 DOF (hip pitch, knee) or 3 DOF (adds hip abduction), giving 8 or 12 actuators. | Both sheets; D1 resolved | High | Review | C | PROPOSED | Which module is the baseline is an owner decision. |
| CREQ-003 | The leg-module interface (mounting pattern, torque path, connector, locating features and 2-DOF/3-DOF swap) shall be defined at concept level and its mass and stiffness cost estimated. | Cross-section (indicative only); D6 | High | Sketch / calculation | C | PROPOSED | Interface not dimensioned on the concept sheet. |
| CREQ-004 | Feet shall be interchangeable (rubber or TPU pad, spike or custom), with an optional 6-axis force sensor; the owner shall decide the baseline. | Both sheets | Low | Review | C | PROPOSED | |
| CREQ-005 | An optional height-adjustable top sensor module (RGB-D camera and IMU) shall be possible; keeping it shall be an owner decision. | Both sheets; D6 | Medium | Review | C | PROPOSED | Height adjustment on the cross-section only. |
| CREQ-006 | The study shall assess the concept against the printed size (body 420 × 260 × 250 mm; overall 560 × 520 mm) and show how each module type gives the overall width. | Both sheets (CONCEPT_TARGET) | Medium | Review / calculation | C | PROPOSED | Overall length on the concept sheet only. |
| CREQ-007 | The study shall assess the printed weight and payload targets per the owner's resolved values, and state the payload mount position. | Concept sheet (CONCEPT_TARGET) | High | Calculation | C | PROPOSED | Weight and payload UNKNOWN. |
| CREQ-008 | The study shall define the kinematics, joint ranges, foot workspace and stride for both module types. | `MECHANICAL_ANALYSIS.md` §5 | High | Sketch / calculation | C | PROPOSED | Link lengths not printed. |
| CREQ-009 | Each joint's torque, speed and range shall be derived independently for each module type and compared with S/M/L data once supplied. The elbow reference values shall not be copied. | `ACTUATOR_ANALYSIS.md` | High | Calculation | C | PROPOSED | S/M/L mapping not started. |
| CREQ-010 | Static stability shall be assessed for standing and a crawl gait with each module type, including side-stepping and turning ability. | `MECHANICAL_ANALYSIS.md` §5 | High | Calculation | C | PROPOSED | Dynamic gaits not assessed. |
| CREQ-011 | The study shall provide a mass estimate by subsystem for 8 and 12 actuators, kept separate from the printed 4 – 6 kg. | `MASS_BUDGET.md` | Medium | Calculation | C | PROPOSED | |
| CREQ-012 | The power direction shall be 24 V DC (investigation only) with 5 V and 12 V rails; battery capacity, placement, protection and charging are TBD, and runtime shall be estimated on paper. | Both sheets | High | Calculation | C | PROPOSED | No battery drawn. |
| CREQ-013 | The body shall be assessed for housing Kritva Edge, 8 or 12 drivers, the power board and the battery, with cooling considered. | Cross-section sheet | High | Sketch / review | C | PROPOSED | Cooling UNKNOWN. |
| CREQ-014 | Cable and connector paths through the hip interface, thigh and shank shall be listed, with repeated-mating and bend concerns. | Cross-section sheet; `README.md` §8 | Medium | Sketch / review | C | PROPOSED | |
| CREQ-015 | Safety hazards (falls, collapse on power loss, pinch at joints and the module interface, battery, emergency stop) shall be identified as open items; no safeguard is selected. | `MECHANICAL_ANALYSIS.md` §6 | High | Review | C | PROPOSED | No emergency stop shown. |
| CREQ-016 | Work shall remain paper-based under HOLD D-003. | HOLD D-003 | High | Review | C | PROPOSED | Constraint on the study. |

## 3. Assumptions and Constraints

- Payload: UNKNOWN (printed 0.5 – 1.0 kg, CONCEPT_TARGET)
- Reach: not applicable as arm reach; leg workspace TBD
- Target mass: UNKNOWN (printed 4 – 6 kg est. with 12 DOF, CONCEPT_TARGET)
- Joint torque and speed: TBD (estimates exist in `ACTUATOR_ANALYSIS.md`, not requirements)
- Power direction: 24V DC investigation only
- Actuator direction: BLDC/PMSM, S/M/L; compatibility TBD
- Other constraints: interface is indicative only; flat indoor and outdoor terrain; runtime UNKNOWN; evidence type C only; the elbow reference of 24 V, 10 N·m continuous and 20 N·m peak is not a universal specification.

## 4. Requirement Traceability

`FREQ-xxx` and `U-xxx` IDs are TBD because `feasibility/REQUIREMENTS_REGISTER.md` was not available for this draft.

| Requirement | Related FREQ / open item | Concept-specific evidence |
|---|---|---|
| CREQ-001, -002, -004 | FREQ-TBD; D1 resolved | `ARCHITECTURE.md` §2, §3 |
| CREQ-003, -005 | FREQ-TBD; D6 open | `MECHANICAL_ANALYSIS.md` §2; CALC-QR05-03 |
| CREQ-006 | FREQ-TBD | `ARCHITECTURE.md` §1 |
| CREQ-007, -011 | FREQ-TBD; U-TBD (payload, weight) | CALC-QR05-02 |
| CREQ-008, -010 | FREQ-TBD | CALC-QR05-03 |
| CREQ-009 | FREQ-TBD | CALC-QR05-01 |
| CREQ-012, -013, -014 | FREQ-TBD; U-TBD (battery) | `ARCHITECTURE.md` §4 |
| CREQ-015, -016 | FREQ-TBD; HOLD D-003 | `MECHANICAL_ANALYSIS.md` §6 |

CALC-QR05-01, -02 and -03 are referenced and still to be filed in `calculations/`.

## 5. Open Requirements

| Item | Missing information | Dependency / action |
|---|---|---|
| Weight and payload targets | UNKNOWN | Owner decision |
| Module interface definition (D6) | OPEN: pattern, connector, torque path, swap | Owner decision; sketch (CREQ-003) |
| Baseline module type and feet options | TBD | Owner decision |
| Leg link lengths, hip height, joint ranges | TBD | Owner input or confirmation of intern proposal |
| Joint S/M/L mapping | BLOCKED: no `kritva-actuator` data | Owner to supply |
| Battery capacity, placement, protection, charging | TBD | Owner decision |
| Gait, turning and terrain expectations | TBD | Owner decision |
| Cooling, interface list, EtherCAT | UNKNOWN / TBD | `INTERFACES.md`; owner data |
| Safety requirements | TBD | Owner decision |

## 6. HOLD D-003

Requirements definition and paper analysis only. CAD, final BOM, quotations, procurement, fabrication, assembly and physical testing remain NOT STARTED and require explicit owner decision. This template does not authorize implementation.
