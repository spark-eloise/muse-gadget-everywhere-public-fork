# Instructions for coding agents

Muse Gadget Everywhere turns Android phones, tablets and TVs into programmable Muse gadgets. Kotlin owns Android hardware, UI and lifecycle. Python, embedded in the app, owns command validation, scenes and integrations. The upstream Muse Gadget SDK owns pairing and cloud transport.

You do not need Muse to work on this code.

## This is a fork

- Work in `spark-eloise/muse-gadget-everywhere` only. The original project, `hypery11/muse-gadget-everywhere`, belongs to other people.
- Do not push, open pull requests, or post issues or comments on the original unless the owner of this fork explicitly asks.
- `gh` can target the original by default in a fork. Pass `--repo spark-eloise/muse-gadget-everywhere` to `gh pr` and `gh issue` commands.

## How a command flows

Muse cloud commands, local buttons and scenes all go through the same validation:

1. Muse reaches the Python runtime through the SDK. The app's buttons reach it through `LocalClient.kt` and `service.py`.
2. `runtime.py` validates the command against the catalog in `commands.py`, then dispatches it.
3. Android work goes to `DeviceBridge.kt`. Home Assistant, MQTT, events and scenes stay in Python.

Do not add a shortcut that skips this path. Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Where things are

Kotlin, in `app/src/main/java/ai/muse/gadgeteverywhere/`:

| File | Role |
| --- | --- |
| `ControlActivity.kt` | Main screen and navigation |
| `Ui.kt` | Reusable UI helpers |
| `GadgetService.kt` | Foreground service; starts and stops Python |
| `LocalClient.kt` | Sends commands from the UI to Python |
| `DeviceBridge.kt` | Runs Android work requested by Python |
| `PairActivity.kt`, `BleTransport.kt` | Pairing over Bluetooth |

Python, in `app/src/main/python/androidtv/`:

| File | Role |
| --- | --- |
| `commands.py` | Command catalog, parameters and validation |
| `runtime.py` | Command dispatch, events and scenes |
| `service.py` | Starts the SDK and the runtime |
| `guide.py` | What the device tells Muse about itself |
| `tests/` | Python tests |

User-facing text is in `app/src/main/res/values/strings.xml`.

## Adding a capability

- **For Muse:** add the command to `SPECS` in `commands.py`, then implement it in `runtime.py`, `DeviceBridge.kt`, or both.
- **For the app:** add the control in `ControlActivity.kt` and send it through `LocalClient`.
- A button alone does not give Muse a command. A catalog entry alone does not add a button.
- Add tests for success, failure and limits, and document the command in [docs/FEATURES.md](docs/FEATURES.md).

## Rules

- Do not edit `vendor/muse-gadget-sdk`. It is a submodule of Meta's SDK.
- Do not add an Android permission without a user-visible feature that needs it.
- Report unsupported hardware and missing permissions clearly. "Accepted" is not "completed".
- Never commit tokens, pairing files, signing keys, private chats or local network details.
- New or changed images under `docs/img/` need a review and an updated hash in `docs/img/assets.json`.
- Keep changes small, match the existing style, and leave unrelated work alone.

## Build

Get the SDK first; the build fails without it:

```sh
git submodule update --init --recursive
```

Builds need JDK 17 and Android SDK 35. On Windows, use `.\gradlew.bat` instead of `./gradlew`.

| Build | For | Python | Command |
| --- | --- | --- | --- |
| Universal | Chromecast and other 32-bit devices | 3.11 | `./gradlew :app:assembleDebug` |
| Modern | 64-bit devices, including 16 KiB pages | 3.13 | `./gradlew -PmodernRuntime=true :app:assembleDebug` |

Both write to `app/build/outputs/apk/debug/app-debug.apk`, so copy the first APK before building the other. Details: [docs/BUILD.md](docs/BUILD.md).

## Checks

Python tests need Linux, macOS or WSL. On Windows they stop at import, because the SDK uses `fcntl` and `pwd`:

```sh
python3.11 -m pip install pytest cryptography==42.0.8 websockets==17.2 paho-mqtt==2.1.0
PYTHONPATH=app/src/main/python:vendor/muse-gadget-sdk/linux/src \
  python3.11 -m pytest app/src/main/python/androidtv/tests -q
```

These run anywhere. `-X utf8` is needed on Windows:

```sh
python -X utf8 scripts/check_docs.py
python -X utf8 scripts/check_public.py
```

For Kotlin or resource changes, also run `./gradlew :app:lintDebug`. Hardware behavior needs an emulator or a real device.

When you finish, say what changed, which checks you ran and their results, and what you could not test.
