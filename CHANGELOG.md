## **2.13.0 - 30/11/2026**

### New Features

- **💣 C4 Damage Preview**: In the last 10 seconds of the bomb, the HUD shows what the explosion would do to each player, using the data sent by CS2 (walls are taken into account).
  - The part of the health bar the blast would take is slightly dimmed, in the team color, with the HP lost shown next to the health (e.g. −24)
  - Players the blast would kill get a skull next to their health, and on the minimap
  - Works in horizontal, vertical and clutch/duel cards, and on the standalone minimap page
  - Nothing is shown while the bomb is being defused, or for players out of range
  - Can be turned off with the new **C4 damage preview** option, next to Round Winner

### Fixes & Improvements

- **🗺️ Faceit Veto Import: Logos No Longer Swapped**: Faceit changed its match page, and the team on the right could end up with the other team's logo. The import now reads the match data straight from Faceit: every name stays with its own logo, and the BO format and match date are read reliably.
- **⚡ Faster Faceit Team Import for Scenes**: Importing teams from a Faceit link for the Versus scene no longer waits 15 seconds.
- **🏆 "Won the Round" Stuck on the First Round**: After a knife round or a restart (ESEA, Faceit...), the banner could stay on screen for the whole first round. It now always goes away when the next round starts.
- **🛠️ HLAE Update Button**: The update button no longer offers a version that isn't released yet (which reinstalled the current one), and a message now tells you when an HLAE update fails.
- **🛠️ HLAE Update**: HLAE is updated to version 2.193.2.


## **2.12.0 - 11/10/2026**

### New Features

- **Online Documentation**: Every feature of MyHUD is now explained step by step at https://docs.myhud.app, also reachable from the Tutorials tab.
- **My Account on the Website**: Manage your account directly on https://myhud.app/account: subscription, license, Twitch channel and invoices.
- **New My Account Page in the Software**: Redesigned with your subscription, your license and when you can move it to another computer, your Twitch channel and your invoices.
- **Local Automation API**: Control almost all of MyHUD from a Stream Deck, Bitfocus Companion or your own scripts: HUD panels, vetoes, teams and scores, scenes, replays and more. Turn it on in OPTIONS > Integrations > Local automation, everything is explained in the documentation.
- **Auto Clips Stream Delay**: New setting (0 to 300 s) so clips still capture the action when your stream has an OBS or anti-ghosting delay.
- **Smarter Auto Clips**: Only plays from the live match (no more warmup aces) that were actually on screen are clipped.
- **OBS Replay Duration**: Choose the length of the replay, from 3 to 30 seconds.
- **New Killfeed & HLAE Page**: A clearer page to launch CS2 with HLAE and set up the in-game killfeed and effects.

## **2.11.0 - 28/09/2026**

### **What's New**

- **⚔️ 1v1, 2v2 and 3v3 Match Formats**
  MyHUD now fully supports small formats (aim duels, wingman, rush, arenas...), not only 5v5.
  - The format is detected automatically from the number of players per team (4v4 is shown as 5v5), and can be forced from the config panel
  - Round history, score and top bar adapt to the format's round count
  - New duel layout: clutch-style cards for every player, stacked in 2v2/3v3, with the T side mirrored and a grid-aligned data bar
  - In horizontal mode, 2v2/3v3 use the classic player cards; the vertical layout keeps the stacked cards
  - **1v1 webcam**: the player's webcam is built into their card, beside it or above it (configurable)

- **🎮 New "Game mode" Tab**
  A dedicated tab in the config panel groups everything about the match structure.
  - Match format: Auto, 1v1, 2v2, 3v3 or 5v5
  - Round presets: **MR12** (Premier/Competitive), **MR15**, **Wingman**, **Rush** or **Custom**
  - In Custom: rounds per half, rounds to win and a "No halftime" option for modes where teams never swap sides. Leave them empty for auto (format default, corrected at the first halftime)
  - Clutch mode settings now live here too

- **🔥 Clutch Mode for Every Format**
  - Clutch mode now triggers on any 1vX situation, in every format, after a 2-second delay to avoid flickering. The old "clutch trigger" option is removed
  - Only the solo side hides its dead players; the other team keeps its normal cards and size
  - In duel stacks, the last survivor drops to the bottom and dead cards collapse
  - The wide clutch card no longer pushes the center column (sponsors) aside
  - Clutch card order is now slot, avatar, name, HP, with a death icon instead of "0 HP"

- **🗺️ Minimap on Custom & Workshop Maps**
  Maps with no bundled radar (aim, arena, 1v1/2v2/3v3 maps, workshop maps...) used to show "Error reading the map file". The minimap now finds a radar by itself.
  - MyHUD reads the overview and radar texture straight from your CS2 install and your Workshop items, and serves them to the HUD and the OBS minimap page
  - Order: bundled radar first, then the radar extracted from the game/workshop files, and as a last resort the players drawn on a grid that frames them
  - **Multi-level maps**: lower levels are supported too. Each level is cropped to the map's footprint and packed in the most compact layout (wide maps stacked, tall maps side by side), and players are drawn on the right level based on their altitude
  - **Transparent background**: many workshop radars come with an opaque black background, grid and labels. It is now removed automatically, while floors and dark areas inside the map stay. Radars that are already transparent (like the official ones) are unchanged
  - The "Maps without radar" setting is removed: the minimap is never hidden on these maps anymore

