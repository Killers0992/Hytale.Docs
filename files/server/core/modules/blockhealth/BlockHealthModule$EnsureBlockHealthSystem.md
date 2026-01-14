# server/core/modules/blockhealth/BlockHealthModule$EnsureBlockHealthSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockhealth/BlockHealthModule$EnsureBlockHealthSystem.java`

## Types

### class `EnsureBlockHealthSystem`

```java
class EnsureBlockHealthSystem extends HolderSystem<ChunkStore> /* */
```

#### Fields

- `BlockHealthChunk> blockHealthChunkComponentType`

#### Methods / Constructors

- **method** `public EnsureBlockHealthSystem(@Nonnull ComponentType<ChunkStore, BlockHealthChunk> blockHealthChunkComponentType)`
- **ctor** `ensureComponent(this.blockHealthChunkComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

