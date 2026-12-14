# Magaoidh NGE customisations

This branch (`magaoidh`) is upstream SWG-Source/swg-main plus the magaoidh server tweaks.
Deployed on Tower via `pjmagee/unraid` `stacks/swgnge` (runs alongside the swgprecu Core3 server).

## How swg-main differs from Core3 (important)

Core3 tunes rates at runtime (env `CORE3_XP_MULTIPLIER`, a `hyper`/`stock` server-rates profile,
live admin commands). **swg-main has almost none of that** — only XP is a clean knob. Every other
tweak is a build-time `dsrc` datatable/script change compiled into the server image, so changing
it means a rebuild + restart, not a live toggle.

## How the config tweaks are actually applied (implemented 2026-12-14)

Config-level tweaks do **not** live on this branch after all: the deployed stack
(`pjmagee/unraid` `stacks/swgnge`) mounts `/mnt/cache/appdata/swgnge/custom` into the
container, and its `entrypoint.sh` splices every `custom/*.cfg` into
`exe/linux/localOptions.cfg` between markers on every start (idempotent; later values
win over the generated defaults). So ports, XP and the other cfg knobs are editable on
the host and applied with a `docker restart swgnge` — no rebuild, and this branch stays
a clean upstream + docs (+ future dsrc patches).

Current `rules.cfg`:

```ini
[LoginServer]
clientServicePort=44553        ; stock 44453 — swgprecu owns it on the host
pingServicePort=44560          ; stock 44460

[ConnectionServer]
clientServicePortPublic=44563  ; stock 44463
clientServicePortPrivate=44564 ; stock 44464

[GameServer]
xpMultiplier=10                ; stock 3
adminGodToAll=true             ; everyone is a god: NGE stand-in for precu's
adminGodToAllGodLevel=50       ;   CHARACTER_BUILDER sandbox. Client needs
                               ;   user.cfg 0fd345d9=true for god commands.
maxHousingLots=20              ; stock 10
```

Character slots (20/account, stock 10) are build-time: `swg.properties`
(`max_characters_per_account`, `character_slots`) in the stack's image build.

Port key names verified in `ConfigLoginServer.cpp` / `ConfigConnectionServer.cpp`.
Internal cluster ports (central 44452, task 44459, game 44451, planet 44455…) stay
stock — on a bridge network they never bind the host, so only the client-facing
ports needed shifting.

## Tweaks

| Tweak | Mechanism | Type | Status |
|---|---|---|---|
| x10 XP | `xpMultiplier=10` (ConfigServerGame) via `custom/rules.cfg` | config — restart | **live** |
| god sandbox | `adminGodToAll=true` level 50 via `custom/rules.cfg` | config — restart | **live** |
| 20 char slots | `swg.properties` in the image build | build | **live** |
| rarer/better loot | `dsrc/.../datatables/loot/master_loot.tab`, `loot_items/`, `loot_types/`, `npc/` | datatable → rebuild | todo (this branch) |
| repair costs | `dsrc/.../datatables/cloning/repair_costs.tab` + repair scripts | datatable + script → rebuild | todo (this branch) |
| faster shuttles | shuttle/ticket scripts + `datatables/travel/zone_transition.tab`; cfg `maxPopulationForNewbieTravel`, `minNewbieTravelLocations` | script + cfg | todo |
| more events | `dsrc/.../datatables/event/*` + event-manager script timers | datatable + script → rebuild | todo (this branch) |
| (bonus) harvest rate | `harvesterExtractionRateMultiplier` cfg | config | todo (rules.cfg) |
| (bonus) item decay | `baseDecayRate` cfg | config | todo (rules.cfg) |
| (bonus) regen | `defaultHealthRegen/ActionRegen/MindRegen` cfg | config | todo (rules.cfg) |

## Ports (shifted off swgprecu's 44453/44462/44463)

Client-facing only, set in `custom/rules.cfg` (see above): login
`clientServicePort=44553`, ping `pingServicePort=44560`, zone
`clientServicePortPublic/Private=44563/44564`. Published 1:1 on the Tower host.
Client `login.cfg`: `loginServerAddress0=192.168.1.102`, `loginServerPort0=44553`
(swgnge.magaoidh.pro once DNS + router forwards exist).

## Layout of changes on this branch

- `docs/` — this file.
- `patches/` — (future) loot/repair/travel/event dsrc patches, applied at image
  build before compiling dsrc, exactly like the SWG 2.0 server patches.
- Submodule commit pins recorded in the image's BUILD-REVISIONS.txt.

See swg-ops `docs/nge-unraid-deployment-plan.md` for the full analysis, and the
"SWG NGE Customised" org project for live status.
