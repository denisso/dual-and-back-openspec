# Proposal

## Why

The Dual N-Back app has a concrete data model (types, constants, localStorage
keys, defaults) that is undocumented in the OpenSpec specs. Without a written
domain-model spec, future changes have no contract to verify against.

## What Changes

- Add a new `domain-model` capability spec that documents the existing data
  entities, their types, default values, persistence keys, and merge behavior.
- No code changes. No behavior changes. Pure documentation of existing code.

## Capabilities

### New Capabilities
- `domain-model`: Describes the existing data model: GameSettings, NLevel,
  IntervalMs, SessionLength, LetterSetSize, VoiceType, GamePhase, TrialItem,
  ChannelStats, BlockStats, CellFeedback, localStorage keys, defaults, and
  partial-JSON merge behavior.

### Modified Capabilities
- (none)

## Impact

- `app/src/types/game.ts` and `app/src/utils/nback.ts` are the source of truth.
- No code is modified; the spec is a read-only contract.
