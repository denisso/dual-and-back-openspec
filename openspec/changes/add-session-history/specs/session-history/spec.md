# Spec Delta

## Purpose

Records completed Dual N-Back training blocks, persists them across browser sessions, and exposes history plus aggregate statistics so users can review their progress over time.

## ADDED Requirements

### Requirement: Completed blocks are recorded
The system SHALL append a session record to persistent storage each time a block finishes (after the progress panel is shown).

#### Scenario: Normal block completion
- **WHEN** a block completes after the configured number of trials
- **THEN** a session record containing timestamp, N-level, session length, stimulus speed, position accuracy, and sound accuracy is appended to the history store

#### Scenario: Block aborted before completion
- **WHEN** the user stops a block before all trials are finished
- **THEN** no session record is appended

### Requirement: History survives page reload
The system SHALL persist session history in localStorage under a dedicated key separate from settings and best-N.

#### Scenario: Reload after several blocks
- **GIVEN** the user has completed three blocks
- **WHEN** the page is reloaded
- **THEN** the history panel still shows all three past sessions

#### Scenario: Fresh install
- **WHEN** the page is loaded for the first time
- **THEN** the history store is an empty array

### Requirement: History panel displays past sessions
The system SHALL show a scrollable list of past sessions in reverse-chronological order (newest first).

#### Scenario: Open history panel
- **GIVEN** the user has completed at least one block
- **WHEN** the user opens the History panel
- **THEN** each past session is displayed with its date, N-level, session length, and per-channel accuracy

### Requirement: Aggregate statistics are computed
The system SHALL compute and expose aggregate statistics: best accuracy per N-level and a trend of recent-session accuracy.

#### Scenario: Best accuracy per level
- **GIVEN** the user has completed blocks at N-levels 1, 2, and 3
- **WHEN** the statistics view is rendered
- **THEN** the best position and sound accuracy for each N-level is shown

#### Scenario: No history
- **WHEN** the statistics view is rendered with an empty history
- **THEN** the view shows a "no data" placeholder instead of numbers

### Requirement: History can be cleared
The system SHALL provide a "Clear history" action that removes all stored session records.

#### Scenario: Clear history
- **GIVEN** the user has at least one recorded session
- **WHEN** the user activates "Clear history" in the settings drawer
- **THEN** the history store is emptied and the history panel shows an empty state

#### Scenario: Clear history is irreversible
- **WHEN** the user confirms the clear action
- **THEN** the records are permanently removed and cannot be recovered
