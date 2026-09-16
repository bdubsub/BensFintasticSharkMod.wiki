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

Selection, arrival, waiting, resumed movement, pauses, releases, recovery, and rejected interactions are reported in chat and in the action bar. Arrival feedback states that the mob remains selected and there is no need to move farther away before clicking it again. A status page shows selected, following, waiting, and paused counts. Putting the stick away or moving too far away pauses following while retaining membership. Logging out, changing dimensions, or stopping the server releases the affected ownership safely.

## Dive equipment

The four dive armor pieces are available through normal item access and have no crafting recipe in this pass. Wearing the complete suit in survival or adventure while touching water enables seabed movement with reduced gravity, grounded jumping and normal collision. Gravity is 0.02 blocks per tick squared, descent is bounded at 0.30 blocks per tick and a grounded jump uses a 0.24 block per tick impulse. Releasing jump rearms the next grounded jump.

The server owns a 6,000 tick oxygen reserve, equivalent to five minutes at 20 ticks per second. It decrements once per submerged tick without Water Breathing and refills by 20 ticks per tick when the player's eyes are in breathable air. An empty reserve uses normal drowning rules. Removing a piece preserves the remaining reserve. The action bar reports oxygen at bounded intervals, and the owning client receives revisioned snapshots. Stale or unsupported revisions are ignored by the client. See the [Dive Suit reference](https://github.com/bdubsub/BensFintasticSharkMod/blob/1.20.1/docs/test/dive-equipment.md) for eligibility and lifecycle details.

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
