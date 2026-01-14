# server/core/util/PrefabUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/PrefabUtil.java`

## Types

### class `PrefabUtil`

```java
public class PrefabUtil
```

#### Fields

- `BlockType block`
- `int blockIdAtPos`
- `String blockKey`
- `BlockType> blockTypeMap`
- `BlockType> blockTypeMap`
- `int bx`
- `int bx`
- `int bx`
- `int bx`
- `int by`
- `int by`
- `int by`
- `int by`
- `int bz`
- `int bz`
- `int bz`
- `int bz`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `LocalCachedChunkAccessor chunkAccessor`
- `LocalCachedChunkAccessor chunkAccessor`
- `LocalCachedChunkAccessor chunkAccessor`
- `LocalCachedChunkAccessor chunkAccessor`
- `ChunkColumn column`
- `ChunkColumn column`
- `String EDITOR_BLOCK`  
  _final_
- `String EDITOR_BLOCK_PREFAB_AIR`  
  _final_
- `String EDITOR_BLOCK_PREFAB_ANCHOR`  
  _final_
- `int editorBlock`
- `PrefabPasteEvent endEvent`
- `Vector3d entityPosition`
- `Holder<EntityStore> entityToAdd`
- `Vector3d entityWorldPosition`
- `ChunkColumn fluidColumn`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `Store<ChunkStore> fluidStore`
- `int i`
- `int index`
- `int index`
- `AtomicInteger PREFAB_ID_SOURCE`  
  _final_
- `int prefabId`
- `PrefabPlaceEntityEvent prefabPlaceEntityEvent`
- `int prefabRadius`
- `int prefabRadius`
- `int prefabRadius`
- `int prefabRadius`
- `Ref<ChunkStore> ref`
- `RotationTuple rot`
- `PrefabRotation rotation`
- `Ref<ChunkStore> section`
- `Ref<ChunkStore> section`
- `PrefabPasteEvent startEvent`
- `Store<ChunkStore> store`
- `Store<ChunkStore> store`
- `TransformComponent transformComp`
- `return true`
- `BlockType type`
- `BlockType type`
- `int updatedSetBlockSettings`
- `double xLength`
- `double xLength`
- `double xLength`
- `double xLength`
- `double zLength`
- `double zLength`
- `double zLength`
- `double zLength`

#### Methods / Constructors

- **ctor** `add(position)`
- **ctor** `addEntity(entityToAdd, AddReason.LOAD)`
- **method** `new AtomicInteger(0)`
- **ctor** `breakBlock(bx, by, bz, updatedSetBlockSettings)`
- **method** `boolean canPlacePrefab(@Nonnull IPrefabBuffer prefabBuffer, World world, @Nonnull Vector3i position, @Nonnull Rotation yaw, @Nullable IntSet mask, Random random, boolean ignoreOrigin)`  
  _static_
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `for(int i = 0; i < entityWrappers.length; i++)`
- **ctor** `fromRotation(yaw)`
- **ctor** `get(blockRotation)`
- **ctor** `getAndIncrement()`
- **ctor** `getAsset("Editor_Empty")`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAsset(index)`
- **ctor** `getAsset(index)`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(bx, by, bz)`
- **ctor** `getId()`
- **ctor** `getIndex("Editor_Block")`
- **ctor** `getIndex("Editor_Anchor")`
- **ctor** `getIndex(blockKey)`
- **method** `int getNextPrefabId()`  
  _static_
- **ctor** `getNextPrefabId()`
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `if(technicalPaste)`
- **ctor** `if(blockId == 0 && fluidId == 0)`
- **method** `else if(!force)`
- **ctor** `if(transformComp != null)`
- **ctor** `if(transformComp != null)`
- **ctor** `if(fluidId != 0)`
- **ctor** `if(!force)`
- **method** `new IllegalArgumentException("Unknown key! Editor_Block")`
- **method** `void paste(@Nonnull IPrefabBuffer buffer, @Nonnull World world, @Nonnull Vector3i position, @Nonnull Rotation yaw, boolean force, Random random, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `paste(buffer, world, position, yaw, force, random, 0, componentAccessor)`
- **method** `void paste(@Nonnull IPrefabBuffer buffer, @Nonnull World world, @Nonnull Vector3i position, @Nonnull Rotation yaw, boolean force, Random random, int setBlockSettings, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `paste(buffer, world, position, yaw, force, random, setBlockSettings, false, false, false, componentAccessor)`
- **method** `void paste(@Nonnull IPrefabBuffer buffer, @Nonnull World world, @Nonnull Vector3i position, @Nonnull Rotation yaw, boolean force, Random random, int setBlockSettings, boolean technicalPaste, boolean pasteAnchorAsBlock, boolean loadEntities, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean prefabMatchesAtPosition(@Nonnull IPrefabBuffer prefabBuffer, World world, @Nonnull Vector3i position, @Nonnull Rotation yaw, Random random)`  
  _static_
- **method** `new PrefabPasteEvent(prefabId, true)`
- **method** `new PrefabPasteEvent(prefabId, false)`
- **method** `new PrefabPlaceEntityEvent(prefabId, entityToAdd)`
- **method** `void remove(@Nonnull IPrefabBuffer prefabBuffer, @Nonnull World world, @Nonnull Vector3i position, boolean force, @Nonnull Random random, int setBlockSettings)`  
  _static_
- **ctor** `remove(prefabBuffer, world, position, force, random, setBlockSettings, 1.0D)`
- **method** `void remove(@Nonnull IPrefabBuffer prefabBuffer, @Nonnull World world, @Nonnull Vector3i position, boolean force, @Nonnull Random random, int setBlockSettings, double brokenParticlesRate)`  
  _static_
- **method** `void remove(@Nonnull IPrefabBuffer prefabBuffer, @Nonnull World world, @Nonnull Vector3i position, Rotation prefabRotation, boolean force, @Nonnull Random random, int setBlockSettings, double brokenParticlesRate)`  
  _static_
- **ctor** `return(blockIdAtPos == blockId)`
- **ctor** `rotate(entityPosition)`
- **ctor** `setBlock(bx, by, bz, index, type, blockRotation, filler, setBlockSettings)`
- **ctor** `setBlock(bx, by, bz, index, type, blockRotation, filler, setBlockSettings)`
- **ctor** `setBlock(bx, by, bz, "Empty", updatedSetBlockSettings)`

