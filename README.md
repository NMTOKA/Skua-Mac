# Skua Mac

**Skua Mac** is the AQW bot client [VibeSkua](https://github.com/NinjaXz/VibeSkua), made to run natively on Apple Silicon Macs (M1 and newer). No virtual machine, no Windows, no coding.

> Skua Mac is a macOS port of **[VibeSkua](https://github.com/NinjaXz/VibeSkua) by NinjaXz**, which is built on **[Skua](https://github.com/auqw/skua)**. All the bot features come from those projects; this one makes them work on a Mac. See [Credits](#credits--acknowledgements).

**Version 2.5.0** is based on VibeSkua 2.1.7 (December 2026). See the [Releases page](https://github.com/NMTOKA/Skua-Mac/releases) for what changed in each version.

## Install

1. **Download** the latest `Skua-Mac-….dmg` from the [Releases page](https://github.com/NMTOKA/Skua-Mac/releases/latest).
2. **Open the file** and drag **Skua Mac** onto the **Applications** folder.
3. **Open Skua Mac** from Applications. The first time, macOS will say it can't check the app because it isn't from the App Store. Click **Done**, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Skua Mac. You only do this once.
4. If macOS asks to let it **find devices on your local network**, click **Allow**. This is one-time.
5. **Log in** in the game window under the Skua Mac bar, then use the menus on the bar (Scripts, Options, Tools…) to run the bot.

## Running more than one bot

Each Skua Mac window is its own bot with its own game window. To add another, open the **Skua Mac** menu at the top of the screen and choose **New Skua Window**, or press **⌘N**. New windows open slightly offset so they don't cover each other.

To control all your bots at once, use the **Army** menu in any Skua Mac window. It works on every Skua Mac window that's open:

- **Start scripts / Stop scripts on all windows**
- **Load a script on all windows...**: pick a script once and every window loads it
- **Log in / Log out all windows**: logins are spaced 2 seconds apart
- **Send all to map... / Send all to player...**
- **Lag Killer**, **Hide the game (headless)** and **Hide other players**: switch them on or off everywhere
- **Save CPU on windows you're not using**: bots you aren't looking at run the game at 2 frames a second until you switch to them

The top of the menu lists every Skua Mac window with its character and whether it's logged in and running a script, so you can spot a bot that stopped. After each click it shows how many windows got it. The army hotkeys (Options > HotKeys) do the same things.

## Saved accounts

**Skua Mac** menu > **Account Manager...** opens Skua Manager. Save your accounts there, sort them into groups, and start one bot or a whole group already logged in, optionally with a script loaded or running.

## Notifications

Skua Mac can send a Mac notification when a script stops or crashes, or your character dies, while you're using another app. Choose which in **Skua Mac** menu > **Notifications**. If none appear, turn them on in **System Settings > Notifications > Skua Mac**.

## Included extras

- **Butler** (**Plugins** menu > **ButlerV5 Avalonia**): lets your bots follow a master between rooms and cells, copy its walking, share quests, and send or summon everyone to a player. It needs more than one logged-in account.
- **Get Map Item**: looks up a map's items from its game file. Skua Mac includes its own copy of Java and FFDec, so there is nothing to install.
- **UltrasLW**: the Lone Wolf ultra scripts. The first time you open Skua Mac they are copied into your Scripts folder as `UltrasLW`. A folder you have edited is kept.
- **Calendar** (**Tools & Helpers** menu): daily and weekly reset timers and the current and coming game boosts.
- **Script watchdog, relogin fixes and script option profiles**, from VibeSkua 2.1.7.

## Remote control is off

VibeSkua can run a small web server so its Android app can control the bot. It has no password, so on Mac it is **off by default**. Turn it on under **Options** only on a network you trust. Windows-only parts of VibeSkua, such as 32-bit mode and the Android app itself, are not part of Skua Mac.

## Updating

Skua Mac checks for a new version once a day and asks if you want to download it. You can also check yourself: **Skua Mac** menu > **Check for Updates...**. To update, download the new `.dmg` and drag Skua Mac into Applications to replace the old one. Your settings and scripts are kept.

## If something goes wrong

- **The game window never appears.** Quit and reopen Skua Mac. If you switched to the Flash engine (**Skua Mac** menu > **Game Engine**), it also needs the [Artix Game Launcher](https://www.artix.com/downloads/artixlauncher/) in Applications and Rosetta.
- **"Skua Mac is damaged" or it won't open.** Do the Open Anyway step in Install step 3. If that option is missing, open the Terminal app and run `xattr -dr com.apple.quarantine "/Applications/Skua Mac.app"`, then try again.
- **The game window keeps closing.** Skua Mac restarts it once by itself if it closes while loading. If it keeps happening, please report it on the Issues page and attach `~/Library/Logs/Skua Mac/game-window.log` (in Finder: Go > Go to Folder, then paste that path).
- **A button shows "Something went wrong".** The bot keeps running. Details are saved in `crash.txt` inside the app; please report it on the Issues page.

> Botting is against AQW's rules. Use an alt account if you don't want to risk your main.

Want to build it yourself or see how it works? See [README-macOS.md](README-macOS.md).

## What was changed to make it work on Mac

**Running the game.** VibeSkua shows the game through Windows' ActiveX Flash control, which doesn't exist on macOS. Skua Mac runs the game in [Ruffle](https://ruffle.rs), a Flash emulator, inside a native Apple Silicon window (`Skua.RuffleHost`). The original Flash engine is still available under **Skua Mac** menu > **Game Engine**: a small Electron window with PepperFlash, the same setup the official Artix Game Launcher uses on Mac (its Flash player is borrowed from your launcher install). A local bridge (`FlashUtil.Unix.cs` + `Skua.FlashHost`) connects the bot to the game and matches the Windows behaviour exactly, so scripts and the bot core don't need changes. Each game call takes about 0.4 ms.

**One window.** The Skua Mac bar shrinks to its title and menus, and the game window docks underneath it and moves, resizes and minimizes with it. Headless mode hides the game, hotkeys work from either window, Discord screenshots come from the game window, and a closed or crashed game window can be reopened. For multiple accounts, open the app again; each copy gets its own game profile, and the Army menu controls them all (each copy listens on a private local socket instead of the Windows window messages).

**Scripts.** Community scripts use Windows-only pieces, so two compatibility fixes were added. A small stand-in for Windows Forms (`Skua.Compat.WinForms`) lets `CoreBots.cs` compile. On macOS, CoreBots' "requires Windows 10" check is reworded before compiling so it no longer stops every script. Script files themselves are never edited.

**Crash fixes.** The file pickers (Load Script and others), Open VSCode, the themes folder button and the army hotkeys all called Windows-only code and crashed on Mac; each now has a Mac version. A frozen window caused by the bridge was fixed, and any button that still fails now shows an error instead of closing the app.

**Performance.** On the login screen the bot dropped from about 24% to 2% of a CPU core, and the game window from 19% to 7%. The fixes: a hidden loading bar that kept animating, Apple's Metal renderer instead of OpenGL, and fewer background status checks. CPU use is higher in game, but the same fixes apply.

**Packaging.** `./build-mac.sh` builds a self-contained, double-clickable `Skua Mac.app`. It also bundles FFDec with a trimmed Java runtime (needs a JDK with `jlink` to build), the ButlerV5 plugin and the UltrasLW scripts. Skua Mac 2.5.0 uses Avalonia 12, like VibeSkua 2.1.7. Every push is built on both Windows and macOS by GitHub Actions, so Mac changes can't break the Windows build. Windows behaviour is otherwise unchanged.



### Manual .NET build

* **[auqw/skua](https://github.com/auqw/skua)** — Original Skua framework and core botting API.
* **[ArrowDev](https://github.com/ArrowDev123/Skua) (BlackArrow on Discord)** — Early Avalonia UI port foundation.
* **[NinjaXz](https://github.com/NinjaXz/VibeSkua)** — VibeSkua, the client Skua Mac is ported from. Client overhaul: engineered the multi-client tabbed host, army controls & grid view, headless mode, autonomous script scheduler, repaired broken subsystems & crash loops, and modernized the desktop UI with Avalonia.
* **[NMTOKA](https://github.com/NMTOKA/Skua-Mac)** — Skua Mac: the macOS port (game window bridge, Mac fixes, packaging, Army menu).

---

## Project layout

| Directory | Purpose |
| --- | --- |
| `Skua.App.Avalonia/` | Main desktop client. |
| `Skua.Manager.Avalonia/` | Account and client Manager. |
| `Skua.Core/`, `Skua.Core.Interfaces/`, `Skua.Core.Models/`, `Skua.Core.Utils/` | Core services, APIs, models, and shared utilities. |
| `Skua.Shared.Avalonia/` | Shared Avalonia UI components and assets. |
| `Skua.Plugin.*` | Optional client plugins, including OMNISCOPE, ButlerV5, Cosmetics, and Daily Tracker. |
| `Skua.App.Android/` | Android remote-control companion. |
| `Skua.AS3/` | ActionScript 3 game-client sources and compiler setup. |
| `BuildTools/` | Build, packaging, and runtime-staging helpers. |
| `FFDec/` | Bundled FFDec tooling used by source-inspection features. |

---

## Credits

- [auqw/skua](https://github.com/auqw/skua) for the original Skua framework and core botting API.
- [ArrowDev](https://github.com/ArrowDev123/Skua) for the early Avalonia UI port foundation.
- [NinjaXz](https://github.com/NinjaXz) and the VibeSkua contributors for the upstream project and ongoing development.

---

## License and disclaimer

VibeSkua is provided under the MIT License. It is a derivative project built on the Skua framework. Original game assets, data, and intellectual property remain the property of their respective owners.

**Educational and personal use only.** Use of this software may violate the associated game's Terms of Service. You are responsible for understanding and accepting the risks of using it, including possible account actions. The project is provided "as is", without warranty.