- **🧑‍🏫 Coach Support**
  Players with the `coach|` prefix no longer break your spectator keys or your HUD.
  - Coaches are hidden everywhere: HUD, radar and Dashboard only show real players
  - HUD key labels now follow the rank among real players (1-9, then 0). Before, a coach sitting between players shifted every label after it. The Local automation / Stream Deck slots use the same numbering
  - Coach detection is now case-insensitive (`coach|` and `Coach|`)
  - `fix_coach.cfg` is rebuilt so the number keys spectate the N-th real player (the old command did not exist in CS2). It works on any keyboard layout
  - MyHUD runs `fix_coach` by itself, **only when a coach is on the server**: on map load, when the match goes live and at every freezetime. Without a coach, your own keys are left untouched
  - `fix_coach_off` restores your own binds, read from your CS2 config. It runs automatically at the end of the match, when you quit MyHUD mid-match, and when CS2 closes (or at the next MyHUD start)
  - If a coach leaves mid-match, your keys are given back right away
  - Commands wait while the console, chat or menu is open, so they never type into them
  - A new section in the **Players** tab explains when each cfg runs, with a copy button for both console commands

- **🗃️ Pro Teams/Players Database**
  A new **DB Teams/Players** tab lets you browse our internal database of Pro teams and players.
  - Search and pagination (20 per page), with teams sorted by most recently updated and a "last updated" date on each card
  - Players without a team are shown under a "No team" card instead of being hidden
  - The **Auto Pro Teams/Players** option moved here. Spot wrong info? Disable it and let us know on Discord

- **🎨 Duplicate Color Profiles**
  A new **Duplicate** button creates an editable custom copy of any color profile, built-in ones included. Duplicate and Delete now sit next to the Configuration title.

### **Fixes & Improvements**

- **🎥 Smarter Smart Observer**
  - **Pause after manual switch**: when you change POV yourself in-game, the Smart Observer stays hands-off for a configurable time, then takes back control. Each new manual switch resets the timer, and the Dashboard shows the countdown ("Manual — resuming in Xs")
  - Manual switches are detected more reliably: a manual switch right after an auto-switch is no longer ignored, and auto-switches are no longer mistaken for manual ones
  - Distance checks (imminent duels, kill-streak locks, grouped teammates) now take floors into account, so players on different levels are no longer treated as "close"
  - The short pause after a kill now only applies to the players involved in the switch, not to any kill on the map
  - The cinematic camera handoff no longer gets undone right away by an old prediction
  - Better highlight scoring: tight kill timings are rewarded, fast doubles are detected, and slow multi-minute "aces" no longer score like quick ones

- **🧩 Reworked "My Teams" / "My Players" Tabs**
  Same look as the Pro database: cards with a blurred logo/avatar background, player strip and pill toolbar, redesigned add/edit forms and roster window. Active teams get a green border and the active toggle moves to the card footer.

- **🧭 Simpler Menu**
  Tutorials and Changelog are merged into a single **Help** tab, and Export/Import moves into the **Integrations** tab.

- **✅ New Confirmation Windows**
  Every browser confirm popup is replaced by a MyHUD confirmation window, translated in all languages. Deleting a single team no longer shows the "delete all" message.

- **🌐 Language Picker Fix**
  The language picker list no longer hides behind the page content on the config page, where it could not be clicked.

- **🛠️ HLAE Update**
  HLAE is updated to version 2.192.6.
  

## **2.10.0 - 24/08/2026**

### **What's New**

- **🎬 Scenes**
  Brand-new standalone broadcast graphics for stream production, separate from the live HUD — build them once in the config panel, then use them as a native window or an OBS browser source.
  - **Versus**: face-off screen for both teams with match date countdown and BO format — pull teams from your saved roster, type them in manually, or import directly from a Faceit or HLTV match link
  - **Talents**: showcase your observers/casters with name, role, and photo
  - **Sponsors**: full-screen rotating sponsor carousel that auto-sizes to each logo's real aspect ratio instead of squeezing every shape into the same box
  - **Intermission**: map score recap with upcoming maps and series score, falling back to the Versus screen until a match is configured
  - Optional sponsor carousel and event name badge overlay on every scene, with a configurable position
  - Live preview directly in the config panel before opening a scene
  - Open natively (click, or press Escape, to close) or drop the OBS websource URL straight into a browser source

### **Fixes & Improvements**

- **⏱️ Smoother Bomb/Defuse Timer**
  The bomb countdown (progress bar and timer) now updates at the same smooth, constant rate as the defuse timer instead of visibly stepping once per second while more than 10 seconds remain.

- **🖼️ Cleaner Imported Team Logos**
  Slightly reduced the display size of team logos pulled from Faceit/HLTV imports, since provider artwork is often lower resolution than manually uploaded logos.

- **🖼️ Broken Local Logos on the End Screen**
  Team logos on the end-of-map scoreboard and the round-win banner now load correctly when using a locally stored image and the OBS browser source — they were previously loaded as a direct file path, which browser sources can't read.

- **🚀 Startup Fix After Updates**
  Fixed a rare case where MyHUD could fail to start with a port-already-in-use error right after installing an update, by exiting immediately when the single-instance check detects another copy is already running.


## **2.9.5 - 08/08/2026**

### **What's New**

- **🗺️ Canvas Minimap**
  The minimap now draws on a single canvas layer instead of many DOM elements.
  - Smoother player and grenade motion with less CPU during live matches
  - Same radar for the HUD widget and the standalone browser/OBS view
  - Safer path under Windows software compositing, to avoid blank or crash edge cases on some setups

