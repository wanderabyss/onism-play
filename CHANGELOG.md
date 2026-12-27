# Changelog

User-facing release notes for Onism Play. Downloads: https://play.onism.ai/download/

## 2.50.0 - December 26, 2026

A 3D Library view, short game descriptions from AI on your Mac or a cloud provider you choose, game details from the web, sorting by score and size, and less memory for game art.

- **NEW: 3D Library.** A list of your games beside a large 3D case of the selected one, with Play, a short description and its achievements. It is the starting view unless you picked another.
- **NEW: Short game descriptions.** If Apple Intelligence is on, it shortens long store texts on your Mac. Or use Gemini, OpenAI or Claude with your own API key; your provider bills you.
- **NEW: Game details from the web.** With Claude or OpenAI, picking a game in the 3D Library looks up time to beat, age rating and play modes, with links to the sources. On unless you turn it off.
- **NEW: Explain a failed launch with a cloud provider.** Used only if you choose one and press Explain. Read the text first with Show what's sent. Names and sign-in details are masked, but some personal details may remain.
- **NEW: You decide when your provider is asked.** Automatically when you select a game, or only when you ask. One button gets what is missing for all installed games. API keys are saved in the macOS Keychain.
- **NEW: Scores, sizes and filters.** Sort by Metacritic or size, or filter by achievements. Store pages show Steam player ratings for games without a score, and open on your installed games if you have any.
- **IMPROVED: Sidebar and Play page.** Steam, Epic Games and GOG have their own sidebar entries with the number of installed games. The featured game on Play has a larger title and, if known, its Metacritic score.
- **IMPROVED: Less memory for game art.** Tiles and rows load art at the size they are drawn. Starting a game clears artwork from memory and keeps little until it ends.
- **FIXED: Steam page and Table selection.** Close Steam shows only while Steam is open, and Open Steam can bring back its window. In Table, a click on empty space no longer clears the games you ticked.
- **FIXED: Right game details for titles in other scripts.** A new lookup no longer gives a title in Japanese or another non-Latin script another game's Steam details. A wrong match saved earlier can stay up to 30 days.

## 2.48.0 - December 19, 2026

Safer profiles and bottle actions, better TV Mode and Welcome, save snapshots, a trophy summary, a Calendar tab, storage cleanup and a disk chart in Downloads.

- **FIXED: A game keeps its own profile and logs.** OptiScaler, Return and TV Mode save a profile only for the game on screen. Logs opens that game's newest log, and another game's diagnosis is dropped.
- **FIXED: Safer bottle, download and save actions.** Reset bottle refuses while a game or its wineserver runs. A failed download keeps its own error, a paused row says Resume, and a local save copy reads On this Mac, not Synced.
- **FIXED: Shortcuts and sign-in.** Reserved shortcuts such as Command-Q are refused and clashes are shown. A pasted Epic authorizationCode= address works, web sign-in can be retried, and Open Steam runs Wine.
- **FIXED: TV Mode, Welcome and window shortcuts.** TV Mode offers the update choices for outdated Epic and GOG games, and overlays block clicks behind them. Welcome fits at 150%, and shortcuts bring the window forward.
- **NEW: More on the game page.** Create an app shortcut for a game, keep and restore save snapshots, see frame pacing and stalls from the last log, set the DXMT scale, and choose Command keys per game.
- **NEW: Command palette, Now Playing and library tools.** The palette can enter TV Mode, open logs, stop or focus a game and jump to a store. Now Playing shows the game's art, and the library can edit custom games and multi-select.
- **NEW: Storage, queue and Activity.** Settings shows what uses storage, with a cleanup for each, and removes engines one by one. Downloads can be reordered. Activity has a filterable, exportable Sessions list.
- **NEW: A trophy summary and a Calendar tab.** Achievements open with a trophy summary, and game pages show up to three rarest earned trophies. A Calendar tab shows time played per day and the games on the picked day.
- **NEW: A Mac check and display notices.** Settings checks Apple Silicon, macOS, free disk and memory. A launch shows the display notices it used to drop.
- **IMPROVED: A narrower spatial audio overlay and a disk chart.** The PHASE overlay is narrower and keeps one size as audio changes. Downloads shows disk space as a pie chart and works out time left from the measured speed.

