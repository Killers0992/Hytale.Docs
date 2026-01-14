# server/npc/systems/NPCPreTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/NPCPreTickSystem.java`

## Types

### class `NPCPreTickSystem`

```java
public class NPCPreTickSystem extends SteppableTickingSystem /* */
```

#### Fields

- `float DEFAULT_DESPAWN_CHECK_DELAY`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `SpawnBeaconReference spawnBeaconReference`
- `WorldTimeResource timeManager`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.modelComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public NPCPreTickSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`
- **ctor** `of(new ComponentType[] { npcComponentType, this.transformComponentType })`
- **ctor** `setDespawnCheckRemainingSeconds(30.0F)`
- **ctor** `setDespawning(false)`
- **ctor** `setDespawning(true)`
- **ctor** `setDespawnRemainingSeconds(0.0F)`
- **ctor** `setPlayingDespawnAnim(true)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `storeTickStartPosition(position)`

