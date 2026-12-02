# FSPM/OSM VFR Map

A free VFR map for Microsoft Flight Simulator 2020 and 2024.

## Download

**[⬇ fspm-panel-vfrmap_modif_osm_1.12.3.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.12.3/fspm-panel-vfrmap_modif_osm_1.12.3.zip)** — version 1.12.3, 70 MB

The same package is available on the project page [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/) and on [flightsim.to](https://flightsim.to/file/3181/fspm-vfr-map). Every version is listed under [Releases](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases).

| File | SHA-256 | VirusTotal |
|---|---|---|
| `fspm-panel-vfrmap_modif_osm_1.12.3.zip` | `2d2dc551668e8a815813be33bfb7ef39fcf2ca83502793a6973c06fcbdde8f99` | [0 of 61 engines](https://www.virustotal.com/gui/file/2d2dc551668e8a815813be33bfb7ef39fcf2ca83502793a6973c06fcbdde8f99) |
| `fspm-osm-connector.exe` (inside the zip) | `0eeff665680620524035d870cf3bac51470206f53d32c58f09d72635c6fe0b17` | [0 of 63 engines](https://www.virustotal.com/gui/file/0eeff665680620524035d870cf3bac51470206f53d32c58f09d72635c6fe0b17) |

The reports are explained in the Download section of the [project page](https://a5tr0.sk/fspm-osm/#virustotal).

**Jump to:** [Description](#description) · [Installation](#installation) · [Changelog](#changelog)

---

## Description

A community-maintained update of the original FSPM VFR Map by Scelt, now for both MSFS 2020 and MSFS 2024.

One map in three places: the toolbar panel of MSFS 2020 and 2024, the **EFB tablet** in the MSFS 2024 cockpit, and **any browser** on your network — a second monitor, a tablet, your phone. The free Connector app in the same download ties them together and starts and stops with the simulator.

> **Project page, gallery and setup guide:** [https://a5tr0.sk/fspm-osm/](https://a5tr0.sk/fspm-osm/)
> **Support development:** [https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk)

### Main features

- **16 map styles** — offline OpenStreetMap in five styles, MapTiler and CARTO (free key), the free community maps and NASA's Earth views, with hillshade on top.
- **Aviation maps** — OpenAIP airspaces, navaids, airports and reporting points, and the VFR charts of Open FlightMaps.
- **Offline maps** — OpenStreetMap (the planet or your regions), OpenAIP, Open FlightMaps and hillshade, downloaded with a click in the Connector; in the panel and the EFB too.
- **Teleport** — anywhere on the map with your altitude, speed and heading; from the air straight to a gate, stand or runway start, or from the ground up into the air; at random, to coordinates, or onto a 10 nm final.
- **Flight plans** — your SimBrief plan with times and fuel (teleport to any waypoint with the plan's fuel and clock, no MobiFlight), the MSFS 2024 EFB route with SID, airways, STAR and approach, or the MSFS 2020 flight plan.
- **Favourites & search** — find any airport or place by name, save points, airports and gates, share them with your team.
- **Flight trail** — recorded all the time, coloured by altitude, click it to fly that part again; **KML export** to Google Earth.
- **Traffic** — MSFS AI, VATSIM (pilots with routes, controllers, ATIS) and FSPM Multiplayer for your friends.
- **Approach guide** — a 3° glide path with altitude gates and a live deviation panel; the runway's ILS tuned into NAV1 with one click.
- **Weather** — animated wind (NOAA GFS) at your level, weather layers and rain radar.

### And more

Day / night with twilight and the solar eclipse shadow · distance, cross-fix and AP route tools · true and magnetic headings · flight data HUD and clock · autopilot (in development) · help tooltips on every button · interface zoom up to 300 %, on-screen keyboards, made for VR · settings, keys and trail shared between the panel, EFB and browser, with backup · the map from anywhere over HTTPS.

---

## Installation

**Updating from 1.12.x (simplest):** close MSFS and the Connector (tray icon > Exit), extract the zip over your old `Community\fspm-panel-vfrmap` folder and replace all files. Your settings, favourites, keys and offline maps stay - nothing to import. Have both simulators? Only into the MSFS 2024 Community folder - the Connector copies it to MSFS 2020 by itself.

**Clean installation:** in your old Connector click **Backup > Export settings** first (favourites, settings, API keys, callsign and team in one file), then:

1. Close MSFS 2020 / 2024 and the Connector if they are running.
2. Delete the previous version: the `Community\fspm-panel-vfrmap` folder. Have both MSFS 2020 and 2024? Delete it from both.
3. Extract the zip into your `Community` folder ([where is it in MSFS 2024](https://a5tr0.sk/fspm-osm/howto2024/)). Have both simulators? Put it only into the MSFS 2024 Community folder - the Connector copies it to MSFS 2020 by itself.
4. Run `Community\fspm-panel-vfrmap\fspm-osm-connector.exe`.
5. Accept the recommended setup. Had an FSPM Multiplayer callsign before? Do not type a new one: leave the callsign field empty, click **Reg** and choose **Restore by ID** (on another PC: **Restore by code** with your callsign code).
6. Coming from a backup: in the Connector click **Backup > Import settings**.
7. Start MSFS.

Upgrading from 1.11 or older: once the map is running, do a **Factory Reset** (the control panel, at the very bottom) - it clears the settings stored by the old version.

Requirements: MSFS 2020 v1.38.2+ or MSFS 2024 v1.4.10+, Windows x64. Free keys (MapTiler, CARTO, OpenAIP, OpenWeatherMap) and a SimBrief username are optional. The Connector is not code-signed, so Windows SmartScreen may ask once: "More info", then "Run anyway".

---

## Credits

- **[Scelt](https://flightsim.to/profile/scelt)** — original FSPM VFR Map
- **[a5tr0](https://flightsim.to/profile/a5tr0)** — additional features, VR support, the redesign, the Connector app, offline data and maintenance
- **Friends and the community** — testing and ideas

Built on OpenStreetMap, OpenAIP, Open FlightMaps, Leaflet, MapLibre, SimBrief, VATSIM, NOAA and other free data — the full list is on the [project page](https://a5tr0.sk/fspm-osm/#sources). These are free, community-maintained services — please use them responsibly.

Found a bug, or have an idea for an improvement or a new feature? Post it on [flightsim.to](https://flightsim.to/file/3181/fspm-vfr-map) or send a private message.

---

## Changelog

**1.12.3** — released 2026-12-02 - the EFB flight plan as the planner draws it, faster plan updates, fixes. Older versions: [Releases](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases).

### Flight plan

- MSFS 2024: the flight plan exactly as the EFB flight planner draws it - VFR traffic patterns (initial climb, downwind, base, final, teardrop), SID, STAR and approach legs - no more straight line from the runway to the first waypoint.
- A route changed in the EFB flight planner shows in the in-game panel within about 5 seconds - no need to open the VFR Map app in the EFB.
- MSFS 2020: the flight plan's waypoints get their icons (airport, top of climb / descent, user points), airports in the route are named by their ICAO code.

### Find & favourites

- Find airport: "Nearby" from the point you clicked or from your aircraft (a switch beside it); from the menu it measures from your aircraft.
- A place picked in Find place keeps its name when you save it as a favourite from the teleport window.

### Fixes

- "Don't show again" for OpenStreetMap (de) now really holds.
- A soft-close/open key without a modifier (e.g. M) no longer hides the panel while you type into a field.
- API keys and the SimBrief username entered while the Connector was off now reach it - the EFB and the browser see them.
- New validated aircraft for fuel and NAV1 - thank you for sharing them!

---

Thank you kindly for supporting the development and future updates of this addon 💜☕
[https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk)

**Download:** [fspm-panel-vfrmap_modif_osm_1.12.3.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.12.3/fspm-panel-vfrmap_modif_osm_1.12.3.zip) · [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/)

[Back to top](#fspmosm-vfr-map)