## 2.47.5 - December 18, 2026

Closes the December audit follow-up: safer saves and installers, spatial audio recovery, display restore after a crash, and a software bill of materials.

- **FIXED: Cloud saves and installers.** Cloud saves no longer follow a folder link out of the bottle, a failed restore keeps the live save, and SHA-1 installer signatures are refused unless the exact file is allowed.
- **FIXED: Quit, game links and updates.** Quitting stops the helpers cleanly, Welcome no longer greys out its own sheets, game links reach the right window, and the updater no longer depends on a window.
- **FIXED: Spatial audio recovery.** Spatial audio rebuilds its sounds after an engine restart, the head-tracking helper works from paths with spaces, and the audio bed no longer waits on a lock.
- **NEW: Display restore after a crash.** The app records the display mode it changes and puts it back at the next launch, but never while the earlier game is still running.
- **IMPROVED: A faster library.** Screens no longer read files while they draw, downloads share one progress stream, and the library code is split into smaller parts.
- **IMPROVED: One tuning table for desktop and TV.** Desktop and TV Mode use the same setting names and help text, and the OptiScaler switch locks while a game is starting.
- **IMPROVED: Release checks.** Each release carries a software bill of materials, release notes come from one notes file, and every test suite runs without touching real data.

## 2.47.0 - December 15, 2026

TV Mode now fits screens from 720p to 4K and shows your achievements. Progress bars are neutral, not red, and several memory and audio fixes land.

- **NEW: Achievements in TV Mode.** The TV home screen shows how many you've earned and your latest unlock. A new Achievements button opens them full screen with All, Not earned and Earned filters.
- **IMPROVED: TV Mode fits 720p to 4K.** Text, buttons, spacing and art are sized to the screen, and the text is a little lighter. If full screen does not finish, TV Mode fills the screen anyway.
- **IMPROVED: Readable TV home screen.** Titles, the header and the shelf stay readable over bright art, logos and text. Wide background art is sharper and fades into black.
- **IMPROVED: Neutral progress colour.** Progress bars, the achievement check's ring and the icons and pills for work in progress are no longer red, so running work doesn't look like a failure.
- **IMPROVED: Differentiate without colour.** With this macOS setting on, the idle menu-bar mark is hollow, a held bumper or clicked stick is marked by shape, and the chosen trophy tier has a heavier outline.
- **IMPROVED: GOG helper 1.4.1.** A failed write keeps the files that finished, so trying again doesn't start over, and cancelled downloads stop more cleanly. The updater is now Sparkle 2.11.0.
- **FIXED: Easier to read in light mode.** Warnings, the controller test's messages and small details such as version numbers and shortcut hints use darker text. Explanations status pills stay on one line.
- **FIXED: Finished spatial sounds are released.** With spatial audio, a moving sound that has ended is released right away instead of being kept until the game lets go of it.
- **FIXED: Less left running in long sessions.** A failed Epic download leaves no background check running, and closing Add Game stops its installer check. Very long helper lines no longer grow memory.

## 2.46.0 - December 13, 2026

Onism Play fixes common problems by itself, each store can use its own engine, achievements become cards, and Overview and Sessions are redesigned.

