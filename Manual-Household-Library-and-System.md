# Manual: Household, Library and System

*This page mirrors the in-app manual (the HELP tab in Setup). Words in capitals are labels you will see on screen.*

[Getting Started](Manual-Getting-Started) · [Channels](Manual-Channels) · [Programming](Manual-Programming) · [Picture, Sound, Guide and Theme](Manual-Picture-Sound-and-Themes) · **Household, Library and System** · [Special and Virtual Channels](Manual-Special-Channels) · [Using the Setup Screen](Manual-Using-the-Setup-Screen) · [The Plug-ins Tab](Manual-Plugins-Tab)

## 6.1 Volume Controls

The box has two separate volume levels — CONTENT (your shows) and COMMERCIAL/BUMPER — both set as a percentage you can adjust live with the +/- keys. Turn up the commercial volume if your ads always sound quiet, or down if they blast.

**NOTE:** Any individual channel or block can set its own volume, which always overrides the two sliders above.

VOLUME LEVELER (PICTURE & SOUND › SOUND) plays shows, movies and commercials at one steady loudness. Each file is measured end to end once in the background, and everything is turned down to a house level picked from your own shows (House level, blank for Auto), so turn the TV up a little once. ON evens out files; SMOOTH also evens out loud scenes inside a show. A file not measured yet starts at a typical ad’s or show’s level, never at full volume.

VINTAGE CRT AUDIO FILTER & SFX softens the sound a bit and can add a faint hum and mechanical click sounds, for that old-TV-speaker feel.

## 6.2 The Companion App (Phone Browser Page)

Enable COMPANION APP LAN ACCESS (REMOTE + SETTINGS + FILES) in the Companion App plugin, save, and restart. Its pairing link opens a full remote in any browser on the same WiFi; the short code is exchanged for a private session before controls or channel data are available.

**NOTE:** This only works on your home WiFi, not over cellular data or from outside the house.

**TIP:** If the remote page won't load, double check your phone is on the exact same WiFi network as the box (not a guest network) — that's the most common issue.

## 6.3 Watching on Other Screens (The LAN Viewer)

WATCH ON OTHER DEVICES is off by default. Enable it, save, and restart, then open its pairing link on a laptop, tablet, or second TV. The viewer receives schedule data and opaque media ids, never host filesystem paths.

**NOTE:** Each paired viewer is an independent read-only instance of the channel lineup and can tune locally without changing the main box.

There's also an early Android TV app included in this project for a proper big-screen version of the same viewer, if you're comfortable building it yourself.

## 6.4 The Party Page (Guest Bulletin & Jukebox)

When the PARTY channel (see SECTION 7) is enabled and RerunTV restarted, it shows a pairing QR code for the guest page. Guests need no account, but must use that host-issued link before posting or controlling party features.

From that page, a guest can: post a photo or short video to the screen, send a text-to-speech announcement, play a sound effect, join a trivia round, submit a caption contest entry, vote for what plays next, check in on the guest wall, and — if the jukebox is turned on — add or vote to skip a song.

**TIP:** The QR code shows right on screen whenever the PARTY channel is idle, so guests can just scan it — no need to read a URL out loud over the music.

**NOTE:** Anything posted from the party page only lasts for that session — it's not saved permanently, and clears out the next time the box restarts.

## 6.5 The Android Companion App and Connected Devices

There's also a separate Android app (different from the browser remote above) with quick-tap favorite channels you set up yourself, plus the same core remote controls — a faster option if you're often using just one hand.

Its SCREEN tab shows what the TV is showing right now (a setup page, a dialog, the TV menu, the guide or a plugin page) and lists every button, switch, list and text field on it. Tap one to press it, pick a choice, move a slider, or type into a field with the phone's keyboard. Its D-pad, OK, BACK and MENU work the way the box's own remote does. Plugin, network, update, backup, PIN lock and PC power controls are listed but locked; change those on the box.

MORE › SCHEDULE CALENDAR on the app shows each channel's month the way SCHEDULE › CALENDAR does here. Add a block for a day, change a block's dates, hours, days, priority and how it runs, pick its folder from your channel folders, remove it, or override one day of a daily or weekly block.

CONNECTED DEVICES shows every remote, viewer, and party guest currently active on your network. NOTE: A device drops off this list about 30 seconds after it stops checking in — think of it as "who's active right now," not a permanent list.

## 6.6 Backing Up Your Settings

**CAUTION:** Your settings are backed up automatically on a rotating basis, and you can also click "snapshot now" any time for a manual backup. If something ever goes wrong, click "RESTORE" next to any backup to roll back to it — and if that wasn't what you wanted, Ctrl+Z undoes even that (see SECTION 8).

