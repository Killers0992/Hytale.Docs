# server/core/modules/entity/item/ItemPrePhysicsSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemPrePhysicsSystem.java`

## Types

### class `ItemPrePhysicsSystem`

```java
public class ItemPrePhysicsSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `double area`
- `BlockBoundingBoxes.RotatedVariantBoxes blockBoundingBoxes`
- `BlockType blockType`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `double density`
- `double gravityStep`
- `Vector3i nearestBlock`
- `boolean overlap`
- `PhysicsValues physicsValuesComponent`
- `PhysicsValues> physicsValuesComponentType`
- `Query<EntityStore> query`  
  _final_
- `int rotation`
- `NearestBlockUtil.IterationElement[] SEARCH_ELEMENTS`  
  _final_
- `double terminalVelocity`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`
- `Velocity> velocityComponentType`
- `double VERTICAL_CLIMB_SCALE`  
  _final_
- `World world`
- `WorldChunk worldChunkComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **method** `void applyGravity(float dt, @Nullable Box boundingBox, @Nonnull PhysicsValues values, @Nonnull Vector3d position, @Nonnull Velocity velocity)`  
  _static_
- **ctor** `assign(nearestBlock.x + 0.5D, nearestBlock.y, nearestBlock.z + 0.5D)`
- **ctor** `floor(position.x)`
- **ctor** `floor(position.y)`
- **ctor** `floor(position.z)`
- **ctor** `get(rotation)`
- **ctor** `getBlockType(x, y, z)`
- **ctor** `getBlockType(block)`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkRef()`
- **ctor** `getChunkStore()`
- **ctor** `getComponent(index, this.velocityComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.physicsValuesComponentType)`
- **ctor** `getComponent(index, this.boundingBoxComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRelativeDensity(position, boundingBox)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getWorld()`
- **ctor** `if(!overlap)`
- **ctor** `if(nearestBlock != null)`
- **ctor** `if(boundingBox != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public ItemPrePhysicsSystem(@Nonnull ComponentType<EntityStore, ItemComponent> itemComponentType, @Nonnull ComponentType<EntityStore, BoundingBox> boundingBoxComponentType, @Nonnull ComponentType<EntityStore, Velocity> velocityComponentType, @Nonnull ComponentType<EntityStore, TransformComponent> transformComponentType, @Nonnull ComponentType<EntityStore, PhysicsValues> physicsValuesComponentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void moveOutOfBlock(@Nullable WorldChunk chunk, @Nonnull Vector3d position, @Nonnull Velocity velocityComponent, @Nonnull Box boundingBox)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

