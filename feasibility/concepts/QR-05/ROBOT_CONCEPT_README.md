# QR-05 — Modular Quadruped

| Property | Value |
|---|---|
| Document ID | KMECH-CONCEPT-QR-05 |
| Repository | `KritvaOS/kritva-mechanical` |
| Document Type | Concept Overview |
| Status | PROPOSED |
| Owner | Dinesh |
| Assigned Intern | INTERN-02 |
| Version | 0.4.0 |
| Last Updated | 2026-11-25 |
| Authority | Feasibility study; subject to owner review |
| Related Documents | `feasibility/STUDY_PLAN.md`, `REQUIREMENTS.md`, `ARCHITECTURE.md`, `MECHANICAL_ANALYSIS.md`, `ACTUATOR_ANALYSIS.md`, `MASS_BUDGET.md`, `COST_MODEL.md`, `OPEN_QUESTIONS.md`, `docs/images/ARTWORK_MANIFEST.json` |

This overview records the concept as printed on the two artwork sheets and the state of the preliminary paper work. Printed values are CONCEPT_TARGET (indicative, unapproved). Calculated values are ESTIMATES. Nothing here approves any value.

## 1. Concept Identification

- Concept ID: QR-05
- Concept name: Modular Quadruped
- Family: Legged
- Complexity: High (relative engineering category, not a validated assessment)
- Assigned intern: INTERN-02
- Assessment revision: Draft 1 (preliminary paper analysis, owner review pending)

## 2. Concept Summary

- **Intended configuration:** A compact central body with four interchangeable leg modules on common mounting interfaces. Each module is 2 DOF (hip pitch, knee) or 3 DOF (adds hip abduction), so the robot has 8 or 12 actuators. Rubber, spike or custom feet with an optional 6-axis force sensor, and an optional height-adjustable top sensor module (RGB-D camera and IMU). Sheets: `docs/images/KMECH-CONCEPT-QR-05.png`, `docs/images/KMECH-CROSS-SECTION-QR-05.png`.
- **Primary demonstration objective:** Kritva platform demonstration, and a study of modularity, maintenance and upgrade paths on indoor and outdoor flat terrain.
- **Key capabilities (as printed, CONCEPT_TARGET):** body 420 mm × 260 mm × 250 mm; overall 560 mm × 520 mm with leg extension; target weight 4 – 6 kg (est., with 12 DOF); target payload 0.5 – 1.0 kg (est.); 24 V DC with 5 V and 12 V rails.
- **Major assumptions:** Listed in `ACTUATOR_ANALYSIS.md` (A1 – A10), `MASS_BUDGET.md` (M1 – M12) and `MECHANICAL_ANALYSIS.md` (S1 – S8). Key ones: thigh 160 mm and shank 180 mm; hip height 260 mm; feet at ±250 mm × ±240 mm; hips at ±130 mm × ±150 mm; interface bolt pattern 50 mm × 50 mm; battery 6S 7.5 Ah (capacity and placement are not drawn).
- **Known limitations:** The module interface is only an "indicative concept" on the cross-section and is not dimensioned. Not to scale, not CAD. No joint ranges, link lengths, torque, speed, battery or sensor data are printed. No S/M/L mapping.

## 3. Folder Contents

Drafted (preliminary, PROPOSED): `REQUIREMENTS.md`, `ARCHITECTURE.md`, `MECHANICAL_ANALYSIS.md`, `ACTUATOR_ANALYSIS.md`, `MASS_BUDGET.md`, `COST_MODEL.md` (categories and scope only, no cost values), `OPEN_QUESTIONS.md`.

Not yet created: `INTERFACES.md`, `calculations/` (CALC-QR05-01, -02, -03 are referenced and still to be filed), `references/`, `reviews/`, `sketches/`. No `cad/` folder while HOLD D-003 is active.

## 4. Current Assessment

- Overall status: PROPOSED. Preliminary paper drafts exist; owner review pending.
- Requirements completeness: INCOMPLETE. Weight and payload remain UNKNOWN until the owner resolves them; the interface is undefined.
- Architecture assessment: Preliminary draft complete; interface, battery placement (not drawn) and cooling (not drawn) not yet assessed in detail.
- Engineering assessment (estimates):
  - Estimated mass about 10.4 kg for 12 DOF and about 8.5 kg for 8 DOF, against the printed 4 – 6 kg; the printed target is at or below the bottom of the estimate range (5.6 – 15.2 kg for 12 DOF).
  - Worst static joint loads (12 DOF, 11.4 kg with payload, two-foot support): knee about 7.5 N·m, hip abduction about 6.7 N·m, hip pitch about 3.3 N·m; about 15, 13 and 7 N·m with a 2× dynamic allowance.
  - The modular interface costs about 0.32 kg (about 3%) and some stiffness; bolt loads are small, so stiffness, fit and the connector are the real questions.
  - A crawl gait needs a body shift of about 42 mm with 2-DOF legs but about 30 mm with 3-DOF legs, which can shift sideways; only 3-DOF legs can side-step.
  - Static tipping angle about 45°; foot friction (about 27° at 0.5) limits slopes first.
- Actuator compatibility: NOT ASSESSED. No `kritva-actuator` data supplied.
- Cost assessment: Categories and scope listed only. No cost values estimated.
- Major risks: undefined interface (mounting, connector, torque path, swap); printed weight target versus estimated mass and actuator size; heavy lateral loading of the abduction joint; two module types to qualify; unknown battery and cooling; power-off collapse and falls.
- Evidence gaps: interface definition, S/M/L data, leg link lengths, joint ranges, battery capacity, thermal data, foot and ground data, interface list.

## 5. Checkpoint Progress

| Checkpoint | Status | Review reference |
|---|---|---|
| CP2 | TBD | `reviews/` |
| CP3 | TBD | `reviews/` |
| CP4 | TBD | `reviews/` |

## 6. Open Decisions

1. **D6 (OPEN):** whether the body mounting interface (4 × M5 holes, 2 × Ø5 mm dowels) and the height-adjustable sensor module, both on the cross-section only, are kept as indicative concept.
2. Payload (0.5 – 1.0 kg) and weight (4 – 6 kg) targets: UNKNOWN until the owner resolves them.
3. Which module type is the study baseline (2 DOF or 3 DOF) and whether foot force sensing is included: TBD.
4. Joint to S/M/L actuator mapping and `kritva-actuator` source data: BLOCKED.
5. Battery capacity and placement, cooling, joint ranges and link lengths: TBD.
6. Duplicated risk items 1 and 2 in the earlier README, and overall length (560 mm) printed on the concept sheet only: owner to confirm.

## 7. HOLD D-003

Paper feasibility work only. CAD, final BOM, quotations, procurement, fabrication, assembly and physical testing remain NOT STARTED and require explicit owner decision. This template does not authorize implementation.
