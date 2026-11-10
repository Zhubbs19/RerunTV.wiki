# Headless, LAN and Remotes

RerunTV can be controlled and watched from other devices on your home network. These services are **off by default**, are protected by a pairing code, and are plain HTTP, so use them only on a network you trust. See [Security](Security).

## The Companion App (Phone Browser Page)

Enable COMPANION APP LAN ACCESS (REMOTE + SETTINGS + FILES) in the Companion App plugin, save, and restart. Its pairing link opens a full remote in any browser on the same WiFi; the short code is exchanged for a private session before controls or channel data are available.

**NOTE:** This only works on your home WiFi, not over cellular data or from outside the house.

**TIP:** If the remote page won't load, double check your phone is on the exact same WiFi network as the box (not a guest network) — that's the most common issue.

## Watching on Other Screens (The LAN Viewer)

WATCH ON OTHER DEVICES is off by default. Enable it, save, and restart, then open its pairing link on a laptop, tablet, or second TV. The viewer receives schedule data and opaque media ids, never host filesystem paths.

**NOTE:** Each paired viewer is an independent read-only instance of the channel lineup and can tune locally without changing the main box.

There's also an early Android TV app included in this project for a proper big-screen version of the same viewer, if you're comfortable building it yourself.

## The Android Companion App and Connected Devices

There's also a separate Android app (different from the browser remote above) with quick-tap favorite channels you set up yourself, plus the same core remote controls — a faster option if you're often using just one hand.

Its SCREEN tab shows what the TV is showing right now (a setup page, a dialog, the TV menu, the guide or a plugin page) and lists every button, switch, list and text field on it. Tap one to press it, pick a choice, move a slider, or type into a field with the phone's keyboard. Its D-pad, OK, BACK and MENU work the way the box's own remote does. Plugin, network, update, backup, PIN lock and PC power controls are listed but locked; change those on the box.

MORE › SCHEDULE CALENDAR on the app shows each channel's month the way SCHEDULE › CALENDAR does here. Add a block for a day, change a block's dates, hours, days, priority and how it runs, pick its folder from your channel folders, remove it, or override one day of a daily or weekly block.

CONNECTED DEVICES shows every remote, viewer, and party guest currently active on your network. NOTE: A device drops off this list about 30 seconds after it stops checking in — think of it as "who's active right now," not a permanent list.

## Headless / server mode

```bash
npm run server
```

Runs without the full TV window and opens a small local browser control page with the
pairing code, viewer addresses, connection instructions, and a Stop button. Starting in
server mode explicitly enables the paired LAN viewer for that run even when **WATCH ON
OTHER DEVICES** was previously switched off. Use `npm run headless` instead when you want
the same server without automatically opening the local control page. Pairing, session
expiry, rate limits, and opaque media references remain enabled in both modes.

On an installed Windows build, **SYSTEM > NETWORK & DEVICES > START SERVER WHEN I SIGN IN**
registers server mode with Windows Startup Apps. At sign-in, the normal updater box runs
according to the selected update policy, then the local server control site opens in the
default browser. Opening RerunTV from the Start menu while that server is running switches
cleanly back to the full desktop interface.

The `android-tv-client/` project provides the matching large-screen client. It
auto-discovers RerunTV on the LAN, renders against a stable TV-sized viewport on 1080p and
4K panels, supports D-pad controls, and includes a phone remote served directly by the TV.

More: [Manual: Household, Library and System](Manual-Household-Library-and-System)
