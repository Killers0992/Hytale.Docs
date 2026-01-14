# server/npc/util/PositionProbeBase.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/PositionProbeBase.java`

## Types

### class `PositionProbeBase`

```java
public class PositionProbeBase
```

#### Fields

- `BlockChunk blockChunkComponent`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreAccessor`
- `int depthBelowSurface`  
  _protected_
- `return false`
- `int groundLevel`  
  _protected_
- `int heightOverGround`  
  _protected_
- `int heightOverSurface`  
  _protected_
- `int heightOverWater`  
  _protected_
- `boolean inWater`  
  _protected_
- `int lastWaterCheckDistanceMinSquared`  
  _final_
- `int lastWaterCheckLevel`  
  _private_
- `int lastWaterCheckX`  
  _private_
- `int lastWaterCheckZ`  
  _private_
- `boolean onGround`  
  _protected_
- `boolean touchCeil`  
  _protected_
- `TransformComponent transformComponent`
- `boolean validPosition`  
  _protected_
- `int waterLevel`  
  _protected_
- `World world`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `floor(position.x)`
- **ctor** `floor(position.y)`
- **ctor** `floor(position.z)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **method** `int getDepthBelowSurface()`  
  _public_
- **method** `int getGroundLevel()`  
  _public_
- **ctor** `getHeight(x, z)`
- **method** `int getHeightOverGround()`  
  _public_
- **method** `int getHeightOverSurface()`  
  _public_
- **method** `int getHeightOverWater()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWaterLevel(chunkStore, chunkColumn, blockChunk, x, z, this.groundLevel)`
- **method** `int getWaterLevel()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `if(chunkColumnComponent == null || blockChunkComponent == null)`
- **ctor** `if(this.waterLevel < this.groundLevel)`
- **method** `else if(y > this.waterLevel)`
- **ctor** `indexChunkFromBlock(position.x, position.z)`
- **method** `boolean isInWater()`  
  _public_
- **method** `boolean isOnGround()`  
  _public_
- **method** `boolean isTouchCeil()`  
  _public_
- **method** `boolean isValidPosition()`  
  _public_
- **method** `boolean movedFarEnough(int x, int z)`  
  _private_
- **method** `boolean probePosition(@Nonnull Ref<EntityStore> ref, @Nonnull Box boundingBox, @Nonnull Vector3d position, @Nonnull CollisionResult collisionResult, @Nonnull T t, @Nonnull CollisionFilter<BoxBlockIntersectionEvaluator, T> blockTest, int materialSet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `reset()`
- **method** `void reset()`  
  _protected_
- **ctor** `return(x * x + z * z > 25)`
- **method** `String toString()`  
  _public_
- **method** `int updateWaterLevel(@Nonnull ComponentAccessor<ChunkStore> chunkStore, @Nonnull ChunkColumn chunkColumn, @Nonnull BlockChunk blockChunk, int x, int z)`  
  _protected_

