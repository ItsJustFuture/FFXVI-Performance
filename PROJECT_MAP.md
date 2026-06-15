# FFXVI-Performance Project Map

Generated from repository state at `origin/main` commit `706ef3b` (`Create research_targets.md`).

## Scope

This repository is currently an FFXVIFix-derived ASI plugin for Final Fantasy XVI. The project name and README describe a future performance optimization framework, but the current implemented code is still concentrated in `src/dllmain.cpp` and modifies display, HUD, movie playback, camera, frame pacing, graphics toggles, window behavior, JPEG XL screenshots, and combat/gameplay tweak paths.

Project-owned sources inspected:

- `src/dllmain.cpp`: configuration parsing, logging, pattern scans, patches, hooks, Win32 window hooks, JXL hooks, gameplay tweak hooks.
- `src/helper.hpp`: memory write/patch helpers and executable pattern scanner.
- `src/GameObject.h`: reverse-engineered combat structures used by gameplay tweak hooks.
- `FFXVIFix.ini`: shipped user configuration surface.
- `research_targets.md` and `README.md`: intended future performance systems and non-goals.
- `assets/r2-package/ModConfig.json`: Reloaded-II package metadata.

Vendored SafetyHook/Zydis code under `external/safetyhook` is hook infrastructure, not project-owned game behavior.

## Build And Runtime Shape

- Target: `FFXVIFix.asi`, a Windows dynamic library loaded into `ffxvi.exe`.
- Version string: `FFXVIFix v0.8.5` in `src/dllmain.cpp`.
- Visual Studio project: `FFXVIFix.vcxproj`, C++ latest standard for x64, output extension `.asi`.
- Hooking library: SafetyHook via `external/safetyhook`.
- Config parser: `inipp`, included through project include path.
- Logging: `spdlog`, writes `FFXVIFix.log` next to the ASI with a 10 MB truncate-on-start sink.
- Main entry: `DllMain` creates a high-priority thread that runs `Logging`, `Configuration`, `Resolution`, `HUD`, `Camera`, `Framerate`, `Misc`, `GameplayTweaks`, `JXL`, and `WindowFocus`.

## Core Patterns

### Memory Patching

`Memory::Write` and `Memory::PatchBytes` in `src/helper.hpp` temporarily change page protection with `VirtualProtect`, write raw values or bytes, then restore protection.

### Pattern Scanning

`Memory::PatternScan` in `src/helper.hpp` scans the main executable image (`baseModule`) using byte signatures with `?` wildcards. Every `Memory::PatternScan(baseModule, "...")` use in the current project is listed below.

### Hook Types

- `safetyhook::create_mid`: mid-instruction hook used to alter CPU register context at scanned instruction sites.
- `safetyhook::create_inline`: function detour used for known function entries or exported APIs.
- Direct byte patch: `Memory::PatchBytes` or `Memory::Write` applied at a scan result offset.
- Win32 hook/subclass: `SetWindowsHookExW(WH_CALLWNDPROC)` locates the game window, then `SetWindowLongPtr(GWLP_WNDPROC)` subclasses it.

## Configuration Options

All options are parsed in `Configuration()` in `src/dllmain.cpp:209` and read from `FFXVIFix.ini`.

