# LinApple Next-Gen UI: Competitive Research

Survey of 15 Apple II emulators and emulator frontends, drawn mostly from primary sources (documentation, source code, issue trackers). Conducted 2026-09-22.

## 1. Downstream Integration

* **ES-DE** runs `linapple -f -b --d1 <file>` from `PATH` ([es_systems.xml](https://gitlab.com/es-de/emulationstation-de/-/raw/master/resources/systems/linux/es_systems.xml)). Its user guide points Arch users at the AUR `linapple-git` package, which builds from `linappleii/linapple`.
* **RetroPie** builds from the `dabonetn/linapple-pie` fork, not this project, and documents that fork's F-key scheme ([Apple-II docs](https://github.com/RetroPie/RetroPie-Docs/blob/master/docs/Apple-II.md)).

## 2. Findings by Emulator

| Emulator | Summoning / input bleed | Floppy management | Audio | Controllers | Accessibility / i18n |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AppleWin** | F1–F8 toolbar; command-line switches control Alt hooking | Drop on drive button; 4-color LED (off/read/write/read-on-protected); track/sector readout; no recent list ([#1473](https://github.com/AppleWin/AppleWin/issues/1473)), no flip | Master volume only (separate sliders removed) | Legacy API; no pad-to-key; per-disk keymaps requested since 2006 ([#42](https://github.com/AppleWin/AppleWin/issues/42)) | English only; screen reader requested ([#1304](https://github.com/AppleWin/AppleWin/issues/1304)) |
| **Virtual ][** | Native Mac menus; pass-through toggle for Cmd/Ctrl combinations; mappable "Pause and Configure" pad button | Drag onto drive; write-protect only while ejected; Spotlight/Quick Look for image contents | Single volume | Pad can open host UI | Reads screen text aloud via the Mac synthesizer; Dark Mode; international character ROMs |
| **KEGS / GSplus** | F4 text-panel config | E eject, L lock; GSplus adds drag-and-drop with slot guessed from file size | No host volume | GSplus: SDL3 hot-plug | n/a |
| **Epple ][** | Every F-key bound; F9 quits with no confirmation | Typed commands; `*` marks unsaved changes; per-drive track display | n/a | n/a | n/a |
| **MAME** | UI disabled on keyboard machines; Scroll Lock then Tab to reach it (hard to discover) | Read-only / read-write / write-to-diff chosen at mount; software lists give catalog and metadata | Per-channel level sliders and a mixer that routes each channel (-96 to +12 dB) | Analog sensitivity, dead zone, centering; game port as a pluggable device | ~52 UI languages; menus inaccessible to screen readers ([#5357](https://github.com/mamedev/mame/issues/5357)) |
| **Clock Signal** | No in-emulator menu; native menus; SDL build reserves Ctrl+Shift chords | Drive 1 only; no eject, flip, or write-protect | Single volume | Hot-plug on macOS only | English only; overlays hide bottom text rows ([#1176](https://github.com/TomHarte/CLK/issues/1176)) |
| **microM8** | Hot corner or Ctrl+Shift+.; "Disable Meta Keys" passes chords through while the menu stays reachable | Left/right window halves drop to drive 1/2; per-drive write-protect; cloud library | Master, speaker, and per-AY-chip balance | Two fixed maps; no remap, no hot-plug | n/a |
| **RetroArch + AppleWin core** | F1 menu; preset pad combos; hold-to-enable hotkey modifier; "Game Focus" mode; single Esc quits ([#2670](https://github.com/libretro/RetroArch/issues/2670)) | Disk Control: eject, next/prev, M3U sets with labels; writable blank disk | n/a | Auto-detect by VID:PID; per-core and per-game remaps; pad button to key | Narrator via OS text-to-speech; OCR/translate/speak service; ~47 languages ([docs](https://docs.libretro.com/guides/accessibility/)) |
| **OpenEmu** (no Apple II) | Fade-away mouse control bar | "Select Disc" only when a set has several discs | n/a | Click-then-press remapping | n/a |
| **Apple2TS** (browser) | Keys reach the machine only while it has focus; Cmd/Alt host chords with synthetic Apple-key release; Shift+Esc overlay panel | Four-state drive image as activity light; `*` modified marker; write-protect; Internet Archive and cloud loading; drive sounds | Mute only | Recognizes ~20 games by memory signature and applies keymaps, pad-to-key, rumble, and help; hot-plug; touch joystick | 13 languages via gettext; no screen reader |
| **apple2js** (browser) | Keystrokes dropped while a dialog is open | LED with disk name and side ("Side B") | Mute only | Per-disk pad maps in the disk's JSON | n/a |
| **sa2** (AppleWin, Linux) | UI input capture drops all machine input while a settings window has focus; visible "Apple keyboard enabled" state | Per-drive track/phase/status table; drag-and-drop target choice | Separate speaker and Mockingboard volume | No hot-plug | n/a |
| **Mariani** (AppleWin, macOS) | Keeps Ctrl+Tab, Ctrl+arrows, Ctrl+Esc for macOS | Drive icons for empty/loaded/protected/active | Single volume | n/a | One translation |

## 3. Cross-Cutting Patterns

* **Input bleed** is handled three ways: a capture gate (input goes to the machine or the UI, never both), a reserved host chord, or native OS menus. Every approach eventually adds a pass-through switch; some key always belongs to the host.
* **Controller access to the menu** uses a modifier-plus-button combination or a dedicated mappable button.
* **Separate speaker and sound-card volume** is rare (MAME, microM8, sa2).
* **Disk sets and side flipping** are nearly unsolved in native emulators; only RetroArch's labelled M3U sets and apple2js's side labels address them.
* **Per-software input mappings** exist only in browser emulators and RetroArch.
* **Accessibility** is nearly absent; only RetroArch and Virtual ][ offer any speech.

## 4. What Works

* Visible drive state: multi-state LEDs, track readouts, unsaved-change markers.
* Dropping media onto a specific drive.
* Choosing the access mode at mount time; one-click write-protect.
* A menu that stays reachable when shortcuts are passed through; hotkeys gated behind a held modifier.
* Automatic controller detection with press-the-button remapping.
* Recognizing software and applying suitable input mappings.

## 5. What Fails

* Multi-step, undiscoverable summoning sequences.
* Destructive keys with no confirmation.
* Only one usable drive; no write-protect control.
* Menus unusable with a screen reader, blocking basic tasks such as swapping a disk.
* Controllers recognized only at startup; hardcoded controller maps.
* No recent-media list.
* Overlays covering the running software.
* Chord-only interfaces users never learn.
