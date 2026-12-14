# Magaoidh NGE customisations

This branch (`magaoidh`) is upstream SWG-Source/swg-main plus the magaoidh server tweaks.
Deployed on Tower via `pjmagee/unraid` `stacks/swgnge` (runs alongside the swgprecu Core3 server).

## How swg-main differs from Core3 (important)

Core3 tunes rates at runtime (env `CORE3_XP_MULTIPLIER`, a `hyper`/`stock` server-rates profile,
live admin commands). **swg-main has almost none of that** — only XP is a clean knob. Every other
tweak is a build-time `dsrc` datatable/script change compiled into the server image, so changing
it means a rebuild + restart, not a live toggle.

## Tweaks

| Tweak | Mechanism | Type |
|---|---|---|
| x10 XP | `xpMultiplier=10` (ConfigServerGame) in the server `.cfg` | config — restart |
| rarer/better loot | `dsrc/.../datatables/loot/master_loot.tab`, `loot_items/`, `loot_types/`, `npc/` | datatable → rebuild |
| repair costs | `dsrc/.../datatables/cloning/repair_costs.tab` + repair scripts | datatable + script → rebuild |
| faster shuttles | shuttle/ticket scripts + `datatables/travel/zone_transition.tab`; cfg `maxPopulationForNewbieTravel`, `minNewbieTravelLocations` | script + cfg |
| more events | `dsrc/.../datatables/event/*` + event-manager script timers | datatable + script → rebuild |
| (bonus) harvest rate | `harvesterExtractionRateMultiplier` cfg | config |
| (bonus) item decay | `baseDecayRate` cfg | config |
| (bonus) regen | `defaultHealthRegen/ActionRegen/MindRegen` cfg | config |

## Ports (shifted off swgprecu's 44453/44462/44463)

login `clientServicePort=44553`, `centralServicePort=44552`, `pingServicePort=44560`,
`taskServicePort=44559`, game/zone `44562-44564`. Set in the login/game `.cfg` on this branch.

## Layout of changes on this branch

- `docker/` — port overrides (445xx), `xpMultiplier=10`, Oracle volume `swgnge`.
- `patches/` — loot/repair/travel/event dsrc patches, applied at image build before compiling dsrc.
- Submodule commit pins recorded for reproducible builds.

See swg-ops `docs/nge-unraid-deployment-plan.md` for the full analysis and execution order.
