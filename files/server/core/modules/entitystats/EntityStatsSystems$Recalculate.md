# server/core/modules/entitystats/EntityStatsSystems$Recalculate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$Recalculate.java`

## Types

### class `Recalculate`

```java
public class Recalculate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityStatMap entityStatMapComponent`
- `EntityStatMap> entityStatMapComponentType`
- `LivingEntity livingEntity`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `getComponent(index, this.entityStatMapComponentType)`
- **ctor** `getEntity(index, archetypeChunk)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public Recalculate(@Nonnull ComponentType<EntityStore, EntityStatMap> entityStatMapComponentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

