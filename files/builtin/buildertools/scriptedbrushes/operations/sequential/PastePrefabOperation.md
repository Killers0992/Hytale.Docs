# builtin/buildertools/scriptedbrushes/operations/sequential/PastePrefabOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/PastePrefabOperation.java`

## Types

### class `PastePrefabOperation`

```java
public class PastePrefabOperation extends SequenceBrushOperation
```

#### Fields

- `PrefabBuffer.PrefabBufferAccessor accessor`
- `BlockType block`
- `String blockKey`
- `BlockType> blockTypeMap`
- `int bx`
- `int by`
- `int bz`
- `WorldChunk chunk`
- `LocalCachedChunkAccessor chunkAccessor`
- `Ref<ChunkStore> chunkRef`
- `BuilderCodec<PastePrefabOperation> CODEC`  
  _final_
- `ChunkColumn column`
- `return false`
- `return false`
- `return false`
- `return false`
- `FluidSection fluidSection`
- `boolean hasBeenPlacedAlready`  
  _private_
- `PrefabListAsset prefabListAsset`
- `String prefabListAssetId`  
  _public_
- `Path prefabPath`
- `int prefabRadius`
- `RotationTuple rot`
- `Ref<ChunkStore> section`
- `Store<ChunkStore> store`
- `World world`
- `double xLength`
- `double zLength`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get(rotation)`
- **ctor** `getAsset(blockId)`
- **ctor** `getAssetMap()`
- **ctor** `getId()`
- **ctor** `getRandomPrefab()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(prefabListAsset == null)`
- **ctor** `if(prefabPath == null)`
- **ctor** `if(supportValue != 0)`
- **method** `boolean modifyBlocks(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, BrushConfigCommandExecutor brushConfigCommandExecutor, BrushConfigEditStore edit, int x, int y, int z, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `newAccess()`
- **method** `public PastePrefabOperation()`
- **ctor** `release()`
- **method** `void resetInternalState()`  
  _public_
- **ctor** `setErrorFlag("PrefabList asset not found: " + this.prefabListAssetId)`
- **ctor** `setErrorFlag("No prefab found in prefab list. Please double check your PrefabList asset.")`
- **ctor** `super("Paste Prefab", "Paste a prefab at the origin+offset point", true)`

