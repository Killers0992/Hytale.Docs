# server/core/modules/block/BlockModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/block/BlockModule.java`

## Types

### class `BlockModule`

```java
public class BlockModule extends JavaPlugin
```

#### Fields

- `Holder[] arrayOfHolder`
- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk blockComponentModule`
- `int blockId`
- `int blockIndex`
- `int blockIndex`
- `BlockMapMarker> blockMapMarkerComponentType`
- `BlockMapMarkersResource> blockMapMarkersResourceType`
- `Ref<ChunkStore> blockRef`
- `return blockRef`
- `return blockRef`
- `Ref<ChunkStore> blockRef`
- `return blockRef`
- `Ref<ChunkStore> blockRef`
- `BlockState blockState`
- `BlockStateInfo> blockStateInfoComponentType`
- `BlockStateInfoNeedRebuild> blockStateInfoNeedRebuildResourceType`
- `BlockType blockType`
- `BlockType blockType`
- `BlockType> blockTypeAssetMap`
- `WorldChunk chunk`
- `Ref<ChunkStore> chunkRef`  
  _final_
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStore`
- `ChunkColumn column`
- `BlockModule.BlockStateInfo> componentType`
- `Holder<ChunkStore> data`
- `return false`
- `Holder<ChunkStore> holder`
- `int index`
- `int index`  
  _final_
- `BlockModule instance`  
  _static_
- `return instance`
- `LaunchPad launchPad`
- `LaunchPad> launchPadComponentType`
- `PluginManifest MANIFEST`  
  _final_
- `MigrationSystem> migrationSystemType`
- `boolean needRebuild`  
  _private_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Vector3i position`
- `RespawnBlock> respawnBlockComponentType`
- `BlockSection section`
- `int sectionIndex`
- `int sectionY`
- `int sectionYBlock`
- `BlockState state`
- `StateData state`
- `return true`
- `UnknownComponents<ChunkStore> unknown`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `addEntity(data, AddReason.SPAWN)`
- **method** `public BlockModule(@Nonnull JavaPluginInit init)`
- **method** `public BlockStateInfo(int index, @Nonnull Ref<ChunkStore> chunkRef)`
- **method** `new BlockStateInfo(this.index, this.chunkRef)`
- **method** `public BlockStateInfoNeedRebuild()`
- **method** `public BlockStateInfoNeedRebuild(boolean needRebuild)`
- **method** `new BlockStateInfoNeedRebuild(this.needRebuild)`
- **method** `public BlockStateInfoRefSystem(ComponentType<ChunkStore, BlockModule.BlockStateInfo> componentType)`
- **ctor** `build()`
- **ctor** `clone()`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `Ref<ChunkStore> ensureBlockEntity(WorldChunk chunk, int x, int y, int z)`  
  _static_
- **ctor** `ensureState(chunk, x, y, z)`
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int sectionY = 0; sectionY < 32; sectionY++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **method** `BlockModule get()`  
  _static_
- **ctor** `get(x, y, z)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockComponentEntity(x, y, z)`
- **method** `Ref<ChunkStore> getBlockEntity(@Nonnull World world, int x, int y, int z)`  
  _static_
- **method** `BlockMapMarker> getBlockMapMarkerComponentType()`
- **method** `BlockMapMarkersResource> getBlockMapMarkersResourceType()`
- **method** `BlockStateInfo> getBlockStateInfoComponentType()`
- **ctor** `getBlockStateInfoComponentType()`
- **method** `BlockStateInfoNeedRebuild> getBlockStateInfoNeedRebuildResourceType()`
- **ctor** `getBlockStateInfoNeedRebuildResourceType()`
- **ctor** `getBlockType(x, y, z)`
- **ctor** `getChunk()`
- **method** `Ref<ChunkStore> getChunkRef()`  
  _public_
- **ctor** `getChunkStore()`
- **method** `T getComponent(ComponentType<ChunkStore, T> componentType, World world, int x, int y, int z)`
- **ctor** `getComponent(blockRef, componentType)`
- **method** `BlockStateInfo> getComponentType()`
- **ctor** `getEntityReference(blockIndex)`
- **ctor** `getEntityReference(blockIndex)`
- **ctor** `getHolder()`
- **method** `int getIndex()`  
  _public_
- **method** `LaunchPad> getLaunchPadComponentType()`
- **method** `MigrationSystem> getMigrationSystemType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **method** `BlockStateInfoNeedRebuild> getResourceType()`
- **method** `RespawnBlock> getRespawnBlockComponentType()`
- **ctor** `getSectionHolders()`
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getUnknownComponentType()`
- **ctor** `if(blockRef != null)`
- **ctor** `if(state != null)`
- **ctor** `if(this.needRebuild)`
- **ctor** `if(launchPad != null)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **method** `boolean invalidateAndReturnIfNeedRebuild()`  
  _public_
