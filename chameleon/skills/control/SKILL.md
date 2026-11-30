---
name: control
description: How to answer questions about Chameleon projects, buildings, apartments, controllers, heating zones and meters with the Chameleon Control connector, and how to connect it. Use whenever the user mentions Chameleon or asks about their buildings, flats, controllers, heating, comfort, energy, meters, offline devices or issues.
---

# Chameleon Control

This plugin connects Claude to Chameleon Control: read-only data about the buildings, apartments, controllers, heating zones and meters the user manages in Chameleon Admin.

**Before your first answer in a conversation, call `get_guidelines` once and follow the rules it returns for the whole conversation.** They come from the Chameleon Control server and take precedence over this file.

## If the connector is not connected yet

If `get_guidelines` and the other Chameleon Control tools are not available in this conversation, the user has installed this plugin but has not connected the Chameleon Control connector yet. Do not answer from guesses. In the user's language and in two or three short sentences, tell them how to connect it once:

1. Open **Customize → Connectors** (https://claude.ai/customize/connectors).
2. Choose **Chameleon Control** (it can also be listed as chameleon-control) and click **Connect**.
3. Sign in with their Chameleon Admin email and password, then ask the question again in a new chat.

Keep the menu names Customize, Connectors and Connect exactly as written, because that is how Claude shows them. In Claude Code the same step is `/mcp`, then `chameleon-control`, then Authenticate.

## Vocabulary

- **Project**: a condominium or development in Chameleon Admin. Contains buildings.
- **Building**: one building in a project. Contains apartments.
- **Apartment** (flat): one home. Usually has one flat controller.
- **Controller**: the unit that runs heating, cooling and devices in an apartment, identified by its **public serial** (8 lower-case characters, for example `ab12cd34`). A **common-area** controller is attached to a building rather than a flat.
- **Controller version**: the software version a controller runs, for example 4.9.44 (Hungarian: vezérlő verzió). Never call it firmware.
- **Zone**: one heated or cooled room or area on a controller, with a current temperature, a target, a mode (heat, cool, off) and a state.
- **Force stop**: the controller stopped a zone on purpose. `StopSignFromBMS` (the building management system asked), `CondensationAlert` (cooling stopped to protect the floor), `WaterTemperatureSensor` (water temperature out of range), `NoTemperatureData` (no sensor reading, the zone cannot be regulated).
- **Meter**: a heat, cooling or water meter of an apartment, read by Chameleon (usually once a day). Readings are cumulative; consumption is the difference between two readings.
- **Online**: the controller reported in the last 30 minutes. Controllers report every 15 minutes.

## Which tool for which question

- Overview of a project: `get_project_overview`, then `find_issues`.
- One controller now: `get_controller_status`. Its recent history: `get_controller_health_history`, `get_zones`, `get_zone_history`, `get_config_changes`, `get_device_history` (which device went offline when).
- Longer or older history (up to two years): `get_zone_graph_history` (room temperatures), `get_port_history` (energy and other graphed ports).
- Switches, lights, sensors and meters wired to a controller: `get_ports` (current values), `get_port_value_history` (how a value changed); `search` also finds them by name or room.
- Heat, cooling and water consumption of an apartment: `get_meter_readings`.
- Meter consumption of a whole project or building (project-wide meter questions): `get_project_meter_readings`.
- Meaning of an issue code: `explain_issue_codes`.
- The projects the user can open, the first call when no project is named: `list_projects`.
- The controllers of a project or building with their online state and issue counts: `list_controllers`.
- What happened on one controller in the last hours or days, in time order (restarts, version changes, config changes, devices going offline, issues opened and closed, zone state changes): `get_timeline`.
- Why one room does not heat or cool, link by link from demand to the room's response: `diagnose_zone`.
- Fleet-wide statistics per controller version, device type or issue code: `get_fleet_analytics`.
- A controller detail no other tool shows: `get_controller_report`.
