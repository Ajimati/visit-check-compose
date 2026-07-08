# visit-check-compose

A small Compose app that walks a participant through pick, check and result, with the state held in one ViewModel.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Recipes

### 1. Run it

- **SDK:** The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- **Licence:** Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- **Build:** Sync Gradle in Android Studio (JDK 17).
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.85 and liveness is 0.60. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own participant flow

Confirms the same participant attends each visit of a trial. Change the strings and the decision callback; the engine calls stay the same. Protocols forbid storing identifiable data you do not need. Store the result and the subject id, not the image.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
