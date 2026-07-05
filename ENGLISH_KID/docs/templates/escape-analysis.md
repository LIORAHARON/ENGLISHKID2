<!-- TEMPLATE: Escape Analysis (MAI-5, DOC-FLOW §Maintenance). Due ≤ 72h after a
     production defect is confirmed. Blameless: the question is which GATE failed,
     never which person/session failed. -->

# Escape Analysis — <defect, one line>

| Field | Value |
|---|---|
| Defect ID / date found | |
| Severity / zero-defect class? | |
| Releases affected | |
| Child impact (honest) | |

## 1. What happened
<!-- Symptom as a child/parent experienced it; technical mechanism underneath. -->

## 2. Timeline
<!-- Introduced (commit/PR) → shipped (release) → detected (how?) → mitigated. -->

## 3. Which gate should have caught it
<!-- Name the specific gate (G0–G7) and the specific checklist line / rule / test that
     should have fired but didn't exist or didn't run. This section is the whole point. -->

## 4. Root cause (5-whys, condensed)
<!-- Keep asking why until you reach a process/rule gap, not a person. -->

## 5. Corrective actions (the system learns)
| Action | Type (rule / test / checklist / tooling) | Link (amendment PR / test / DEBT-###) | Status |
|---|---|---|---|
| | | | |

## 6. Class extinction check
<!-- Why this *class* of defect (not just this instance) can no longer escape.
     If it still can, say so and open the debt entry (DEBT-010). -->