| INI section | Option | Default | Validation | Behavior |
| --- | --- | ---: | --- | --- |
| `Fix Resolution` | `Enabled` | `true` | none | Enables startup, fullscreen/borderless, and windowed resolution fixes. |
| `Fix Resolution` | `WindowedResX` | `0` | none | Custom windowed width. `0` uses desktop width. |
| `Fix Resolution` | `WindowedResY` | `0` | none | Custom windowed height. `0` uses desktop height. |
| `Fix HUD` | `Enabled` | `true` | none | Enables HUD size, pillarbox/letterbox, cursor, blur, and fade fixes when `Fix Resolution` is also enabled. |
| `Fix HUD` | `HUDSize` | `3` | none | Selects HUD width/height target: `0` auto, `1` 4:3, `2` 16:10, `3` 16:9, `4` 21:9. |
| `Fix Movies` | `Enabled` | `true` | none | Enables movie status, size, and offset fixes, or the alternate movie path. |
| `Fix Movies` | `Alternative` | `false` | none | Uses the alternate movie correction path instead of status/size/offset hooks. |
| `Fix FOV` | `Enabled` | `true` | none | Enables narrow-aspect FOV correction. |
| `Gameplay Camera` | `AdditionalFOV` | `0` | clamped `-40` to `140` | Adds degrees to gameplay vertical FOV when nonzero. |
| `Gameplay Camera` | `AdditionalFOVLockOn` | `0` | clamped `-40` to `140` | Adds degrees to lock-on camera FOV when nonzero. |
| `Gameplay Camera` | `HorizontalPos` | `0.95` | clamped `-5` to `5` | Overrides gameplay camera horizontal offset when changed from default. |
| `Gameplay Camera` | `VerticalPos` | `-0.65` | clamped `-5` to `5` | Overrides gameplay camera vertical offset when changed from default. |
| `Gameplay Camera` | `DistanceMultiplier` | `1` | clamped `0.1` to `10` | Multiplies gameplay camera distance when changed from default. |
| `Gameplay Tweaks` | `AdjustStaggerTimers` | `false` | none | Enables three stagger timer hooks. |
| `Gameplay Tweaks` | `StaggerTimerMultiplierType1` | `1.0` | clamped `0` to `100` | Multiplies partial/trash-mob armor stagger timer. |
| `Gameplay Tweaks` | `StaggerTimerMultiplierType2` | `1.0` | clamped `0` to `100` | Multiplies one full-stagger timer path. |
| `Gameplay Tweaks` | `StaggerTimerMultiplierType3` | `1.0` | clamped `0` to `100` | Multiplies another full-stagger timer path. |
| `Gameplay Tweaks` | `AdjustDamageOutput` | `false` | none | Enables health and will damage detours. |
| `Gameplay Tweaks` | `HealthDamageScale` | `1.0` | clamped `0.05` to `100` | Scales normal health damage for non-Clive entities. |
| `Gameplay Tweaks` | `WillDamageScale` | `1.0` | clamped `0` to `100` | Scales will damage. |
| `Gameplay Tweaks` | `CliveDamageScale` | `1.0` | clamped `0.05` to `100` | Scales damage when code identifies the target as Clive. |
| `Game Window` | `BackgroundAudio` | `false` | none | Keeps game window activated while unfocused so audio can continue. |
| `Game Window` | `Resizable` | `false` | none | Adds resizable/maximize window styles in windowed mode. |
| `Game Window` | `DisableScreensaver` | `true` | none | Blocks screensaver/display sleep commands while focused. |
| `JPEG XL Tweaks` | `NumThreads` | `4` | must be `1..hardware_concurrency`, else `1` | Overrides JXL screenshot worker thread count. |
| `JPEG XL Tweaks` | `Quality` | `99.5` | clamped `1` to `100` | Overrides JXL screenshot compression quality. |
| `Motion Blur + Frame Generation` | `Enabled` | `false` | none | Re-enables motion blur option/logic while frame generation is enabled. |
| `Disable Depth of Field` | `Enabled` | `false` | none | Forces depth-of-field branches off. |
| `Disable Cinematic Effects` | `Enabled` | `false` | none | Masks cinematic effect flags for vignette, film grain, and chromatic aberration paths. |
| `Dynamic Resolution` | `MaxResolution` | `100` | clamped `50` to `100` | Writes dynamic-resolution maximum scale. Code default threshold is `95`, so the shipped INI installs this hook. |
| `Dynamic Resolution` | `MinResolution` | `50` | clamped `50` to `100` | Writes dynamic-resolution minimum scale. |
| `Level of Detail` | `Multiplier` | `1` | clamped `0.1` to `10` | Multiplies LOD distance when changed from default. |
| `Remove 30FPS Cap` | `Enabled` | `true` | none | Removes cutscene/photo-mode 30 FPS cap when true. |
| `Remove 30FPS Cap` | `Framerate` | `29.97` | minimum `10` | If cap removal is disabled and this differs from `29.97`, writes a custom cutscene cap. |
| `Custom Framerate` | `Enabled` | `false` | none | Replaces the in-game `30.00 FPS` option with a custom value. |
| `Custom Framerate` | `Framerate` | `30` | minimum `10` | Target FPS for the custom in-game menu value. |
| `Cutscene Frame Generation` | `Enabled` | `true` | none | Allows frame generation during real-time cutscenes. |
| `Disable Graphics Debugger Check` | `Enabled` | `true` | none | Disables a graphics debugger check; INI notes this can help Linux performance. |

## Pattern Scans And Game-Executable Hooks

