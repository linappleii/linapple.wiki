# LinApple Next-Gen UI: Problem Definition

This document assumes the TOML configuration model, where each slot's card and that card's settings are configured independently. That is the platform the new interface will sit on.

## 1. Vision

LinApple should feel like one coherent product that carries the character of Apple II-era software and is easy to use by today's standards.

A user might run it in a text terminal, possibly over SSH, on a pixel display, or through a native desktop toolkit. Wherever they run it, it should work the same way. It shouldn't feel like generic desktop software wrapped around an old machine, and it shouldn't make people memorize function keys to get anything done.

The interface should reflect how the machine is built: cards in slots, and sound coming from several voices at once. The keyboard has two jobs, typing on the Apple II and controlling the emulator. The look should draw on classic Apple II software while staying easy to read and find your way around.

## 2. Problem Statement

### 2.1. Who Is Affected

Most users play Apple II games, largely out of nostalgia. Developers writing or debugging Apple II software come second. For both groups the most common task is managing floppy disks, followed by audio and game controllers. Everything else happens less often, so the problems below hurt most around those tasks.

### 2.2. First Run

The first run assumes the user already knows how to operate an Apple II. The default disk boots to a bare `]` prompt with nothing to say what to do next, yet many returning players no longer remember commands like `CATALOG`, `PR#6`, or `BRUN`, and newcomers never learned them.

### 2.3. Keyboard Conflicts

* Keys the Apple II never had, such as the navigation cluster, the numeric keypad, and the extra function keys, have no defined behavior. The user can't predict whether one of them goes to the emulated machine or to LinApple.
* Many keyboards lack keys LinApple relies on today. Laptops and compact boards often have no `Pause`, `Scroll Lock`, numeric keypad, or right-hand `Super` or `Ctrl`. On many international layouts right `Alt` is `AltGr`, which people need for typing. The only keys we can count on are the alphanumeric block, the arrows, and the usual modifiers.
* Open Apple and Closed Apple are mapped to `Alt` and `Super`, and they double as joystick buttons 0 and 1. The mapping is messy. Right `Alt` or `Super`, or any `Alt` held while typing, presses both Apple keys at once, so software can't always tell them apart.
* LinApple already takes keys that Apple software might want: `Alt` plus a digit for quick-save slots, the numeric keypad for speed and the keypad joystick, right `Ctrl` for paddle trim, `Pause`, and `Scroll Lock`. A few keys are claimed by two host features at once.
* Every key we can count on, and every `Ctrl` combination of those keys, is also a real Apple II input, and `Alt` and `Super` belong to the emulated machine. So whatever brings up LinApple's own interface has to take an input away from the emulated machine or hold input back long enough to tell the two apart. A game controller has the same problem, since the running software may use every button.
### 2.4. Function-Key Controls

* Emulator functions are spread across `F1`–`F12` and their `Shift`, `Ctrl`, and `Alt` combinations. You can't find a function without reading the documentation, some combinations aren't in the built-in help, and many actions give no sign that anything happened.
* Quit, reset, and restart happen on a single key or chord with no confirmation, so one slip can end a session.

### 2.5. Pausing

* Some tasks are easier with the machine paused, like swapping a disk mid-game. Others only make sense while it runs, like adjusting audio and hearing the result. Nothing today treats these differently.
* The same question comes up when the user switches to another window. A game can be lost while they're away, but music or a long computation should keep going. Today the machine always keeps running.
* Players notice input, audio, and display lag, and have no way to see it.

### 2.6. Slot Configuration

* A machine can hold anywhere from zero to seven expansion cards in any mix. It might have no disk controller at all, several hard disks, more than one serial or sound card, or seven Disk II cards driving 14 floppy drives.
* The configuration can put any supported card in any slot with its own settings, but the interface doesn't show or manage any of that, and some per-slot settings do nothing today. The controls and indicators assume one floppy controller in slot 6 and one hard disk in slot 7.
* New cards will keep arriving, possibly from third parties, each with its own settings. The interface can't know about all of them ahead of time.

### 2.7. Audio