- **NEW: Fix problems automatically.** A new switch in Settings → Diagnostics & firewall → Problems, on by default. When something fails, Onism Play tries one fix and says what it changed.
- **NEW: A failed launch is retried once.** Onism Play returns to the settings that last worked, or switches graphics, and starts the game again, with Undo on the game page. A failed fix isn't tried again.
- **NEW: .NET when a game needs it.** A game that fails because it is a .NET program gets Wine Mono installed into its environment and starts again, unless an engine used there already includes it.
- **NEW: Engine repair and downloads that recover.** A pinned engine with missing files is repaired from a copy on this Mac. Epic and GOG downloads retry after connection drops and resume after a quit.
- **NEW: An engine for each store.** Each store's page has an Engine menu for its games, launcher and Steam itself. Ubisoft, EA and Rockstar list only D3DMetal or DXMT engines.
- **NEW: Libraries sync on their own.** Each store's page shows when its library last synced, and libraries refresh every 30 minutes when no game, download or other sync is under way.
- **NEW: Achievement cards you can sort and open.** Showcase or Tiles cards, sorted by Earned, Rarity or Grade, filtered by tier or Not earned, with a detail sheet and Platinum effects.
- **IMPROVED: Redesigned Overview and Sessions tabs.** Totals across the top, weekly and weekday play charts, sessions grouped by month, and the latest and rarest achievements as cards.
- **IMPROVED: Richer trophies and steadier store helpers.** Tier colours, Steam global rarity and full-size GOG and Epic art. Comet is retried if it stops as it starts, and expired Epic and GOG sign-ins are renewed.
- **FIXED: Trophy pop-ups and quitting.** The GOG trophy status no longer lingers, a trophy isn't announced twice, and no game can start while Onism Play is quitting.

## 2.40.0 - December 9, 2026

Epic and GOG games show a trophy pop-up when you unlock an achievement, and GOG games now record their achievements.

- **NEW: Trophy pop-ups for Epic and GOG games.** A trophy card appears over the game when you unlock an achievement, tinted by its rarity. The store is asked every 30 seconds, so it can arrive a little late.
- **NEW: GOG achievements are recorded.** Comet, an open-source helper downloaded on your first GOG launch, records unlocks on your account. GOG GALAXY is not needed.
- **FIXED: Steam overlay and the Settings menu.** Steam's in-game overlay loads again for games started through Steam, and the Onism Play menu lists Settings once.

## 2.39.15 - December 7, 2026

A fixed sidebar and a new Stores page, and store launchers now close with Onism Play.

- **NEW: A new Stores page.** Each store has a card with art from your own games, and a Controllers menu sits before TV Mode.
- **IMPROVED: One fixed sidebar.** Engines, Graphics and Controllers are in Settings, each game is tuned on its own page, and Library opens on Installed.
- **FIXED: Launchers and Steam stay out of the way.** Quitting closes the store launchers when no game is running, and syncing another store no longer opens Steam.

## 2.39.3 - December 6, 2026

A GOG repair shows "Checking files… N%" instead of sitting at 0%, and hero art is cropped evenly from both sides in a narrow window.

- **FIXED: GOG Repair no longer looks stuck while it checks files.** Downloads, the game page, the library tile and the File check card show "Checking files… N%", measured from what GOG's helper reads.
- **FIXED: Hero art no longer loses its left side in a narrow window.** Hero art is cropped evenly from both sides, so a centred title stays whole, and a game page's header is taller in a wide window.
- **IMPROVED: A running file check is a neutral card.** The accent stays on the card's icon and progress bar, and its Cancel stops a repair's check.

## 2.39.0 - December 6, 2026

Quitting right after an update no longer empties the library, and failed launches keep a masked log for 3 days ready to share.

- **NEW: A failed launch's log is kept for 3 days to share.** A masked copy of a failed launch's log is kept for 3 days. Game Tune's Last launch card offers Share log… and Show in Finder.
- **FIXED: Explain works with Ollama thinking models, and GOG Repair finishes.** Ollama thinking models now answer instead of returning nothing, and GOG Repair no longer loops on games with support files.
- **FIXED: Updating no longer empties the library.** Quitting in the first seconds, as after an update restart, saved an empty game list. The library is now never saved before it is read, and is saved on quit with no window open.

## 2.38.3 - December 5, 2026

Settings → Credits now says Legendary is included in the app, names the bundled 0.21.1 release and links the official legendary-gl project.

- **FIXED: The Legendary credit matches what ships.** It said Legendary was downloaded when first needed and linked another project. It now says it is included in the app, names 0.21.1 and links legendary-gl.

## 2.38.2 - December 5, 2026

The Wine source link in Settings → Credits → View licenses now names the archive for the version you run. The 2.38.0 and 2.38.1 notices named the 2.21.0 archive.