This table lists every current `Memory::PatternScan(baseModule, "...")` call.

| # | Source | Scan variable | Condition | Signature | Action |
| ---: | --- | --- | --- | --- | --- |
| 1 | `src/dllmain.cpp:399` | `StartupResolutionScanResult` | `Fix Resolution.Enabled` | `45 ?? ?? 0F 84 ?? ?? ?? ?? 8B ?? C5 ?? ?? ?? C4 ?? ?? ?? ?? 41 ?? ??` | Patches `+0x4` to `85` to alter startup resolution flow. |
| 2 | `src/dllmain.cpp:410` | `ResolutionFixScanResult` | `Fix Resolution.Enabled` | `C4 ?? ?? ?? ?? 48 8B ?? ?? ?? ?? ?? ?? 8D ?? ?? ?? ?? ?? 48 ?? ?? 05 48 8D ?? ?? ?? ?? ?? ?? ?? ??` | Mid-hook at `+0x5`; copies `r8/r9` into `rdi/rsi` for borderless/fullscreen resolution. |
| 3 | `src/dllmain.cpp:426` | `WindowedResolutionsScanResult` | `Fix Resolution.Enabled` | `8B ?? ?? 3B ?? ?? ?? ?? ?? 77 ?? 8B ?? ?? 3B ?? ?? ?? ?? ?? 77 ?? 89 ?? ??` | Mid-hook changes first windowed resolution list entry to desktop or configured custom resolution. |
| 4 | `src/dllmain.cpp:454` | `CurrentResolutionScanResult` | always | `48 89 ?? ?? 8B ?? ?? ?? ?? ?? C5 ?? ?? ?? C4 ?? ?? ?? ?? 8B ?? ?? ?? ?? ??` | Mid-hook reads current resolution from `rax` and recalculates aspect/HUD metrics. |
| 5 | `src/dllmain.cpp:478` | `FSRFramegenAspectScanResult` | always | `74 ?? 41 8B ?? ?? C5 FA ?? ?? ?? ?? ?? ?? C5 ?? ?? ?? C4 ?? ?? ?? ?? 41 ?? ?? ??` | Mid-hook at `+0xE`; writes current aspect ratio to `xmm0` for FSR frame generation aspect behavior. |
| 6 | `src/dllmain.cpp:493` | `VignetteStrengthScanResult` | always | `C5 ?? ?? ?? ?? C5 ?? ?? ?? ?? 41 ?? ?? ?? 00 00 80 3F` | Mid-hook at `+0x12`; scales vignette strength by `1 / fAspectMultiplier` on wider-than-16:9 displays. |
| 7 | `src/dllmain.cpp:516` | `HUDSizeScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `D1 ?? 89 ?? ?? ?? 48 8B ?? ?? 48 85 ?? 74 ?? 48 8B ?? 48 8B ?? FF 50 ?? 48 8B ?? ??` | Mid-hook at `+0x6`; makes HUD size match current resolution and clears pillarbox/letterbox values. |
| 8 | `src/dllmain.cpp:541` | `HUDPillarboxingScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `C5 ?? ?? ?? ?? ?? ?? ?? 48 85 ?? 74 ?? C5 ?? ?? ?? C5 ?? ?? ?? ?? ?? 44 ?? ?? 76 ??` | Mid-hook writes `fAspectRatio` into `xmm5`. |
| 9 | `src/dllmain.cpp:556` | `GameplayHUDWidthScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `C5 F2 ?? ?? ?? ?? ?? ?? 8B ?? 99 2B ?? D1 ?? C5 ?? ?? ?? C5 ?? ?? ??` | Mid-hook selects wide HUD width from `HUDSize` and computes Eikon cursor width offset. |
| 10 | `src/dllmain.cpp:591` | `GameplayHUDHeightScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `C5 ?? ?? ?? ?? ?? ?? ?? 2B ?? D1 ?? C5 ?? ?? ?? C5 ?? ?? ?? C5 ?? ?? ?? E8 ?? ?? ?? ??` | Mid-hook selects narrow HUD height from `HUDSize` and computes Eikon cursor height offset. |
| 11 | `src/dllmain.cpp:626` | `EikonCursorScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `C5 ?? ?? ?? C5 ?? ?? ?? ?? C5 ?? ?? ?? 8B ?? ?? 99 2B ?? D1 ?? C5 ?? ?? ??` | Two mid-hooks: one at `+0x22` adjusts wide cursor X, one at scan base adjusts narrow cursor Y. |
| 12 | `src/dllmain.cpp:651` | `PhotoModeBgBlurScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `48 8B ?? ?? 48 89 ?? ?? ?? 75 ?? 80 ?? ?? ?? ?? ?? 00 75 ??` | Mid-hook zeros width for detected 660x1080 photo-mode side blur panels. |
| 13 | `src/dllmain.cpp:675` | `FadeToBlackScanResult` | `Fix HUD.Enabled && Fix Resolution.Enabled` | `89 ?? ?? 44 ?? ?? ?? C6 ?? ?? ?? ?? ?? 01 74 ?? B8 ?? ?? ?? ?? 89 ?? ?? 89 ?? ?? ?? ?? ?? 80 ?? ?? ?? ?? ?? 00` | Mid-hook resizes and offsets fade-to-black overlay for wide or narrow aspect ratios. |
| 14 | `src/dllmain.cpp:710` | `MovieStatusScanResult` | `Fix Movies.Enabled && !Fix Movies.Alternative` | `0F 84 ?? ?? ?? ?? C5 ?? ?? ?? ?? ?? ?? ?? C4 ?? ?? ?? ?? 48 8B ?? 80 ?? ?? ?? ?? ?? 02` | Mid-hook reads zero flag and tracks `bIsMoviePlaying`. |
| 15 | `src/dllmain.cpp:732` | `MovieSize1ScanResult` | `Fix Movies.Enabled && !Fix Movies.Alternative` | `44 89 ?? ?? ?? 44 89 ?? ?? ?? C5 ?? ?? ?? ?? 41 ?? ?? ?? 77 ??` | Mid-hook forces a movie size update and changes width/height for active movies. |
| 16 | `src/dllmain.cpp:733` | `MovieSize2ScanResult` | `Fix Movies.Enabled && !Fix Movies.Alternative` | `49 ?? ?? 4C 89 ?? ?? 4C 89 ?? ?? E8 ?? ?? ?? ?? 8B ?? ?? ?? 48 8D ?? ??` | Mid-hook applies the paired movie width/height update when the first hook requested it. |
| 17 | `src/dllmain.cpp:775` | `MovieOffsetScanResult` | `Fix Movies.Enabled && !Fix Movies.Alternative` | `C5 ?? ?? ?? ?? ?? C5 ?? ?? ?? ?? ?? 49 ?? ?? ?? 4D ?? ?? ?? ?? ?? ?? ?? 4C ?? ?? 4D ?? ??` | Mid-hook adjusts movie X/Y offsets for current aspect. |
| 18 | `src/dllmain.cpp:803` | `AltMoviesScanResult` | `Fix Movies.Enabled && Fix Movies.Alternative` | `8B ?? ?? 48 8B ?? C5 ?? ?? ?? C4 ?? ?? ?? ?? C5 ?? ?? ?? ?? ?? C5 ?? ?? ?? ?? ??` | Patches `+0x1E` to `4C`, then mid-hooks `+0xF` to adjust movie rect and offsets. |
| 19 | `src/dllmain.cpp:847` | `FOVScanResult` | `Fix FOV.Enabled` | `89 ?? ?? ?? ?? ?? 48 8B ?? ?? 48 8B ?? ?? C5 ?? ?? ?? ?? ?? ?? ?? 48 8B ?? 48 8B ?? FF 90 ?? ?? ?? ??` | Mid-hook corrects cropped FOV below 16:9 using aspect-ratio conversion. |
| 20 | `src/dllmain.cpp:869` | `GameplayFOVScanResult` | `Gameplay Camera.AdditionalFOV != 0` | `48 8D ?? ?? ?? ?? ?? C3 C5 FA ?? ?? ?? ?? ?? 00 C5 FA ?? ?? ?? ?? ?? ?? C5 F2 ?? ?? ?? ?? ?? ?? C3` | Mid-hook at `+0x10`; adds configured gameplay FOV and clamps to `1..179`. |
| 21 | `src/dllmain.cpp:886` | `LockOnFOVScanResult` | `Gameplay Camera.AdditionalFOVLockOn != 0` | `c5 fa ?? ?? ?? ?? ?? ?? c3 cc cc cc 48 8b 42 ?? 48 89 41` | Inline hook replaces returned lock-on FOV with original plus configured radians delta, clamped. |
| 22 | `src/dllmain.cpp:898` | `GameplayCameraPosScanResult` | camera position differs from defaults | `C5 ?? ?? ?? ?? ?? ?? ?? 8B ?? 41 ?? ?? 48 8D ?? ?? E8 ?? ?? ?? ??` | Mid-hook at `+0x8`; overrides `xmm1` horizontal and `xmm2` vertical camera offsets. |
| 23 | `src/dllmain.cpp:919` | `GameplayCameraDistScanResult` | `Gameplay Camera.DistanceMultiplier != 1` | `C5 ?? ?? ?? ?? ?? ?? ?? 48 8D ?? ?? ?? ?? ?? 4C 8D ?? ?? ?? ?? ?? 48 8B ?? C4 ?? ?? ?? ?? E8 ?? ?? ?? ??` | Mid-hook multiplies `xmm3` camera distance. |
| 24 | `src/dllmain.cpp:939` | `CutsceneFramerateCapScanResult` | cap removal disabled and custom cap set | `C7 44 ?? ?? 01 00 00 00 C7 44 ?? ?? ?? ?? 00 00 89 ?? ?? ?? C7 44 ?? ?? ?? ?? 00 00` | Writes integer FPS cap at `+0xC` as `Framerate * 100`. |
| 25 | `src/dllmain.cpp:953` | `FramerateCapScanResult` | `Remove 30FPS Cap.Enabled` | `75 ?? 85 ?? 74 ?? 40 ?? 01 41 ?? ?? ?? ?? ?? ?? ??` | Patches `+0x8` to `00` to disable cutscene/photo-mode cap. |
| 26 | `src/dllmain.cpp:966` | `CutsceneFramegenScanResult` | `Cutscene Frame Generation.Enabled` | `41 ?? ?? 74 ?? 33 ?? 48 ?? ?? E8 ?? ?? ?? ?? 8B ?? ?? ?? ?? ?? D1 ??` | Patches `+0x3` to `EB` to permit frame generation in real-time cutscenes. |
| 27 | `src/dllmain.cpp:978` | `GameplayFramerateCapScanResult` | `Custom Framerate.Enabled && Framerate != 30` | `48 ?? ?? ?? ?? 48 ?? ?? ?? ?? ?? ?? 48 ?? ?? 4D ?? ?? 4C ?? ?? 74 ??` | Mid-hook replaces the `30.00 FPS` menu value encoded in `rdx` with configured FPS. |
| 28 | `src/dllmain.cpp:1003` | `FrameGenMotionBlurLockoutScanResult` | `Motion Blur + Frame Generation.Enabled` | `0F 85 ?? ?? ?? ?? 44 ?? ?? ?? ?? ?? ?? 44 88 ?? ?? ?? C6 ?? ?? ?? ?? 44 88 ?? ?? ?? E9 ?? ?? ?? ??` | Patches 6 bytes to NOPs so the menu does not hide motion blur while frame generation is enabled. |
| 29 | `src/dllmain.cpp:1004` | `FrameGenMotionBlurLogicScanResult` | `Motion Blur + Frame Generation.Enabled` | `74 ?? C4 ?? ?? ?? ?? ?? ?? ?? ?? E8 ?? ?? ?? ?? C4 ?? ?? ?? ?? ?? ?? ?? ?? EB ?? 41 ?? ?? ?? ?? ?? ?? 74 ??` | Patches first byte to `EB` so game logic does not force motion blur to zero with frame generation. |
| 30 | `src/dllmain.cpp:1023` | `GraphicsDbgCheckScanResult` | `Disable Graphics Debugger Check.Enabled` | `74 ?? E8 ?? ?? ?? ?? 84 ?? 0F 85 ?? ?? ?? ?? 48 8B ?? ?? ?? ?? ?? 48 85 ?? 74 ??` | Patches branch byte to `EB` to bypass graphics debugger check. |
| 31 | `src/dllmain.cpp:1036` | `DepthofFieldScanResult` | `Disable Depth of Field.Enabled` | `74 ?? 80 ?? ?? 08 73 ?? 44 ?? ?? ?? 41 ?? ?? C3` | Patches branch byte to `EB` for depth-of-field path. |
| 32 | `src/dllmain.cpp:1037` | `NearDepthofFieldScanResult` | `Disable Depth of Field.Enabled` | `75 ?? 48 ?? ?? ?? 44 ?? ?? ?? ?? ?? ?? 75 ?? 0F ?? ?? ?? 48 ?? ?? ?? ?? ?? ??` | Patches branch byte to `EB` for near depth-of-field path. |
| 33 | `src/dllmain.cpp:1054` | `CinematicEffectsScanResult` | `Disable Cinematic Effects.Enabled` | `89 ?? ?? C1 ?? ?? 41 ?? ?? 74 ?? C6 ?? ?? ?? EB ?? 8B ??` | Mid-hook masks effect flags in `rcx` to keep cinematic effects disabled. |
| 34 | `src/dllmain.cpp:1077` | `DynamicResBoundsScanResult` | dynamic-res bounds differ from code defaults | `0F ?? ?? ?? 3A ?? 0F ?? ?? 0F ?? ?? 0F ?? ?? ?? 3B ?? 0F ?? ?? 3B ?? 0F ?? ?? ??` | Mid-hook writes max scale to `[rdi+0x22]` and min scale to `[rdi+0x20]`. |
| 35 | `src/dllmain.cpp:1097` | `LevelOfDetailScanResult` | `Level of Detail.Multiplier != 1` | `44 ?? ?? ?? ?? ?? ?? 75 ?? C5 ?? ?? ?? ?? ?? ?? ?? C5 ?? ?? E8 ?? ?? ?? ??` | Mid-hook multiplies `xmm6` by configured LOD distance multiplier. |
| 36 | `src/dllmain.cpp:1392` | `FullStaggerScanResult` | `Gameplay Tweaks.AdjustStaggerTimers` | `c5 fa 11 43 ?? c5 fa 11 43 ?? c7 43 ?? 01 00 00 00` | Mid-hook multiplies `xmm0` by `StaggerTimerMultiplierType2`. |
| 37 | `src/dllmain.cpp:1406` | `FullStaggerScanResult2` | `Gameplay Tweaks.AdjustStaggerTimers` | `c5 fa 11 73 ?? c5 fa 11 73 ?? 88 43 ?? c7` | Mid-hook multiplies `xmm6` by `StaggerTimerMultiplierType3`. |
| 38 | `src/dllmain.cpp:1421` | `PartialStaggerScanResult` | `Gameplay Tweaks.AdjustStaggerTimers` | `41 8b 41 ?? 89 43 ?? eb` | Patches 7 bytes to NOPs, then mid-hooks to set `CombatDetail::StaggerTimer` from `[r9+0x7C] * Type1`. |
| 39 | `src/dllmain.cpp:1442` | `NormalDamageScanResult` | `Gameplay Tweaks.AdjustDamageOutput` | `48 89 5c 24 08 48 89 74 24 10 48 89 7c 24 18 41 56 48 83 ec ?? 8b fa` | Inline hook scales health damage; code uses `Will == 20 && WillBarHalf == 0 && WillBarHalf1 == 0` as the Clive path. |
| 40 | `src/dllmain.cpp:1452` | `WillDamageScanResult` | `Gameplay Tweaks.AdjustDamageOutput` | `48 89 5c 24 08 56 48 83 ec ?? 41 8a f1 48 8b d9 85 d2` | Inline hook scales will damage by `WillDamageScale`. |

