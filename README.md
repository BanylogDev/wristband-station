# wristband-station

A full-screen kiosk for the wristband tent that resets itself after every guest and has an operator fallback.

Work in progress. Things move around between releases.

## Run it

1. `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Plug in an arm64 phone and run the `app` configuration.
5. Tap the screen to start a check. Long-press anywhere to open the operator PIN prompt.

## Before you use this for real

- [ ] Get consent and write down how long you keep each guest's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Face paint, glitter and hats are the whole point of a festival. Be ready for a higher manual rate.

## Credits

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