- **FIXED: The licenses notice links this version's Wine source.** It now names the source archive for the version you run, and packaging stops if a copy of the notice would name another version's archive.

## 2.38.1 - December 5, 2026

After a failed launch, Explain now lists what to try, shows the log line it relied on as written, and leads with the store's repair for a missing file.

- **IMPROVED: Explain lists what to try next.** The card lists general steps in Onism Play's own words, not the model's, including when no failure shows in the log. A log filtered by a launch option is named first.
- **IMPROVED: Explain shows the log line as written, and repair first.** "Based on" shows the log line with its original quotes and slashes. For a missing file in an installed Epic or GOG game, Verify and repair (Repair for GOG) is the first step.
- **FIXED: Explain no longer guesses from Onism Play's own lines.** When the only evidence is a line Onism Play wrote, such as the exit line, the card shows a not-clear area and general steps instead of a guessed area.

## 2.38.0 - December 5, 2026

Epic and GOG games show updates and can be updated, checked and repaired. A failed launch can offer an Explain written on this Mac, and the last good run's frame rate can show.

- **NEW: Updates, verify and repair for Epic and GOG games.** A game's page shows when the store has an update and can update it; Play asks first. Epic can verify and repair its files, and GOG can repair.
- **NEW: Explain a failed launch.** After a failed launch, Game Tune can say in two sentences what the log shows, written on this Mac by Apple Intelligence or a local Ollama model you choose.
- **NEW: See how the last good run performed.** With Metal HUD metrics on, the settings-that-worked card and Game Tune show the last good run's frame rate.

## 2.34.1 - December 2, 2026

After a failed launch a game can offer its last working settings, Activity can show earlier weeks and months, and downloads, engine builds and the Engines page are steadier.

- **NEW: Go back to the settings that worked.** After a failed launch, the game page and Game Tune offer to restore the last clean run's engine, graphics and launch options, with Undo.
- **NEW: Browse earlier weeks and months in Activity.** Arrows beside Week and Month step back through your play history, so a new month no longer looks empty.
- **IMPROVED: Steadier downloads, engine builds and Engines page.** Download pauses are kept, helper output is no longer lost, Engine 1.x builds check disk space, and Engines cards stay inside their columns.

## 2.32.8 - December 2, 2026

A failed GOG write is no longer shown as installed, stalled GOG downloads say they are retrying, and the spatial audio monitor follows the stream a game plays on.

- **FIXED: A failed GOG write is not an install.** If the GOG downloader cannot write a file, the game stays unfinished and you are asked to check free disk space and try again.
- **IMPROVED: Stalled GOG downloads say they are retrying.** The row shows Retrying (n of 3), and after three reruns that get nowhere the install stops and can be resumed.
- **FIXED: Audio monitor follows the playing stream.** When a game pauses one surround stream and plays on another, the monitor and overlay move to the stream that is playing.

## 2.32.6 - December 1, 2026

The Play banner now fills tall windows instead of leaving them partly empty, and its shading leaves more of the artwork clear.

- **IMPROVED: A bigger Play banner.** In tall windows the banner takes the space the shelves leave free. In other windows it can grow to 640 points, up from 420.
- **IMPROVED: More artwork, less shadow.** In a tall banner, the dark shading behind the text now stops above it, so more of the artwork shows.

## 2.32.5 - November 30, 2026

Engine 1 is now built on your Mac from Wine 11.23, stalled GOG downloads restart themselves, and spatial audio speakers light from every stream.

- **NEW: Engine 1.0.3 on Wine 11.23.** Built on your Mac from the WineHQ source. It needs Homebrew build tools, asked for first, and takes several minutes. Installed engines are left alone.
- **FIXED: Stalled GOG downloads restart.** A download that stops advancing restarts and continues from disk, and stops with a Resume message if restarts get nowhere.
- **FIXED: Spatial audio speakers light up.** When a game opens several surround streams and plays on only one, the monitor and overlay now light the speakers that have sound.

## 2.32.0 - November 30, 2026