* Sound comes from separate emulated devices: the built-in 1-bit speaker and plug-in cards like the Mockingboard. The Apple II had many sound and speech cards and LinApple will likely add more, so there's no fixed list of sources or fixed number of voices.
* Each device produces one or more mono voices and suggests where each should be placed.
* The host might have no audio output, or anything from mono up to 7.1 surround. LinApple only produces stereo today.
* Users can't see which voices are playing or where each one lands among their speakers. They also can't move voices around, or set volume or mute for each source.

### 2.8. Hidden Machine State

The user can't see:

* whether the window has captured the mouse and keyboard, or which input mode is active
* the Caps Lock mode (`host` or `emulated`) and the state of the emulated Caps Lock key
* motor, track, and read/write activity for each drive on each controller
* speed and turbo changes, which are only printed to the terminal LinApple was started from, or whether the machine is paused, which isn't shown anywhere
* whether the machine is running at true speed or the host is falling behind, which makes it hard to tell a buggy game from a struggling emulator
* which machine model, ROM, and cards are running
* errors, which show up as OS message boxes, terminal output, or nowhere at all

### 2.9. Media Safety

* Disk writes are held in memory until the drive moves to another track or stops spinning. A crash or forced quit in that window loses the change, and a write-back that fails is never reported, even when the disk is ejected and the change is discarded.
* Disks can be read-only for reasons the user can't see: they locked it themselves, the image carries a write-protect flag, the host file permissions forbid writing, or the image is compressed.
* Save states store a path to each disk rather than its contents and assume a fixed slot layout. What a restore gives back depends on files and settings outside the save state.
* Save states and quick-save slots are shared by all software. Before loading or overwriting one, the user can't see which game it came from or when it was saved.
* Loading disks over FTP is slow and can fail, and it freezes the interface while it runs. Listing a directory shows a static wait message, and downloading shows no progress and can't be cancelled.

### 2.10. Media Identity

* Users identify disks only by filename, and for multi-disk software names like `disk1.woz` and `disk2.woz` tell them very little.
* Some formats carry useful metadata. WOZ can record the title, publisher, version, language, disk side and its name, and the machine and memory the software needs. 2MG has a creator and a comment. Most formats carry nothing, leaving only the disk's catalog or volume name.
* Because none of that is shown, users guess which disk or side comes next, and a disk that won't run on the current machine fails without explanation. Examples are a disk that needs a 128K //e booted on a ][+, or a 13-sector disk.
* Nothing groups the disks of a multi-disk program or the sides of a disk, so coming back to a program means hunting down its files again.

### 2.11. Settings

* Most settings can only be changed by editing the configuration file, and changing the machine model, ROMs, or slot cards always means a restart.
* The core and every installed card contribute settings, so the list keeps growing as cards are added.
* Some changes take effect immediately and others need a reset or a cold boot. The user can't tell which.
* Different programs want different settings, such as machine model, speed, controls, and display, so switching between them means reconfiguring by hand.
* Settings can come from the command line, the configuration file, or built-in defaults, so what's running may not match what's saved. Choosing a disk or a save-state folder quietly writes to the configuration file, and so do some command-line values. The user can't see what was saved, where, or when.
* Several copies of LinApple running at once share one configuration file and overwrite each other's settings without saying so.

### 2.12. Host Devices

#### Input devices

* The Apple II game port has four paddle inputs and three buttons, and two of the buttons are shared with Open Apple and Closed Apple. Depending on the program, software expects one joystick, two, or up to four single-axis paddles.
* Modern gamepads look nothing like that. They have several sticks, a d-pad, triggers, and a dozen or more buttons. The d-pad is digital where the Apple II expects analog positions, and centering, dead zones, calibration, and trim all affect whether a game plays properly.
* A lot of Apple II software is played from the keyboard, not the game port, so people may expect their controller to send keystrokes. No single mapping from controller to Apple II inputs works for every program.
* Controllers get plugged in and unplugged mid-session, two of the same model can't be told apart, and their order changes between sessions. As a result, which controller belongs to which player isn't stable. Today a missing controller silently falls back to another input mode, and button numbers differ from one controller model to the next.
* One device can do several jobs. The mouse can drive the interface, an emulated mouse card, or an emulated joystick, and the keyboard can act as a joystick. Nothing shows which job a device is doing right now.

