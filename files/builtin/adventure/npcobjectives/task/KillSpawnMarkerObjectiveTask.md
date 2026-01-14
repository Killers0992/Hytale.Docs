# builtin/adventure/npcobjectives/task/KillSpawnMarkerObjectiveTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/npcobjectives/task/KillSpawnMarkerObjectiveTask.java`

## Types

### class `KillSpawnMarkerObjectiveTask`

```java
public class KillSpawnMarkerObjectiveTask extends KillObjectiveTask
```

#### Fields

- `KillSpawnMarkerObjectiveTaskAsset asset`
- `BuilderCodec<KillSpawnMarkerObjectiveTask> CODEC`  
  _final_
- `Ref<EntityStore> entityReference`
- `SpawnMarkerEntity entitySpawnMarkerComponent`
- `HytaleLogger logger`
- `Vector3d objectivePosition`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `SpawnMarkerEntity> SPAWN_MARKER_COMPONENT_TYPE`
- `String spawnMarkerId`
- `String[] spawnMarkerIds`
- `KillTaskTransaction transaction`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **method** `KillSpawnMarkerObjectiveTaskAsset getAsset()`  
  _public_
- **ctor** `getAsset()`
- **ctor** `getAsset()`
- **ctor** `getComponent(entityReference, SPAWN_MARKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getLogger()`
- **ctor** `getSpawnMarkerId()`
- **ctor** `getSpawnMarkerIds()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `if(objectivePosition != null)`
- **method** `public KillSpawnMarkerObjectiveTask(@Nonnull KillSpawnMarkerObjectiveTaskAsset asset, int taskSetIndex, int taskIndex)`
- **method** `protected KillSpawnMarkerObjectiveTask()`
- **ctor** `next()`
- **method** `TransactionRecord[] setup0(@Nonnull Objective objective, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `watch(transaction)`