- **⚡ 60 Hz Default Frame Rate**
  New installs and unset configs now default to **60 Hz** for smoother minimap and overlay updates.
  - You can still switch back to **30 Hz** in the config panel for lower CPU usage

- **🎯 FACEIT Anti-Cheat Warning**
  Smart Observer now detects when the FACEIT client anti-cheat (`faceitservice.exe`) is running and blocks auto POV switches.
  - Warning in the config panel when auto-switch mode is on
  - Live status on the Dashboard Live Smart Observer card
  - Quit the FACEIT client to restore auto-switching, or use suggest mode and change POV manually

### **Fixes & Improvements**

- **📡 Smarter GSI Updates**
  Game state updates are now split into HUD state and radar frames, with fewer redundant refreshes when nothing meaningful changed.
  - More accurate bomb and round countdown timing on the overlay
  - Lower CPU during quiet phases of the round

- **🎬 OBS Replay on Browser Source**
  OBS Replay Buffer clips now play in the OBS websource, not only in the overlay.

- **🛡️ HUD Auto-Recovery**
  If the transparent HUD renderer crashes or goes blank, MyHUD recreates the overlay automatically.

## **2.9.3 - 05/08/2026**

### **What's New**

- **📥 Live Update Progress**
  The update window now shows real download and install progress with a percentage bar.
  - See which phase you're in: checking, downloading, or installing
  - Progress reflects actual work instead of a static spinner
  - The manual download fallback still appears if the download takes too long

- **⚡ HUD Performance & Frame Rate**
  MyHUD now uses less CPU during live matches, with a new setting to choose your priority.
  - **30 Hz (recommended)** - lower CPU usage, leaves more headroom for CS2 and OBS
  - **60 Hz** - smoother minimap and overlay updates when you have CPU to spare
  - The HUD skips unnecessary refreshes when game data hasn't meaningfully changed

