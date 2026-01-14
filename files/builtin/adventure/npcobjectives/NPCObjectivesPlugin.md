# builtin/adventure/npcobjectives/NPCObjectivesPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/NPCObjectivesPlugin.java`

## Types

### class `NPCObjectivesPlugin`

```java
public class NPCObjectivesPlugin extends JavaPlugin
```

#### Fields

- `Set<UUID>> entityObjectives`
- `Set<UUID>> entityObjectiveUUIDs`
- `return false`
- `return instance`
- `NPCObjectivesPlugin instance`  
  _static_
- `KillTrackerResource> killTrackerResourceType`
- `return null`
- `return null`
- `return null`
- `return null`
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `Set<UUID> objectiveUUIDsForTaskId`
- `UseEntityObjectiveTaskAsset taskAsset`
- `UseEntityObjectiveTask useEntityTask`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `for(UUID objectiveUUID : objectiveUUIDsForTaskId)`
- **method** `NPCObjectivesPlugin get()`  
  _static_
- **ctor** `get(taskId)`
- **ctor** `getAnimationIdToPlay()`
- **ctor** `getAsset()`
- **ctor** `getEntityTasksForPlayer(playerUUID)`
- **method** `KillTrackerResource> getKillTrackerResourceType()`
- **ctor** `getObjective(objectiveUUID)`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getWorld()`
- **method** `boolean hasTask(@Nonnull UUID playerUUID, @Nonnull UUID npcId, @Nonnull String taskId)`  
  _static_
- **ctor** `if(task instanceof UseEntityObjectiveTask)`
- **ctor** `injectLoadsAfter(SpawnMarker.class)`
- **ctor** `injectLoadsAfter(BeaconNPCSpawn.class)`
- **ctor** `injectLoadsAfter(NPCGroup.class)`
- **method** `public NPCObjectivesPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `registerCoreComponentType("HasTask", com.hypixel.hytale.builtin.adventure.npcobjectives.npc.builders.BuilderSensorHasTask::new)`
- **ctor** `registerResource(KillTrackerResource.class, KillTrackerResource::new)`
- **method** `void setup()`  
  _protected_
- **method** `void startObjective(@Nonnull Ref<EntityStore> playerReference, @Nonnull String taskId, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `super(init)`
- **method** `String updateTaskCompletion(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull UUID npcId, @Nonnull String taskId)`  
  _static_

