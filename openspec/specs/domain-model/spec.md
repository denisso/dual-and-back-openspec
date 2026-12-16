# domain-model Specification

## Purpose

Document the existing Dual N-Back data model: types, constants, defaults,
localStorage persistence, and partial-JSON merge behavior in the app.

## Requirements

### Requirement: GameSettings defaults
The system SHALL use these default values for GameSettings: audioEnabled true,
visualHints false, letterSetSize 5, voiceType female, sessionLength 20.

#### Scenario: Defaults applied on first launch
- **WHEN** no saved settings exist in localStorage
- **THEN** the system SHALL use audioEnabled true, visualHints false,
  letterSetSize 5, voiceType female, sessionLength 20

#### Scenario: Defaults returned on corrupt JSON
- **WHEN** localStorage contains invalid JSON for the settings key
- **THEN** the system SHALL return the full default GameSettings object

### Requirement: NLevel default
The system SHALL default NLevel to 2 on first launch.

#### Scenario: Default NLevel
- **WHEN** the app mounts with no prior level selection
- **THEN** NLevel SHALL be 2

### Requirement: IntervalMs default
The system SHALL default IntervalMs to 2000 on first launch.

#### Scenario: Default IntervalMs
- **WHEN** the app mounts with no prior interval selection
- **THEN** IntervalMs SHALL be 2000

### Requirement: bestClearedN default
The system SHALL default bestClearedN to 1 when no value is stored.

#### Scenario: Default bestClearedN
- **WHEN** localStorage has no best-N key
- **THEN** bestClearedN SHALL be 1

#### Scenario: bestClearedN on corrupt stored value
- **WHEN** the stored best-N value is not an integer between 1 and 4
- **THEN** bestClearedN SHALL be 1

### Requirement: Letter pools
The system SHALL use LETTERS_5 for letterSetSize 5 and LETTERS_9 for
letterSetSize 9, in the defined order.

#### Scenario: Five-letter pool
- **WHEN** letterSetSize is 5
- **THEN** the pool SHALL be A, B, C, G, K in that order

#### Scenario: Nine-letter pool
- **WHEN** letterSetSize is 9
- **THEN** the pool SHALL be A, B, C, G, K, L, M, R, T in that order

### Requirement: Partial settings merge
The system SHALL merge partially valid parsed JSON with defaults on a
per-field basis, keeping valid fields and replacing invalid ones.

#### Scenario: Valid field preserved
- **WHEN** parsed JSON has a valid boolean audioEnabled
- **THEN** the system SHALL keep that value, not replace with default

#### Scenario: Invalid field replaced
- **WHEN** parsed JSON has a non-boolean audioEnabled
- **THEN** the system SHALL use the default true

#### Scenario: letterSetSize only 9 is explicit
- **WHEN** parsed JSON has letterSetSize equal to 9
- **THEN** the system SHALL use 9

#### Scenario: letterSetSize any other value
- **WHEN** parsed JSON has letterSetSize not equal to 9
- **THEN** the system SHALL use 5

#### Scenario: voiceType only male is explicit
- **WHEN** parsed JSON has voiceType equal to male
- **THEN** the system SHALL use male

#### Scenario: voiceType any other value
- **WHEN** parsed JSON has voiceType not equal to male
- **THEN** the system SHALL use female

#### Scenario: sessionLength 40 or 60 explicit
- **WHEN** parsed JSON has sessionLength equal to 40 or 60
- **THEN** the system SHALL use that value

#### Scenario: sessionLength any other value
- **WHEN** parsed JSON has sessionLength not equal to 40 or 60
- **THEN** the system SHALL use 20

### Requirement: CellFeedback type
The system SHALL represent cell feedback as an object with index (number)
and kind (hit or miss).

#### Scenario: CellFeedback shape
- **WHEN** the system produces cell feedback
- **THEN** it SHALL have fields index and kind, where kind is hit or miss

### Requirement: Feedback duration
The system SHALL clear cell feedback after 220 milliseconds.

#### Scenario: Feedback timeout
- **WHEN** cell feedback is shown
- **THEN** the system SHALL clear it after 220 ms

### Requirement: Block-clear threshold
The system SHALL require 80 percent or higher accuracy on both channels to
clear a block. Accuracy is hits/(hits+misses+fa).

#### Scenario: Both channels meet threshold
- **WHEN** position accuracy is >= 80 and sound accuracy is >= 80
- **THEN** the system SHALL update bestClearedN if the current N is higher

#### Scenario: One channel below threshold
- **WHEN** either channel accuracy is below 80
- **THEN** the system SHALL NOT update bestClearedN

### Requirement: localStorage keys
The system SHALL use dualNBackSettings for settings and dualNBackBestN for
the best cleared N level.

#### Scenario: Settings key
- **WHEN** the system persists settings
- **THEN** it SHALL use the localStorage key dualNBackSettings

#### Scenario: Best-N key
- **WHEN** the system persists the best cleared N
- **THEN** it SHALL use the localStorage key dualNBackBestN
