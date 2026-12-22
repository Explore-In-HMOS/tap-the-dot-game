# Tap The Dot Game

Reflex game for the round watch screen. "Start Game" shows a dot at a random point inside the circle; tapping it scores `4000 - reaction ms` points and moves it. Every 5 taps the time limit drops by 0.5 s (from 4 s, minimum 1 s); the game ends when the countdown runs out. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); `deviceTypes: ["phone", "tablet", "2in1", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, `@Observed`/`@ObjectLink` state |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | ArkUI only |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | Start screen, creates `Timer` and `GameState`, swaps in `GameComponent` |
| entry/src/main/ets/components/GameComponent.ets | Dot placement (LCG random, 466 px screen), scoring, difficulty ramp |
| entry/src/main/ets/services/TimerService.ets | `Timer`: 50 ms ticks, `refresh`, `formattedTime` |
| entry/src/main/ets/states/GameState.ets | `gameRunning`, `isGameOver` |
| entry/src/main/resources/base/media/dot.png | Dot image |

## Gotchas

- `moveDot` assumes a 466 px screen; other sizes place the dot off center.
- `isGameOver` is never set to true, so the "Game Over" text does not appear.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
