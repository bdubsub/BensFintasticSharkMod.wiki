# Debug controls

The debug commands are operator tools for tuning and reproducing behavior in a test world. They require permission level two and keep their changes in the current server session.

## Session tuning

```text
/bfs debug settings help
/bfs debug settings list
/bfs debug settings get <entity|*>
/bfs debug settings set <entity|*> <field> <value> [revision]
/bfs debug settings reset [entity|*] [field] [revision]
/bfs debug settings reload
/bfs debug setspeed <entity|*> <horizontal> <vertical> [revision]
/bfs debug setsprint <entity|*> <horizontal_multiplier> <vertical_multiplier> [revision]
/bfs debug setspawnsize <entity|*> <minimum> <maximum> [revision]
/bfs debug setscale <entity|*> <minimum> <maximum> [revision]
/bfs debug sethealth <entity|*> <multiplier> [revision]
/bfs debug setdamage <entity|*> <multiplier> [revision]
/bfs debug setknockback <entity|*> <value> [revision]
/bfs debug setbehavior <entity|*> <detection> <disengage> <action_timeout> <memory_ticks> [revision]
```

Use an entity identifier for one species or `*` for every supported species. A wildcard edit validates the whole transaction before publishing it. `settings get` reports effective values, their source, the revision, and capability results. Reset clears session overrides. Restarting the server clears all debug overrides.

## Follow testing

Give yourself the reusable marker with:

```text
/bfs debug followme
```

Right click each living mob you want to test. Every mob is selected independently, with no follower count limit. A mob stays selected when it arrives and waits until it has room to move again. Release the use button before clicking a selected mob to toggle only that mob off. The stick can be used with mobs from any family when the server can install and restore a compatible controller.

Use these commands for feedback and recovery:

```text
/bfs debug followme status [recipient] [page]
/bfs debug followme stopone <target> [recipient]
/bfs debug followme stop [recipient]
```

Selection, arrival, waiting, resumed movement, pauses, releases, recovery, and rejected interactions are reported in chat and in the action bar. A status page shows selected, following, waiting, and paused counts. Putting the stick away, moving too far away, logging out, changing dimensions, or stopping the server releases the owned movement state safely.

## Dive equipment

The four dive armor pieces are available through normal item access and have no crafting recipe in this pass. Wearing the complete suit in survival or adventure while touching water enables seabed movement with ordinary gravity, grounded jumping, and normal water block interaction. The suit stores a server-owned oxygen reserve for five minutes of submerged use. Real breathable air refills the reserve. Partial suits, dry players, creative mode, spectator mode, and external breathing effects use vanilla oxygen behavior.

The dive armor state is server authoritative and is synchronized to the owning client. If the client reports stale or unsupported state, the server keeps the reserve safe and returns to vanilla behavior until the state is valid again.

## Capture and rendering diagnostics

```text
/bfs debug on [category] [ticks] [targets]
/bfs debug status
/bfs debug off
/bfs debug client on
/bfs debug client status
/bfs debug client off
```

The server capture is bounded and records movement, follow, disturbance, boat, and other diagnostic categories. The local client capture records selected render resources, raw brightness, layer selection, resource reload generation, and bounded failure reasons. Use the local capture only on the affected client and keep its output private when sharing a support report.