- **🎛️ Local Automation & Stream Deck**
  Control MyHUD from Stream Deck, scripts, or any tool on your PC via a new localhost API.
  - New **Local automation** tab in the config panel, plus a status card on the Dashboard Live tab
  - Enable a WebSocket + HTTP server on `127.0.0.1` - connections from other machines are blocked
  - Built-in commands mirror your in-app hotkeys: scoreboard, veto, reload overlay, toggle HUD, player stats, and color presets
  - Show a specific player's stats by HUD slot (1-9, 0 for the 10th) - no Steam ID needed
  - [Official Stream Deck plugin](https://marketplace.elgato.com/product/myhud-deck-ca96acc7-b6d4-4264-b3fe-59168dc0368e) on the Elgato Marketplace - also linked from the config panel
  - Recent request log for debugging what your Stream Deck or scripts sent

- **📊 Automatic Player Stats**
  The player stats card can now follow whoever you're currently spectating.
  - **Manual** - pick a fixed player from the Dashboard or config panel (as before)
  - **Automatic** - the card tracks the observed player in real time and switches as you change spectate target
  - Switch the stats provider (Faceit, Leetify, or live in-game) from the Dashboard Live tab

### **Fixes & Improvements**

- **🎯 Faceit Level Icons**
  Faceit skill level badges on the player stats card now display correctly with dedicated level icons (levels 1-10).

- **🔄 Smaller Updates**
  Delta update packages now build correctly against the previous release, so incremental updates download less when available.

- **🚫 Single Instance**
  MyHUD now allows only one running instance at a time.
  - Launching the app again brings the existing window to the foreground instead of starting a duplicate
  - Prevents silent failures where a second copy can't receive game data from CS2

## **2.9.1 - 25/07/2026**

### **What's New**

* **🗺️ Native Minimap**
  The minimap is now built directly into MyHUD.
  * Same radar for the HUD widget and the standalone browser/OBS view
  * Team colors sync from your HUD color scheme - no separate minimap config

* **🖥️ Standalone Minimap Page**
  Browser and OBS sources now use `http://localhost:36364/minimap` instead of the old root URL. Existing links to `/` redirect automatically.

### **Fixes & Improvements**

* **⚡ Minimap Performance**
  Rewritten rendering engine with smoother updates and lower CPU usage during gameplay.

* **🌐 Translation Updates**
  Minimap labels updated across all 11 supported languages.

## **2.9.0 - 24/07/2026**

### **What's New**

* **🎛️ Live Dashboard Tab**
  A brand-new "Dashboard Live" tab in the config panel centralizes everything happening during a match in one place.
  * **Live server readout**: map, round number, score, phase (warmup / live / freezetime / round over), timer, bomb state, and currently observed player, updated in real time from GSI
  * **Per-feature status cards**: Smart Observer, OBS Replay, Player Stats, and Veto each get a status card (disabled / waiting / live) so you can see at a glance what's active
  * **Player Stats card**: pick which connected player to track directly from the live player list, no need to leave the dashboard
  * **Veto card**: follow the current map and live score inputs, and finish a map straight from the dashboard — the "Finish map" action now requires a live server connection to avoid finishing a map with stale data

### **Fixes & Improvements**

* **📡 Replay Status Live Feedback**
  The dashboard now shows real-time replay status (recording / pending / playing) instead of only reflecting it after the fact.

* **🌐 Full Translation Coverage**
  The new Dashboard Live tab is fully translated across all 11 supported languages.

## **2.8.11 - 18/07/2026**

### **Fixes & Improvements**

* **🖥️ Windows Display Scaling Fix**
  The HUD now correctly uses native screen resolution when Windows display scaling is enabled (125%, 150%, etc.).
  * Previously, the HUD was sized in DIP units, so it could appear too small or misaligned on scaled displays
  * The main app window UI is scaled to match the OS DPI so the config panel stays readable
    
## **2.8.4 - 11/07/2026**

### What's New
* **🎬 Cinematic Freezetime** 
  * Now Independent from Smart Observer
  * The round-start cinematic can now be enabled on its own, without requiring Smart Observer in auto-switch mode.
  * Both features are now configured independently from the config panel

* **🚀 Update Server Migration** 
  * Effective from Next Update
  * We are migrating auto-updates to our own dedicated servers. Starting from the next release, downloads will go through our infrastructure instead of GitHub Releases.
  * Significantly faster and more reliable downloads from the next update onwards
  * Manual fallback: if a download takes more than 30 seconds, a "Download manually →" button appears to open the release page directly in your browser

### **Fixes & Improvements**

* **⚡ Performance Optimizations**
Process priority is now reset via the Windows API to prevent the HUD from competing with CS2 for CPU resources

## **2.8.1 - 01/07/2026**

### **What's New**

* **🎬 Replays via OBS**
  MyHUD integrates with the **OBS Replay Buffer** to automatically create and display replays.
  * Triggers the OBS buffer save via a configurable keyboard shortcut — buffer duration is set directly in OBS
  * At the start of the next freezetime, the replay is automatically displayed in the HUD
  * New **Replay** section in the config panel

* **📊 Player Stats Card**
  Real-time player statistics now appear on the HUD.
  * **Multi-provider support**: choose between Leetify, Faceit, or live in-game data from the config panel
  * Configurable keyboard shortcut to show/hide the card during a match
  * New **Stats** section in the config panel with a live preview

* **🏆 Team Won This Round Card**
  A new card highlights which team won the round, displayed briefly after each round ends — configurable from the config panel.

* **🌐 Portuguese Language Support**
  Portuguese joins our supported languages. MyHUD is now available in 11 languages.

* **🗺️ de_cache Added to the Official Map Pool**
  de_cache replaces de_overpass in the active duty map pool and is now fully supported across the BO system, veto, and minimap.

### **Fixes & Improvements**

* **🏅 MVP Animation — Optional Trophy**
  Added an option to hide the trophy icon on the round MVP animation, for a cleaner look.

* **🗺️ Minimap Performance**
  Significant optimizations to the minimap rendering to eliminate stutters and lag spikes during gameplay.

* **🖼️ Team Logo as Player Fallback — Now Optional**
  When a manually added player has no photo, MyHUD previously always displayed their team's logo. You can now choose: keep the team logo, or fall back to the default CT/T icons instead.

* **🎬 Auto Clips — Detection Adjustments**
  Fine-tuned trigger conditions to reduce false positives and better capture the actual highlight moment.

* **💥 Damage Shake — Full Avatar**
  The shake animation on damage now applies to the entire player card rather than just the HP number.

* **⚡ General Performance Optimizations**
  Several under-the-hood improvements to reduce CPU load and make the HUD more responsive.
  * Computed HUD values (stats, teams, animation delays) are now cached and only recalculated when something actually changes, avoiding unnecessary work on every refresh


## **2.7.3**

### **Fixes & Improvements**

*   **🎯 Smart Observer — Better tracking inside stacks**
    POV now correctly follows the actual fragger inside a stacked T execute instead of staying glued to a random teammate.
    *   New candidate-side hard signal switches to whoever starts firing close-range, even mid-stack
    *   T-stack signal isolated so it no longer falsely flags every stacked teammate as "in combat"
    *   Fight detection now reads direct combat facts (shots, damage, kills) instead of score thresholds

*   **🎯 Smart Observer — Mode-aware tuning**
    Switching behavior now adapts to context:
    *   **Clutch mode** — stricter lock on the 1vX survivor
    *   **Execute mode** — looser stack margin to catch the entry fragger
    *   **Duel mode** — tighter protection on active mutual-aim duels

*   **🎯 Smart Observer — 1v4 detection fix**
    Real 1v4 clutches were sometimes labeled as 1v3. Now correctly recorded.

*   **🎬 Auto Clips — Aces & Multi-Kills actually trigger now**
    A timing bug was silently swallowing every multi-kill (3+) and ace before emission. Fixed.

*   **🎬 Auto Clips — Clips now land on the action**
    Clips used to trigger at round end, often missing the actual play on the Twitch 30-second window. Trigger now fires ~8s after the last contributing kill, placing the moment near the end of the clip.

*   **🎬 Auto Clips — Bomb Defuse removed**
    Too many low-value clips. A defuse inside a real clutch is still captured via **clutch_win**.

## **2.7.1**

### **What's New**

*   **🎯 Smart Observer**
    Real-time GSI analysis that picks the most interesting player to observe and switches POV automatically — no more missed clutches because the observer was on the wrong player.
    *   **Suggestion mode**: MyHUD only highlights who to spectate; you press the key yourself
    *   **Auto-switch mode**: MyHUD presses the slot keys inside CS2 for you (works only when CS2 is the focused window — live focus indicator shown in the config panel)
    *   **Cinematic freezetime shots**: Every freezetime, the camera cycles through two fixed map shots (T side then CT side, order tied to the previous round winner) before handing back to Smart Observer.

*   **🎬 Auto Clips Generation**
    MyHUD detects your best plays during a match and automatically creates clips on your Twitch channel.
    *   Triggers on **aces**, **clutch wins**, **multi-kills (3+)** and **bomb defuses** (with a boost when the defuse happens mid-clutch)
    *   One highlight per round max, 60s global cooldown to avoid spam
    *   New **"Auto Clips"** section in the config: enable the feature and browse all your generated clips directly inside MyHUD, with status (in progress / created / posted / failed) and a link straight to Twitch
    *   Requires a Twitch username set in the **My account** page

*   **💨 Live Smoke Timer on the Minimap**
    Smokes on the minimap now display a live camembert (pie-chart) countdown that drains over the smoke's 20-second duration, so spectators can see exactly when a smoke is about to fade.

## **2.6.6**

### **What's New**

*   **🎯 Clutch Mode** Automatically highlights the player in a clutch situation on the HUD. Can be toggled on/off and configured to display for **1v1**, **1v2** or **1v3** scenarios.

*   **🧑‍🎤 Default CT/T Agent Skins** Removed default Steam profile pictures and replaced them with the in-game official CT/T agent skins for a cleaner and more consistent look.

*   **🪟 Resizable Main Window** The main application window can now be minimized to a smaller size, and the menu bar can also be collapsed to save screen space.

*   **👥 Player Count per Team** The number of players in each team is now displayed directly on the teams page.

*   **📋 Roster on Team Detail Page** View the full roster from a team's detail page, with the ability to add or remove players directly from there.

*   **🗺️ Minimap Polish**
    *   Slightly larger player dots for better readability
    *   Added a **text shadow** on player numbers
    *   Subtle **gradient** applied to the dot colors

### **Fixes**

*   Fixed window display issue in the Windows taskbar
*   Removed HUD lag feeling when previewing OBS via the web source (HUD bumped from **30 to 45 FPS**)
*   Fixed **bomb/defuse timer**: an incorrect rounding could display a wrong value
*   Spanish translations revised, along with various missing translations across the app
*   Reworked app responsiveness to allow a more compact window size


## **2.6.1**

### **What's New**

- **🌐 Standalone Veto Web Source**
  Display the veto as a standalone browser source in OBS, independently from the HUD and without needing to join a server. A new dedicated page is available. Copy the URL directly from the config panel.

- **🎬 Step-by-Step Veto Reveal**
  Toggle between instant display or revealing maps one by one in real-time from the config panel. Controls include Next, Prev, Reset, and All buttons with a live counter.

- **🖼️ Faceit Logo**
  Team logos are now automatically imported when using the Faceit match import feature.

### **Improvements**

- Veto overlay now supports standalone mode with transparent background and no scrolling bands
- Team name is now displayed between the logo and ban/pick label on veto cards
- Real-time veto sync between config panel, HUD, and web source via WebSocket
- Teams list is now refreshed when adding, editing, or changing active teams
- Fixed duplicate winner/pick names in the BO component

## **2.6.0**

### **What's New**

- **🗺️ Veto System**
  Full veto management directly from the configuration panel. Configure map bans, picks, and deciders for BO1, BO3, and BO5 formats.
  - **Manual veto**: Select teams, choose format, and walk through the ban/pick sequence step by step
  - **Import from FACEIT & HLTV**: Paste a match URL to automatically import the veto
  - **Live veto overlay**: Display the veto on the HUD during a match via a configurable keyboard shortcut
  - **Step-by-step reveal**: Toggle between instant display or reveal maps one by one from the config panel in real-time

- **🎯 Veto Keyboard Shortcut**
  New configurable shortcut (default F7) to toggle the veto overlay live on the HUD, alongside the existing tab shortcut.

- **📊 Improved BO System**
  Refactored Best-of map win tracking with a new `TeamMatcherService` for more reliable team/side detection across scoreboard, top bar, and match score components.

- **🔧 Manual BO Increment**
  Added the ability to manually increment Best-of scores from the config panel.

### **Improvements**

- Smoother animations on the veto overlay and finished screen
- Fixed visual artifacts (1px white borders) on player cards, veto cards, top bar, and match score
- Picks and deciders now visually stand out from bans in the veto overlay
- Scoreboard now supports open/close animations
- Compressed image assets
- Full translations for the veto system across all 10 languages

### **Fixes**

- Fixed free trial expiration not being properly enforced
- Fixed shortcuts not working on the OBS websource
- Fixed config shortcut not being read locally

## **2.5.2**

### **What's New**

- **🖥️ Screen Selection**
  Choose which screen to display the HUD on when multiple monitors are connected. Includes automatic fallback if the selected screen is no longer available.

- **⚡ HUD Performance Optimizations**
  Major improvements to reduce CPU usage and minimize FPS loss in-game.
  - **GPU Rendering**: HUD now uses hardware-accelerated rendering instead of software rendering
  - **Optimized CSS Transitions**: Scoped animations to specific properties across all HUD components
  - **Optimized HUD Window**: Non-focusable, frameless overlay that never steals focus from the game

### **Fixes**

- Fixed refresh token issue when using the websource on OBS
- Fixed "Open/Close HUD" button state on the home page after opening via keyboard shortcut

---

## 2.5.1

### Fixes
- **HLAE**: Fixed issues with HLAE not launching correctly


## **2.5.0**

### **What's New**

- **👁️ Live HUD Preview Dock**
  A brand-new toggleable mini-preview is now embedded directly in the configuration page, letting you see your HUD changes in real time without opening the full overlay.
  - **Sticky Dock**: Collapsible preview panel that stays visible while you scroll through settings
  - **Dynamic Tooltips**: Hover tooltip adapts to show "Expand preview" or "Reduce preview"
  - **Auto-Disable**: Preview automatically turns off when the real HUD is open to save resources

- **⚡ Performance Optimizations**
  Significant under-the-hood improvements to reduce CPU and memory usage during live gameplay.
  - **Smart GSI Throttle**: Game state events are now capped at ~30fps at the source, while critical state changes (round phase, bomb, map phase) always pass through instantly
  - **RxJS Event Throttle**: Angular-side event processing capped at ~30fps with `auditTime` to prevent unnecessary renders
  - **Shallow Array Comparison**: Replaced expensive `JSON.stringify` comparisons for team arrays with lightweight element-by-element checks

- **🛠️ Code Quality & Architecture**
  - Migrated Electron window modules to fully compiled TypeScript
  - Replaced HUD-dependent CSS variables with hardcoded colors in config styles for UI stability


## **2.4.35**

### **What's New**

* **🎨 New Central Player Card Design**
  * Visual redesign of the central panel used to display the selected player (Improved readability and a more modern look)

* **🔧 Multi-fixes**
  * Various minor fixes and small stability improvements

## 2.4.29
### What's New

🎨 **Horizontal design update**  (Screenshot)
Minor adjustments to the horizontal layout  

🗺️ **Minimap fix**  
The minimap now works correctly after switching PCs, without needing to change colors  

⚡ **Performance optimization testing**  
Angular components are loaded only when needed  

↕️ **Responsive fixes**  
Improved responsive interface for teams and players in the options  

📏 **Configurable application size**  
The application size can now be adjusted

## **2.4.28**

### **What's New**

* **🎛️ Configurable Sponsor Height**
  * **Height Range**: Adjustable from 50px to 200px with 5px increments
  * **Real-time Preview**: See changes instantly in the configuration panel
  * **Persistent Setting**: Height preference is saved and applied automatically

* **📁 Players & Teams Import/Export**
  * **Selective Export**: Choose to export only players, only teams, or both
  * **Smart Import Options**: Merge with existing data or completely overwrite
  * **Duplicate Prevention**: Built-in warnings when merging to avoid data conflicts

* **🌍 Swedish Translation Support**
  * **Special Thanks**: Huge shoutout to **@mrmn_** for the Swedish translation contribution 🙌
  * **Complete Coverage**: Swedish joins our 10 supported languages (EN, FR, DE, ES, CN, RU, UA, SE, RO, HU)

* **🛠️ Code Quality Improvements**
  * Simplified configuration system with cleaner debounce logic
  * Better error handling and performance optimization
  * Improved component architecture for maintainability
  * DE_ANUBIS comeback in BO system


## **2.4.20**

### **What's New**

* **New “My Account” Section**
  A brand-new area dedicated to user account management has been added.
  Users can now view all their personal and billing details, including:
  * Their **email address**
  * **Subscription start date**
  * **Subscription end date** (if the subscription is ending)
  * **Next billing date** (if the subscription is active)
  * A full list of **all invoices**, available to view or download anytime
    This section allows users to manage their subscription and recover documents without needing to contact support.

* **Miscellaneous Improvements**
  Several minor enhancements and optimizations have been made to improve the overall user experience.

## **2.4.15**

### **What's New**

* **Required Fields Highlighting**
  Mandatory player fields (Nickname, SteamID, etc.) now highlight in **red** when invalid or missing, helping users instantly identify what's required.

* **Improved Player Creation UX**
  Users can no longer create a player with incomplete mandatory data.
  Visual indicators now clearly guide the user.

* **Smart Player Logo Fallback System**
  The correct image is always displayed thanks to improved fallback logic:
  * If the player has **no personal image** but **has a team**, the **team logo** is shown.
  * If the player has **no image** and **no team**, the **Steam profile picture** is used.
  * If a **team has no logo**, default **CT/T icons** are displayed.

* **Config Files Health Check**
  The software now checks whether config files are correctly installed in the CS2 directory.
  * A **red cross** appears when something is wrong.
  * A clear and explicit error message explains the issue.

* **HUD Stability Improvements**
  Closing the software while reviewing a demo no longer triggers repeated error pop-ups — spam completely removed.

* **Cooldown Screen Localization**
  All cooldown screens are now properly translated in every supported language.

* **Subscription / Unsubscription Fix**
  A bug preventing users from unsubscribing has been fixed.
  Users can now freely and correctly **cancel their subscription**.

* **Miscellaneous Fixes**
  Several small bugs and issues have been fixed to improve stability and overall user experience.

## 2.4

### New Features

- **New Auth System**: You can now create an account and log into the app. It's a real step forward for us to achieve more professional account management in the future.  
- **Browser Source**: Highly requested; you can now use our link directly in OBS to get your HUD in the output for spectators. This will enable new possibilities, as shown in the roadmap, such as additional HUDs like **Replay** or **Clutch mode**, and will improve production/observer workflows.  

### Some QoL changes:

- Added a **"Reload HUD"** button to easily refresh it without closing the HUD.
- The **"Search for a player by team name"** text field is now **persistant**, no more rewriting after each modification of a player
- You can now **update HLAE** directly in MyHUD and never be outdated again.

---

## 2.3.6

### New Features

- **HLAE Update**: Updated to the latest version (2.186.14).  

---

## 2.3.5

### New Features

- **HLAE Update**: Updated to the latest version (2.186.13).  

---

## 2.3.4

### New Features

- **HLAE Update**: Updated to the latest version (working again).  
- **Minimap Bomb on Player**: The player carrying the bomb is now displayed on the minimap.  
- **Team Without Logo**: If a team has no logo, the default CT/T logos are displayed.  

---

## 2.3.3

### New Features

- **HLAE Update**: Updated to the latest version (2.186.9).  
- **Subscription**: Prices updated according to the previous announcement.  

---

## 2.3.2

### New Features

- **Refreshed Options Screen**: The options screen has been redesigned.  
- **New Colors Category**: Partners now have a dedicated category for their colors.  
- **Player Names**: Names now default to the server-provided ones.  

### Under the Hood

- **Electron Update**: Updated to the latest version.  
- **Remote Colors**: Colors are now stored remotely.  
  - ⚠️ If you were using a default color prior to this update, you will have to select it again.  

---


## 2.3.1

### New Features

- **Custom Color Profiles**: You can now create and save up to 8 color profiles for the HUD. Your current custom color will automatically be turned into a profile.  
- **TeamID Overhead (HLAE)**: The TeamID Overhead now uses the colors of the HUD.  
- **Sponsors File Browser**: Added a button to choose images and a drag-and-drop system, instead of only a URL field.  
- **HLAE Update**: Updated to the latest version (2.186.1).  

### Fixes

- **Header Top**: The new header now displays properly if the match is paused (Tech pause).  

---

## 2.3.0

### New Features

- **New Header Top**: A new header design is now available for the HUD (enabled by default).  
- **Hide Team Name**: With the new header, you can now hide team names during the round.  
- **Hide Players Alive**: Added an option to constantly hide the number of players alive during the round (top right corner).  

---

## 2.1.7

### New Features

- **File Chooser**: Added a button to choose images (players/teams) and a drag-and-drop system, instead of only a URL field.  
- **Scoreboard Avatars**: Player avatars are now displayed in the scoreboard.  

### Fixes

- **Performance**: Reduced the number of GSIs to only one for both HUD and Minimap (direct FPS gain).  
- **BO3 Setup**: BO3 setup is no longer overwritten and now works properly.  
- **HLAE Update**: Updated to the latest version.  
- **Translations**: Revised translations to provide more details (player image link, etc.).  
- **Multiple Fixes**: Numerous small fixes to stabilize the software.  

---

## 2.1.0

### New Features

- **HLAE Support**: Added the option to launch the game with HLAE (included in MyHUD).  
- **Custom Killfeed (HLAE)**: Possibility to display the killfeed personalized (colors, player names, etc.).  
- **xRay (HLAE)**: Possibility to display the xRay (glow around players) in the colors of the HUD.  
- **Trails (HLAE)**: Possibility to display grenade trajectories in the colors of the HUD.  
- **Smokes (HLAE)**: Possibility to display smokes in the colors of the HUD.  
- **Automatic Update**: The software now checks and installs updates automatically.  
- **Country Search**: Added the possibility to search the country of a player in the list.  
- **Scoreboard Bind**: Possibility to display the scoreboard when pressing a key.  

### Fixes

- **Translations**: Some translations have been revised for better accuracy (player image link, etc.).  
- **Multiple Fixes**: Numerous small fixes to stabilize the software.  

---

## 2.0.8

### New Features

- **2K/4K Screen Support**: The HUD now automatically adapts to your screen, ensuring the same rendering on Full HD / 2K / 4K displays.  
- **No Timer for Bomb/Defuse**: Added an option to hide the remaining time for defuse or bomb on top of the progress bar.  
- **BO Maps in Finished Screen**: Displays the remaining maps (BO3/BO5) on the end-of-map screen.  
- **New Language: Hungarian**: Thanks @LiToNN & @TechBarát! Hungarian is now available in the application.  
- **Delete Active Team**: You can now delete active teams directly next to the team in question instead of searching for them in the list.  
- **Country Flag for Players**: Adds a player's country when you override them so that their flag appears on the HUD.  

### Fixes

- **Webcam Size**: Fixed an issue with webcams displaying incorrectly with or without sponsors configured below.  
- **Translations**: Revised for better accuracy (player image link, etc.).  
- **Multiple Fixes**: Numerous small fixes to stabilize the software.  


## 2.0.7

### New Features

- **AI/Round Prediction**: When the bomb is planted, an AI prediction appears to indicate which team has a higher chance of winning the round. (122k snapshot to train neural network)
- **AI/Round Prediction Configuration**: You can choose between two different positions for this feature and select the displayed name (Round Prediction or AI Prediction).
- **Tenths of Seconds**: Bomb/defuse timers now display tenths of a second when less than 10 seconds remain.
- **New Language: Chinese**: Thanks to @zcce1s! A new language is now available in the application.
- **New Design for Saved Teams**: Teams are now displayed as cards instead of a list, making it easier to view players.
- **New Design for Saved Players**: Players are now displayed as cards instead of a list, making it easier to view teams.
- **Delete All Players Button**: Added an option to delete all saved players at once.
- **Delete All Teams Button**: Added an option to delete all saved teams at once.

### Fixes

- **Vertical Mode**: Reduced width and increased height for a better display in vertical mode.
- **Minimap on ESL Impact Servers**: The minimap now works correctly even if coaches are present on the server.
- **Translations**: Some translations have been revised for better accuracy (player image link, etc.).
- **Multiple Fixes**: Various small fixes have been made to improve software stability.


## 2.0.6

### What's new

- **Scoreboard during Timeout**: During the break of one of the teams, a scoreboard now appears under the timer
- **Webcams supported**: Added a link in each edited player to add the webcam (the delay is not managed by MyHUD)
- **Picture player in Finished Screen**: Player images are displayed in the scoreboard on the end screen
- **New players/team managed**: New system for teams/players (a team no longer contains a player, and a player contains a team)
- **New Esportligaen theme colors**: New custom color to formalize the partnership with Esportligaen
- **New config when server doesn't send team name**: New system to enter the team name manually if the server does not return the information

### Fixes

- **Number slot in horizontal mode**: Observation numbers do not overlap more on horizontal mode
- **Pseudo in Finished Screen**: Now if the player is overloaded by the Pro Mode or by the user the correct nickname is displayed in the end screen
- **Translations**: Translations have been revised to provide more precision (player image link etc.)
- **Multi fixes**: Many small fixes have been made to stabilize the software

## 2.0.4

### New features
 
- **Flashed players** : Now when a player is flashed InGame, it appears on the HUD (vertical mode)
- **New option Local Picture** : add option to switch profile picture of your players to pro picture (too large)
- **Shortcut to Open/Close HUD** : Add shortcut configuration to change open/close HUD
- **Timeout Remaining** : Add remaining pause when team take timeout
- **Switch weapon active player** : On player focus, visible weapon is active between Rifles and Pistols

### Fixes

- **Picture pro vertical mode** : Fix center image in vertical mode when is pro picture
- **Nan when disconnected** : When player deconnected, no observer slot appear NaN

## 2.0.3

### New features
 
- **Flashed players** : Now when a player is flashed InGame, it appears on the HUD

### Fixes

- **Override teams/players local** : Fix or when opening the HUD, overloaded players and teams were not displayed.


## 2.0.2

### New features

- **Change the minimap size**: You can now choose the size of the minimap (from 300 to 450 px).
- **Enable/Disable the minimap background**: Option to remove the transparent square beneath the minimap.
- **Add bombsite names to the minimap**: Bombsite names are now displayed on every radar for all maps.
- **Progressive HP loss in horizontal mode**: Gradual HP loss when a player takes damage in horizontal mode (already available in vertical mode).
- **Equipment bar**: Displays the team's inventory bar constantly (if disabled, it will only appear at the start of the round).
- **Money on dead players (horizontal mode)**: Displays a player's money when they are K.O. (already available in vertical mode).

### Fixes

- **Map name not displaying in certain games**: At the top left of the HUD, either the map being played or the configured BO will now be displayed.
- **Fix for utility on the minimap**: Utility trajectories on the minimap have been fixed.
- **HUD launch optimization**: Improved server queries to retrieve player data, etc.
- **Missing translations**: Added missing translations.

## 2.0.1

### New features

- **Remote Configuration for Teams/Players**: We have transferred your entire configuration to one of our servers. This allows you to retain your settings when changing PCs or to share your configuration with someone else.
- **Automatic Display of Pro Players/Teams**: Pro player and team data now automatically appear on the HUD, with no additional setup needed. We’ve collected over 100 teams, logos, and player images for you.
- **MVP Player Animation**: When a player scores more than 3 kills in a round and their team wins, an MVP animation will highlight their performance!
- **Player Number Design**: In horizontal mode, player numbers have been added to their cards (with the focused player highlighted).
- **HUD Redesign**: Fresh new look! The software interface, especially the configuration panel, has been redesigned for a more modern experience.

### Fixes

- **Vertigo Minimap Image Fix**: The Vertigo minimap image now displays correctly.
- **Team Flame Bug Fix**: Resolved the issue where team flames would persist after a side switch.
- **New Flame Design**: Player flames in horizontal mode have been revised.
- **Improved Money Visibility**: The money display in horizontal mode has been enhanced, providing better visibility during buy rounds.

## 1.2.6

### New features

- **New team logo**: A brand-new design for the team logo has been added.
- **MyHUD heats up**:
  - Players on fire: If a player gets more than 3 kills in a single round, their icon will be set ablaze.
  - Team on fire: If a team wins more than 4 rounds in a row, their icon will be surrounded by flames.
- Redesign of the BO3 / BO5 layout with 1 round displayed every 2 rounds during freezetime instead of every 5 rounds.

### Fixes

- **BO3 Display**: Fixed an issue with the display when teams switch sides in BO3 matches. Now, the score and team information will be shown correctly after the side change.

## 1.2.4

### Fixes

- Two modifications to the minimap:
  - Added a subtle glow around player dots to improve visibility, especially with darker color choices
  - Added adaptive contrast for player numbers on the minimap
- Enlarged and readjusted the image of the focused player (in the central frame)
- The display in the top left corner now correctly shows which team picked the map in a BO3/5 if the team is customized

## 1.2.3

### New features

- Player colors on the minimap are now synchronized with HUD colors (change in the config to sync them).
- Polishing the end-game scoreboard:
 - New animation for the end-game scoreboard, it's smooth and pretty, let us know what you think.
 - Display of the map MVP based on K/D, in a nice golden frame.
- In the "maps" tab, if you don't configure anything, the map you're currently viewing will be displayed by default in the top left!
- Revamped "MyHUD" CFG, no more binds, you can simply type "exec MyHUD" in your console to disable the game's default HUD directly.
- Review and update of the "help & tutorials" tab in the app.

### Fixes

- The timer no longer weirdly drops in the middle of the screen at round 0.
- The timer used to show 1:00, then 60, then 0:59 during each round. The countdown now correctly goes from 1:00 to 0:59.
- Round 25 was not recognized as overtime.
- Changed the ports of the entire application and configuration files to avoid interference with other software/HUDs.
- Removed the background video from the software for optimization.
- Player names who plant or defuse the bomb are correctly overridden if you change their nickname in the "Players" tab.