A simpler Play screen, a glass toolbar and sidebar, redesigned Stores and Activity, and achievement checks that ask only about what changed.

- **IMPROVED: A calmer Play screen with macOS 27 glass.** Play is a hero and three rows. Artwork runs under a glass toolbar and sidebar, pages use wide windows, and the Library filters as you type.
- **NEW: Activity, achievements and Stores.** Click a day to see what you played, search achievements by game, see playtime by store. Checks ask only what changed. Stores is redesigned.
- **NEW: Metacritic scores for your library.** Looked up in the background: game titles and Steam app IDs go to Steam, GOG product IDs to GOG. Turn it off in Settings, Store accounts.

## 2.31.0 - November 30, 2026

Watch downloads live, choose which game downloads first, and see DLSS options in D3DMetal games with MetalFX on.

- **NEW: See and prioritize downloads.** A live speed panel on Get, and Download first for Epic and GOG. Get now shows downloads only.
- **IMPROVED: DLSS options in MetalFX games.** D3DMetal games with MetalFX on now see NVIDIA NGX; their options and behaviour may change.
- **FIXED: Licenses, memory readout and engine builds.** Apple's license is shown correctly, the memory peak survives Stop, and engine builds can download Wine again.

## 2.30.0 - November 24, 2026

See how much memory each game used, find Game Tune settings in five tabs, and use the Rockstar launcher with Epic games. Some Rockstar games don't run yet.

- **NEW: Last session memory use.** Each game shows its last session's peak memory next to its video memory budget, and enhanced memory reporting now counts reclaimable memory.
- **IMPROVED: Game Tune in five tabs.** Launch, Display, Graphics, Audio and Advanced replace one long page, on a game's page and on the sidebar's Game Tune page.
- **NEW: Rockstar launcher on engine 2.0.** The launcher opens and signs in, and Red Dead games from Epic start through it. Rockstar, Ubisoft and EA pages can delete their launcher. 32-bit and anti-cheat games don't run yet.

## 2.26.2 - November 21, 2026

Steam games return to Play when you close them, launch with one request, and Steam closes when Onism Play quits.

- **FIXED: Steam games return to Play when the game closes.** Onism Play watches a Steam game from launch, so closing it clears Playing even while Steam stays open.
- **FIXED: Steam launches are reliable.** Play sends Steam one request and shows Starting until the game runs, then returns to Play with a notice if it never starts.
- **IMPROVED: Steam closes when Onism Play quits.** Quitting asks Steam in Onism Play's own bottle to exit, never force-closing it while a game runs. Game Tune cards also stop repeating.

## 2.21.0 - November 15, 2026

New surround bass controls, clearer game settings, and fixes for artwork, launch options and memory reporting.

- **NEW: Surround bass controls.** Choose Off, Blend or Center bass, adjust its level, and recenter head tracking with Control-Command-R.
- **IMPROVED: Clearer game settings.** Find Launch, Display, Graphics and Audio settings faster, with cleaner game details and more flexible layouts.
- **FIXED: More reliable game setup.** Fixes Steam artwork recovery, saved launch options, game memory reporting and a head-tracking Motion permission crash.

## 2.17.0 - November 12, 2026

Minor release. Onism Play asks once, then installs Homebrew and the engine build tools for you in Terminal, and offers to build the bottles too.

- **NEW: One-click build tools.** When Homebrew is missing, Set up build tools opens Terminal and installs Homebrew and the engine build tools for you. Nothing runs until you press the button.
- **NEW: Build the bottles too.** After the tools are ready, choose Yes or Not now to build the Epic and GOG bottles. Not now leaves a Build Bottles button in Engines.
- **IMPROVED: Clearer permission sheet.** The sheet says what the button starts, lists the tools first and is large enough to read without scrolling.

## 2.16.0 - November 12, 2026

Minor release. Onism Play has a single menu bar icon from launch, with Continue playing when idle and the Spatial Audio monitor during spatial games.

