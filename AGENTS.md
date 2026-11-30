# AGENTS.md - PAPER

Orientation for any agent working on PAPER or building a mod on top of it.

PAPER is a Fallout 4 VR F4SE plugin (`PAPER.dll`) that restores reload and weapon-cycling animations: it plays the weapon's native animation and moves the player's arms, hands and fingers with it while ROCK keeps the weapon following the controller. It runs inside ROCK's animation phases through ROCK's provider API 2.0, publishes its own provider API, and links CommonLibF4VR directly. It targets Fallout 4 VR 1.2.72.0 only.

## Building a mod on PAPER

- PAPER publishes provider API 2.0: 2 interfaces, `Provider` and `PhysicalReload`, whose headers are in `include/PAPER/`. They include only the C++ standard library; nothing links against PAPER.
- Add PAPER's `include/` directory through a CMake cache variable such as `PAPER_INCLUDE_DIR`, include `<PAPER/...>`, resolve `PAPERAPI_QueryInterfaceV1` from the loaded `PAPER.dll`, and connect with `paper::api::Client`. Never include headers from `src/` or copy PAPER's headers into the consumer.
- Read `docs/api/Provider.md` first, then `docs/api/PhysicalReload.md` when the mod drives reloads with the player's hands. `tests/ConsumerExample.cpp` is the minimal consumer.
- Updating a mod built against PAPER 1.2 (`PAPERApi.h`): `docs/api/Migration.md` maps every old call to its replacement. ROCK's `skills/rock-1.0-migration/SKILL.md` covers PAPER, ROCK, RPS UI Framework and RobCo PALM together.
- When PAPER is absent, the consumer turns its PAPER features off and keeps running. A consumer built for another PAPER API is refused and named once in `PAPER.log`; the game keeps running. Request exactly the versions your headers declare (`paper::api::Client` does); never probe for optional versions with trial queries.

## Repository map

| Path | Contents |
| --- | --- |
| `src/PaperMain.cpp` | F4SE Query/Load, version guard, ROCK connection, frame and session lifecycle |
| `src/animation/` | Native animation authority and the hand pose pipeline |
| `src/reload_control/` | Manual-reload-only control, the empty-gun bolt hold, the chamber, the hand-worked bolt and the physical-reload lease |
| `src/animation_evidence/` | The off-screen clip reader (`exact_clip_preharvest::stepPoses`) and the hand-action trace (`ClipTelemetry.cpp`) |
| `src/weapon_classification/` | Weapon family classification from ROCK's classification, the weapon form and part evidence |
| `src/attachment_bindings/` | Weapon attachment node remapping |
| `src/compat/` | Merged Root Behavior reserve-reload recovery and the Tactical Reload bridge |
| `src/api/` | Provider API: discovery (`InterfaceNegotiation.h`), the interface tables (`PAPERProvider.cpp`) and the ROCK client |
| `src/debug/` | Diagnostic drawing through RPS UI Framework |
| `src/native/`, `src/support/` | Native offsets, guarded native memory reads, logging and runtime helpers |
| `src/PaperSettings.cpp`, `src/PaperConfig.cpp` | Settings catalog (tables, keys, help, compiled defaults, old INI keys) on RPS Framework's settings store, and loading with hot reload and Mods Config's preview values |
| `src/mods_config/` | PAPER's client of Mods Config FO4 VR's native API; `ModsConfigFO4Api.h` is Mods Config's header, copied as is |
| `include/PAPER/` | Public provider API headers, the only copy |
| `docs/api/` | One page per provider interface, and `Migration.md` for mods built against PAPER 1.2 |
| `docs/dev/behavior.md` | How PAPER behaves at runtime |
| `data/config/PAPER_example.toml` | Example settings file, a reference only |
| `data/mod/` | Game data for the mod package, deployed with the plugin: PAPER's Mods Config FO4 VR page (`ModsConfigFO4/Config/PAPER/spec.json`) |
| `tests/` | Tests and the consumer example |
| `cmake/` | Version resource and release packaging |

## Build and test

Requirements: Windows x64, Visual Studio 2022 (v143), CMake 4.2 or newer, vcpkg with `VCPKG_ROOT` set, and checkouts of CommonLibF4VR, ROCK and RPS UI Framework (their `include/` headers) and RPS Framework (built with its `custom-fast` preset, which stages the package PAPER links). PAPER uses C++23.

