# server/core/modules/entity/system/EntitySystems$NewSpawnTick.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems$NewSpawnTick.java`

## Types

### class `NewSpawnTick`

```java
public class NewSpawnTick extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent> newSpawnComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.newSpawnComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