- **NEW: One menu bar icon.** Onism Play now shows one menu bar icon from launch. Its popover has Continue playing, Settings, the version Quit and a Show Onism Play option for when the window is closed, and switches to the Spatial Audio monitor while a game plays with spatial audio.
- **IMPROVED: Close game keeps the app open.** Close game in the monitor now ends only the running game. Onism Play stays open, and Quit is its own action.
- **IMPROVED: Matching glass popovers.** The idle and Spatial Audio popovers share the same glass panel, compact header and gold action chips.

## 2.15.3 - November 12, 2026

Patch release. The command line tool says when it is already installed, Engines uses its empty space, and the Command Palette and Settings shortcuts work from any window.

- **FIX: Command line tool shows Already installed.** In Settings, Command line tool, the button now reads Already installed (disabled) when the tool is linked to this app, instead of offering to install it again.
- **FIX: Engines build commands on the right.** Or build in Terminal moves to the right column of Engines, under Which engine, so the left column is shorter.
- **FIX: Command K and Command comma.** Command-K opens the command palette in the main window even when Settings is in front, and Command-comma always opens and fronts Settings.

## 2.15.2 - November 12, 2026

Patch release. Game shortcuts has a new Open Settings shortcut that works from any app.

- **NEW: Open Settings shortcut.** Press Control-Command-comma from any app, including with a game in front, to open Settings. It can be changed or turned off in Settings, Game shortcuts.

## 2.15.1 - November 12, 2026

Patch release. The bottom of the main sidebar is now the version on the left and a bare Settings gear on the right, and the Bottles list moved into Settings.

- **IMPROVED: Cleaner sidebar footer.** The version sits on the left and a bare Settings gear on the right, replacing the wide Settings button and the build line.
- **IMPROVED: Bottles have their own Settings section.** The per-store Wine environments moved from the Engines page to a Bottles section in Settings, with Browse above Reset on each row.

## 2.15.0 - November 12, 2026

Minor release. Settings is now a section list on the left and the chosen section on the right, and About is a Settings page with the full version and build number.

- **NEW: Two-panel Settings with search.** A section list with a search field on the left and the selected section on the right. The window opens smaller and remembers the last section.
- **NEW: About page.** App icon, version and build number, with icon links for the website, GitHub and a Credits page with the third-party licenses.

## 2.14.3 - November 12, 2026

Patch release. After you allow Wine through the firewall, Settings keeps saying so instead of the card disappearing.

- **FIXED: Firewall access stays visible in Settings.** Once Wine is allowed through the firewall, Settings keeps showing it as granted, including after a restart, instead of the card disappearing.

## 2.14.2 - November 12, 2026

Firewall banner, Steam session ending fix.

- **IMPROVED: The Allow Wine offer now shows as a banner above every page.** The Allow Wine offer now shows as a banner above every page, so you see it where the firewall pop-ups happen.
- **FIXED: A Steam game with a symbol in its name.** A Steam game with a symbol in its name (such as War in the North™) no longer stays on Playing after you close it.
- **IMPROVED: Launching skips a redundant Wine step.** Launching skips a redundant Wine step, and each launch log now records how long the pre-launch steps took.

## 2.14.1 - November 12, 2026

Clearer Homebrew setup for Engine 2.0.

- **IMPROVED: Homebrew install steps in setup.** When Engine 2.0 needs Homebrew packages and Homebrew is missing, setup now shows the steps, the official install command, an Open Terminal button and a link to the install guide on the website. Check again continues the build.
- **IMPROVED: Smaller Play pill.** The Play pill in the app's header is smaller.

## 2.14.0 - November 12, 2026

One step to stop the macOS firewall pop-ups.

- **NEW: Allow Wine through the firewall.** macOS kept asking whether Wine's helper programs may accept incoming connections. A new Allow Wine button in Settings and setup adds them to the firewall's allowed list with one administrator prompt. The firewall stays on, and a program Wine has not run before can still ask once.

## 2.13.1 - November 12, 2026

Fixes for launching and ending Steam games.

