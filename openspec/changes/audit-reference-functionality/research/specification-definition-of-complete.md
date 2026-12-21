# Specification Definition of Complete

A single standard for determining when an OpenSpec specification is
complete. Applies to every specification listed in the specification
catalog.

Two distinct concepts are defined. They are not interchangeable.

---

## 1. Specification Completeness

**Definition**: The specification fully describes the behaviour within its
responsibility boundaries. A complete spec leaves no behavioural question
unanswered for its scope.

A specification is **complete** when all of the following 12 conditions
hold:

### 1.1 All Reference scenarios are accounted for

Every user-facing or system behaviour in the reference application that
falls within the spec's capability boundaries is described. No scenario
from `research/user-flows.md` or `research/behavior-catalog.md` that
belongs to this spec is omitted.

**Check**: For each row in the capability-specification matrix assigned to
this spec, the corresponding behaviour catalog entries are all present.

### 1.2 Normal behaviour is described

The expected, happy-path behaviour is specified for every requirement.
Inputs, processing, and outputs are stated.

**Check**: Every requirement has at least one "WHEN/THEN" scenario
describing the normal case.

### 1.3 Boundary cases are described

Edge conditions at the limits of the input domain are specified. Examples:
first-N trials cannot match; interval=1500 (shortest); sessionLength=60
(maximum); nLevel=4 (maximum); posPct exactly 80 (threshold boundary);
bestClearedN=4 and nLevel=4 (no update).

**Check**: The spec's "Boundary cases" section lists at least the cases
enumerated in the specification catalog entry. No listed case is left
without a specified outcome.

### 1.4 State transitions are described (if applicable)

If the capability owns state, every legal transition is specified and
illegal transitions are explicitly excluded. The four-phase game lifecycle
is the primary example: all 6 legal transitions are specified; the
illegal idle→stopped transition is explicitly excluded.

**Check**: For `game-lifecycle` spec: transition table has exactly 6 legal
transitions + 1 explicit exclusion. For other specs: if state is owned,
transitions are enumerated; if no state is owned, this criterion is N/A.

### 1.5 Inputs and outputs are described

Every operation states its inputs (types, constraints, valid ranges) and
its outputs (type, value, side effects). Pure functions state the return
value and its type.

**Check**: Each requirement either states input/output types or references
the `domain-model` spec for the type definition.

### 1.6 Errors and non-performance conditions are described

Conditions under which an operation does not execute, returns early, or
fails silently are specified. Examples: try/catch on localStorage (errors
silently ignored); `runningRef` guard (press outside running → ignored);
double-press ref guard (second press → ignored); no speechSynthesis →
no-op; corrupted JSON → defaults.

**Check**: Every early-return or error path in the reference source that
belongs to this spec's scope has a specified outcome.

### 1.7 Temporal characteristics are described (if they affect observable behaviour)

Timing values that change what the user sees or hears are specified with
exact numbers. Examples: 45% active cell duration; eval at interval-240;
240ms gap to next trial; 220ms feedback clear; speech rate 1.05; pitch
0.78/1.18.

**Check**: Every numeric timing constant in the reference source that
belongs to this spec is stated with its exact value and unit.

### 1.8 Interaction with other subsystems is described

The spec states what it consumes from and produces for other capabilities.
It does not redefine the other subsystem's behaviour — it references the
owning spec.

**Check**: The spec's "Dependencies" section lists every other spec it
consumes from. For each dependency, the consumed concept is named (e.g.,
"GamePhase values from domain-model" not "see domain-model").

### 1.9 Requirements are verifiable and unambiguous

Every requirement uses "SHALL" for mandatory behaviour. No vague terms
("should", "appropriate", "reasonable"). Every numeric value is exact. No
requirement can be read two ways.

**Check**: No "should" or "appropriate" in requirement text. Every number
has a unit. Every boolean condition is stated as a predicate, not prose.

### 1.10 Every requirement has a reference-source trace

Each requirement cites the specific file and line range in the reference
project that confirms the behaviour. If a behaviour cannot be traced, it
is either (a) not in the reference and must not be in the spec, or (b) a
gap that must be recorded in `audit-issues.md`.

**Check**: Every requirement has a "Reference sources" entry with file path
and line numbers. No requirement cites "assumed" or "inferred".

### 1.11 No contradictions with other specifications