## Non-Pattern Hooks And Export Hooks

| Source | Hook target | Condition | Action |
| --- | --- | --- | --- |
| `src/dllmain.cpp:1144` | `jxl.dll!JxlEncoderDistanceFromQuality` | always after `jxl.dll` and `jxl_threads.dll` are loaded | Export resolved with `GetProcAddress`; inline hook replaces requested quality with `JPEG XL Tweaks.Quality`. |
| `src/dllmain.cpp:1145` | `jxl_threads.dll!JxlThreadParallelRunnerDefaultNumWorkerThreads` | always after JXL libraries are loaded | Export resolved with `GetProcAddress`; inline hook returns `JPEG XL Tweaks.NumThreads`. |
| `src/dllmain.cpp:1271` | `user32.dll!ShowWindow` | after game window is found and subclassed | Inline hook prevents `SW_HIDE` for the game window. |
| `src/dllmain.cpp:1276` | `GWLP_WNDPROC` on `FAITHGame` window | after the call-window-proc hook identifies the game window | Subclasses the game window with `NewWndProc`. |
| `src/dllmain.cpp:1348` | `WH_CALLWNDPROC` on main game thread | any of `BackgroundAudio`, `Resizable`, or `DisableScreensaver` true | Installs a temporary Win32 hook to find the `FAITHGame` window, then unhooks and subclasses it. |

