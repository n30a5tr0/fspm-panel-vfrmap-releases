# FSPM/OSM VFR Map

A free VFR map for Microsoft Flight Simulator 2020 and 2024.

## Download

**[⬇ fspm-panel-vfrmap_modif_osm_1.12.1.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.12.1/fspm-panel-vfrmap_modif_osm_1.12.1.zip)** — version 1.12.1, 70 MB

The same package is available on the project page [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/) and on [flightsim.to](https://flightsim.to/file/3181/fspm-vfr-map). Every version is listed under [Releases](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases).

| File | SHA-256 | VirusTotal |
|---|---|---|
| `fspm-panel-vfrmap_modif_osm_1.12.1.zip` | `c214f51c85d48c955e398a9a084cb1ba7b212fd7b84cf73b4b3be37ec4f8ff87` | [0 of 67 engines](https://www.virustotal.com/gui/file/c214f51c85d48c955e398a9a084cb1ba7b212fd7b84cf73b4b3be37ec4f8ff87) |
| `fspm-osm-connector.exe` (inside the zip) | `2ae9c9dbbce87b7c5b0e20aab3fea14b81286c83b8e89e90c8df0472560b49d7` | [0 of 67 engines](https://www.virustotal.com/gui/file/2ae9c9dbbce87b7c5b0e20aab3fea14b81286c83b8e89e90c8df0472560b49d7) |

The sandbox findings inside the reports are explained in the Download section of the [project page](https://a5tr0.sk/fspm-osm/#virustotal).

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

1. Close MSFS 2020 / 2024 if it is running.
2. Delete the previous version: the `Community\fspm-panel-vfrmap` folder. Have both MSFS 2020 and 2024? Delete it from both.
3. Extract the zip into your `Community` folder ([where is it in MSFS 2024](https://a5tr0.sk/fspm-osm/howto2024/)). Have both simulators? Put it only into the MSFS 2024 Community folder - the Connector copies it to MSFS 2020 by itself.
4. Run `Community\fspm-panel-vfrmap\fspm-osm-connector.exe`.
5. Accept the recommended setup. Had an FSPM Multiplayer callsign before? Do not type a new one: leave the callsign field empty, click **Reg** and choose **Restore by ID** (on another PC: **Restore by code** with your callsign code).
6. Start MSFS.

Upgrading from an older version? Once the map is running, do a **Factory Reset** (the control panel, at the very bottom) - it clears the settings stored by the old version.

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

**1.12.1** — released 2026-11-13. Older versions: [Releases](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases).

### Offline maps (new)

- OpenStreetMap (the planet or regions), OpenAIP, Open FlightMaps and hillshade - downloaded with a click in the Connector, no scripts.
- Also in the in-game panel and the EFB, drawn on the GPU; online map tiles cached on your PC.

### Teleport, reworked

- Tabs Here, Random and Coordinates; paste coordinates in almost any format.
- To gates, stands, GA parking and runway starts - from the air too, set down level on the wheels.
- From the ground up into the air, at your aircraft's own speed.
- Find airport, Find place and Favourites - saved, and shared with your team.

### Approach guide (new)

- A 3° glide path with altitude gates, a live deviation bar and a side view with the terrain.
- Approach! teleports you onto a 10 nm final; the runway's ILS goes into NAV1 with one click.

### Flight plans & fuel

- Fuel and time from your SimBrief plan at any waypoint, no MobiFlight - tested on the default aircraft of both simulators and popular addons (PMDG, Fenix, FlyByWire, Headwind, iniBuilds, Salty ...).
- The MSFS 2024 EFB route (SID, airways, STAR, approach) on every map.
- Aircraft validation: the Connector checks in a minute whether your aircraft takes fuel and the ILS.

### Traffic, wind, day & night

- VATSIM: pilots with routes, controllers and ATIS; traffic moves smoothly.
- Wind from NOAA GFS at your level; day / night with twilight and the solar eclipse shadow.

### Map & tools

- Flight trail coloured by altitude, click it to fly that part again; KML export by piece to Google Earth.
- Distance, AP route and cross-fix in one window; true and magnetic headings.
- Help tooltips on every button and a welcome window; the panel finds the Connector and connects by itself.
- Smart zoom's auto zoom is off by default; a safety brake zooms out when the free map servers would be asked too much.

### Connector & fixes

- A small WASM module in the simulator: about 20 times fewer messages, settings saved at once (also in MSFS 2024).
- Remote access HTTPS only, separate logins for Public networks, sign-in locked after repeated failures.
- MSFS 2020: no more "Simulator data frozen"; the EFB map comes back by itself if the tablet drops it.
- Smoother moving map, VR keeps its own zoom, many smaller fixes.

---

Thank you kindly for supporting the development and future updates of this addon 💜☕
[https://buymeacoffee.com/a5tr0.sk](https://buymeacoffee.com/a5tr0.sk)

**Download:** [fspm-panel-vfrmap_modif_osm_1.12.1.zip](https://github.com/n30a5tr0/fspm-panel-vfrmap-releases/releases/download/v1.12.1/fspm-panel-vfrmap_modif_osm_1.12.1.zip) · [a5tr0.sk/fspm-osm](https://a5tr0.sk/fspm-osm/)

[Back to top](#fspmosm-vfr-map)
