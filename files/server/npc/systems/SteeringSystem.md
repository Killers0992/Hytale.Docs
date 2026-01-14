# server/npc/systems/SteeringSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/SteeringSystem.java`

## Types

### class `SteeringSystem`

```java
public class SteeringSystem extends SteppableTickingSystem /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `double l`
- `NPCEntity npc`
- `NPCEntity> npcEntityComponent`
- `TransformComponent npcTransformComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Role role`
- `double v`
- `.4f v`
- `double vh`
- `double vx`
- `double vz`
- `double x`
- `float yaw`
- `double z`

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException|IllegalStateException e)`
- **ctor** `getComponent(index, this.npcEntityComponent)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRole()`
- **ctor** `getX()`
- **ctor** `getYaw()`
- **ctor** `getZ()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log()`
- **ctor** `sqrt(x * x + z * z)`
- **method** `public SteeringSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcEntityComponent)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

