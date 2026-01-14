# server/core/modules/entity/damage/DamageSystems$FallDamagePlayers.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageSystems$FallDamagePlayers.java`

## Types

### class `FallDamagePlayers`

```java
public class FallDamagePlayers extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `float CURVE_MODIFIER`  
  _final_
- `float CURVE_MULTIPLIER`  
  _final_
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `double MIN_DAMAGE`  
  _final_
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `World world`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int systemIndex, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

