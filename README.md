# Rive `onStateChange` behavior difference

Minimal browser repro for a behavior change between `@rive-app/canvas@2.26.4` and `@rive-app/canvas@2.26.5`.

This repo is intentionally neutral: the behavior changed, but `2.26.5` may be the more internally consistent behavior.

## What it shows

The same Rive file and same JS flow behave differently:

1. Create `new rive.Rive({ artboard: 'MyArtboard', stateMachines: 'StateMachine', autoplay: false, onStateChange })`.
2. In `onLoad`, call `play('StateMachine')`.
3. In the `onStateChange` callback, drive the next input.
4. Observe whether the first post-`play()` statechange is reported.

Observed:

- `2.26.4` emits `['LoopingAnimation']`, `['PingPongAnimation']`, then `['exit']`.
- `2.26.5` emits no statechange immediately after `play('StateMachine')`.

If the later inputs are driven by timers instead of chained from the first `onStateChange`, `2.26.5` still reports later transitions. So this is not “all statechange callbacks are broken.” The difference is specifically that `2.26.5` no longer reports the initial active state when a paused state machine is later played.

The `.riv` file is the public state-machine fixture from `rive-app/rive-wasm`'s JS runtime tests, converted from `js/test/assets/bytes.ts` into `state-machine-test.riv` so this repo has no build step.

## Run locally

```sh
python3 -m http.server 4179
open http://localhost:4179
```

Or serve the folder with any static web server.

## Why this matters

Apps that set up a state machine with `autoplay: false`, call `play()` after load, and use the first `onStateChange` as the next-step trigger can stall after upgrading past `@rive-app/canvas@2.26.4`.

The likely upstream cause is in `rive-wasm` 2.26.5, which added an initial `advanceAndApply(0)` for state machines created with `playing === false`. That may mean the initial state is applied at construction time instead of being reported later when `play()` is called.