## Modified Game And Runtime Systems

### Resolution And Aspect

Implemented in `Resolution()`:

- Startup resolution branch patch.
- Borderless/fullscreen resolution register rewrite.
- Windowed resolution list replacement with desktop or custom INI dimensions.
- Current resolution tracking and aspect/HUD recalculation.
- FSR frame generation aspect-ratio correction.
- Vignette strength scaling for wider-than-16:9 aspect ratios.

### HUD, UI Overlays, And Movies

Implemented in `HUD()`:

- Gameplay HUD size and pillarboxing/letterboxing removal.
- Gameplay HUD width/height target selection based on `HUDSize`.
- Eikon cursor offset correction.
- Photo mode background blur side-panel suppression.
- Fade-to-black overlay resizing and offsetting.
- Movie playback status detection, movie size adjustment, and movie offset adjustment.
- Alternate movie fix path that patches one byte and rewrites movie rect/offset registers.

### Camera

Implemented in `Camera()`:

- Narrow-aspect FOV correction below 16:9.
- Gameplay FOV additive adjustment.
- Lock-on FOV inline detour.
- Gameplay camera horizontal and vertical offset overrides.
- Gameplay camera distance multiplier.

### Framerate And Frame Generation

Implemented in `Framerate()`:

- Cutscene/photo-mode cap removal.
- Optional custom cutscene cap when cap removal is disabled.
- Cutscene frame generation branch patch.
- Custom replacement for the in-game `30.00 FPS` option.

