# Features

**Core, always available:**

- **Multi-folder channels** — merge several folders into one channel's loop; add/remove
  them independently without rescanning the rest
- **Photo slideshows** — **+ ADD PHOTOS** adds a folder of photos (JPG, PNG, GIF, WebP, BMP)
  to a channel as one slideshow program: one entry in the guide, a few seconds per photo
  (set per slideshow), and breaks, tune-in and the time machine land on the right photo like
  any other show. Dropping a folder that has only photos onto the lineup makes a photo
  channel. **RESCAN PHOTOS** picks up photos added to the folder later. Each slideshow can
  have background music (**MUSIC FOLDER…** or **ONE SONG…**), looped for as long as it airs and,
  like the photos, picked up mid-song where it would really be when you tune in. **SHUFFLE**
  plays the songs in a new order on every pass, and the music has its own volume under the
  box's
- **Sub-channels (opt-in)** — switch on ALLOW SUB-CHANNELS at the bottom of the LINEUP tab
  and a channel can sit at `7.1` / `7.2` the way a digital broadcast sub-channel does; type
  `7`, `.`, `1` on the keypad to tune one. Off by default, so ordinary channel numbers keep
  stepping by whole numbers
- **Time-grid guide** with half-hour columns, a live "now" line, channel icons, filtering
- **Seven-day program search and local reminders** directly from guide results, with a
  pending-reminder list you can edit, optional auto-tune when one comes due, and a desktop
  notification for the case the app is running behind another window
- **Schedule-drift correction** — a periodic check that the picture is still at the point
  the schedule says it should be, easing it back after a machine sleep or a long stall
- **Display wake lock** — keeps the monitor from sleeping while the set is powered on,
  including on still-picture states like a plugin channel, a NO SIGNAL card, or the guide
- **Air checks** — mark the moment you're watching with `X`, then jump straight back to it
  from the TV menu; nothing is recorded, a mark is just a channel and a point in time
- **Channel SCAN** — the old cable-box SCAN button: hold on each channel for a few seconds
  until something's worth stopping for, and any key stops it
- **Viewing history** — a log of what actually aired, kept in its own file rather than in
  your channel config, with estimated watch time and most-watched channel/program
- **Media keys** — the OS now-playing overlay shows the channel and program, and a
  keyboard's next/previous track keys change channel
- **Poster frames without a metadata match** — the program details card falls back to a
  frame pulled out of the file itself when there's no matched poster art
- **Channel icons** — assign an image per channel, or use the auto-colored number badge
- **Dayparting** — give a channel time blocks that swap in a different folder by hour
  (cartoons 6am–8pm, something else overnight); guide and playback both follow
- **Commercial breaks** — a box-wide default bumper folder and interval, overridable per channel
  (its own bumper folder, its own interval, or timed before/after each show instead of on a
  timer) and per schedule block (different ads for specific hours, or a block used purely to
  carve out an ad-free/ad-different stretch of the day without changing content)
- **Breaks at the fades** (opt-in) — mid-show breaks move to the nearest fade to black, so a
  break lands where the show was cut for commercials instead of mid-scene. Each file is read
  once (FIND FADES, or TITLES › AUTO-FILL › Find act breaks) to find its fades and where its
  end credits start, and a title's DETAILS can set where its credits start by hand (a time
  like 21:35, or a time before the end)
- **Generated station IDs, bumpers and promos** — a channel with no station ID of its own gets
  one made from its name, number, call letters and logo, in a style you pick; generated
  "we'll be right back" bumpers and network promos can join its breaks
- **Every channel and block its own way** — almost every break setting (station IDs and
  trivia, commercials per break or a target length, ad minutes per hour, first break, ad
  variety, fades, fit and end credits) can be set per channel or per schedule block; each
  Breaks page lists the channels and blocks that differ
- **Play order and stripping** — shuffled, shows in rotation or season by season, the lineup
  starting over each day; a weekday block can air one episode per day, carry another
  channel, or start on a moving holiday; off-air hours can show a test pattern or carry
  another channel overnight
- **Sped-up end credits** — a squeeze-back that plays the credits fast beside an "up next"
  promo, in four layouts, starting where a film's credits really begin
- **Fit to time slots** (opt-in, per channel or box-wide) — every program ends on the next
  half hour or hour: a long one is trimmed by its credits and a few percent of speed-up, within
  limits you set, and shows a formatted-for-television card; a short one gets breaks
- **Formats** — slot types by era (sitcom, drama hour, movie, news, kids, talk, game show,
  cable rerun) that lay out breaks, cold opens and station IDs the way stations did; breaks
  are filled to the second from your ads, and each ad can say how often it airs