#### Host connections

* Many emulated cards connect to something on the host. Serial cards talk to serial devices, sockets, or files. Printers go to files or real printers, the clock reads host time, and sound goes to an audio device. Disks are local or remote files, and future network cards will need the host network.
* Any of those can be missing, busy, or off-limits, and today such failures go unreported.
* Some host resources can't be shared between emulated cards. Others can be assigned to several cards, sometimes on purpose and sometimes by mistake.
* A configuration copied to another computer may point at devices that don't exist there.
* In a terminal session over SSH, the user's controllers, speakers, and printer are on their own machine, while LinApple runs on the server.

### 2.13. Display

* The Apple II can be shown in color, with its artifact colors, or in green, amber, or white monochrome. Today you switch by cycling through the modes without seeing where you are in the list.
* In a window, the picture is stretched to whatever size is set, by scale factor or by exact width and height, without keeping its proportions. Only fullscreen letterboxes. In some frontends the window can't be resized at all.

### 2.14. Developer Workflows

* The debugger's disassembly, memory, breakpoint, and symbol views take over the whole screen and look nothing like the rest of the interface. Developers still need that density for low-level work.

### 2.15. Multiple Frontends

* OS message boxes and ordinary desktop menus and file pickers look out of place over the running program.
* LinApple has frontends for text terminals, local or remote, and for pixel displays, windowed or fullscreen, and a native desktop toolkit frontend is expected. Native toolkits' own widgets and dialogs tend to pull toward a generic desktop look.
* Each frontend has its own copy of the hotkeys, file choosers, and indicators, and they've already drifted apart.

### 2.16. Command Line & Launchers

Users and external launchers start LinApple with command-line options for display mode, boot behavior, disks, configuration, and save states, which makes the command line part of the interface too.

#### Disk options assume a fixed machine

* `--d1`/`--d2` and `--hd1`/`--hd2` assume one floppy controller in slot 6 and one hard disk controller in slot 7. LinApple doesn't know what's installed until it reads the configuration. There might be no disk controller, several, or a different card in those slots, and nothing defines what the options mean then.
* Disks on any other controller or drive can't be named at all.
* Which option you use decides whether a file is treated as a floppy or a hard disk, not the file itself. A launcher usually just has a game file and knows nothing about the machine's configuration.
* A multi-disk program can't be passed as a set, and only two floppies can be named.

#### Uneven coverage

* There are too many settings for each to get its own option, and the options that exist don't match what people most often change for a single launch. For example, the only way to pick a machine model is through options documented as testing aids, and those reach only two of the supported models. Anything else means keeping a separate configuration file.
* Options for users, developers, testing, maintenance, and individual frontends all sit in one flat list with one help screen, and every frontend offers options that only apply to one of them.
* Naming is inconsistent. Several options are synonyms for the same thing, and the short options follow no pattern.
* Options overlap with saved settings, and nothing shows which settings the command line has overridden.

#### Launched without a terminal or keyboard

* External launchers start LinApple without any interaction and expect it to boot straight into the software, fullscreen, with no interface in the way. ES-DE, for example, runs `linapple -f -b --d1 <file>` and relies on those options keeping their names and behavior.
* Unrecognized options are silently ignored, and a disk that fails to load produces no message even when a terminal is open. Without a visible terminal nobody sees anything, and the launcher can't tell whether LinApple started properly.
* A user who started LinApple from a controller-driven launcher may not have a keyboard, but getting back to the launcher requires one. The configuration has a controller exit combination, but it doesn't do anything.

## 3. Constraints

