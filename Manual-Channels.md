# Manual: Channels

*This page mirrors the in-app manual (the HELP tab in Setup). Words in capitals are labels you will see on screen.*

[Getting Started](Manual-Getting-Started) · **Channels** · [Programming](Manual-Programming) · [Picture, Sound, Guide and Theme](Manual-Picture-Sound-and-Themes) · [Household, Library and System](Manual-Household-Library-and-System) · [Special and Virtual Channels](Manual-Special-Channels) · [Using the Setup Screen](Manual-Using-the-Setup-Screen) · [The Plug-ins Tab](Manual-Plugins-Tab)

## 3.1 Editing a Channel: Folders, Schedule, Titles, Ads, and Logo

Pick a channel in the list to open its settings. The pages along the top are OVERVIEW (the common options), CONTENT (FOLDERS and TITLES), SCHEDULE, LOOK (LOGO, OVERLAYS, TICKER, IDENTITY), BREAKS (ADS, END CREDITS, FIT TO TIME SLOTS) and ADVANCED. The main ones:

FOLDERS — add or remove which video folders feed this channel.

TITLES — rename individual shows, set their order, and fill in episode titles, descriptions and posters (see 3.6).

SCHEDULE — set up a real broadcast-style schedule using PROGRAMMING BLOCKS, plus a CALENDAR for marking special dates.

ADS — control how often commercial breaks happen on this channel. END CREDITS and FIT TO TIME SLOTS are covered in 4.5.

LOGO — show a small logo in the corner of the screen while this channel is playing, like a real TV network watermark.

**NOTE:** If you don't set up any BLOCKS, the channel just plays through its whole library on a loop. Blocks are completely optional — only bother with them once you want an actual schedule, like "cartoons in the morning, movies at night."

## 3.2 Programming Blocks and the Calendar

A PROGRAMMING BLOCK is just a time slot with its own lineup — for example, "cartoons, weekdays, 4–6 PM." You can trigger a block two ways: by day of the week and time (repeats every week), or by a specific date range (great for holidays or a limited-time marathon).

**TIP:** Turn on WEEKLY ROTATION on a block if you want its lineup to change from week to week instead of repeating the exact same shows every time.

ON AIR (the first view in SCHEDULE) shows the week this channel will actually broadcast, with every show, ad break and sign-off after blocks, calendar days, presets and flows are all applied. Click any program to see which block or preset produced it, the breaks inside it, and a WATCH FROM HERE button.

The CALENDAR (same tab as SCHEDULE) shows you a full month at once, color-coded by what's playing each day. It automatically flags anything that conflicts, and you can override a single day without messing up your regular schedule.

## 3.3 Previewing, Fixing Problems, and Editing Multiple Channels

PREVIEW (on every channel row) shows you what that channel would look like at any date and time, right in the setup screen — no need to actually tune to it. Use the quick-jump buttons to skip to the start of a show, the next ad break, an hour later, and so on.

**CAUTION:** If you move, rename, or delete video files outside the app, the channel won't know where they went. Click "CHECK CHANNELS" to scan for anything missing, and "FIX PLAYBACK" to relink or remove those files.

Need to change something on a bunch of channels at once — like favoriting several, or bulk-deleting? Ctrl+click channels in the list to pick several (Shift+click picks a range, Ctrl+A picks them all) and the editor turns into bulk actions for the selection. Esc goes back to one channel.

The selection bar can also hide channels from tuning, or shift their schedules by some hours, and it tells you how many programs will move first.

**TIP:** DUPLICATE, RUNNING BEHIND… on a channel's menu makes a copy that runs a few hours behind the original, so the two are never on the same episode — like the East and West Coast feeds of a real network.

## 3.4 Playback Order, Channel Packages, and Broadcast Identity

The TITLES editor can sort naturally, reverse, restore folder order, create a repeatable seeded shuffle, or accept drag-and-drop ordering. Every automatic reorder previews the change and asks before it re-anchors the live channel.

EXPORT CHANNEL creates a portable package containing that channel and the programming resources it directly uses. IMPORT CHANNEL merges one into your current box, remaps conflicting channel/resource numbers, and can relink missing local folders without replacing unrelated settings.

IDENTITY lets one channel override the box theme, tune sound, static style, and accent colors. Leave any choice on INHERIT to keep following the box-wide theme.

## 3.5 Sub-Channels (7.1, 7.2)

Off by default. Most lineups are whole numbers all the way through, and there is no reason to put decimal points in front of everyone who does not want them.

Switch on ALLOW SUB-CHANNELS at the bottom of the LINEUP tab and a channel number can then carry one decimal place, so you can run 7.1 and 7.2 alongside 7 the way a digital broadcast station carries sub-channels. Type the number into a channel's number box as 7.1.

To tune one from the remote, type the main number, press the period key, then the sub-channel digit: 7 . 1. Everything else treats it as an ordinary channel — it sorts straight after 7, appears in the guide, takes blocks and breaks, and can be marked as a favorite.

Only one decimal place is allowed. 7.1 is a channel, 7.12 is not.

**NOTE:** with the option on, the up/down arrows in a number box step in tenths rather than whole numbers — that is the trade, and why it is off unless you ask for it. Switching it back off later does not break a sub-channel you already made: it stays in the lineup, in the guide and tunable. The option only controls whether you can type a new one.

## 3.6 Episode Titles, Descriptions and Posters

A guide full of file names is no fun, so the TITLES page has a few ways to fill in the real details. They only fill in what's empty, so nothing you typed yourself gets overwritten.

AUTO-FILL › Read NFO files and embedded tags (on a channel’s TITLES page) reads what is already on your disk: the .nfo files that media centers and library managers write next to your videos, and the tags stored inside the files themselves. It also picks up a poster sitting beside your media (a file's own -poster or -thumb image, or a poster.jpg or folder.jpg in its folder). To do every channel at once, or to fill in new files as they arrive, use LIBRARY › SYNC & TAGS › DETAILS FROM YOUR FILES.

MATCH looks a title up on TheMovieDB (the TMDB Metadata plugin, which needs a free API key). A file with a season and episode in its name, like S02E01, gets that episode's own title, description and air date; a feature-length file is matched to a film. A year in the name is used to pick the right version. MATCH FOR SELECTED does many rows at once and looks each show up only once.

TVMAZE (the TVmaze Episodes plugin) fills in episode titles, synopses and series names, and records when and on which network an episode first aired. It needs no account or key.

A match belongs to the file, not the channel: every channel and block that plays the same file gets it too.

Press I while watching to see what was found: the series, the episode, the poster, the cast and when it first aired. Prefer it without the cast and air date? Turn off Cast and air date on program info under GUIDE & TIME MACHINE › GUIDE.

**NOTE:** The two lookup plugins reach the internet, so each asks for your approval before its first use. Their settings are on the PLUG-INS tab.
