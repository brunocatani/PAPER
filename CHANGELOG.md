# Changelog

## 2.0.2

### Requirements

- PAPER needs ROCK 1.0.4 or newer. With an older ROCK it stays idle and names the mismatch in `PAPER.log`.

### Changed

- **PAPER's settings move to Mods Config FO4 VR.** PAPER's page there edits `PAPER.toml`, and each change shows in the game as you make it, before you save; Discard, or closing the menu without saving, puts the saved values back. Its Developer page holds the log level and debug drawing. RPS UI Framework's settings menu (RobCo PALM's Config) no longer has a PAPER page. Without Mods Config FO4 VR, edit `PAPER.toml` by hand as before; it still reloads while the game runs.

### Fixed

- A gun a physical-reload mod has taken over is wholly that mod's. PAPER no longer puts back the rounds it saved for that gun when the takeover pauses, as it did in menus, and no longer opens its empty action or keeps its chamber meanwhile.
- A hand-worked bolt keeps throwing its spent cases when another mod has routed the game's casing call. PAPER used to turn the bolt's casings off as soon as it found that call changed.
- The rounds PAPER keeps for each gun survive a load when your load order changes. They were saved by load-order position, so adding, removing or reordering plugins, or a gun from a light plugin, lost them. They are now saved by plugin name.

## 2.0.1

### Changed

- A version mismatch no longer closes the game. A mod built for another PAPER API, a ROCK that does not serve the API PAPER was built for, or an RPS UI Framework older than PAPER supports is named in `PAPER.log`, and the game keeps running without the mismatched features. No error box appears at the main menu.

## 2.0.0

### Requirements

- PAPER now runs on ROCK 1.0.0 and binds ROCK's provider API 2.0 (Core, Hands, Grab, Weapon, WeaponParts and Animation). ROCK 0.92 and earlier are no longer supported: with one of them the game stops at the main menu with an error box naming the mismatch. Without ROCK, PAPER logs why and animates nothing.
- PAPER's in-game settings page and diagnostic drawing go through RPS UI Framework, which is optional. An RPS UI Framework older than PAPER supports stops the game at the main menu the same way.

### Changed

- Settings move to `PAPER.toml`, with each option's help above it, and are kept organized and up to date at every start. The first start carries every option you changed in `PAPER.ini` into `PAPER.toml` and deletes the INI; nothing to do by hand. Keys lose their type letters (`bChamberRound` is now `ChamberRound`).
- PAPER has no on/off switch: installed, it runs. The hand-worked bolt has its own section, Bolt Appreciation (`[BoltAppreciation]`); the slide held open on empty and the round in the chamber are with the reload options. Each option has a title and a plain explanation.
- Weapons ROCK seats from a FRIK user weapon offset keep the game's own reload and cycling.
- PAPER takes the hands only for a native reload or cycle action; firing alone no longer does.
- Two copies of the same weapon equipped in both hands are now recognized as dual wielding.
- During a cycle the left hand follows the animation only when the clip works the weapon with it; otherwise it stays where ROCK puts it. A reload always plays both hands.
- The Tactical Reload bridge and the Merged Root Behavior reserve-reload recovery keep working for weapons whose hands PAPER leaves to the game.
- `[Reload] ManualReloadOnly` and `ChamberRound` are on by default. An upgraded `PAPER.ini` that left them off, their old default, takes the new default.

### Added

- An empty gun's bolt or slide stays open, in either hand, until a reload starts or rounds arrive, with parts that move with it such as a tilting barrel (`[Reload] SlideOpenOnEmpty`, `SlideCloseSeconds`), with `ManualReloadOnly`. PAPER reads the open position off screen from the gun's own animations the first time it is equipped each session. Bolt, lever, pump and double-barrel guns and revolvers never hold.
- `[Reload] HandBlendSeconds` blends the left hand onto a reload, pump stroke or cycle animation and back; 0 moves it instantly.
- `[Reload] ChamberRound` keeps a round in the chamber of every gun that fires cartridges, in either hand: it stays through a reload on top of the full magazine, except on revolvers, double-barrels and miniguns, shows on the ammo counter, and each gun keeps its rounds when unequipped and in saves.
- `[BoltAppreciation] BoltAppreciation` lets you work the bolt of a bolt-action rifle by hand after each shot, and leave it open, with `BoltPullDistance`. The hand the rifle's cycle animation uses takes the bolt from the moment the rifle is drawn. The bolt plays the rifle's own clip sounds as it moves, throws spent cases out of the visible ejection port as world debris, and throws a live round you cycle out as a real round you can pick up.
- With `ManualReloadOnly`, each trigger pull on an empty gun plays one dry-fire click instead of starting a reload.
- Mods that drive a reload or manual cycle with the player's own hands can take the weapon away from PAPER's animation through a renewed lease, including taking over early and owning the bolt cycle, chambering, casing ejection and their sounds. PAPER keeps that ownership after firing.

### Removed

- The development capture and weapon motion cache settings (`[DevelopmentCapture]`, `[WeaponMotionCache]`) and the work behind them. They were off by default; `PAPER.toml` keeps old values as comments that never apply.

### Fixed

- A gun put away empty is drawn with its bolt or slide already open. It used to show closed for about a third of a second after every equip and then open again.
- A long reload keeps its hand animation until the reload ends; the hands used to let go after 600 frames.
- Missing native node remaps of weapon attachments are repaired.
- PAPER's hooks chain behind another plugin's patch of the same game code instead of refusing to install.
- The game closes normally on exit; PAPER no longer raises R6025 during shutdown.
- `ManualReloadOnly` keeps working when another plugin routes the game's action-dispatcher jump.
- A pump shotgun that shares a double-barrel's fire sound keyword is no longer taken for a double-barrel, and two revolvers with unusual keywords are now recognized as revolvers.
- Guarded native memory reads no longer query page protection first, which lowers their per-frame cost.
- The `RELOAD-PERF` log line no longer repeats every second while game frames take longer than 20 ms.
- Log messages and settings help describe the current ROCK connection and RPS UI drawing.

### For mod authors

- PAPER's provider API is now 2.0, published in this repository's `include/PAPER/` with one page per interface in `docs/api/`: `Provider` (16 calls) and `PhysicalReload` (3 calls), discovered through `PAPERAPI_QueryInterfaceV1`. `paper::api::Client` registers an owner and acquires each interface.
- Mods built against the pre-2.0 API (`PAPERApi.h`, `PAPERAPI_QueryPhysicalReloadV1/V2/V3`) are refused with a logged reason, and the game stops at the main menu with an error box naming each one; they must be rebuilt against the new headers.
