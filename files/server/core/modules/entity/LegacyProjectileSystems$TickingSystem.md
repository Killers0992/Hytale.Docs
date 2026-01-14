# server/core/modules/entity/LegacyProjectileSystems$TickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/LegacyProjectileSystems$TickingSystem.java`

## Types

### class `TickingSystem`

```java
public class TickingSystem extends EntityTickingSystem<EntityStore> /* */ implements DisableProcessingAssert /* */ implements DisableProcessingAssert /* */
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BoundingBox boundingBox`
- `BoundingBox> boundingBoxComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `ProjectileComponent projectileComponent`
- `ProjectileComponent> projectileComponentType`
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `forEnclosingClass()`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.projectileComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getWorld()`
- **ctor** `log("Exception while ticking entity! Removing!! %s", projectileComponent)`
- **ctor** `of(new ComponentType[] { projectileComponentType, transformComponentType, velocityComponentType, boundingBoxComponentType })`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, ProjectileComponent> projectileComponentType, @Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, BoundingBox> boundingBoxComponentType)`