- **FIXED: Games set to a missing engine now launch.** A game pinned to an engine that is no longer installed used to fail to start. Onism Play now uses another engine and tells you.
- **FIXED: Steam sessions end properly.** A Steam game no longer shows Playing when only Steam is open, and its session ends when the game or Steam quits.
- **IMPROVED: Open Steam goes to the game.** Open Steam on a game, and Play, now show that game's page in the Steam library. Launch errors also show their real message.

## 2.13.0 - November 12, 2026

Steam handles its own games, and setup explains engines and the Apple toolkit.

- **NEW: Steam installs and deletes in Steam.** Steam games show Open Steam instead of Install and Uninstall. Download in the Steam client and the game appears in your library. The Steam page has one Open Steam / Close Steam button.
- **IMPROVED: Clearer first-run setup.** Setup offers Epic Games and GOG, confirms when you are signed in, and explains Engine 1.0 (DirectX 9–11) and Engine 2.0 (DirectX 12) with Apple's Game Porting Toolkit, so you choose which to download first.
- **FIXED: Clear message when updates cannot install.** Run from a disk image or Downloads, Onism Play now tells you to move it to Applications instead of failing to update.

## 2.12.0 - November 11, 2026

A readability fix and clearer credit for CrossOver.

- **FIXED: Readable Continue playing card.** The Continue playing card on the Activity page stays readable on artwork that has its own logo or banner.
- **IMPROVED: CrossOver credit.** Credits now name CodeWeavers' open-source CrossOver Wine, the source Engine 2.0 is built from.

## 2.11.0 - November 11, 2026

Onism Play can now update itself.

- **NEW: Automatic updates.** The app asks the first time you open it whether to check for updates, and you can change that any time in Settings.
- **NEW: Installs that wait for your game.** Updates install when you quit the app and wait for a running game.
- **NEW: Check for Updates….** Available in the app menu and in Settings, with the time of your last check.

## 2.10.0 - November 11, 2026

A new Activity page and achievements that sync on their own.

- **NEW: Activity, rebuilt.** Hours with a trend, your streak and best day, a calendar and a when-you-play heatmap, and one row per game.
- **NEW: Achievements sync in the background.** Every Steam, GOG and Epic game updates by itself, with rarity labels and the games closest to finished.
- **IMPROVED: Save backups in the Library.** Save backups moved from Activity to a button in the Library header.

## 2.9.0 - November 11, 2026

Controller test sheet, per-game pads and a quieter Play page.

- **FIXED: Test Vibration vibrates.** The test now plays a real buzz, and you can test the left and right motors separately.
- **NEW: Smarter controller test sheet.** Button names follow your pad, sticks are checked for drift, and DualSense pads get a light bar colour picker.
- **NEW: Per-game pad choices.** Hide a pad from one game (experimental). A game's PlayStation mode is now remembered after a restart.

## 2.8.1 - November 10, 2026

The audio monitor knows which headset head tracking follows.

- **FIXED: No false headset mismatch.** A renamed or look-alike headset no longer shows a false or missed mismatch in the monitor.

## 2.8.0 - November 10, 2026

PHASE audio monitor, in-game overlay and automatic engine link.

- **NEW: Audio monitor.** A menu-bar popover shows whether PHASE is rendering, the speaker layout, per-channel levels and head direction.
- **NEW: In-game overlay.** A click-through overlay toggled with ctrl-cmd-A, placed in a corner or dragged anywhere.
- **NEW: Restore original audio.** Put an engine's audio back to how it was from Tune → Engines.

## 2.1.0 - November 6, 2026

Surround sound on headphones, with AirPods head tracking.

- **NEW: PHASE surround.** Choose Off, PHASE Surround or Head-tracked Surround per game, in Tune and in TV Mode. It needs a PHASE-enabled engine.
- **NEW: AirPods head tracking.** Live status, plus recenter controls that stay available during play. Motion data never leaves your Mac.
- **FIXED: No freeze when switching games.** Cloud-save details now load in the background, and a running game is recovered if you reopen the app.

## 2.0.0 - November 5, 2026

A redesign: new Play page, floating sidebar and TV Mode.

