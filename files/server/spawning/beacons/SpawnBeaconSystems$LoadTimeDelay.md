# server/spawning/beacons/SpawnBeaconSystems$LoadTimeDelay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeaconSystems$LoadTimeDelay.java`

## Types

### class `LoadTimeDelay`

```java
public class LoadTimeDelay extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `InitialBeaconDelay beaconDelayComponent`
- `InitialBeaconDelay> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_

#### Methods / Constructors

- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `lastSet()`
- **method** `public LoadTimeDelay(ComponentType<EntityStore, InitialBeaconDelay> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

