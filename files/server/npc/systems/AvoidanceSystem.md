# server/npc/systems/AvoidanceSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/AvoidanceSystem.java`

## Types

### class `AvoidanceSystem`

```java
public class AvoidanceSystem extends SteppableTickingSystem /* */
```

#### Fields

- `NPCEntity> componentType`
- `Vector3f DEBUG_COLOR_AVOIDANCE`  
  _final_
- `Vector3f DEBUG_COLOR_SEPARATION`  
  _final_
- `Vector3f DEBUG_COLOR_STEERING_POST`  
  _final_
- `Vector3f DEBUG_COLOR_STEERING_PRE`  
  _final_
- `double DEBUG_MIN_VECTOR_DRAW_LENGTH_SQUARED`  
  _final_
- `double DEBUG_VECTORS_SCALE`  
  _final_
- `float DEBUG_VECTORS_TIME`  
  _final_
- `DebugSupport debugSupport`
- `boolean debugVisAvoidance`
- `boolean debugVisSeparation`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `NPCEntity npcComponent`
- `Ref<EntityStore> npcRef`
- `Vector3d position`
- `Vector3d preBlendSteering`
- `Query<EntityStore> query`  
  _final_
- `boolean renderSteering`
- `Role role`
- `Vector3d scaledDir`
- `Vector3d scaledDir`
- `Vector3d start`
- `Ref<EntityStore> target`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `add(target)`
- **ctor** `addArrow(world, position, scaledDir, color, 0.05F, false)`
- **ctor** `addArrow(world, start, scaledDir, color, 0.05F, false)`
- **method** `public AvoidanceSystem(@Nonnull ComponentType<EntityStore, NPCEntity> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getDebugSupport()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRole()`
- **ctor** `getTargetReferenceToIgnoreForAvoidance()`
- **ctor** `getWorld()`
- **ctor** `if(debugVisAvoidance)`
- **ctor** `if(debugVisSeparation)`
- **ctor** `if(renderSteering)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.VisAvoidance)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.VisSeparation)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void renderDebugSteeringVector(@Nonnull Vector3d position, @Nonnull Vector3d direction, @Nonnull Vector3f color, @Nonnull World world)`  
  _static_
- **ctor** `renderDebugSteeringVectorInverse(position, preBlendSteering, DEBUG_COLOR_STEERING_PRE, world)`
- **method** `void renderDebugSteeringVectorInverse(@Nonnull Vector3d position, @Nonnull Vector3d direction, @Nonnull Vector3f color, @Nonnull World world)`  
  _static_
- **ctor** `scale(4.0D)`
- **ctor** `scale(4.0D)`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `subtract(scaledDir)`
- **method** `new Vector3f(0.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(1.0F, 0.0F, 0.0F)`
- **method** `new Vector3f(1.0F, 1.0F, 1.0F)`
- **method** `new Vector3f(0.0F, 0.0F, 1.0F)`

