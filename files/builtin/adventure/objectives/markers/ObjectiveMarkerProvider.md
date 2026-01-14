# builtin/adventure/objectives/markers/ObjectiveMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/ObjectiveMarkerProvider.java`

## Types

### class `ObjectiveMarkerProvider`

```java
public class ObjectiveMarkerProvider implements WorldMapManager.MarkerProvider
```

#### Fields

- `Set<UUID> activeObjectiveUUIDs`
- `ObjectiveMarkerProvider INSTANCE`  
  _final_
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `Player player`
- `UUID playerUUID`
- `ObjectiveTask[] tasks`

#### Methods / Constructors

- **ctor** `for(UUID objectiveUUID : activeObjectiveUUIDs)`
- **ctor** `for(ObjectiveTask task : tasks)`
- **ctor** `getActiveObjectiveUUIDs()`
- **ctor** `getCurrentTasks()`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getPlayer()`
- **ctor** `getUuid()`
- **ctor** `if(objective == null)`
- **method** `new ObjectiveMarkerProvider()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

