## Skua Mac

A native macOS version of the AQW bot client [VibeSkua](https://github.com/NinjaXz/VibeSkua) by NinjaXz
(built on [Skua](https://github.com/auqw/skua)), for Apple Silicon Macs.

### New in this version

- **Big update from VibeSkua 2.1.7 (2.5.0):** Skua Mac now includes everything VibeSkua added since 2.0.2, including the script watchdog and relogin fixes, the Calendar tool, script option profiles, saving all logs, more reliable quests, equipping, bank and drops, and the new look of the Script Repo and title bars. Plugins such as Omniscope come with it.
- **Remote control is off on Mac (2.5.0):** VibeSkua can run a small web server for its Android app. It has no password, so on Mac it stays off unless you turn it on under Options.
- **Known gap (2.5.0):** the login screen no longer says "Mac Port".
- **Butler (2.4.5):** the updated Butler (follow your master between rooms and cells, copy walking, quest sync, Send All, roster window) is now included and appears under the Plugins menu.
- **Map items (2.4.5):** the **Get Map Item** lookup now works on Mac. Skua Mac includes its own copy of Java and FFDec, so nothing extra to install.
- **UltrasLW (2.4.4):** if the first copy failed and left an empty UltrasLW folder, Skua Mac installs it again. An UltrasLW folder you have not edited is replaced when a newer pack comes with the app. A folder you have edited is kept. Resetting scripts still puts UltrasLW back.
- **Lighter on the Mac (2.4.4):** the bot does less repeated work while a script is running and while it talks to the game. Window positions and the CPU-saver setting are kept in memory instead of being read from disk over and over.
- **UltrasLW (2.4.3):** the Lone Wolf ultra scripts come with Skua Mac. The first time you open Skua Mac they are copied into your Scripts folder, as a folder named UltrasLW, if you don't already have one.
- **Fixed (2.4.2):** opening Script Loader, Hotkeys and other windows a second time showed "The menu being updated does not match".
- **Fixed (2.4.1):** Skua Manager couldn't be closed. Closing its window or choosing Quit now exits it.
- **Account Manager:** Skua Mac menu > **Account Manager...** opens Skua Manager, where you can save accounts, put
  them in groups and start bots already logged in, with a script if you want.
- **Notifications:** get a Mac notification when a script stops or crashes, or your character dies. They only show
  while you're using another app. Choose them in Skua Mac menu > **Notifications** (the first time, allow
  notifications for Skua Mac; if none appear, turn them on in System Settings > Notifications > Skua Mac).
- **Mac menu bar:** Scripts, Options, Tools, Army and the rest are now also in the menu bar at the top of the screen,
  and **Settings...** (⌘,) is in the Skua Mac menu.
- **Windows remember where they were:** the Skua Mac bar and tool windows reopen where you left them. With several
  bots, each window keeps its own spot.
- **Fixed:** the game window could crash when Skua Mac quit, and its log filled up with repeated sound warnings.

**Install:** download the `.dmg` below, open it, and drag **Skua Mac** into Applications.

**First launch:** macOS will block it once because it isn't from the App Store. Open
System Settings > Privacy & Security, scroll down, and click **Open Anyway** next to Skua Mac.

**More bots:** Skua Mac menu > **New Skua Window** (⌘N). Each window is its own bot; use the **Army** menu to
control them all.

Botting is against AQW's rules. Use an alt account if you don't want to risk your main.
