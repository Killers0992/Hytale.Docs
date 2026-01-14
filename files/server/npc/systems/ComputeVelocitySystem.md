# server/npc/systems/ComputeVelocitySystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/ComputeVelocitySystem.java`

## Types

### class `ComputeVelocitySystem`

```java
public class ComputeVelocitySystem extends SteppableTickingSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity> npcEntityComponentType`
- `Vector3d oldPosition`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **method** `public ComputeVelocitySystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull Set<Dependency<EntityStore>> dependencies)`
- **ctor** `getComponent(index, this.npcEntityComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getOldPosition()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `set(x, y, z)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

