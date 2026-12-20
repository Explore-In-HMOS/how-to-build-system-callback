# How To Build System Callback

HarmonyOS smart watch codelab with two tabs: a Telemetry dashboard that polls process and system CPU, system memory and battery level every 2 seconds and listens to thermal level callbacks, and a Serial controller that scans USB serial ports, requests the per-port access right, opens a port at 9600 or 115200 baud (8N1), runs a cancellable read loop and sends text. The layout scales margins and fonts from the display geometry and reacts to `display.on('change')`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with `@Observed` view models |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Basic Services Kit (`serialManager`, `thermal`, `batteryInfo`, `deviceInfo`), Performance Analysis Kit (`hidebug`, `hilog`), ArkUI (`display`, `window`), ArkTS (`util` text encoder/decoder) |
| Permissions | None (serial access is a runtime right from `serialManager.requestSerialRight`, not a manifest permission) |
| Dependencies | None (no OHPM packages) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Tab switch (Telemetry / Serial), owns `ResponsiveMetrics` and its display listener |
| `entry/src/main/ets/components/TelemetryDashboard.ets` | Metric tiles; starts and stops the telemetry view model |
| `entry/src/main/ets/components/SerialController.ets` | Port list, baud choice, read loop toggle, send, close, console log |
| `entry/src/main/ets/services/TelemetryService.ets` | `hidebug` CPU and memory reads, thermal callback, battery SOC, derived 0..3 load level |
| `entry/src/main/ets/services/SerialService.ets` | `serialManager` wrapper: scan, right, open, `setAttribute`, read loop, write, close |
| `entry/src/main/ets/viewmodel/` | `TelemetryViewModel` (2 s `setInterval`), `SerialViewModel` (log trimmed to 200 lines) |
| `entry/src/main/ets/utils/ErrorHandler.ets` | `guardSync`/`guardAsync`, formats `BusinessError` codes into `DiagnosticError` |
| `entry/src/main/ets/utils/ResponsiveMetrics.ets` | Display snapshot to vp/fp metrics, round vs square detection |
| `entry/src/main/ets/model/Types.ets` | Telemetry snapshot, serial config, port and log types, labels |

## Before it runs

- Serial needs `SystemCapability.USB.USBManager.Serial` (API 19+) and a USB-to-serial port. Most watches lack it; `canIUse` then disables the Serial tab actions and shows an "unsupported" error (code 801).
- Every syscap (`HiDebug`, `ThermalManager`, `BatteryManager.Core`) is checked with `canIUse`; missing ones leave tiles at their empty values.

## How it works

- No `systemLoad` API is used: the load level is derived locally as the max of CPU, memory and thermal scores (`TelemetryService.deriveLoad`).
- `serialManager.open`, `close`, `setAttribute` and `cancelSerialRight` are synchronous and wrapped in `guardSync`; `read`, `write` and `requestSerialRight` are promises.
- The read loop uses a 250 ms timeout and an 8192-byte buffer; error `31400006` (timeout) is ignored, any other error stops the loop.
- Tabs are rendered with `if/else`, so switching away from Serial runs its `aboutToDisappear`, which stops the read loop and closes the port.
- Teardown is mandatory: clear the poll timer, `thermal.unregisterThermalLevelCallback()`, and `display.off('change', handler)` with the same handler reference. A `disposed` flag stops sinks from writing `@State` during teardown.
- Avoid `hidebug` smaps-based reads (`getPss`, `getAppNativeMemInfo`) on the UI thread.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (API 24 SDK); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator (telemetry callbacks may not work in the Previewer). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Guard every new system API with `canIUse` and route errors through `ErrorHandler`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