* **Downstream compatibility.** Don't break the way external launchers start LinApple without first coordinating with those projects' maintainers. Today that means ES-DE's `linapple -f -b --d1 <file>`.
* **Keyboard-complete.** Everything must be doable with only the alphanumeric block, the arrow keys, and the usual modifiers. Mice and gamepads are supported, but nothing may require them.
* **Terminal limits.** Terminals, especially over SSH, send navigation keys as escape sequences that vary between terminals. They report key presses but not releases, can't report a modifier pressed on its own, and keep some combinations like `Ctrl-C` for themselves. Terminal multiplexers such as `tmux` claim more keys. When two approaches are otherwise equal, prefer the one that doesn't clash with them, but don't limit the interface for their sake.
* **Input isolation.** Input meant for LinApple's interface must never reach the emulated machine, and input meant for the machine must never trigger the interface. This covers every emulated input: keyboard, Apple keys, game port, mouse cards, and future cards. It also covers keys and buttons still held down when control moves between the machine and the interface. It applies whether the machine is running or paused, and it doesn't forbid deliberately sending host data to the machine.
* **Every frontend.** The interface must work in text terminals, local and remote, on pixel displays, windowed and fullscreen, and in native desktop toolkits, which differ in what they can draw and what input they get. The design should be written so every frontend can follow it. Where a frontend can't follow it fully, its implementers decide how close to get.
* **Accessible and translatable.** All interface text must be translatable, including into scripts and text directions the Apple II never supported, and the interface must meet WCAG. Color must never be the only way something is shown.
* **Open-ended hardware.** The interface must show the cards, drives, and audio sources that are actually installed, including cards it wasn't written for.
* **Undistorted picture.** Nothing the interface shows while software is running may distort the emulated picture.

## 4. High-Level Goals

* Moving between terminal, pixel, and native-toolkit frontends, the user finds the same navigation, key bindings, and look, changed only where a frontend can't do otherwise.
* The interface looks like it descends from Apple II software while still being easy to read and use.
* Every machine-management task can be found without memorizing anything, and the user always knows whether a keystroke went to the machine or to LinApple.
* Users see and manage controllers, drives, and disks as they're actually configured, from no controllers up to seven Disk II cards.
* Users can see each voice that's playing, how loud it is, and where it lands among their speakers, from no output up to 7.1, and can move it and change each source's volume.
* Drive activity, speed changes, saves and loads, Caps Lock, input capture, and errors are noticeable at a glance without pausing or covering the running software.
* Users always know whether their disk changes are safe, why a disk is read-only, and what a save state contains.
* Every setting, including hardware changes, can be seen and changed inside LinApple, and the user knows when a change takes effect and whether it's been saved.
* People using assistive technology or another language can use every function, and where practical the emulated machine's text screens are readable by assistive technology.
* Disk handling (inserting, flipping, ejecting, write-protecting, creating images, viewing metadata, browsing local and FTP files) and starting, resetting, and quitting the machine all happen inside LinApple.

## 5. Definition of Done

* A first-time user feels welcome. They can insert a disk, reboot, change speed, and save state without reading documentation or memorizing keys.
* Someone who used an Apple II recognizes it in the interface, and nobody mistakes it for generic desktop software bolted onto an emulator.
* It feels as responsive and polished as a well-made modern application.
* Keyboard-only users don't feel like second-class users, and mouse and gamepad users don't feel like an afterthought.
* Users never wonder where a keystroke went or what state the machine is in.
* The interface never distorts or covers the running software, and never leaks input into it.
* Users never lose work without warning.
* Nothing about the interface depends on the user's language, sight, or hearing.
* Switching frontends feels like the same application, and a bare-bones machine feels as coherent as a fully loaded one.

## 6. Open Questions

* The native frame is 560×384 (35:24), which original hardware displayed as a 4:3 picture with non-square pixels. True 4:3 needs uneven pixel scaling at any practical size. Which proportion do we honor? And where do the interface's own indicators go when the picture fills the screen, as it does in an 80×24 terminal?
* How does an Apple II look hold up when translated text runs longer than the English, uses scripts the Apple II never displayed, or has to meet WCAG contrast rules?
* Which WCAG version and level apply? Do they cover only LinApple's interface, or also the emulated machine's output, whose flashing text and colors come from the running software?
* When authenticity, accessibility, consistency across frontends, and staying out of the way conflict, which one gives way?

## 7. Out of Scope

Frontends without an interface are out of scope, except for text they share with other frontends, such as error messages and command-line help, which still has to be translatable.