- **NEW: TV Mode.** A full-screen mode for keyboard or controller, with its own library, game details and per-game Tune.
- **NEW: New Play page and sidebar.** A full-width hero, landscape shelves and a floating sidebar. Game Tune, Engines and Controllers each get their own page.
- **IMPROVED: Needs attention.** The library lists installed games with a known problem and says why.

## 1.29.0 - November 4, 2026

Hide a store you don't use.

- **NEW: Hide store.** Every store page has a Hide store button. Hidden stores come back from the bottom of the Stores page, and their games stay in your library.

## 1.28.0 - November 4, 2026

The whole hero image, and a shortcut to minimize your game.

- **NEW: Minimize game shortcut.** Press ctrl-cmd-M to hide the running game and return to Onism Play, and again to bring it back. You can change it in Settings.
- **FIXED: Hero image no longer cropped.** The Play banner follows the art's own shape, so the top and bottom of the picture show.

## 1.27.6 - November 4, 2026

The EA app runs on the Apple graphics engine.

- **IMPROVED: EA app on D3DMetal or DXMT.** Like Ubisoft Connect, the EA app now uses an engine with D3DMetal or DXMT, so DirectX 12 games started from it can run.

## 1.27.5 - November 4, 2026

Clearer EA and Ubisoft pages.

- **IMPROVED: Account first.** Launcher store pages show the account state and main action first, with a neutral note instead of a warning about how these stores work.
- **IMPROVED: Set up engine.** On an install with no Wine engine yet, the main button says Set up engine instead of an Install button that fails.

## 1.27.2 - November 4, 2026

Your EA games, not just installed ones.

- **NEW: Owned EA games.** Sync library on the EA app page now lists the games your EA account owns. Install opens the EA app.
- **IMPROVED: Ubisoft install uses the right engine.** Ubisoft's Install now starts the launcher on the same engine as its games.

## 1.27.0 - November 4, 2026

Your Ubisoft Connect library, and Install from Onism Play.

- **NEW: Owned Ubisoft games.** Sync library now lists every Ubisoft Connect game you own, not just installed ones.
- **NEW: Install from Onism Play.** Install opens the game's install in the launcher. Finish there, then sync again.

## 1.26.1 - November 4, 2026

Open launcher no longer looks dead.

- **FIXED: Stuck launcher restarts.** Open launcher on Ubisoft Connect or the EA app now restarts a launcher that is already running.
- **FIXED: No blank Ubisoft window.** Ubisoft Connect now starts with the same rendering switches as the EA app, so its login page draws.

## 1.26.0 - November 4, 2026

Ubisoft Connect and the EA app.

- **NEW: Two new stores.** Ubisoft Connect and the EA app appear on the Stores page, in the library filter and in the environment list, each with its own bottle.
- **NEW: Install and sync.** Each store page installs the launcher, opens it to sign in and syncs the games you install through it.

## 1.25.0 - November 4, 2026

A calmer Play screen.

- **IMPROVED: Full-width shelves.** Recently played and Installed stack at full width, with evenly sized posters and quieter section headers.
- **FIXED: Readable in dark mode.** The glow behind bright artwork is fainter, so text over it meets the 4.5:1 contrast target.

## 1.23.0 - November 4, 2026

Themes, engine builds from the app, and a more tactile Play screen.

- **NEW: Color themes.** Pick Cream, Midnight, Graphite or Theater in Settings, plus a Light, Dark or System toggle in the toolbar.
- **NEW: Build engines from the app.** Build Engine now works from the installed app, and the Engines page has an Apple Game Porting Toolkit card.

## 1.22.0 - November 4, 2026

The onismplay command ships inside the app.

- **NEW: Command line tool.** Install the onismplay command from Settings. If the app moves, Settings says so and Reinstall repairs the link.

## 1.21.0 - November 4, 2026

About credits every third-party component.

- **NEW: Credits and licenses.** The About window lists the software Onism Play is built on, with licenses and links. View licenses opens the full notices.

## 1.20.0 - November 4, 2026

Fully renamed.

- **IMPROVED: One name everywhere.** The app, command-line tool, data folder and packaging all use the Onism Play name. Your library, saves, bottles and engines move over on first launch.

