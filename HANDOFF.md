# Handoff

State of this fork on 2026-12-13, for the next coding agent. Read [AGENTS.md](AGENTS.md) first: it has the project rules, file map, build steps and checks.

## What the owner wants

- Work on their own version of the app, in this fork only. The original project belongs to other people.
- Be able to change the Android UI and what their Muse agent can do on the device.
- Design on the computer, then try it on their tablet.

**No design has been chosen and no UI has been changed.** An earlier agent pushed its own redesign ideas and the owner objected. Ask what they want before proposing or building a new look. Explain things in plain language, and do not add extras without asking.

## What changed in this fork

Two changes on top of the original's `8390c53` (0.4.0-beta.2), plus this file:

| Commit | Change |
| --- | --- |
| `fa03131` | Added `AGENTS.md` and `CLAUDE.md` |
| `05e21c3` | Added the optional `sideBySide` build setting |

With `-PsideBySide=true`, the debug build becomes a separate app: package `ai.muse.gadgeteverywhere.dev`, named "Muse Gadget DEV". Without it, the package and app name stay the same as the original's. It is set in `app/build.gradle.kts` and `app/src/main/AndroidManifest.xml`.

## The tablet

- Samsung Galaxy Tab S7 (SM-T870), Android 13, 64-bit ARM. The owner was holding it upright when tested.
- "Muse Gadget DEV" 0.4.0-beta.2 is installed and opens to its Home page.
- The old 0.3.0 app was uninstalled at the owner's request, along with its Muse pairing.
- When last checked, the DEV app's service was not running. It is not paired with Muse yet: the owner will do that later, so do not push for it.

When the owner is ready to pair: open the app, tap **Pair with Muse**, save an SDK token from [gadgets.muse.ai](https://gadgets.muse.ai/settings/sdk-tokens), tap **Open setup**, then add the device in the Muse phone app. Afterwards, tap **Start service** on Home. The owner enters the token; never ask for it in chat or commit it.

Uninstalling the DEV app erases its pairing and data. If an install fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, stop and ask. Do not uninstall to get past it.

## The computer

Windows 10 with 16 GB of memory. Installed and working:

- JDK 17 (Temurin), with `JAVA_HOME` set
- Android SDK: platform 35, build-tools 35.0.0, platform-tools. `ANDROID_HOME` is set.
- Python 3.11 for the universal build. `MUSE_BUILD_PYTHON` points to it.
- Android Studio 2026.2.3
- `sideBySide=true` in the user's own `~/.gradle/gradle.properties`, so local builds should produce the DEV app. This has not been tested with Android Studio's Run button.
- A `.venv` in the project with the Python test packages (ignored by Git)

Programs opened before the installation may need a restart to see these settings.

### Build without freezing the computer

A normal build used 96% of the processor and appeared to freeze the mouse. Use the gentler form:

```powershell
.\gradlew.bat -PsideBySide=true :app:assembleDebug --priority=low --max-workers=2 --no-daemon
```

The result is `app/build/outputs/apk/debug/app-debug.apk`.

### Install over Wi-Fi

`adb` is in the SDK's `platform-tools` folder. On the tablet, the owner turns on **Developer options → Wireless debugging**. The computer is already paired, so only connecting should be needed:

```powershell
adb connect TABLET_ADDRESS:PORT
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Read the address and port from the Wireless debugging page. The port changes when Wireless debugging restarts, and automatic discovery did not work.

## Local changes that are not pushed

These are in the owner's local copy, from using Android Studio:

- `build.gradle.kts`: Android Gradle Plugin updated from 9.2.1 to 9.5.3. The owner accepted this update when Android Studio offered it, so keep it. **No build has been tested with it yet**; the working builds used 9.2.1. If a build fails, check this first.
- `gradle/gradle-daemon-jvm.properties`: asks Gradle to run on Java 25. The project is documented for JDK 17. Not reviewed.
- `.idea/`: Android Studio's own project settings.

## What was checked

| Check | Result |
| --- | --- |
| Universal debug build | Passed, with and without `sideBySide` |
| `scripts/check_apk.py` | Passed on the build without `sideBySide` |
| `check_docs.py` and `check_public.py` | Passed |
| DEV app opens on the Tab S7 | Yes; only the Home page was looked at |
| Python tests | Not run: they need Linux, macOS or WSL |
| Lint and Android device tests | Not run |
| Modern build (Python 3.13) | Not tried |
| Muse pairing and commands in the DEV app | Not yet; the owner will pair later |
| GitHub Actions on this fork | No run has started. The owner may need to enable workflows in the Actions tab. |

## How the UI works today

- Screens are built in Kotlin code. There are no layout files and no Compose, so Android Studio's design preview cannot show them.
- `ControlActivity.kt` holds five pages: Home, Display, Media, Scenes and Device. Screens at least 840dp wide get a side menu; narrower ones get bottom navigation.
- `DisplayActivity.kt` shows the cards Muse sends. Each card opens as its own full screen.
- Colors are in `app/src/main/res/values/colors.xml`, and shared components are in `Ui.kt`.

## Next steps

1. Ask the owner what they want to change first.
2. Check that the app still builds with Android Gradle Plugin 9.5.3, then commit the update.
3. Get GitHub Actions running, so the Python tests run on Linux.
