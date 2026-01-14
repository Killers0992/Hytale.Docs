# server/spawning/commands/SpawnStatsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnStatsCommand.java`

## Types

### class `SpawnStatsCommand`

```java
public class SpawnStatsCommand extends AbstractWorldCommand
```

#### Fields

- `double[] chunkExpected`
- `Store<ChunkStore> chunkStore`
- `SpawnMarkerEntity entity`
- `NPCEntity entity`
- `int environmentIndex`
- `FlagArg environmentsArg`  
  _final_
- `AtomicInteger filtered`
- `AtomicInteger inactiveSpawnMarkerCount`
- `int index`
- `int index`
- `SpawnMarkerEntity marker`
- `Ref<EntityStore> markerRef`
- `FlagArg markersArg`  
  _final_
- `String message`
- `String message`
- `String name`
- `NPCEntity npc`
- `Object2IntOpenHashMap<String> roleCounts`
- `Object2IntMap<String>> roleCountsPerMarkerType`
- `String roleName`
- `StringBuilder sb`
- `Object2IntMap<String> spawnedRoles`
- `int spawnJobsCompleted`
- `AtomicInteger spawnMarkerCount`
- `AtomicInteger spawnMarkerNPCCount`
- `SpawnMarkerReference spawnMarkerReference`
- `Object2IntOpenHashMap<String> spawnMarkerTypeCounts`
- `AtomicInteger totalNPC`
- `AtomicInteger trackedNPC`
- `boolean verbose`
- `FlagArg verboseArg`  
  _final_
- `WorldSpawnData worldSpawnData`

#### Methods / Constructors

- **ctor** `append("\nRoles by marker type:")`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **ctor** `booleanValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getEnvironmentIndex()`
- **ctor** `getId()`
- **ctor** `getRoleName()`
- **ctor** `getStore()`
- **ctor** `getTotalSpawnJobsCompleted()`
- **ctor** `log(message)`
- **ctor** `log(message)`
- **ctor** `mergeInt(roleName, 1, Integer::sum)`
- **ctor** `mergeInt(roleName, 1, Integer::sum)`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `public SpawnStatsCommand()`
- **method** `new StringBuilder()`
- **ctor** `super("stats", "server.commands.spawning.stats.desc")`
- **ctor** `withFlagArg("environments", "server.commands.spawning.stats.arg.environments.desc")`
- **ctor** `withFlagArg("markers", "server.commands.spawning.stats.arg.markers.desc")`
- **ctor** `withFlagArg("verbose", "server.commands.spawning.stats.arg.verbose.desc")`