### Graphics And Rendering Options

Implemented in `Misc()`:

- Motion blur while frame generation is enabled.
- Graphics debugger check bypass.
- Depth of field and near depth of field disabling.
- Cinematic effect flag masking.
- Dynamic resolution min/max bounds.
- LOD distance multiplier.

### JPEG XL Screenshot Encoding

Implemented in `JXL()`:

- JXL encoder quality override.
- JXL worker-thread count override.
- The function waits until `jxl.dll` and `jxl_threads.dll` are loaded, then detours both exports.

### Window Behavior

Implemented in `WindowFocus()` and `NewWndProc()`:

- Window discovery through `WH_CALLWNDPROC` for class `FAITHGame`.
- WndProc subclassing.
- Optional background audio behavior by suppressing inactive activation messages.
- Optional resizable window/maximize style in windowed mode.
- Optional screensaver/monitor power suppression while focused.
- `WS_EX_APPWINDOW` addition so the game behaves like a normal taskbar app.
- `ShowWindow` detour prevents the game window from being hidden.

### Combat And Gameplay Tweaks

Implemented in `GameplayTweaks()` using structures in `src/GameObject.h`:

- Type 1 partial stagger/super-armor timer scaling.
- Type 2 full stagger timer scaling.
- Type 3 full stagger timer scaling.
- Health damage scaling for normal entities.
- Separate Clive damage scaling based on current code's combat-structure heuristic.
- Will damage scaling.

## Research Targets Not Yet Implemented

`README.md` and `research_targets.md` name performance-oriented systems that are not currently implemented as hooks or config sections:

- NPC update distance.
- Crowd simulation distance.
- Object activation/update distance.
- Shadow update distance/caster distance/cascade update frequency.
- Particle/effect simulation distance.
- Streaming distance.
- Background update frequency.
- Worker thread scheduler.
- LOD update frequency beyond the existing LOD distance multiplier.

There are no current INI sections named `NPC`, `Crowds`, `Shadows`, `Particles`, `Streaming`, or worker-scheduler equivalents. There are also no pattern scans whose implemented behavior currently targets those systems.

## Notable Mismatches

- The README states the project is not intended to be a cheat, gameplay modification, or graphics overhaul, and lists combat modifications as non-goals. The current code includes optional combat gameplay hooks for stagger timers, health damage, will damage, and Clive damage.
- The README mission emphasizes CPU-side performance systems, but the implemented codebase still primarily changes the original FFXVIFix graphics/HUD/camera/framerate behavior. The only implemented performance-adjacent systems are dynamic resolution, LOD distance, JXL screenshot threading, graphics debugger check bypass, frame cap/frame generation toggles, and window/sleep behavior.
