# server/core/util/TargetUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/TargetUtil.java`

## Types

### class `TargetUtil`

```java
final class TargetUtil
```

#### Fields

- `int blockId`
- `int blockId`
- `int blockId`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `TargetBuffer buffer`
- `TargetBufferLocation buffer`
- `TargetBuffer buffer`
- `long chunkIndex`
- `long chunkIndex`
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `int chunkX`
- `int chunkX`
- `int chunkZ`
- `int chunkZ`
- `Ref<EntityStore> closest`
- `return closest`
- `BlockChunk currentBlockChunk`  
  _private_
- `BlockChunk currentBlockChunk`  
  _public_
- `ChunkColumn currentChunkColumn`  
  _private_
- `Ref<ChunkStore> currentChunkRef`  
  _private_
- `Ref<ChunkStore> currentChunkRef`  
  _public_
- `int currentChunkX`  
  _private_
- `int currentChunkX`  
  _private_
- `int currentChunkZ`  
  _private_
- `int currentChunkZ`  
  _private_
- `Vector3d dir`
- `Vector3d dir`
- `Vector3d direction`
- `double distance`
- `float ENTITY_TARGET_RADIUS`  
  _final_
- `EntityStore> entitySpatialResource`
- `EntityStore> entitySpatialResource`
- `EntityStore> entitySpatialResource`
- `float eyeHeight`
- `return false`
- `return false`
- `return false`
- `return false`
- `int fluidId`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `Transform lookVec`
- `double minDist2`
- `Vector2d minMax`
- `ModelComponent modelComponent`
- `return null`
- `long packedBlockLocation`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `Vector3d pos`
- `Vector3d pos`
- `Vector3d position`
- `Vector3d position`
- `Vector3d position`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `boolean success`
- `boolean success`
- `boolean success`
- `List<Ref<EntityStore>> targetEntities`
- `TransformComponent targetTransformComponent`
- `Transform transform`
- `Transform transform`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `Vector3d transformPosition`
- `return true`
- `World world`
- `World world`
- `World world`  
  _final_
- `World world`  
  _final_
- `int x`  
  _private_
- `double x`  
  _private_
- `int y`  
  _private_
- `double y`  
  _private_
- `int z`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `for(LongOpenHashSet locations : blocksToIgnore)`
- **ctor** `for(Ref<EntityStore> targetRef : targetEntities)`
- **ctor** `get(x, y, z)`
- **ctor** `get(x, y, z)`
- **ctor** `get(x, y, z)`
- **method** `List<Ref<EntityStore>> getAllEntitiesInBox(@Nonnull Vector3d min, @Nonnull Vector3d max, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `List<Ref<EntityStore>> getAllEntitiesInCylinder(@Nonnull Vector3d position, double radius, double height, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `List<Ref<EntityStore>> getAllEntitiesInSphere(@Nonnull Vector3d position, double radius, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getAllEntitiesInSphere(position, radius, componentAccessor)`
- **ctor** `getBoundingBox()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getDirection()`
- **ctor** `getDirection()`
- **ctor** `getDirection()`
- **ctor** `getEyeHeight(ref, componentAccessor)`
- **ctor** `getFluidIdAtPosition(iBuffer.chunkStoreAccessor, iBuffer.currentChunkColumn, x, y, z)`
- **ctor** `getLook(ref, componentAccessor)`
- **ctor** `getLook(ref, componentAccessor)`
- **ctor** `getLook(ref, componentAccessor)`
- **method** `Transform getLook(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **method** `Vector3i getTargetBlock(@Nonnull World world, @Nonnull BiIntPredicate blockIdPredicate, double originX, double originY, double originZ, double directionX, double directionY, double directionZ, double maxDistance)`  
  _static_
- **method** `Vector3i getTargetBlock(@Nonnull Ref<EntityStore> ref, double maxDistance, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `Vector3i getTargetBlock(@Nonnull Ref<EntityStore> ref, @Nonnull IntPredicate blockIdPredicate, double maxDistance, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `Vector3i getTargetBlockAvoidLocations(@Nonnull World world, @Nonnull IntPredicate blockIdPredicate, double originX, double originY, double originZ, double directionX, double directionY, double directionZ, double maxDistance, @Nonnull LinkedList<LongOpenHashSet> blocksToIgnore)`  
  _static_
- **method** `Ref<EntityStore> getTargetEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return getTargetEntity(ref, 8.0F, componentAccessor)`
- **method** `Ref<EntityStore> getTargetEntity(@Nonnull Ref<EntityStore> ref, float radius, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `Vector3d getTargetLocation(@Nonnull World world, @Nonnull IntPredicate blockIdPredicate, double originX, double originY, double originZ, double directionX, double directionY, double directionZ, double maxDistance)`  
  _static_
- **method** `Vector3d getTargetLocation(@Nonnull Ref<EntityStore> ref, double maxDistance, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `Vector3d getTargetLocation(@Nonnull Ref<EntityStore> ref, @Nonnull IntPredicate blockIdPredicate, double maxDistance, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return getTargetLocation(transform, blockIdPredicate, maxDistance, componentAccessor)`
- **method** `Vector3d getTargetLocation(@Nonnull Transform transform, @Nonnull IntPredicate blockIdPredicate, double maxDistance, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `return getTargetLocation(world, blockIdPredicate, pos.x, pos.y, pos.z, dir.x, dir.y, dir.z, maxDistance)`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(blockId != 0)`
- **ctor** `if(distance < minDist2)`
- **ctor** `if(modelComponent != null)`
- **ctor** `if(boundingBoxComponent == null)`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `boolean isHitByRay(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d rayStart, @Nonnull Vector3d rayDir, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `pack(x, y, z)`
- **method** `new TargetBuffer(world)`
- **method** `new TargetBuffer(world)`
- **method** `public TargetBuffer(@Nonnull World world)`
- **method** `new TargetBufferLocation(world)`
- **method** `public TargetBufferLocation(@Nonnull World world)`
- **ctor** `test(blockId, fluidId)`
- **ctor** `test(blockId)`
- **ctor** `test(blockId)`
- **ctor** `updateChunk(x, z)`
- **ctor** `updateChunk(x, z)`
- **ctor** `updateChunk(x, z)`
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_
- **method** `new Vector2d()`
- **method** `new Vector3d(buffer.x, buffer.y, buffer.z)`
- **method** `new Vector3i(buffer.x, buffer.y, buffer.z)`
- **method** `new Vector3i(buffer.x, buffer.y, buffer.z)`

### class `TargetBuffer`

```java
static class TargetBuffer
```

#### Fields

- `long chunkIndex`
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `int chunkX`
- `int chunkZ`
- `BlockChunk currentBlockChunk`  
  _private_
- `ChunkColumn currentChunkColumn`  
  _private_
- `Ref<ChunkStore> currentChunkRef`  
  _private_
- `int currentChunkX`  
  _private_
- `int currentChunkZ`  
  _private_
- `World world`  
  _final_
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getStore()`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `public TargetBuffer(@Nonnull World world)`
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_

### class `TargetBufferLocation`

```java
static class TargetBufferLocation
```

#### Fields

- `long chunkIndex`
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `int chunkX`
- `int chunkZ`
- `BlockChunk currentBlockChunk`  
  _public_
- `Ref<ChunkStore> currentChunkRef`  
  _public_
- `int currentChunkX`  
  _private_
- `int currentChunkZ`  
  _private_
- `World world`  
  _final_
- `double x`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getStore()`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `public TargetBufferLocation(@Nonnull World world)`
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_

