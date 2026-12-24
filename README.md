# Pūrē Keyboard — Native Android InputMethodService

Pūrē Keyboard is a native Kotlin + Jetpack Compose Android keyboard (`InputMethodService`) inspired by iOS frosted-glass ergonomics.

## Features
- **True `InputMethodService`**: Works system-wide across all Android apps (`minSdk 26`, `targetSdk 35`).
- **Real Background Blur + Translucent Fallback**: Uses Android 12+ (`API 31+`) `setBackgroundBlurRadius` clipped strictly to the keyboard's outline (without `FLAG_BLUR_BEHIND`, so text boxes and apps above stay sharp), with automatic frosted translucent fallback.
- **iOS-Inspired Frosted Glass UI**: Rounded rectangular keys, 1dp bottom shadow bevels, key press pop-out bubbles, and adaptive Light & Dark themes.
- **Full Typing Stack**:
  - Multi-language layouts (`EN-US` QWERTY, `DE-DE` QWERTZ, `FR-FR` AZERTY, `ES-ES` QWERTY)
  - Shift & double-tap Caps Lock
  - Continuous Backspace delete on hold
  - Dynamic Enter key (`Search`, `Send`, `Next`, `Done`, `Return`)
  - `123` Numbers & `#+=` Symbols panels
  - Categorized Emoji panel with Recent history
  - Long-press alternate character strip with slide-to-select
  - Customizable haptic feedback & keyboard height
- **Privacy First**: Only declares `BIND_INPUT_METHOD` and `VIBRATE` (for key haptics). Respects `TYPE_*_VARIATION_PASSWORD` and `IME_FLAG_NO_PERSONALIZED_LEARNING` automatically.

## Build an Installable APK

### Option 1: Android Studio (Recommended)
1. Open the `PureKeyboard` folder in **Android Studio** (Ladybug or newer).
2. Let Gradle sync download dependencies automatically.
3. Connect an Android device (USB debugging enabled) or start an emulator.
4. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** or press **Run** (`Shift + F10`).
5. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

### Option 2: Command Line (Gradle)
```bash
gradle assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
