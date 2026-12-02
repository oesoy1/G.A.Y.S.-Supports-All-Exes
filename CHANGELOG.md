# Changelog

## v0.3.2 — Stick hysteresis & hidden HUD wheel hotfix

- Added lower hysteresis (Schmitt trigger) to the KBM/gamepad stick arbitration in `gp_universal.dll` so minor stick drift or noise near the deadzone threshold no longer steals input back from mouse/keyboard (`gp_stick_hold`).
- Allowed opening the Quick Access Wheel (`Hold LB`) while the HUD is hidden (`hud_draw off` / HUD-hiding mods), while keeping it blocked in inventory, PDA, NPC dialogues, main menu, active UI screens, optic zoom, or when dead.

## v0.3.1 — Main menu crash hotfix

- Fixed a crash (NULL dereference in ActorMenu.get_pda_menu / get_actor_menu) on the first controller button press in the main menu before a save is loaded (reported on Slop-Ray / Quark builds when the first-launch calibration check ran).
- Guarded remaining ActorMenu.get_pda_menu calls in gp_universal_bridge.script so PDA helpers never touch game UI before level.present() and db.actor are ready.
## v0.3.0 — G.A.Y.S. - Supports All Exes

One universal archive (`Gamepad-At-Your-Service-Universal-v0.3.0.zip`) with **0 files in `bin\`**:
- All native libraries (`gp_universal.dll`, `SDL3.dll`, `gamecontrollerdb.txt`) load from `gamedata\plugins\win64\` via LuaJIT FFI. No `Install_Engine.cmd` and no `.exe` replacements.
- Automatic engine and modpack detection tested across 96 game executables: vanilla S.T.A.L.K.E.R. Anomaly 1.5.3 (DX8-DX12), Modded Exes (Standard & MT), brodrigz DLSS / FSR 3.1 / Frame Generation (DX11-AVX & DX12), Bodycam (Classic and Reference modes), Quark Engine, Slop-Ray, Bodycam + PiP + DLSS, GC64 (LuaJIT 2.1), Ecolog, Old World Addon, Anthology-era builds, and G.A.M.M.A. 0.9.5.
- Safe fallback to keyboard & mouse on unrecognized future engine updates instead of crashing.
- Automatic disabling/replacement of external Quick Action Wheel mods when installed at the bottom of Mod Organizer 2.

Combat, movement, and quick actions:
- Smart `LB` tap slot (auto-picks bandage, medkit, antirad, food, water, or stims with FDDA animations and active buff tracking; hides HUD icon when healthy; manual mode available in settings).
- Rebuilt 3-tab Quick Access Wheel (`Hold LB`: Consumables, Gear & Actions, Companions with squad panel, move-to-point, and squad teleport) with built-in sector editor, adjustable slow-motion strength, and hold/toggle mode.
- Quick grenade on `RB` (auto-refills slot), context-aware `X` (`LT + X` force reload), quick knife (`R3`), exoskeleton (`LB + RB`), body/crate drag (`X + A`), optics controls (`LT + D-Pad`), RF receiver tuning (`D-Pad Up/Down`), and two-row weapon selector (`Hold Y`).
- Optional auto cover peek near walls/corners, optional Easy Aim (-15% aiming recoil on gamepad only), reworked aim assist (single `LT` snap, free vertical aim, thin wall/door/bush checks, modded mutants), and stick-matched first-person hand, leg, and footstep animation tempo.

Settings, UI, PDA, and stability:
- Rebuilt 4-tab menu (`Options -> Controls -> Gamepad`: Buttons, Camera & Aim, Controls, Debug) with `LB`/`RB` layout presets, first-connect stick/trigger calibration, live right-stick response curve graph, vibration + trigger rumble + test button, battery readout, 19-input tester, 21-step wizard, diagnostic report collector, and live EN/RU/UKR switching.
- Three-tier UI adaptation with built-in profiles for 6 UI packs (vanilla Anomaly 1.5.2/1.5.3, EFT Raid UI, EFP, Old World Addon, Dark Minimal UI, G.A.M.M.A.) and automatic handling of unknown modded windows.
- Inventory no longer pauses the world; added `Hold X` disassemble inside stacks, `LT`/`RT` side memory on sort tabs, instant `X`/`B` confirmation popups, and faster rendering on heavy backpacks.
- 2D/3D PDA: smooth 24x pixel-level zoom, high-contrast map crosshair, `LB`/`RB` filter presets, `Y` tooltip toggle, double-`A` jump to active task target.
- Fixed keyboard reset on `Print Screen`/`F12`/`Win`/media keys, left-stick drops during FPS dips, and long-session LuaJIT memory leaks.

## v0.2.2 (preview on `MT-TEST 2026.05.15`)

Engine builds:
- `gamma-monolith` (`gp-release-mt-may`): ported onto the standard G.A.M.M.A. `MT-TEST 2026.05.15` multithreaded DX11 engine (`AnomalyDX11AVX.exe` and `AnomalyDX11.exe`) with SDL3 `3.4.18`. Keyboard and mouse input is unchanged when no controller is active.
- `gamma-monolith-dlss` (`gp-release-mt-may-dlss`): same `MT-TEST 2026.05.15` base paired with `brodrigz`'s DX12 presentation bridge for NVIDIA DLSS, Streamline Frame Generation, and AMD FSR 3 (`AnomalyDX12-DLSS.exe`).

November 20 preview refresh:
- Open a companion's inventory from dialogue or from the Quick Action Wheel.
- Choose additional device actions in the wheel settings and turn the on-screen keyboard on or off.
- Fixed crashes when closing certain settings menus and drop-downs, and improved controller handling in the main menu and hideout.
- Fixed a DX12 presentation bridge crash when switching out of fullscreen with Alt+Tab.

Recent fixes (`FIX-LIVE5` through `FIX-LIVE7`):
- Easing the left stick below 70% physical tilt for 150 ms drops out of sprint back to a jog or walk without clicking `L3` again.
- Added a right-stick neutral barrier (`< 0.3` deflection) when closing the Quick Action Wheel, weapon fan, or modal windows so the camera does not snap if the stick was held during selection.
- Pressing `D-Pad` inside an open Quick Action Wheel triggers pinned quick slots when `RS` is centered, and pins a slot when `RS` points at a wheel sector.
- Deferred lazy UI creation in `gp_workshop.script` to the outermost `CUIWindow::Update` call, fixing iterator invalidation and `Busy Hands` errors on the Craft tab.
- Moved `gp_icons` Lua queries off the render thread (`UIMessageBox` and `OSK`), matched dual-hand HUD animation speed to stick tilt, and added a null check for early NPC spawns in `CInventoryOwner::load`.

## v0.2.0

Initial feature-complete build:
- 360-degree analog movement, `L3` sprint steering within 60 degrees, three right-stick response curves, deadzones, and optional `RayQuery` line-of-sight aim assist (disabled in optics above 4x).
- Controller navigation for inventory, loot, trade, and technician (`gp_inv_rework`).
- Controller support for 2D/3D PDA (`PAW` pins), HarukaSai Quick Action Wheel, weapon fan, four-tab workshop, field cooking/repair, mutant loot, sleep, 21-point cards, NPC dialogs, character creation, hideout furniture, companions, `Experience`/`HarukaSkills`, `BHS`, all 14 `UI_MCM` widget types, and an `EN`/`RU` on-screen keyboard.
- Native four-tab `Options -> Controls -> Gamepad` menu, 18-slot button remapper, `Dot Marks` icon sets, 19-indicator button tester, Class C setup wizard, and five vibration channels.
- Separate profile storage in `appdata\gamepad\profile.ltx` (nothing saved in `.scop`/`.scoc`) and `xpcall` error guards (`gp_safe_guard`, `gp_failover`).
