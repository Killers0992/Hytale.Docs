# server/core/modules/entity/item/ItemPhysicsSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemPhysicsSystem.java`

## Types

### class `ItemPhysicsSystem`

```java
public class ItemPhysicsSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `BlockCollisionData blockCollisionData`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `CollisionResult collisionResult`
- `return false`
- `ItemPhysicsComponent itemPhysicsComponent`
- `ItemPhysicsComponent> itemPhysicsComponentType`
- `HytaleLogger LOGGER`  
  _final_
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Vector3d scaledVelocity`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `add(scaledVelocity)`
- **ctor** `assign(blockCollisionData.collisionPoint)`
- **ctor** `findBlockCollisionsIterative(world, boundingBox, position, scaledVelocity, true, collisionResult)`
- **ctor** `findBlockCollisionsShortDistance(world, boundingBox, position, scaledVelocity, collisionResult)`
- **ctor** `forEnclosingClass()`
- **ctor** `getBoundingBox()`
- **ctor** `getComponent(index, this.itemPhysicsComponentType)`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getFirstBlockCollision()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public ItemPhysicsSystem(@Nonnull ComponentType<EntityStore, ItemPhysicsComponent> itemPhysicsComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, BoundingBox> boundingBoxComponentType)`
- **ctor** `reset()`
- **ctor** `scale(dt)`
- **ctor** `scale(dt)`
- **ctor** `setZero()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

