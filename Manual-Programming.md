# Manual: Programming

*This page mirrors the in-app manual (the HELP tab in Setup). Words in capitals are labels you will see on screen.*

[Getting Started](Manual-Getting-Started) · [Channels](Manual-Channels) · **Programming** · [Picture, Sound, Guide and Theme](Manual-Picture-Sound-and-Themes) · [Household, Library and System](Manual-Household-Library-and-System) · [Special and Virtual Channels](Manual-Special-Channels) · [Using the Setup Screen](Manual-Using-the-Setup-Screen) · [The Plug-ins Tab](Manual-Plugins-Tab)

## 4.1 The Bumper & Ad Pool

This is the shared library of everything that plays between shows — commercials, station IDs, "up next" bumpers, trivia cards. Each item is tagged with which channels or blocks it belongs to, so ad breaks automatically pull from the right ones.

**STEP 1:** Click "+ ADD FOLDER" to bring in a whole folder of commercials at once, or "+ ADD ENTRY" to add one by hand — you can even make a text-only station ID with no video file needed.

The GLOBAL DEFAULT AD CADENCE sets how often breaks happen for any channel that hasn't set its own. Drag directly on the timeline, or type in exact break points.

## 4.2 Ad Presets and the Show & Ad Flow Builder

PRESETS (BREAKS › PRESETS) lets you save a break pattern and apply it to anything with a matching tag, instead of picking one channel at a time — handy if you want every "sitcom"-tagged show to break the same way.

ADVANCED FLOWS is a visual builder for the rare channel that needs an exact order of segments, bumpers, ad pods, and IDs instead of the usual automatic cadence.

## 4.3 On-Screen Extras

TEXT TICKER scrolls a message along the bottom of the screen, like a news channel.

The Emergency Alert System and Breaking News Alerts have their own settings — look for SETTINGS next to each one in the PLUG-INS tab. EAS runs a periodic test alert (or press E to trigger one now); Breaking News interrupts with a styled bulletin, either automatically or on demand with the B key.

**NOTE:** Press I any time to see details about what's currently playing, including why it is on (the block or lineup that picked it). Press T to open the TIME MACHINE and jump the schedule backward or forward, and Q to skip the commercial break you are in (the blue button on a remote) — the show comes back where it left off.

## 4.4 Air Check

AIR CHECK is the broadcast resolver console. Pick a channel and time to see which source, show position, schedule block, ad policy, and output RerunTV resolves, plus why that result won. Previous/next boundary buttons make timing problems easier to isolate.

The pool inspector shows which bumper and ad entries are eligible. FORCE ON TV previews one selected entry without rewriting the real schedule.

## 4.5 Breaks at Fades, End Credits, and Fitting Programs to Time Slots

Three options make a channel run more like a real station. All of them are off until you turn them on.

LINE UP MID-SHOW BREAKS WITH FADES (BREAKS › AD BREAKS › WHERE BREAKS GO) moves each break inside a show to the nearest fade to black, within 3 minutes by default, so a break lands where the show was really cut for commercials instead of in the middle of a scene. A break with no fade nearby stays where it was.

**STEP 1:** First the shows have to be read once to find their fades. FIND FADES on that same page does every show on channels that break inside shows; AUTO-FILL › Find act breaks and end credits on a channel's TITLES page does just the files you pick. Expect about half a minute per episode and a few minutes per film. You can stop and pick up later.

SPEED UP END CREDITS (a channel's BREAKS › END CREDITS) plays the credits fast while the screen promotes what's on next, the way networks squeeze credits to the side. Choose from four layouts. The same reading that finds fades also finds where a film's credits really start, so the speed-up begins there instead of a fixed time before the end.

FIT PROGRAMS TO TIME SLOTS (box-wide under BREAKS › FIT TO TIME SLOTS, or per channel under BREAKS) makes every program end on the next half hour or hour. A program that runs a little long is shortened by speeding up its credits, then by playing it slightly fast, within limits you set, and opens with a formatted-for-television card. One that runs short gets breaks to fill the gap, from your ad pool or as placeholder slots.

**TIP:** Keep PLAY A PROGRAM FASTER BY AT MOST at 5% or below. Stations really did this, but above that voices start to sound rushed.

## 4.6 Finding Your Way Around the Breaks Pages

Each Breaks page is split into titled cards, with a row of links at the top that jumps to each one; a number on a link counts the settings on that card you changed from the default.

When a channel or schedule block sets its own value for something on a page, a line under the page title says so. SHOW lists them, and each one opens that channel or block.

A channel’s BREAKS tab has the same pages and cards (Ad breaks, Station breaks, End credits, Fit to time slots), each row starting on "Box default". SHOW ONLY WHAT THIS CHANNEL CHANGES hides the rest.

A schedule block’s SETTINGS button opens the same pages for that block, each row starting on "Channel setting", plus its own ad schedule. USE THE CHANNEL’S SETTINGS clears everything the block sets.

## 4.7 Play Order, Stripping, Holidays and More Break Options

PLAY ORDER (a channel’s CONTENT › ORDER, or a block’s SETTINGS › ORDER) plays shows shuffled, one episode of each show in turn, or season by season. START THE LINEUP OVER EACH DAY AT begins every day with the first show at that hour; shuffled, the order is new each day.

A weekday block can air ONE EPISODE PER DAY (its mode on the block card), and a block can CARRY another channel for its hours. A date-range block can start on a holiday that moves: Easter, Mother’s Day, Memorial Day, Father’s Day, Labor Day, Thanksgiving or Super Bowl Sunday. Outside broadcast hours a channel can show a test pattern or carry another channel overnight.

BREAKS › AD BREAKS can fill each break to about a length, cap commercial minutes per hour, and keep the first break a few minutes into a show. BREAKS › STATION BREAKS can air station IDs and trivia between programs (the show waits) and trivia inside each ad break. An entry in the pool can air only in a season.