**TIP:** Give an important backup a LABEL (like "before reorganizing cartoons") and PIN it so automatic rotation never removes it. PREVIEW shows channel, title-count, schedule, and box-setting differences before you restore.

A few big changes save a named restore point first, without you asking: importing a config, settings or channel, applying a channel preset, and relinking a folder.

## 6.7 Opt-In Library Synchronization

LIBRARY SYNC is off by default. When enabled, it checks only the folders already linked to your channels, either after startup or at your chosen interval, and adds new titles automatically.

Likely renames preserve your title, tags, and other metadata only when the match is unambiguous. Missing titles are reported but kept by default; automatic removal is a separate warned option you must explicitly enable.

## 6.8 Staying On Schedule and Staying Awake

Two settings in SYSTEM › POWER keep a long unattended session honest.

KEEP THE DISPLAY AWAKE holds off your monitor's screensaver and sleep timer while the set is powered on. Playing video normally keeps a screen up by itself, but a plugin channel, a NO SIGNAL card, or an open guide is a still picture as far as your computer is concerned. Powering the set off, including into AUTO STANDBY, releases it again immediately.

KEEP PLAYBACK IN SYNC re-checks every 20 seconds that the picture is still at the point the schedule says it should be, and eases it back if it has fallen behind. This matters most after the computer sleeps and wakes, when the wall clock has moved on but the video has not. It also covers a file that stalls long enough to lose its place.

**NOTE:** Turn the sync option off if your media lives somewhere slow enough that you would rather sit through an occasional stall than be moved past it. Everything else about the schedule is unaffected either way.

## 6.9 Updates and Beta Releases

RerunTV is in beta, and releases are numbered like 0.2.0-beta.7: the first part is the version, and the number after beta only goes up, so a higher one is always newer.

In SYSTEM, the UPDATE POLICY setting decides when updates happen: BEFORE APP OPENS — INSTALL AUTOMATICALLY, AFTER APP OPENS — INSTALL WHEN I QUIT, AFTER APP OPENS — ASK WHEN READY, ONLY WHEN I ASK, or NEVER. CHECK NOW looks for a newer build right away, and HELP › WHAT'S NEW lists what changed.

Your channels and settings live in the userData folder next to the app, and a backup is taken before an update installs, so an update keeps your lineup.

**NOTE:** Beta installers are not code-signed, so Windows SmartScreen may warn the first time you run one. Choose "More info" and then "Run anyway" if you downloaded it from the project's own GitHub releases page.

## 6.10 Shutting Down the PC From the Box

If RerunTV is the only thing your computer does, you can turn the whole PC off from the couch. It is off by default.

Switch on ALLOW SHUTTING DOWN THE PC FROM RERUNTV (SYSTEM › POWER). The TV menu then has SHUT DOWN PC, and so does the companion remote. Both ask first, then count down 20 seconds on the screen and on the phone, with CANCEL on either.

A second switch, SHUT DOWN THE PC WHEN THE BOX IS TURNED OFF, makes the box's own power-off (P, the remote's power button, or the TV menu) shut the computer down too.

**NOTE:** AUTO STANDBY and the screen turning itself off never shut the PC down, only a power-off you choose.

## 6.11 Profiles, Recordings and Watching Together

The HOUSEHOLD section is for sharing the box. WHO'S WATCHING holds a profile per person: favorites, hidden channels, reminders, recordings, resume points and viewing history belong to the selected profile, while the channels and programming stay shared.

ON DEMAND & DVR › DVR lists what this profile has asked to record. In the guide, pick a program and choose RECORD ONCE or RECORD SERIES. Click QUOTA to cap the space recordings use, KEEP to hold only the newest few episodes of each series, and SIMULATED TUNERS to limit how many recordings can happen at once, the way a real DVR could.

WATCH TOGETHER starts a shared session that another screen on your network can JOIN, so both stay on the same channel.

PARENTAL LOCK asks for a four-digit PIN before tuning to a channel or rating you restrict. CAUTION: The PIN starts as 1234, so change it before you rely on it.

## 6.12 The Media Library: Catalogue, Review and Smart Channels

LIBRARY keeps a catalogue of every file in the folders your channels use, so you can tag and find things without digging through folders.

CATALOGUE lists your linked folders. SCAN looks for new and changed files, and UPDATE LOCATION… fixes the paths if you moved a whole folder yourself. Nothing on your disk is ever moved, renamed or deleted from here.

REVIEW shows tag suggestions grouped by series or folder, so one decision covers a whole show. It can also READ NFO & TAGS so its suggestions use a show's real name. Accepting a suggestion only changes the catalogue; what airs doesn't change until you rebuild a smart channel.

