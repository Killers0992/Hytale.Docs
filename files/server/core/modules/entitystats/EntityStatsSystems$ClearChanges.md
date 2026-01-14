# server/core/modules/entitystats/EntityStatsSystems$ClearChanges.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$ClearChanges.java`

## Types

### class `ClearChanges`

```java
public class ClearChanges extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityStatMap> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityStatMap statMap`

#### Methods / Constructors

- **method** `public ClearChanges(ComponentType<EntityStore, EntityStatMap> componentType)`
- **ctor** `clearUpdates()`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

