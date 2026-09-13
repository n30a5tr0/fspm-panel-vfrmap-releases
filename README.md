# FSPM/OSM VFR Map

An advanced VFR map addon for Microsoft Flight Simulator 2020 and 2024.

## Download

**[⬇ fspm-panel-vfrmap_modif_osm_1.11.1.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.11.1/fspm-panel-vfrmap_modif_osm_1.11.1.zip)** — version 1.11.1, 80 MB

The same package is available on the project page [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/) and on [flightsim.to](https://flightsim.to/addon/3181/fspm-vfr-map). Every version is listed under [Releases](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases).

| File | SHA-256 | VirusTotal |
|---|---|---|
| `fspm-panel-vfrmap_modif_osm_1.11.1.zip` | `abb8458f2aafc70a308b69a9b01c319cd211ea4e1df8a91a1fd6a4c59e16796d` | [0 of 75 engines](https://www.virustotal.com/gui/file/abb8458f2aafc70a308b69a9b01c319cd211ea4e1df8a91a1fd6a4c59e16796d) |
| `fspm-osm-connector.exe` (inside the zip) | `7156dad207144d633b425232aa119c3a8a52dc8e6cd083035e04cc14fdbfa051` | [0 of 75 engines](https://www.virustotal.com/gui/file/7156dad207144d633b425232aa119c3a8a52dc8e6cd083035e04cc14fdbfa051) |

**Jump to:** [Description](#description) · [Installation](#installation) · [Changelog](#changelog)

---

## Description

FSPM/OSM VFR Map is a free, advanced alternative to the built-in MSFS VFR map. If the default in-game map has ever felt like it’s missing the things VFR pilots actually rely on — proper VFR-style charts, real weather, airspaces, planning tools, a triangulation fix, a screen of its own — this addon is built for exactly that.

The same map runs in three places: on the **EFB tablet in the MSFS 2024 cockpit**, in **any browser on your network** (a second monitor, a tablet beside the yoke, your phone, another PC), and as a classic **in-game toolbar panel** in both MSFS 2020 and 2024. A bundled Connector app ties them together and can start and stop with the simulator, so in practice you set it up once and forget it.

Originally created by **Scelt** and continuously maintained and developed by **A5tr0**. Free, built on open data, no ads, no telemetry beyond an optional update check you can decline at first run.

> **Project page, gallery and setup guide:** [https://a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm)  
> **Support development:** [https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk)

---

### What’s new in v1.11.1

Three headline additions, plus a long tail of improvements.

- **MSFS 2024 EFB** — the map now runs on the in-cockpit EFB tablet, not just the toolbar panel. If the EFB is all you use, you can hide the toolbar entry entirely. Needs the Connector running.
- **FSPM Multiplayer** — your teammates and friends appear live on your map, and you on theirs. This is our own lightweight position sharing, *not* the simulator’s multiplayer: no shared airspace, no ATC, no collisions. Everyone in the group runs the Connector with sharing on, picks a callsign, and forms or joins a team.
- **Offline maps** — OpenStreetMap styles and OpenAIP airspace served from files on your own PC, for flying without an internet connection. Fair warning: the files are large and prepared by hand, and they only work with the map open in a browser. Not how you fly? Skip it — everything else works without them.

Also in this release: safer remote access over the internet, Start/Stop with MSFS, backup & restore of your whole configuration, map scaling and on-map zoom buttons, a Smart-zoom / Map Data Saver mode that cuts tile downloads, tracking reload & repair, extra MapTiler map styles, Carto DB and Carto Dark on your own free CARTO API key, a redesigned Connector window that is finally crisp on 4K displays, and a substantially steadier SimConnect layer that no longer stalls while the simulator loads or pauses.

---

### Part 1 — The Map Addon

A powerful VFR map that goes far beyond the default, in MSFS 2020 and MSFS 2024.

#### Maps, airspaces and navigation

- **Multiple map styles** — OpenStreetMap (DE/CH), OpenTopoMap, a low-resolution base optimized for weather overlays, Carto DB and Carto Dark *(needs a free CARTO API key)*, and several MapTiler layers including satellite and topo imagery *(needs a free MapTiler API key)*. CARTO now watermarks their maps for requests without a key, so the two Carto styles stay hidden until you add one — the addon walks you through the one-minute registration and can copy the suggested project description for you.
- **OpenAIP airspaces, navaids and airports** — toggled directly from the map, with the most current crowd-sourced aeronautical data *(needs API key)*.
- **MSFS waypoint visualization** — flight-plan waypoints connected on the map, with interactive tooltips.
- **Day / night terminator** — calculated from the simulator’s UTC time using subsolar-point math, so you always know where the line really is.

#### SimBrief integration

- **One-click flight plan import** *(needs SB username)* — your latest SimBrief plan is downloaded and drawn on the map as a polyline with waypoint markers, ETAs and fuel data, and an interactive waypoint table.
- **Generic runway and approach visualization** — when a flight plan is loaded, the destination runway is shown with ILS (green), NPA (orange) and visual (blue) corridors, distance rings at 1, 5 and 10 nm, and recommended altitudes and speeds. Click any green dot to preset a teleport directly onto the suggested position, altitude, heading and speed.
- **SimBrief Fuel & Time updates** — load SimBrief’s estimated fuel into the simulator’s tanks before teleporting, with aircraft-specific fuel-density handling (Avgas / Jet-A) and proportional distribution across all tanks. Set the simulator time from your SimBrief departure or arrival, using your takeoff time as reference. Requires the free [MobiFlight WASM module](https://www.mobiflight.com/en/index.html); supported aircraft include the FlyByWire A32NX and A380X, Airbus A310 / A320neo / A321LR / A330, Boeing 737 MAX 8 and 747-8, the Cessna 172, 208B and Citation CJ4, the Cirrus Vision SF50, Daher TBM 930, Pilatus PC-12 NGX, Diamond DA62, Beechcraft Bonanza G36 and King Air 350i, the De Havilland DHC-6, Douglas DC-3, and others.

#### Weather you can actually see

- **OpenWeatherMap layers** *(needs API key)* — clouds, precipitation, rain, snow, atmospheric pressure, wind speed and temperature, all rendered directly on the map.
- **Animated wind particles via Open-Meteo** *(in Connector mode)* — flowing particles show real-time wind direction and speed across the map, similar to Windy. Multiple altitude levels are supported (surface, 850, 700, 500, 300, 200 hPa) along with an **Auto-FL** mode that automatically matches the visualization to your current aircraft altitude. Free, no API key needed.
- **Weather radar via RainViewer** — real-time precipitation overlay showing rain, snow and storm cells. The latest radar frame is auto-refreshed every 15 minutes. Free, no API key needed.

#### Traffic and multiplayer

- **Live traffic display** *(in Connector mode)* — nearby AI and live traffic from the simulator are shown on the map in real time as plane icons. Hover for a tooltip with callsign, model, altitude, speed and heading; click an aircraft to pre-fill the teleport popup with its altitude and heading. Traffic is whatever MSFS exposes via SimConnect, including its built-in distance limits.
- **FSPM Multiplayer** *(in Connector mode)* — see your team’s and friends’ aircraft on the map, and let them see you. Create a callsign and form or join a team in the Connector’s sign-in window; an existing account can be restored by code or by this PC’s Unique ID. Position sharing only — it does not put you in shared airspace with them.

#### Tools you actually use in flight

- **Measurement tool** — multi-point distance and heading calculations with great-circle correction, draggable points, and the option to keep measurements on the map across reloads.
- **Cross-Fix Triangulation** — an ADF/NAV cross-fix tool: place two bearing lines from different reference points and a green intersection marker shows your calculated position. A **Follow Aircraft** mode keeps one line locked to your plane in real time, so you can verify your fix as you fly.
- **HUD** — toggleable from the top-right of the addon. Shows wind speed and direction, QNH, OAT/TAT, altitude, indicated airspeed and heading, with a 3-mode clock (Sim UTC / Sim Local / System) and an automatically detected or edited takeoff time.
- **Stale-data warning** — a notice appears when what you are looking at has gone out of date, so an old position or old weather cannot quietly mislead you.

#### Teleport, recording and export

- **Teleport anywhere** — editable coordinates, virtual numeric keypad, automatic +2,500 ft elevation, and a **Level the Plane** option that resets pitch and roll to zero on arrival.
- **“Get Lost” random generator** — drop yourself somewhere new with options for daylight, land only, coastal areas or near an airport.
- **Flight track recording** — your trail is recorded in real time (up to roughly 28 hours / 50,000 points). **Tracking reload & repair** pulls the track back from the Connector and cleans up the jumps and stray lines left behind by teleporting, and clearing a whole track now asks for confirmation first. Export to **KML** for Google Earth Pro: in Connector mode the file is saved directly; in-game, “Copy to Clipboard” lets you paste it into any text editor and save as `.kml`.

#### Built-in autopilot `in development`

A built-in autopilot for aircraft that have none of their own, toggleable from the control panel. It cooperates with a native AP where one exists, and can follow waypoint routes drawn with the Measurement Tool’s **AP Route** mode using heading and altitude hold. From the teleport panel, **Direct!** flies you straight to a point or an aircraft you click, and **Follow!** keeps steering toward that aircraft as it moves.

Honest caveat: the FSPM autopilot is far steadier than it was, but it has been properly tested on exactly one aircraft — the Cessna 152. Aircraft with a real autopilot work as before; those with custom systems may not respond to heading or altitude hold at all. Not for you? Hide it entirely under **Settings → Autopilot integration**.

#### Quality-of-life and VR

- **Map scaling and on-map zoom** — size the map layers independently of the interface zoom, with zoom buttons and the current level shown on the map.
- **Smart zoom & Map Data Saver** — picks a sensible zoom automatically (separate settings for cruise and for take-off / landing) and stops following after a while, which noticeably cuts map-tile downloads.
- **Soft-Close / Open hotkey** — hide and re-show the addon with a configurable keyboard shortcut, so it stays out of your way until you need it.
- **Tooltips stay on screen** — waypoint, SimBrief, multiplayer and traffic tooltips are kept inside the map instead of running off the edge.
- **Keep screen awake** on phones and tablets, so your second screen does not blank mid-flight (on some phones you must also disable the browser’s battery saver).
- **Factory Reset** — clears the addon’s settings and saved API keys from MSFS storage (and from the Connector if it’s connected) for a fresh start.
- **VR-friendly controls** — adjustable map brightness, addon zoom from 1× to 3×, virtual numeric keypad for coordinates, altitude, speed, heading and takeoff time input. Tested with Oculus Rift S.
- **Update notifications** when a new version of the addon is available.

---

### Part 2 — The Connector

Use the VFR map outside the simulator — on any device, any screen, any browser — and on the MSFS 2024 EFB tablet.

The bundled `fspm-osm-connector.exe` is a small, self-contained .NET 8 Windows application that bridges MSFS SimConnect data to a web browser. SimVar reads and writes, flight plan data and events are routed through HTTP and **WebSocket**, so the map works outside the sim exactly as it does in-game — including fuel updates and direct KML file export.

The in-game toolbar panel works on its own. The EFB, the browser map, live traffic, multiplayer and the animated wind layer are what the Connector unlocks.

#### What the Connector adds

- **The map on any device on your network** — point a tablet, phone, second PC or your secondary monitor at the local URL and you have a full second-screen VFR map.
- **The MSFS 2024 EFB tablet** — the same map, in the cockpit, on the tablet.
- **Start / Stop with MSFS** — the Connector launches and closes together with the simulator, and handles MSFS 2020 and 2024 side by side on one PC. “Start with Windows” is there too if you would rather have it running all the time.
- **Real-time WebSocket updates** — aircraft data, traffic and settings are pushed live, with no polling and minimal latency.
- **Wind grid caching** — multi-level wind data from Open-Meteo is fetched and cached in a local database, powering the animated wind overlay without hammering the API.
- **Persistent server storage** — flight tracking history and settings live in a local database that survives browser restarts and syncs across every device connected to your Connector. In-game, browser and EFB each keep their own settings, and API keys are passed to the addon automatically.
- **Backup & restore** — save your whole configuration (settings, callsign, API keys) to a file and load it back in one click.
- **Multi-monitor and browser placement** — when *Auto-open browser on connect* is enabled, the Connector can launch the map in fullscreen (F11) on a chosen monitor. Chrome and Edge are supported for kiosk-style “open without tabs, address bar or menus” and custom X / Y / W / H placement, so the map opens exactly where you want it every time.
- **Redesigned window** — crisp and correctly sized on high-DPI and 4K displays, with a status light that turns green when the local server is actually running and red if its port is blocked.
- **Privacy first** — on first run you choose whether the Connector may check for updates. Nothing is sent unless you opt in, and you can change your mind at any time.

#### Remote access, if you want it

You can open the Connector to the internet behind a username and password and watch your flight from anywhere — handy for a phone away from the flying PC. It is encrypted over HTTPS (with a one-time certificate warning you can remove by installing the certificate), the internet side stays shut until you set a password, and your local network is unchanged either way. A built-in check confirms your port forwarding is actually reachable, and a flaky link reconnects quietly rather than shouting at you. Off by default — most people never need it.

#### Offline maps `browser only`

Offline OpenStreetMap styles and OpenAIP airspace served from files on your own PC, for flying without an internet connection. The files are large and prepared by hand, building the OpenAIP set needs a free OpenAIP API key (a guided script walks you through it), and they only work with the map open in a browser — not on the EFB or the in-game panel. Genuinely optional.

---

### Requirements

- **Microsoft Flight Simulator 2020** v1.38.2+ **or MSFS 2024** v1.4.10+
- Windows x64 (the Connector is self-contained .NET 8 — no separate install)
- The **Connector must be running** for the EFB tablet, the browser map, live traffic, multiplayer and the animated wind layer. The in-game toolbar panel works without it.
- *(Optional)* Free API keys for **OpenWeatherMap**, **OpenAIP**, **MapTiler**, **CARTO**, and a **SimBrief username** — full step-by-step instructions on the project page: **[https://a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm)**
- *(Optional, for SimBrief fuel updates)* **[The MobiFlight WASM module](https://www.mobiflight.com/en/index.html)**

### Installation

1. Delete any older `Community\fspm-panel-vfrmap` folder if you have one.
2. Extract the downloaded zip into your MSFS **Community** folder.
3. Run `fspm-osm-connector.exe` from inside that folder once, and accept the recommended setup it offers. It can then start and stop with the simulator, so you never have to think about it again.
4. Launch MSFS — the map is available as an in-game panel, on the MSFS 2024 EFB tablet, and in any browser on your network.

A visual guide for finding the Community folder in MSFS 2024, plus screenshots of every API-key dialog and a complete feature gallery, is available on the project page.

---

### Credits

- **[Scelt](https://flightsim.to/profile/scelt)** — original FSPM VFR Map
- **[A5tr0](https://flightsim.to/profile/a5tr0)** — UI and functional enhancements, the Connector, VR support, and ongoing maintenance
- **Friends and the community** — testing, feedback and ideas that shape every release

Built on the work of **OpenStreetMap**, **Leaflet**, **OpenAIP**, **OpenWeatherMap**, **Open-Meteo**, **RainViewer**, **MapTiler**, **OpenTopoMap**, **Carto**, **SimBrief**, **MobiFlight**, **Natural Earth** and Microsoft’s **SimConnect SDK**. These are free, community-maintained tools and APIs — please use them responsibly.

With this many changes some new bugs may well have slipped in — please report anything on [flightsim.to](https://flightsim.to/addon/3181/fspm-vfr-map) or by private message. Thank you!

If this addon makes your flying better, you can support its development at [https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk) — thank you.

---

## Changelog

**v1.11.1** — released 2026-09-12 🔥🔥🔥🔥🔥

### MSFS 2024 EFB

- VFR MAP now runs on the in-cockpit EFB tablet in MSFS 2024, not just the toolbar panel. This is one of three headline additions this release — alongside FSPM Multiplayer and offline maps. The EFB needs the Connector app running (as does most of what follows), and you can hide the old toolbar entry if you only use the EFB.

### FSPM Multiplayer — see your team's and friends' aircraft on the map

- Your teammates and friends show up live on your map (and you on theirs). It is our own lightweight position sharing — not the simulator's multiplayer (no shared airspace, ATC or collisions). Everyone in the group runs the Connector with data sharing on; you create a callsign and form or join a team.
- Register or restore your account right in the sign-in window — a new callsign, or an existing account by code or by this PC's Unique ID.

### Offline maps (browser only)

- Offline OpenStreetMap — several styles served from files on your own PC. Fair warning: the files are large and prepared by hand, and only work with the map open in a browser. Not how you fly? Skip it.
- Offline OpenAIP — airspace data from your own files too, as a toggleable layer with a group picker. Same deal, and building it now needs a free OpenAIP API key — the script guides you. Not shown in the EFB or in-game panel.

### The Connector app

- Start / Stop with MSFS — launches and closes together with the simulator; handles MSFS 2020 and 2024 on one PC.
- Safer remote access — open the Connector to the internet behind a username and password and watch your flight from anywhere. It is encrypted (HTTPS, with a one-time certificate warning you can remove by installing the certificate); the internet side stays shut until you set a password, and your local network is unchanged. A built-in check confirms your port-forwarding is reachable.
- Rides out short dropouts — a flaky remote link reconnects quietly and only warns after about 30 s of real failure, then clears the warning itself once it recovers.
- Backup & restore — save your whole configuration (settings, callsign, API keys) to a file and load it back in one click.
- First-run setup — offers the two settings most people want on (start with MSFS, start minimised to tray). Optional, changeable anytime.
- Server-status light — a dot by the server address turns green when the local server is running, red if its port is blocked, so a failed start no longer looks like everything is fine.
- Redesigned window — crisp and correctly sized on high-DPI / 4K displays.
- Steadier under load — SimConnect reworked so it no longer stalls while the sim loads, pauses or is busy, and recovers on its own. Your position, heading and nearby traffic now stay correct through those recoveries (a rare MSFS 2020 data mix-up after a reconnect is fixed), and any vars that go quiet re-arm themselves.
- Per-mode settings — in-game, browser and EFB keep separate settings. API keys pass to the addon automatically, each with a help popup on where to get it.
- Housekeeping — cleans up the temporary copies older versions left on your drive (can reclaim a few GB).

### Autopilot — some notes

- The "FSPM" autopilot (for aircraft with none of their own) is far steadier now — but tested properly on exactly one aircraft, the Cessna 152. Elsewhere, correct behaviour is not guaranteed.
- Aircraft with a real autopilot work as before; those with custom systems may not respond to heading or altitude hold at all.
- "Direct" (teleport panel) — fly straight to a point you click on the map, or to an aircraft you click (traffic or a multiplayer friend).
- "Follow!" (teleport panel) — same idea, but the autopilot keeps steering toward the chosen aircraft as it moves. It flies you to it, not just the map.
- Not for you? You can hide the autopilot entirely from the control panel: Settings → "Autopilot integration".

### New online map styles

- Extra MapTiler map layers in the normal (online) modes. Needs your own free MapTiler API key.
- Carto DB and Carto Dark now need a free CARTO key of their own. CARTO started watermarking their basemaps for keyless requests, so the two styles stay hidden until you add a key - the addon shows you where to get one, and it takes about a minute.

### Zoom & map display

- Map scaling — size the map layers on top of the interface zoom, without touching the rest of the panel.
- On-map zoom buttons with the current level shown (not the same as map scaling).
- Smart zoom & Map Data Saver — auto-pick a sensible zoom (separate cruise vs take-off / landing) and stop following after a while. Both cut down on map-tile downloads.
- Tooltips (waypoint, SimBrief, multiplayer, traffic) stay inside the map instead of running off-screen.

### More improvements

- Tracking reload & repair — one button pulls your track back from the Connector and cleans up the jumps and stray lines left by teleporting.
- Clearing your whole track now asks for confirmation first, so a stray tap can't wipe a flight.
- Reworked on-screen date / time keyboards (Takeoff time, SimBrief) with input validation.
- A notice warns when what you are seeing has gone stale, so an old position or old weather cannot mislead you.
- Mobile "Keep screen awake" option (on some phones you must also disable the browser's battery saver).
- Weather legend is now off by default.

### Notes

- With this many changes some new bugs may well have slipped in — please report anything on [flightsim.to](https://flightsim.to/addon/3181/fspm-vfr-map) or by private message. Thank you!

---

Thank you kindly for supporting the development and future updates of this addon 💜☕  
[https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk)

**Download:** [fspm-panel-vfrmap_modif_osm_1.11.1.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.11.1/fspm-panel-vfrmap_modif_osm_1.11.1.zip) · [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/)

[Back to top](#fspmosm-vfr-map)