SMART CHANNELS build a channel from a saved search over the catalogue, like "sitcoms from the 90s." Make one with NEW SAVED QUERY, then BUILD CHANNEL…, and REBUILD… later to pick up new matches. You always see a preview of what will change on air first. With REBUILD SMART CHANNELS AFTER A SCAN on, a rebuild happens by itself only when what's on right now can stay on; anything else waits there for you.

## 6.13 Channel Presets

A CHANNEL PRESET (LIBRARY › PRESETS) is a whole channel described by what it should be, not by file paths: which kinds of programs, when they air, what plays in the breaks, and what shows on screen. RerunTV fills it from your own library.

Each preset shows how much of your library fits it. Building a channel from one previews the result first, and the whole thing is a single undo step. Built-in presets include MUSIC VIDEOS (shuffled around the clock, with the artist and song shown as each video starts) and CHRISTMAS TV.

The preset creator lets you make your own: slots of programs by kind, genre, era, series or tag; weekly or date-range blocks or a 24/7 loop; ads that play only on that channel; shuffle; and the artist / song card. Start from scratch, from an existing channel, from an imported file, or by customizing a built-in one.

**TIP:** + ADD CHANNEL on the CHANNELS list offers the same presets, so a new channel can start from one.

## 6.14 The Video Splicer

Got an old tape or a rip with shows, commercials and bumpers all run together? The Video Splicer (LIBRARY › IMPORT › RECORDINGS) cuts it into separate clips, sorted by length into episodes, commercials and bumpers. The recording itself is never changed.

**STEP 1:** Pick the recording under SPLIT A RECORDING. PREVIEW CUTS finds the cuts (black frames, silence, hard picture changes) and opens them in an editor; REVIEW CUTS adds a before-and-after picture of every cut; SPLIT cuts straight away with no editing.

**STEP 2:** In the editor, add, nudge or drop cuts, merge clips, name them, and say where each one goes. It can also find commercials that aired twice. Then choose SPLIT THESE CLIPS.

**STEP 3:** Send the clips straight into RerunTV: episodes onto a channel, commercials and bumpers into the ad pool. COMBINE CLIPS does the opposite and joins clips into one file.

**NOTE:** The Splicer needs FFmpeg (see the FFmpeg Transcode plugin). Its runs wait in a queue and carry on while you do other things; they are listed in JOBS with the rest of the analysis, splits and exports.

## 6.15 Setup on the Desk Monitor

If the TV is a second screen on your computer, setup can open on the computer’s own screen while the TV keeps playing. Switch on SETUP ON THE DESK MONITOR (PICTURE & SOUND › SCREEN). It needs two screens; with one, setup opens as usual.

S, the setup button or a menu then opens setup in its own window on a screen that is not the TV’s. Changes show up on the TV as you make them. PREVIEW and WATCH FROM HERE play on the TV with a FROM THE DESK banner; press S on the TV to go back to live. CLOSE (or WATCH TV) puts the window away.

Its other settings: DESK MONITOR picks the screen; OPEN SETUP THERE FROM chooses keyboard and mouse only (a remote or controller still opens setup on the TV), everything, or only the SETUP ON THE DESK button in the TV menu; OPEN IT WHEN RERUNTV STARTS keeps it beside the TV from the start; WHEN THE DESK WINDOW CLOSES keeps the TV on what it is showing or takes it back to live.

**NOTE:** These settings can only be changed on the computer itself, not from the companion app or another device.

## 6.16 On Demand and the DVR Screens