- **method** `void markAsNeedRebuild()`  
  _public_
- **method** `void markNeedsSaving()`  
  _public_
- **ctor** `markNeedsSaving()`
- **method** `void onChunkPreLoadProcessEnsureBlockEntity(@Nonnull ChunkPreLoadProcessEvent event)`  
  _static_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `registerComponent(LaunchPad.class, "LaunchPad", LaunchPad.CODEC)`
- **ctor** `registerComponent(RespawnBlock.class, "RespawnBlock", RespawnBlock.CODEC)`
- **ctor** `registerComponent(BlockMapMarker.class, "BlockMapMarker", BlockMapMarker.CODEC)`
- **ctor** `registerGlobal(EventPriority.EARLY, ChunkPreLoadProcessEvent.class, BlockModule::onChunkPreLoadProcessEnsureBlockEntity)`
- **ctor** `registerResource(BlockMapMarkersResource.class, "BlockMapMarkers", BlockMapMarkersResource.CODEC)`
- **ctor** `registerResource(BlockStateInfoNeedRebuild.class, BlockStateInfoNeedRebuild::new)`
- **ctor** `registerSystemType(MigrationSystem.class)`
- **ctor** `requireNonNull(chunkRef)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException()`
- **method** `new Vector3i(x, y, z)`

### class `BlockStateInfoNeedRebuild`

```java
static class BlockStateInfoNeedRebuild implements Resource<ChunkStore>
```

#### Fields

- `return false`
- `boolean needRebuild`  
  _private_
- `return true`

#### Methods / Constructors

- **method** `public BlockStateInfoNeedRebuild()`
- **method** `public BlockStateInfoNeedRebuild(boolean needRebuild)`
- **method** `new BlockStateInfoNeedRebuild(this.needRebuild)`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **ctor** `getBlockStateInfoNeedRebuildResourceType()`
- **method** `BlockStateInfoNeedRebuild> getResourceType()`
- **ctor** `if(this.needRebuild)`
- **method** `boolean invalidateAndReturnIfNeedRebuild()`  
  _public_
- **method** `void markAsNeedRebuild()`  
  _public_

### class `BlockStateInfo`

```java
static class BlockStateInfo implements Component<ChunkStore>
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> chunkRef`  
  _final_
- `int index`  
  _final_

#### Methods / Constructors

- **method** `public BlockStateInfo(int index, @Nonnull Ref<ChunkStore> chunkRef)`
- **method** `new BlockStateInfo(this.index, this.chunkRef)`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `getBlockStateInfoComponentType()`
- **method** `Ref<ChunkStore> getChunkRef()`  
  _public_
- **method** `BlockStateInfo> getComponentType()`
- **method** `int getIndex()`  
  _public_
- **method** `void markNeedsSaving()`  
  _public_
- **ctor** `markNeedsSaving()`
- **ctor** `requireNonNull(chunkRef)`

### class `MigrationSystem`

```java
abstract class MigrationSystem extends HolderSystem<ChunkStore>
```

### class `BlockStateInfoRefSystem`

```java
static class BlockStateInfoRefSystem extends RefSystem<ChunkStore>
```

#### Fields

- `BlockModule.BlockStateInfo> componentType`

#### Methods / Constructors

- **method** `public BlockStateInfoRefSystem(ComponentType<ChunkStore, BlockModule.BlockStateInfo> componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `String toString()`  
  _public_

### class `MigrateLaunchPad`

```java
static class MigrateLaunchPad extends MigrationSystem /* */
```

#### Fields

- `LaunchPad launchPad`
- `UnknownComponents<ChunkStore> unknown`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getUnknownComponentType()`
- **ctor** `if(launchPad != null)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

