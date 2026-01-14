# builtin/blockspawner/BlockSpawnerPlugin$BlockSpawnerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockspawner/BlockSpawnerPlugin$BlockSpawnerSystem.java`

## Types

### class `BlockSpawnerSystem`

```java
class BlockSpawnerSystem extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockModule.BlockStateInfo> BLOCK_INFO_COMPONENT_TYPE`
- `int blockId`
- `String blockKey`
- `String blockSpawnerId`
- `BlockType blockType`
- `Ref<ChunkStore> chunk`
- `BlockSpawner> COMPONENT_TYPE`
- `BlockSpawnerEntry entry`
- `int flags`
- `Holder<ChunkStore> holder`
- `BlockModule.BlockStateInfo info`
- `String key`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `int randomHash`
- `double randomRnd`
- `RotationTuple rotation`
- `long seed`
- `RotationTuple spawnerRotation`
- `BlockSpawner state`
- `BlockSpawnerTable table`
- `VariantRotation variantRotation`
- `WorldChunk wc`
- `WorldConfig worldConfig`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `get(randomRnd)`
- **ctor** `getAsset(blockSpawnerId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getBlockComponents()`
- **ctor** `getBlockName()`
- **ctor** `getBlockName()`
- **ctor** `getBlockName()`
- **ctor** `getBlockSpawnerId()`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BLOCK_INFO_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getIndex(blockKey)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRotated(RotationTuple.NONE, Axis.Y, spawnerYaw, variantRotation)`
- **ctor** `getSeed()`
- **ctor** `getVariantRotation()`
- **ctor** `getVariantRotation()`
- **ctor** `getWorldConfig()`
- **ctor** `if(table == null)`
- **ctor** `if(variantRotation == VariantRotation.None)`
- **ctor** `if(variantRotation == VariantRotation.None)`
- **ctor** `log("Failed to find BlockSpawner Asset by name: %s", blockSpawnerId)`
- **method** `new MatchException(null, null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `random(x, y, z, seed + -1699164769L)`
- **ctor** `rehash(x, y, z, seed + -1699164769L)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `yaw()`

