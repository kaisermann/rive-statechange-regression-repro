# Rive `onStateChange` regression repro

Minimal browser repro for a behavior change between `@rive-app/canvas@2.26.4` and `@rive-app/canvas@2.26.5`.

## What it shows

The same Rive file and same JS flow behave differently:

1. Create `new rive.Rive({ artboard: 'MyArtboard', stateMachines: 'StateMachine', autoplay: false, onStateChange })`.
2. In `onLoad`, call `play('StateMachine')`.
3. When `LoopingAnimation` is reported, fire the `MyTrig` input.
4. When `PingPongAnimation` is reported, set the `MyBool` input.
5. Observe whether the later `exit` statechange is reported.

Observed:

- `2.26.4` emits `['LoopingAnimation']`, `['PingPongAnimation']`, then `['exit']`.
- `2.26.5` emits no state changes after `play('StateMachine')`.

The `.riv` file is the public state-machine fixture from `rive-app/rive-wasm`'s JS runtime tests, converted from `js/test/assets/bytes.ts` into `state-machine-test.riv` so this repo has no build step.

## Run locally

```sh
python3 -m http.server 4179
open http://localhost:4179
```

Or serve the folder with any static web server.

## Why this matters

Apps that set up a state machine with `autoplay: false`, call `play()` after load, and wait for `onStateChange` can stop receiving state changes after upgrading past `@rive-app/canvas@2.26.4`.

The likely upstream behavior change is in `rive-wasm` 2.26.5, which added an initial `advanceAndApply(0)` for state machines created with `playing === false`.
