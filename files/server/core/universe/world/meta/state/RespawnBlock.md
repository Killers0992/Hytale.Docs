# server/core/universe/world/meta/state/RespawnBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/RespawnBlock.java`

## Types

### class `RespawnBlock`

```java
public class RespawnBlock implements Component<ChunkStore>
```

#### Fields

- `BlockModule.BlockStateInfo> BLOCK_INFO_TYPE`
- `BlockModule.BlockStateInfo blockInfo`
- `Vector3i blockPosition`
- `Ref<ChunkStore> chunkRef`
- `BuilderCodec<RespawnBlock> CODEC`  
  _final_
- `RespawnBlock> COMPONENT_TYPE`
- `int i`
- `UUID ownerUUID`  
  _private_
- `Player player`
- `PlayerRef playerRef`
- `PlayerWorldData playerWorldData`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `PlayerRespawnPointData respawnPoint`
- `PlayerRespawnPointData[] respawnPoints`
- `RespawnBlock respawnState`
- `WorldChunk wc`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `for(int i = 0; i < respawnPoints.length; i++)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BLOCK_INFO_TYPE)`
- **method** `RespawnBlock> getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `UUID getOwnerUUID()`  
  _public_
- **ctor** `getPlayer(respawnState.ownerUUID)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRespawnBlockComponentType()`
- **ctor** `getRespawnPoints()`
- **ctor** `if(playerRef == null)`
- **ctor** `log("Need to load PlayerConfig to remove RespawnPoint!")`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `public RespawnBlock()`
- **method** `public RespawnBlock(UUID ownerUUID)`
- **method** `new RespawnBlock(this.ownerUUID)`
- **method** `void setOwnerUUID(UUID ownerUUID)`  
  _public_

### class `OnRemove`

```java
static class OnRemove extends RefSystem<ChunkStore>
```

#### Fields

- `BlockModule.BlockStateInfo> BLOCK_INFO_TYPE`
- `BlockModule.BlockStateInfo blockInfo`
- `Vector3i blockPosition`
- `Ref<ChunkStore> chunkRef`
- `RespawnBlock> COMPONENT_TYPE`
- `int i`
- `Player player`
- `PlayerRef playerRef`
- `PlayerWorldData playerWorldData`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `PlayerRespawnPointData respawnPoint`
- `PlayerRespawnPointData[] respawnPoints`
- `RespawnBlock respawnState`
- `WorldChunk wc`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < respawnPoints.length; i++)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BLOCK_INFO_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getPlayer(respawnState.ownerUUID)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRespawnPoints()`
- **ctor** `if(playerRef == null)`
- **ctor** `log("Need to load PlayerConfig to remove RespawnPoint!")`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

