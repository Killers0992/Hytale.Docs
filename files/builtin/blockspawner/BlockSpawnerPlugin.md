# builtin/blockspawner/BlockSpawnerPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockspawner/BlockSpawnerPlugin.java`

## Types

### class `BlockSpawnerPlugin`

```java
public class BlockSpawnerPlugin extends JavaPlugin
```

#### Fields

- `BlockModule.BlockStateInfo> BLOCK_INFO_COMPONENT_TYPE`
- `BlockSpawner blockSpawner`
- `BlockSpawner> blockSpawnerComponentType`
- `BlockSpawner> COMPONENT_TYPE`
- `BlockSpawnerPlugin INSTANCE`  
  _static_
- `return INSTANCE`
- `HytaleLogger LOGGER`  
  _final_
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `UnknownComponents<ChunkStore> unknown`

#### Methods / Constructors

- **method** `public BlockSpawnerPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `forEnclosingClass()`
- **method** `BlockSpawnerPlugin get()`  
  _static_
- **method** `BlockSpawner> getBlockSpawnerComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponentType()`
- **ctor** `if(blockSpawner != null)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `registerComponent(BlockSpawner.class, "BlockSpawner", BlockSpawner.CODEC)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

### class `BlockSpawnerSystem`

```java
static class BlockSpawnerSystem extends RefSystem<ChunkStore>
```

#### Fields

- `BlockModule.BlockStateInfo> BLOCK_INFO_COMPONENT_TYPE`
- `BlockSpawner> COMPONENT_TYPE`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

### class `MigrateBlockSpawner`

```java
static class MigrateBlockSpawner extends BlockModule.MigrationSystem /* */
```

#### Fields

- `BlockSpawner blockSpawner`
- `UnknownComponents<ChunkStore> unknown`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponentType()`
- **ctor** `if(blockSpawner != null)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