- **Intros and credits by comparing episodes** — a series' shared title sequence, credits,
  trailing logo cards and recaps are found by sound and picture, so a fitted slot can cut
  the recap or shorten the theme; uncertain marks wait in LIBRARY › REVIEW
- **LIBRARY › IMPORT and show memory** — one guided page sorts a folder into series, movies,
  ads and bumpers, finds duplicates and missing episodes, fills the ad pool and suggests
  channels; each show's sound is learned so its next files are recognised whatever they are
  called (or by its title sequence's picture), shows can be taught from one file, two-story files
  can air each story on its own, and watched folders add new episodes. Tapes with their ads
  are split into pieces without re-encoding, their ads and stations remembered for the next
  tape, and aired as recorded or with fresh ads; one marks editor and one JOBS list serve
  the importer, the Video Splicer and REVIEW
- **Interactive Show & Ad Flow Builder** — a timeline canvas for scripting exactly when
  interstitials fire around a piece of content, with its own simulator
- **Air Check resolver console** — inspect source, schedule block, show position, break
  policy, eligible interstitials, and adjacent boundaries for any channel and time
- **Safe playback-order editor** — natural/reverse/folder sorting, seeded shuffle, and drag
  ordering with a live-impact preview before the channel is re-anchored
- **Portable channel packages** — export/import one channel with only its related flows,
  presets, pool entries, and conflict-safe id remapping
- **Per-channel broadcast identity** — optional theme, tune/static treatment, accent, and
  no-signal copy overrides that inherit box defaults unless explicitly changed
- **Opt-in library synchronization** — startup/periodic source polling for additions,
  missing titles, and unambiguous renames; automatic removal remains separately opt-in
- **Program details from your files** — episode titles, descriptions, ratings, series names
  and posters read from `.nfo` files beside your media and from tags inside the files
  (TITLES › AUTO-FILL, or LIBRARY › SYNC & TAGS for every channel); only empty details are filled
- **Media library** (LIBRARY) — a catalogue of every linked file, tag suggestions grouped by
  series, and smart channels built from a saved search, always previewed before anything on
  air changes. Nothing on disk is moved or renamed
- **Channel presets** (LIBRARY › PRESETS) — a whole channel described by intent (kinds of
  programs, when they air, what plays in the breaks) with no file paths, filled from your own
  library in one undo step; built-ins include MUSIC VIDEOS and CHRISTMAS TV, and a preset
  creator makes your own
- **Household profiles and DVR** — per-person favorites, reminders, resume points and history;
  RECORD ONCE / RECORD SERIES from the guide with quota, keep and simulated-tuner limits; a
  shared watch session across screens; a PIN parental lock
- **On Demand and DVR screens** — rent titles from your own library the way a cable box did
  (pretend prices, nothing charged): movies and shows by category, per-channel premium shelves,
  show packages, previews, and My Rentals with Resume and Restart, played on CH 1000 with pause
  and skip. DVR screens list recordings, future recordings and Set a Recording
- **Video Splicer** (LIBRARY › IMPORT › RECORDINGS) — cut a taped or ripped compilation into separate
  episode, commercial and bumper clips by finding black frames, silence, hard picture
  changes or a recurring logo card. A cut editor with a player and timeline lets you
  move, add and drop cuts, name and number episodes, and skip commercials that aired
  twice; clips start on the exact frame without the dead air of the break, and go
  straight onto a channel or into the ad pool. Runs queue in the background; clips can
  also be joined back into one file. Needs FFmpeg (the FFmpeg Transcode plug-in); the
  same tools run from a terminal too (`main/splicer/README.md`)
- **Compared and pinned backups** — preview meaningful differences before restore and keep
  important snapshots out of automatic rotation
- **Up-next banner** ~45s before a program ends
- **Channel logo bug** in the corner, like a network watermark
- **Live overlay layout editor** — drag and anchor the logo and viewer cards over the
  running channel, resize with handles, and optionally snap to 1–10% grid increments;
  a side panel lists every element by group and shows which ones you've placed
- **Theme-scoped guide genre colors** — opt-in palettes for movie, news, sports, kids, and
  any custom taxonomy genre; selected programs keep the theme's own focus treatment
- **Animated hint bar** — optional slide-up/slide-down transitions with independently
  adjustable reveal and hide timing (and automatic reduced-motion handling), and an option
  to run it edge to edge under a 4:3 picture
- **Auto-curation** — tag content by facets (era, mood, rating, etc.), then let day-part
  templates and a scheduler assemble channel lineups from the pool automatically
- **AUTO display mode** — simulates an era-appropriate resolution/aspect ratio per file or
  per theme, with a curvature slider and CRT bias controls
- **Power & auto-standby** with a CRT collapse/warm-up animation
- **Shut down the PC from the box** (opt-in, SYSTEM › POWER) — SHUT DOWN PC in the TV menu
  and on the companion remote, always with a 20-second countdown and CANCEL
- **Volume leveler** — plays shows and commercials at one steady loudness: each file is
  measured end to end and brought to a house level picked from your own shows; SMOOTH also
  evens out loud scenes inside a show
- **Synthesized sound effects** (channel click, volume tick, power thunk) — no audio files
- **Automatic codec repair** — files Chromium can't decode are transcoded to H.264 once via
  ffmpeg; the original moves to `_originals_backup/`, never deleted
- **Undo/redo, a command palette (Ctrl+K), full keyboard nav, and OS drag-and-drop** on
  the setup screen
- **Background auto-update** — checks, a settings panel to choose the policy (silent /
  prompt-first / off), and a guided install flow that preserves your channel library
- **Plugin channels are listed and editable too** — the Channel Setup screen's channel
  list has a PLUGIN CHANNELS section for every plugin-provided channel (Digital Music,
  Party Channel, Guide Channel, Public Access, etc.), where you can rename it, give it a
  different channel number (where the plugin allows it), and set its display overrides,
  right alongside your own channels
- **Plugin developer diagnostics** — registration/capability inventory, bounded main and
  renderer logs, reload status, and redacted JSON support bundles
- **One cable-box layout in three skins** — Classic '05 (blue, rounded, yellow focus, 4:3), HD '15
  (black, square, blue focus, 16:9) and Cloud Guide '16 (dark navy, tabs along the top, posters,
  rounded cells), modelled on digital cable boxes from the mid-2000s to the mid-2010s: the guide keeps
  live TV in its corner, a channel banner and Mini Guide over the picture, Quick and Main menus, Search
  with an on-screen keyboard, Listings by Channel, Messages, and a matching Channel Setup whose
  switches and choices follow the skin. New installs start on HD. A theme plug-in made before the
  skins draws in the HD layout in its own colours.