ON DEMAND (Main Menu, Quick Menu, TV menu, or CH 1000) rents titles from your media library the way a cable box did. Browse NEW RELEASES, MOVIES and TV SHOWS by category, PREMIUM CHANNELS (each of your channels' titles, included with the channel), KIDS, CATEGORIES and A-Z. OK on a title shows its details; ORDER starts it at once.

MY RENTALS keeps each rental until it runs out (24 hours unless you change it), so you can stop and come back with RESUME or RESTART. A show's episodes can also be ordered together as a package, and WATCH A PREVIEW plays part of a title before you order it. NOTE: Prices are pretend. Nothing is ever charged.

While a rental plays, OK or Space pauses, ◀ ▶ skip back 10 seconds or ahead 30, and Back stops. Rentals belong to the selected profile, and its rating limits apply.

DVR (same menus) lists MY RECORDINGS, with how full the DVR is (◀ ▶ sort by date or title), FUTURE RECORDINGS (OK cancels one) and SET A RECORDING, where ◀ ▶ pick a channel and a program. Recording needs the Tape Deck plug-in.

Its settings are under ON DEMAND & DVR › ON DEMAND: switch it off, the rental period, prices, how new a New Release is, and the preview length.

## 6.17 Importing Media and Show Memory

LIBRARY › IMPORT adds a folder or a drive in one guided page: it scans it, sorts what it found into series, movies, music videos, shorts, commercials, bumpers, station IDs and promos, lists what needs tidying (duplicates, episodes in parts, two episodes in one file, missing episodes, extras, odd files), fills details from the files’ own .nfo files and tags, files the ads, bumpers, station IDs and promos into the ad pool, and suggests channels: one per series with enough episodes, plus movies, music videos and shorts, and (unticked) a kids’, genre or decade channel when several shows share one. Nothing on disk is moved or renamed unless you ask, and nothing airs until APPLY IMPORT, which is one undo step. Importing the same folder again offers only what’s new.

Half-hour files that hold two stories can air each story on its own (LOOK FOR TWO STORIES): each becomes a part of its file, nothing re-encoded, and the two from one file stay together.

SHOW MEMORY learns each series an import accepts: its theme, its credits music and the sound of every episode. The next time, a file is recognised by its sound, whatever it is called: a copy of a known episode as exactly that episode, a new episode by the show’s theme. EXPORT a show to share what it learned (never your files), FORGET it, or IMPORT A SHOW from another box.

Show memory also keeps the picture of each show’s title sequence, so a file whose sound it can’t place is recognised by its first minutes. TEACH a show from one of its files: its title sequence and credits open on the marks editor’s lane to move or add, and a second story is a split. NOT THIS SHOW refuses a file, and the refusal is kept. DETAILS lists everything it remembers, with FORGET by part.

RECORDINGS: a tape or rip with shows, commercials and bumpers back to back is spotted at import (named like one, or say IS IT A RECORDING?) and split into its pieces, which become parts of the one file. Ad memory recognises its commercials on any later tape and offers a sharper copy; station memory remembers its bumpers under the station you type. The tape can air as recorded, with fresh ads in its own breaks or as the program only, MAKE A FORMAT measures its breaks into a format, and EDIT PIECES opens it in the marks editor. The RECORDINGS tab beside FOLDERS is the Video Splicer (6.14).

JOBS, under the import and on the Splicer page, lists everything reading or writing media: reading recordings and shows, FIND FADES, background analysis, and the Splicer’s finds, splits and exports, with CANCEL while running and OPEN FOLDER after.

Imported folders are watched: every hour new files there are catalogued and recognised. With ADD NEW EPISODES OF KNOWN SHOWS TO THEIR CHANNEL WITHOUT ASKING on, a new episode joins the end of its show’s channel, and what is on now stays on. A newly added episode reads NEW EPISODE on its first airing.

An episode in parts plays as one program, its parts back to back even on a shuffled channel. A file holding two episodes (S01E05-E06) can air as two: FIND WHERE THEY SPLIT looks for a chapter or a fade near its middle. With LOOK UP MISSING DETAILS ONLINE switched on, a metadata plugin (TVmaze Episodes, TMDB Metadata) fills episode titles, descriptions and genres a file doesn’t have; nothing you set is replaced.

READ TITLE CARDS (Read title cards to name stories: Windows OCR or a plugin) reads each story’s title card and names it from the show’s episode list; stories can then be paired in order. Show memory also remembers each story’s card by its picture, so a copy with different sound is still known. With Offer to rename files on, Organise files lists each rename into Show/Season folders first and moves only what you tick; UNDO RENAMES on the IMPORT page puts every file back, and the channels follow.

## 6.18 AI Assistants (Claude Code and MCP)

An AI assistant on this computer, such as Claude Code, can look at your box through RerunTV’s MCP server: the lineup, what is on now and why, when a show airs next, any channel’s schedule, the guide, the grid, the library and its saved queries, formats, dayparts, settings and the ad pool with its traffic details. It can also try a grid booking and show what would change, without changing anything. Switch on LET AI ASSISTANTS READ THIS BOX (SYSTEM › NETWORK › AI ASSISTANTS) and restart RerunTV. It only answers programs on this computer, never other devices.

Run the command shown under CONNECT CLAUDE CODE once in a terminal (claude mcp add reruntv -- "…\RerunTV.exe" --mcp). Then ask the assistant to pair with the READ code shown there. It keeps its pairing until you press FORGET PAIRED. It can also read a channel’s program log and explain why something is on.

LET THEM CHANGE IT TOO adds a WRITE code. An assistant paired with it can tune the TV, book, edit, move and remove grid slots and specials, change when a block airs, set an ad’s traffic details, tag and name library items, change the settings a phone remote may change, and give a channel or block its own value for a setting that can differ per channel. Plug-ins, network, updates, the PIN lock and PC power can only be changed here, and an assistant can never switch its own access on. Its changes are not in this screen’s UNDO; ask it to change them back, or edit them here.
