# server/npc/systems/StepCleanupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/StepCleanupSystem.java`

## Types

### class `StepCleanupSystem`

```java
public class StepCleanupSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `StepComponent> stepComponentType`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `lastSet()`
- **method** `public StepCleanupSystem(@Nonnull ComponentType<EntityStore, StepComponent> stepComponentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