Copy `CMakeUserPresets.json.template` to `CMakeUserPresets.json` and set `COMMON_LIB_F4VR_PATH` and `COPY_PLUGIN_BASE_PATH` (the mod folder the build copies `PAPER.dll` and `PAPER.pdb` into, under `F4SE/Plugins`); set `ROCK_INCLUDE_DIR`, `RPSUI_INCLUDE_DIR` and `RPSFramework_DIR` (the staged package's `lib/cmake/RPSFramework`) when the checkouts are not where `CMakeLists.txt` looks by default. Then:

```powershell
cmake --preset custom-fast
cmake --build build-fast --config Release --target PAPER
```

Tests live in `build-fast` but outside the default build. Every test target name contains `Tests`. Build and run them with `cmake --build build-fast --config Release --target build_tests`, then `ctest --test-dir build-fast -C Release --output-on-failure`. `PAPERPublicHeaderTests` compiles every public header on its own plus the consumer example; `PAPERDiscoveryTests` checks discovery and refused majors; `PAPERObservationApiTests` checks the ABI layout of the published records and tables; `PAPERModsConfigSpecTests` checks the Mods Config page against the catalog: every option is on it (or in its `kLeftOut`) with PAPER's type and default, and every slider spans exactly what the loader accepts.

## Conventions

- Finite checks on engine points and transforms live in `src/support/TransformMath.h` (`transform_math::isFinitePoint`, `transform_math::isNonCollapsedTransform`, the same rule and name ROCK uses). Use them instead of writing a local copy.

## Runtime files

- Plugin: `Data/F4SE/Plugins/PAPER.dll`, registered with F4SE and with ROCK as `PAPER`. Log: `PAPER.log` in `Documents/My Games/Fallout4VR/F4SE/`.
- Settings: `PAPER.toml` in `Documents/My Games/Fallout4VR/Mods_Config/PAPER/`. Runtime code resolves the Documents known folder.
- Settings page: `Data/ModsConfigFO4/Config/PAPER/spec.json`, read by Mods Config FO4 VR; nothing reads it without that mod.
- Co-save: unique ID `PAPR`, record `BOLT`, written by `src/reload_control/ManualBolt.cpp`. A layout change needs a new record version, and older versions stay readable.

## What PAPER does not own

- **Weapon placement, hands and grips** belong to ROCK. PAPER reads ROCK's presented hands and grip baselines and requests native-animation and hand-visual authority through ROCK's Animation interface; ROCK keeps the weapon following the controller.
- **Ammunition, firing and the reload clock** belong to the game. PAPER coordinates the animation around them.
- **Physical reloads** belong to the consumer holding a PhysicalReload lease: while the lease is live PAPER leaves that weapon's reload, and with `ManualCycle` its bolt cycle, to the consumer.
- **World drawing** belongs to RPS UI Framework. PAPER's diagnostic drawing goes through its world drawing; PAPER has no renderer.
- **Settings screens** belong to Mods Config FO4 VR, from PAPER's `spec.json`. Refresh `ModsConfigFO4Api.h` from Mods Config's `src/api/` and never edit it.

## Invariants

### Animation

- How reloads, cycles, the bolt hold, the chamber and the hand-worked bolt behave is described in `docs/dev/behavior.md`. A change keeps those behaviours unless it is asked to change one, and then updates that page.

### Provider API

- Public headers include only the C++ standard library and other `include/PAPER/` headers: never CommonLibF4VR, ROCK, engine or F4SE types.
- Every entry point validates the caller's record `size` and `version` before reading it. Records use fixed-width types.
- `PAPERAPI_QueryInterfaceV1` serves only the current majors. The pre-2.0 exports (`PAPERAPI_GetProviderApi`, `PAPERAPI_GetProviderDescriptorV1`, `PAPERAPI_QueryPhysicalReloadV1/V2/V3`) only refuse.

### Configuration

- `src/PaperSettings.cpp` declares every option once (table, key, help, compiled default from `PaperConfig`) for RPS Framework's settings store (`RPS::Settings`).
- Never rename a key or move it to another table without an old-key row in `src/PaperSettings.cpp`.
- `data/config/PAPER_example.toml` is what PAPER writes for an all-default file. Regenerate it with `PAPERSettingsTests --write-examples data/config` after any catalog change; the test fails when it differs. PAPER never reads it.
- A new option also goes on the Mods Config page (`spec.json`) with the catalog's title, type, default and the loader's range, or into `kLeftOut` in `tests/ModsConfigSpecTests.cpp`; `PAPERModsConfigSpecTests` fails until it does. Every row is `applies: live` unless the value cannot change mid-use.
- Only the frame thread changes `g_config`; the thread model is in `src/PaperConfig.h`.
