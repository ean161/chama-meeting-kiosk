# Savings group check (kiosk mode)

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Policy reference](#policy-reference)
- [Build and run](#build-and-run)
- [See also](#see-also)

## Overview

A full-screen kiosk for the meeting hall that resets itself after every member and has an operator fallback.

`KioskController` is a small state machine (attract, capturing, result, back to attract) driven by timers. The activity takes a still with CameraX `ImageCapture`, runs identify on the engine worker, and a long press opens an operator PIN prompt for the manual path.

## Architecture

```
  ATTRACT --tap--> CAPTURING --still--> identify --> RESULT --4s--> ATTRACT
                                                     |
                                  too many fails --> operator PIN
```

Files:

- `App.kt`
- `FaceSdk.kt`
- `KioskController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

## Policy reference

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same member |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 12 | seconds before the same member can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

## Build and run

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Use a physical device; liveness needs a real camera. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## See also

- Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
- Part of a bigger KYC flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
