# Manual: Programming

*This page mirrors the in-app manual (the HELP tab in Setup). Words in capitals are labels you will see on screen.*

[Getting Started](Manual-Getting-Started) · [Channels](Manual-Channels) · **Programming** · [Picture, Sound, Guide and Theme](Manual-Picture-Sound-and-Themes) · [Household, Library and System](Manual-Household-Library-and-System) · [Special and Virtual Channels](Manual-Special-Channels) · [Using the Setup Screen](Manual-Using-the-Setup-Screen) · [The Plug-ins Tab](Manual-Plugins-Tab)

## 4.1 The Ad Pool

This is the shared library of everything that plays between shows — commercials, station IDs, "up next" bumpers, trivia cards. Each item is tagged with which channels or blocks it belongs to, so ad breaks automatically pull from the right ones.

**STEP 1:** Click "+ ADD FOLDER" to bring in a whole folder of commercials at once, or "+ ADD ENTRY" to add one by hand — you can even make a text-only station ID with no video file needed.

The GLOBAL DEFAULT AD CADENCE sets how often breaks happen for any channel that hasn't set its own. Drag directly on the timeline, or type in exact break points.

## 4.2 Ad Presets and the Show & Ad Flow Builder

PRESETS (PROGRAMMING › PRESETS) lets you save a break pattern and apply it to anything with a matching tag, instead of picking one channel at a time — handy if you want every "sitcom"-tagged show to break the same way.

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

LINE UP MID-SHOW BREAKS WITH FADES (PROGRAMMING › AD BREAKS › WHERE BREAKS GO) moves each break inside a show to the nearest fade to black, within 3 minutes by default, so a break lands where the show was really cut for commercials instead of in the middle of a scene. A break with no fade nearby stays where it was.

**STEP 1:** First the shows have to be read once to find their fades. FIND FADES on that same page does every show on channels that break inside shows; AUTO-FILL › Find act breaks and end credits on a channel's TITLES page does just the files you pick. Expect about half a minute per episode and a few minutes per film. You can stop and pick up later.