No two specs state different values for the same constant, different
transition tables for the same state machine, or different formulas for
the same calculation. Cross-spec consistency is verified in Phase 5 of the
roadmap.

**Check**: For every numeric constant and state transition, all specs that
mention it agree. The authoritative owner is the spec listed in the
capability-specification matrix; other specs reference, not restate.

### 1.12 No duplication of requirements owned by another specification

A requirement appears in exactly one spec. If two capabilities share a
concept (e.g., 220ms feedback duration appears in CAP-006 stimulus
presentation and is also in domain-model req 8), the owning spec is
`domain-model` for the type/duration constant and `stimulus-presentation`
for the visual rendering contract. Neither redefines the other.

**Check**: No requirement text appears verbatim in two specs. Cross-
references use "see spec X" rather than restating.

---

## 2. Reference Verification

**Definition**: The process of confirming that the behaviour described in a
specification actually matches the reference application's observed
behaviour.

### 2.1 Distinction from specification completeness

A specification can be **complete** (all 12 conditions above satisfied)
without being **verified**. Completeness is about coverage of the spec
text. Verification is about fidelity of that text to the reference source.

| Aspect | Specification completeness | Reference verification |
|---|---|---|
| Question answered | "Does the spec describe all behaviours in its scope?" | "Does the spec's description match the reference app?" |
| Evidence | Internal: all sections present, all scenarios listed | External: each requirement checked against source file and line |
| Can be done without running the app? | Yes (textual review) | No (requires reading reference source) |
| Who performs | Spec author + reviewer | Any auditor with access to reference source |
| When | When spec is drafted | After spec is drafted, before implementation |

### 2.2 Verification procedure

For each requirement in a spec:

1. Locate the cited file and line range in the reference project.
2. Read the source code at that location.
3. Confirm the requirement's stated behaviour matches the code.
4. If the code shows different behaviour, update the requirement (not the
   code).
5. If the code does not exist at the cited location, mark the requirement
   as **unverified** and record in `audit-issues.md`.

### 2.3 Verification status values

| Status | Meaning |
|---|---|
| **Verified** | Requirement text matches reference source at the cited location. |
| **Unverified** | Requirement has no source citation, or the citation does not confirm the text. Not a correctness claim — a gap that must be resolved. |
| **Contradicted** | Requirement text conflicts with the reference source. The spec must be corrected. Recorded in `audit-issues.md`. |

### 2.4 Rule: presence of a spec is not verification

A specification existing for a capability does not mean the capability is
verified. The `domain-model` spec has 10 requirements all marked Verified
because each was checked against `types/game.ts` and `utils/nback.ts`.
Other specs will start as Unverified until their requirements are checked
line-by-line against the reference source.

The coverage status in `capabilities.md` uses the values Covered /
Incomplete / Missing / Not applicable. These describe **specification
coverage** (does a spec exist and how much does it cover), not
**verification** (does the spec match the source). A "Covered" capability
may still have unverified requirements.

---

## 3. Completeness review checklist

Used at Phase 5 of the roadmap (cross-spec consistency audit) and for
each spec when it is drafted.

- [ ] All rows in the capability-specification matrix for this spec have
      corresponding requirements.
- [ ] Every requirement has a WHEN/THEN scenario.
- [ ] Every boundary case from the catalog entry has a specified outcome.
- [ ] State transitions (if any) are enumerated; illegal transitions
      explicitly excluded.
- [ ] Every operation states inputs, outputs, and types.
- [ ] Every error/early-return path in scope has a specified outcome.
- [ ] Every timing constant has an exact value and unit.
- [ ] Dependencies are listed by name and consumed concept.
- [ ] No "should" / "appropriate" / vague terms in requirement text.
- [ ] Every requirement cites a reference file and line range.
- [ ] No requirement text duplicates another spec's requirement.
- [ ] No numeric constant or state transition contradicts another spec.
- [ ] Every requirement has been checked against the reference source
      (verification status is Verified or explicitly Unverified with an
      audit-issues entry).

A spec is **complete** when all 13 checklist items pass. It is **verified**
when item 13 shows all requirements as Verified.

---

## 4. Scope of this document

This definition applies to all 15 specifications in the catalog (1 existing
+ 14 planned). It does not apply to implementation tasks, which are out of
scope for this planning stage.