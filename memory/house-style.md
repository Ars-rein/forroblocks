# House style (applies to every game)

Edit this file to change the defaults. Claude reads it at the start of each session.

## Project layout
- `ServerScriptService/Services/*` — server modules (one per system: DataService, CombatService…)
- `ReplicatedStorage/Shared/*` — shared modules, config, types
- `ReplicatedStorage/Remotes` — all RemoteEvents/RemoteFunctions, created by the server at startup
- `StarterPlayerScripts/Controllers/*` — client modules
- One `Main` bootstrap script per side that requires and starts the modules

## Code
- Luau with `--!strict` at the top of each module
- PascalCase modules and services, camelCase locals
- The server is authoritative: validate every remote argument, never trust the client
- Use ProfileStore/DataStore with session locking; keep a single save schema version field
- Keep tunable numbers in `Shared/Config` modules, not in scattered scripts

## Look and feel
- UI: (fill in: e.g. rounded, flat, one accent color, font GothamBold)
- Art style: (fill in)
- Sound/feedback: every purchase/reward gets a sound + tween pop

## Monetization defaults
- Game passes for permanent perks, developer products for consumables
- No pay-to-win in PvP
