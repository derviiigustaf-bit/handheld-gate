# handheld-gate — camera gate for pickers

_Working notes for a small project. Work in progress. Things move around between releases._

## Where it is at

Watches the live camera at the shared terminal and reports one decision per picker per cooldown window. The use case I had in mind: workers start a shift on a shared handheld by showing their face rather than typing a badge number.

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

## What I learned

- Frames are dropped on purpose: one engine call at a time, with a minimum gap, or the phone gets hot.
- Keep the camera at face height. Looking down at a tablet on a wall gives poor templates.
- The analyzer closes every `ImageProxy`. If you add code that holds one, close it or the preview freezes.
- Gloves, helmets and hi-vis hoods are normal. Test with the real PPE before you pick a threshold.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.78 match, 0.50 liveness) are a first guess, not a measurement.

## Next

- [x] Continuous camera stream with a throttled analyzer
- [ ] Hold-to-confirm to avoid walk-by triggers
- [ ] Sound and vibration feedback
- [ ] Per-person cooldown persisted across restarts
- [ ] Door relay output over HTTP

## Running it

- **SDK:** Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- **Licence:** Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- **Try it:** Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## See also

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