SPEED UP END CREDITS (a channel's PROGRAMMING › END CREDITS) plays the credits fast while the screen promotes what's on next, the way networks squeeze credits to the side. Choose from four layouts. The same reading that finds fades also finds where a film's credits really start, so the speed-up begins there instead of a fixed time before the end.

FIT PROGRAMS TO TIME SLOTS (box-wide under PROGRAMMING › FIT & FORMATS, or per channel under BREAKS) makes every program end on the next half hour or hour. A program that runs a little long is shortened by speeding up its credits, then by playing it slightly fast, within limits you set, and opens with a formatted-for-television card. One that runs short gets breaks to fill the gap, from your ad pool or as placeholder slots.

**TIP:** Keep PLAY A PROGRAM FASTER BY AT MOST at 5% or below. Stations really did this, but above that voices start to sound rushed.

## 4.6 Finding Your Way Around the Breaks Pages

Each Breaks page is split into titled cards, with a row of links at the top that jumps to each one; a number on a link counts the settings on that card you changed from the default.

When a channel or schedule block sets its own value for something on a page, a line under the page title says so. SHOW lists them, and each one opens that channel or block.

A channel’s BREAKS tab has the same pages and cards (Ad breaks, Station breaks, End credits, Fit to time slots), each row starting on "Box default". SHOW ONLY WHAT THIS CHANNEL CHANGES hides the rest.

A schedule block’s SETTINGS button opens the same pages for that block, each row starting on "Channel setting", plus its own ad schedule. USE THE CHANNEL’S SETTINGS clears everything the block sets.

## 4.7 Play Order, Stripping, Holidays and More Break Options

PLAY ORDER (a channel’s CONTENT › ORDER, or a block’s SETTINGS › ORDER) plays shows shuffled, one episode of each show in turn, or season by season. START THE LINEUP OVER EACH DAY AT begins every day with the first show at that hour; shuffled, the order is new each day.

A weekday block can air ONE EPISODE PER DAY (its mode on the block card), and a block can CARRY another channel for its hours. A date-range block can start on a holiday that moves: Easter, Mother’s Day, Memorial Day, Father’s Day, Labor Day, Thanksgiving or Super Bowl Sunday. Outside broadcast hours a channel can show a test pattern or carry another channel overnight.

PROGRAMMING › AD BREAKS can fill each break to about a length, cap commercial minutes per hour, and keep the first break a few minutes into a show. PROGRAMMING › STATION BREAKS can air station IDs and trivia between programs (the show waits) and trivia inside each ad break. An entry in the pool can air only in a season.

## 4.8 Formats, Breaks Filled to the Second and How Often Each Ad Airs

A FORMAT (PROGRAMMING › FIT & FORMATS) is a named slot type the way a station laid out a half hour: a sitcom, drama hour, movie, news, kids’ or talk slot, by era from the 1960s to the 2010s, or a cable rerun. It sets how much of the slot is program, how many breaks there are and how long each is, a cold open before the first break, a station ID in the break after the program, and kids’ rules (bumpers around every break, an hourly ad limit). Pick one for the box, a channel or a block with FORMAT on FIT TO TIME SLOTS; Auto keeps your own settings. COPY a built-in one to make your own.

With SIZE BREAKS TO WHAT THE AD POOL CAN FILL on, a fitted break is set to a length your ads add up to exactly, and the end credits (then a slightly faster program) make up the difference. Each ad in the pool can say how often it airs (AIRS: more, normal, less, rarely), and a channel or block can say the same for any ad. On the TV, the I card’s AIR MORE, AIR LESS and NEVER HERE buttons do it for the ad on screen.

TRAFFIC (PROGRAMMING › AD BREAKS) books ads the way a station’s traffic department did. In the pool, each commercial can say who it’s for (ADVERTISER), its CATEGORY, the dates it runs, the dayparts and show ratings it may air in, first or last in its break, and at most how often an hour or a day. KEEP COMPETING ADS APART keeps two ads of one category or advertiser out of the same break (or out of the same 15 or 30 minutes); an ad that can’t air in a spot is swapped for another of the same length, or the spot becomes unsold time filled with a PSA or a network promo. A break’s length never changes.

A title can be part of a file: its own in and out points, so one story out of a two-story episode can air on its own. TITLES › ACT BREAKS places a fitted program’s breaks exactly where its act breaks are.

## 4.9 Intros, Credits and Cutting to Fit

FIND FADES (PROGRAMMING › AD BREAKS) and FIND ACT BREAKS (a channel’s TITLES) now also read each file’s chapters, where its program really ends, and, with FIND INTROS AND CREDITS BY COMPARING A SERIES’ EPISODES on, compare each episode with the others in its series: what they share near the start is the title sequence, near the end the credits and trailing logo cards, and clips from another episode at the start a recap. Each file is read once, a few seconds per episode, and the results are kept.

LOOK FOR CREDITS OVER PICTURE adds a weaker check for a credits roll or lines of text over a scene. ANALYSE NEW FILES IN THE BACKGROUND reads every unread show one at a time (off at first: a big library takes many hours).

Anything found with too little certainty waits in LIBRARY › REVIEW › MARKS TO CHECK, with a small player and a scrub bar: ACCEPT it, MOVE it (START HERE / END HERE) or REJECT it. A mark you checked is never changed by the next analysis. ASK ME TO CHECK MARKS sets how sure a mark must be to skip this.

CUTTING TO FIT (PROGRAMMING › FIT & FORMATS) can cut the recap, shorten or cut the title sequence, cut the end credits to their last card, cut a scene after the credits, and cut trailing logo cards, only when a program needs the time or every time, in an order you choose. The tag (the scene between the last act and the credits) is never cut. A format can set these too: the cable rerun format cuts the recap and shortens the theme.
