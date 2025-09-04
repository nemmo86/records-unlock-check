# records-unlock-check — step-up check for patients

Asks a patient for a face check only when a risk rule fires, so most sessions are never interrupted.

## Decisions

**Everything runs on the device.** Reception captures a patient's face and the record opens on a match instead of a name search. A phone at the front desk should keep working when the network does not, and biometric images should not travel for a simple check.

**Liveness before the match.** A spoof should never get a similarity score to argue about.

**One thing per project.** `RiskRules.needsFace` looks at the event (amount, new device, unusual hour, location jump). If it fires, the `StepUpViewModel` moves to `NeedFace`, runs identify with liveness, and only clears the session when the face matches the account that is signed in.

**Thresholds live in one file.** `Policy.kt`, because the right numbers depend on your cameras: 0.82 for matching and 0.55 for liveness are where I started.

**Masks and bandages happen in clinics. Keep a manual lookup path, and do not treat a failed match as a reason to turn someone away.**

## Setup

- [ ] The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- [ ] You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- [ ] Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- [ ] Deploy to a phone, not an emulator.
- [ ] Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Credit and related

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