**Shipped as plugins** (install/remove from the **PLUGINS** tab — drop a folder in, or
install a `.zip` — or write your own, see [`PLUGIN_DEVELOPMENT.md`](https://github.com/Zhubbs19/RerunTV/blob/master/PLUGIN_DEVELOPMENT.md)):

- **CH 0 — Video In**: shows a window/app running on this machine (KaraFun, PiKaraoke,
  anything) as a channel, like a real AUX input
- **CH 1 — Preview Guide**: branded header, live clock, and a scrolling now/next listing
  of every channel
- **CH 2 — Public Access**: a community bulletin board cycling text slides you write
- **CH 3 — Local Weather**: a synthetic forecast barker channel, or a real one via NOAA
- **CH 100 — Channel Mosaic**: a paging grid of what's airing on every other channel
  right now. Every tile is a paused frame seeked to that channel's live position, not a
  live feed, so a full page costs a fraction of what a wall of pictures would
- **CH 51 — Classified Intercept**: a fictional radar-and-satellite log channel
- **CH 96 — Shopping Network**, and
  **CH 98 — Pay-Per-View**: interactive fictional cable-channel experiences
- **CH 99 — Teletext Arcade**: a parody teletext-style teletext service, plus a playable
  Snake game
- **Closed captions** — sidecar `.srt`/`.vtt` or embedded subtitle streams, via the
  native `<track>` API, styled per-theme
- **Breaking news overlays** — random or on-demand, four visual styles, TTS readout
- **SMPTE test pattern** in place of a plain "no signal" card
- **Screensaver** — an idle-state overlay after a period of no interaction, themed per
  guide era
- **Ticker** — a bottom-of-screen scrolling text strip
- **Vintage audio texture** — ambient tape hiss/static/carrier hum tied to the active theme
- **Party Channel** — an opt-in, paired LAN guest page (photo/video bulletin, TTS announcements,
  soundboard, trivia, caption contest, vote-for-next, check-in wall, visual effects)
- **Cast to TV** — casts whatever's currently airing to a Chromecast/Google TV device on the
  LAN, kept in sync with the live schedule
- **Companion App** — turns a paired phone on the same WiFi into a remote and mobile setup
  surface; it also provides the API used by the Android companion app, which can read and
  drive whatever is on screen and edit each channel's schedule calendar
- **TMDB metadata matching** for the TITLES tab (needs a free API key) — down to the
  episode, with ratings, posters and cast for program info
- **TVmaze Episodes** — episode titles, synopses, series names and original air dates and
  networks from TVmaze, with no account or key
- **FFmpeg Transcode** — codec-compatibility fix-up (see "About RerunTV" above); resolves
  a system-installed `ffmpeg` from PATH or a custom path you set under DISPLAY & SYSTEM →
  FFMPEG
