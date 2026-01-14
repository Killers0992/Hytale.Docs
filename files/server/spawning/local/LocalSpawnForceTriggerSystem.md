# server/spawning/local/LocalSpawnForceTriggerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/local/LocalSpawnForceTriggerSystem.java`

## Types

### class `LocalSpawnForceTriggerSystem`

```java
public class LocalSpawnForceTriggerSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `HytaleLogger.Api context`
- `LocalSpawnController controller`
- `LocalSpawnState> localSpawnStateResourceType`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `double[] RERUN_TIME_RANGE`  
  _final_
- `double seconds`
- `LocalSpawnController> spawnControllerComponentType`
- `LocalSpawnState state`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `getComponent(index, this.playerRefComponentType)`
- **ctor** `getComponent(index, this.spawnControllerComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.localSpawnStateResourceType)`
- **method** `public LocalSpawnForceTriggerSystem(ComponentType<EntityStore, LocalSpawnController> spawnControllerComponentType, ResourceType<EntityStore, LocalSpawnState> localSpawnStateResourceType)`
- **ctor** `of(new ComponentType[] { this.playerRefComponentType, spawnControllerComponentType })`
- **ctor** `randomRange(RERUN_TIME_RANGE)`
- **ctor** `setTimeToNextRunSeconds(seconds)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

