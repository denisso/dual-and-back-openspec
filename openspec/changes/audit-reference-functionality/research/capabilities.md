# Capability Registry

Updated capability registry derived from the corrected audit of the reference
application at `../dual-and-back-stitch/src/`. This document is the canonical
list of capabilities for the Dual N-Back clone project.

See the workspace root `openspec/capabilities.md` for the full per-capability
definitions. This file provides the registry summary and cross-references.

---

## Product Capabilities (14)

| ID | Name | Purpose (short) | Spec | Coverage |
|---|---|---|---|---|
| CAP-002 | Domain Model | Types, constants, defaults, storage keys | `domain-model` (existing) | Covered (10/10 verified; 13 source entities not yet in spec) |
| CAP-003 | Sequence Generation | Pseudo-random N-Back sequence with 28% match rate | `sequence-generation` (planned) | Missing |
| CAP-004 | Game Lifecycle | Four-phase state machine; start/stop/finish orchestration | `game-lifecycle` (planned) | Missing |
| CAP-005 | Trial Scheduling | Recursive setTimeout chain; 45% active, eval at interval-240, 240ms gap | `trial-scheduling` (planned) | Missing |
| CAP-006 | Stimulus Presentation | 3×3 grid, cell lighting, feedback flash, visual-hints ring, phase hint text | `stimulus-presentation` (planned) | Incomplete (type + duration only) |
| CAP-007 | Response Evaluation | Hit/miss/false-alarm classification per channel; double-press prevention; audio gating | `response-evaluation` (planned) | Incomplete (formula text only) |
| CAP-008 | Accuracy Calculation | Integer percentage formula; div-by-zero → 100 | `accuracy-calculation` (planned) | Incomplete (formula text only) |
| CAP-009 | Block Clear and Best N | 80% threshold (sound conditional on audio); bestN update and persistence | `block-clear` (planned) | Incomplete (3 reqs verified; audio-conditional, bestN update, level meter missing) |
| CAP-010 | Settings Persistence | localStorage load/save, per-field validation, auto-save on change | `settings-persistence` (planned) | Incomplete (defaults/merge verified; validation rules, auto-save, error handling missing) |
| CAP-011 | Audio Engine | Web Speech API letter cues, voice selection, cancel | `audio-engine` (planned) | Missing |
| CAP-012 | Keyboard Input | A/L/Escape keys, modifier suppression | `keyboard-input` (planned) | Missing |
| CAP-015 | Game Controls | Level/speed selectors, trial counter, response buttons, Start/Stop/Next | `game-controls` (planned) | Missing |
| CAP-016 | Settings Panel | Settings drawer UI (toggles, letter set, voice, session length) | `settings-panel` (planned) | Missing |
| CAP-017 | Progress Display | Post-block accuracy summary, level meter, totals | `progress-display` (planned) | Missing |

## Technical Capabilities (2)

| ID | Name | Purpose (short) | Spec | Coverage |
|---|---|---|---|---|
| TC-001 | Application Bootstrap | Vite + Tailwind + asset copy + fonts + HMR gate | `app-bootstrap` (spec created by `add-app-bootstrap` change) | Covered (8 reqs) |
| TC-002 | Dependency Inventory | Declared dependencies and usage status | Not spec-tracked | Not applicable |

## Reclassification notes

- **CAP-001** (Application Bootstrap) → reclassified as **TC-001**. It is
  build/dev-server infrastructure, not user-facing functionality.
- **CAP-014** (Unused Dependencies) → reclassified as **TC-002**. A list of
  libraries is not a functional capability. Recorded for traceability and
  future-use tracking only.
- **CAP-013** (UI Components) → removed as a single capability. The five
  presentational components are distributed across four product capabilities
  by functional responsibility:
  - StimulusGrid → CAP-006 (Stimulus Presentation)
  - Header (level/speed selectors, trial counter, settings gear) → CAP-015
    (Game Controls)
  - ActionBar (Position/Sound/Start buttons) → CAP-015 (Game Controls)
  - SettingsDrawer → CAP-016 (Settings Panel)
  - ProgressPanel → CAP-017 (Progress Display)
- Coverage summary count corrected: 14 product + 2 technical = 16 entries
  total. Previous revision stated "14 total" with internally inconsistent
  partial-coverage counts ("Partially covered: 3" but listed 5 capabilities;
  "No spec coverage: 9" but arithmetic yields 8).

## Specification coverage status values

The following status values are used consistently across all deliverables:

| Status | Meaning |
|---|---|
| **Covered** | Every requirement in the existing spec is verified against reference source. |
| **Incomplete** | The existing spec covers some concepts but not all implementation details; additional requirements are needed. |
| **Missing** | No specification exists for this capability. |
| **Not applicable** | The entry is not a specification target (e.g., dependency inventory). |

## Traceability

Every capability traces to:
- Reference source files in `../dual-and-back-stitch/src/` (see root
  `openspec/capabilities.md` for exact line references).
- Research documents in this directory.
- Existing or planned OpenSpec specifications.