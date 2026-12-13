# Dual N-Back — Delivery Plan

## Capabilities (Game Features)
1. Round-core — the cycle: "stimulus → response → verification → pause"
2. N-level — the N parameter (comparing the current stimulus to the one N steps back)
3. Session-flow — a series consisting of a fixed number of trials, ending with the conclusion of the series
4. Score-feedback — scoring, results displayed after a series, and a threshold for increasing N
5. Settings-persist — saving N, volume, and speed settings to `localStorage`
6. Stats-history — session history and performance trends

## Sequence: 1 → 2 → 3 → 4 → 5 → 6
Each subsequent step consumes events or state from the previous one,
without modifying the internal implementation of any other component.

## Out of Scope for MVP
- Audio beyond a single tone (to be addressed in a separate update, 1b, following step 1)
- N values ​​greater than 3 during the initial launch
- Animations, particle effects, or "polishing" (visual flair)
- Server-side integration, user authentication, or data export for statistics
