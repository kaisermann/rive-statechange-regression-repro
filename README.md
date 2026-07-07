# Rive `onStateChange` regression repro

Minimal browser repro for a behavior change between `@rive-app/canvas@2.26.4` and `@rive-app/canvas@2.26.5`.

## What it shows

The same Rive file and same JS flow behave differently:

1. Create `new rive.Rive({ stateMachines: 'State Machine 1', autoplay: false, onStateChange })`.
2. In `onLoad`, set the `reverse` state machine input.
3. Call `play('State Machine 1')`.
4. Observe `onStateChange` payloads.

Observed:

- `2.26.4` emits `['exit']`.
- `2.26.5` does not emit `['exit']`.

The Rive file is loaded from a public Spoke asset URL so this repo stays tiny and has no build step.

## Run locally

```sh
python3 -m http.server 4179
open http://localhost:4179
```

Or serve the folder with any static web server.

## Why this matters

Apps that wait for the state machine's `exit` statechange before unblocking UI or navigation can stay stuck after upgrading past `@rive-app/canvas@2.26.4`.

The likely upstream behavior change is in `rive-wasm` 2.26.5, which added an initial `advanceAndApply(0)` for state machines created with `playing === false`.
