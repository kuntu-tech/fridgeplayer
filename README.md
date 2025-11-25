# DatailPlayer

Production-ready Android application for NFC-triggered audio playback with NTAG424 DNA SDM URL handling.

## Features

- **NFC Support**: Full NDEF parsing with all entry paths (ACTION_NDEF_DISCOVERED, ACTION_TECH_DISCOVERED, ACTION_TAG_DISCOVERED)
- **Android App Links**: Auto-open app from HTTPS URLs
- **SDM Validation**: Backend validation of NTAG424 DNA SDM parameters
- **Audio Playback**: ExoPlayer-based audio player with auto-play
- **Modern Architecture**: MVVM with Hilt DI, Jetpack Compose, Kotlin Coroutines

## Architecture

- **Language**: Kotlin
- **UI**: Jetpack Compose
- **DI**: Hilt
- **Networking**: Retrofit + OkHttp + Moshi
- **Playback**: ExoPlayer (Media3)
- **Min SDK**: 21 (Android 5.0)
- **Target SDK**: 34 (Android 14)

## Project Structure

```
app/
├── data/
│   ├── ApiService.kt          # Retrofit API interface
│   └── SdmRepository.kt       # Repository layer
├── di/
│   └── NetworkModule.kt       # Hilt dependency injection
├── domain/
│   └── SdmResult.kt          # Domain models
├── nfc/
│   └── NfcParser.kt          # NFC NDEF parser
├── deeplink/
│   └── DeepLinkParser.kt     # App Links parser
├── ui/
│   ├── sdm/
│   │   ├── SdmHandlerActivity.kt
│   │   └── SdmHandlerViewModel.kt
│   └── player/
│       └── PlayerActivity.kt
├── MainActivity.kt
└── DatailPlayerApp.kt
```

## Setup

### 1. Build the Project

```bash
./gradlew clean assembleDebug
```

### 2. Install on Device

```bash
./gradlew installDebug
```

### 3. Configure App Links

#### Get SHA-256 Fingerprints

For debug keystore:
```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

For release keystore:
```bash
keytool -list -v -keystore /path/to/release.keystore -alias your-key-alias
```

#### Update assetlinks.json

Replace the placeholder fingerprints in `assetlinks.json` with your actual SHA-256 fingerprints.

#### Host assetlinks.json

Upload the file to:
```
https://player.datail.ai/.well-known/assetlinks.json
```

#### Verify App Links

```bash
adb shell pm verify-app-links --re-verify ai.datail.player
adb shell pm get-app-links ai.datail.player
```

## Testing

### Test NFC

1. Write an NDEF URI record to an NFC tag using NFC Tools app
2. URI format: `https://player.datail.ai/sdm?t=ABC123&c=DEF456&u=123456789`
3. Scan the tag with your device
4. App should launch and validate the SDM URL

### Test App Links

```bash
adb shell am start -a android.intent.action.VIEW \
  -d "https://player.datail.ai/sdm?t=test123&c=cmac456&u=uid789"
```

## Backend API

The app expects the following endpoint:

**Endpoint**: `GET https://player.datail.ai/sdm`

**Query Parameters**:
- `t`: CTR (Counter)
- `c`: CMAC (Cipher-based Message Authentication Code)
- `u`: UID (Unique Identifier)

**Response**:
```json
{
  "isValid": true,
  "audioUrl": "https://cdn.datail.ai/audio/xxx.mp3",
  "title": "LoFi Night Tape"
}
```

## NFC Tag Format

The app supports NDEF URI records with the following format:

```
NDEF Message:
  Record 1: TNF_WELL_KNOWN, Type "U" (URI)
    Payload: https://player.datail.ai/sdm?t={CTR}&c={CMAC}&u={UID}
```

## License

Copyright © 2024 Datail.ai
# fridgeplayer
