# builtin/buildertools/prefabeditor/saving/PrefabSaver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/saving/PrefabSaver.java`

## Types

### class `PrefabSaver`

```java
public class PrefabSaver
```

#### Fields

- `BlockType> assetMap`
- `int block`
- `int blockCount`
- `BlockPhysics blockPhysicsComponent`
- `BlockSelection blockSelection`
- `BlockState blockState`
- `int bottom`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `int cx`
- `int cz`
- `int depth`
- `long diff`
- `long diff`
- `String EDITOR_BLOCK`  
  _final_
- `String EDITOR_BLOCK_PREFAB_AIR`  
  _final_
- `String EDITOR_BLOCK_PREFAB_ANCHOR`  
  _final_
- `int editorBlock`
- `int editorBlockPrefabAir`
- `int editorBlockPrefabAnchor`
- `long end`
- `return false`
- `return false`
- `int fluid`
- `int fluidCount`
- `byte fluidLevel`
- `FluidSection fluidSectionComponent`
- `CompletableFuture<Ref<ChunkStore>> future`
- `int height`
- `Holder<ChunkStore> holder`
- `Holder<EntityStore> holder`
- `Long2ObjectMap<Ref<ChunkStore>> loadedChunks`
- `int localX`
- `int localY`
- `int localZ`
- `Long2ObjectOpenHashMap long2ObjectOpenHashMap`
- `LongIterator<Long> longIterator`
- `LongOpenHashSet longOpenHashSet`
- `int maxChunkX`
- `int maxChunkZ`
- `int minChunkX`
- `int minChunkZ`
- `int newAnchorX`
- `int newAnchorY`
- `int newAnchorZ`
- `return null`
- `return null`
- `return null`
- `Vector3i position`
- `BlockSelection postClone`
- `Ref<ChunkStore> reference`
- `BlockSection sectionComponent`
- `int sectionIndex`
- `Ref<ChunkStore> sectionRef`
- `BlockSelection selection`
- `return selection`
- `long start`
- `long start`
- `Store<EntityStore> store`
- `int top`
- `return true`
- `int width`
- `WorldChunk worldChunkComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `__internal_getPosition()`
- **ctor** `addEntityFromWorld(holder)`
- **ctor** `addFluidAtWorldPos(x, y, z, fluid, fluidLevel)`
- **ctor** `assign(localX, localY, localZ)`
- **method** `new BlockSelection()`
- **ctor** `catch(PrefabSaveException e)`
- **ctor** `clone()`
- **ctor** `cloneSelection()`
- **ctor** `consumeTaskQueue()`
- **ctor** `copyBlocks(sender, world, anchorPoint, minPoint, maxPoint, pastePosition, originalFileAnchor, settings)`
- **method** `BlockSelection copyBlocks(@Nonnull CommandSender sender, @Nonnull World world, @Nonnull Vector3i anchorPoint, @Nonnull Vector3i minPoint, @Nonnull Vector3i maxPoint, @Nonnull Vector3i pastePosition, @Nonnull Vector3i originalFileAnchor, @Nonnull PrefabSaverSettings settings)`  
  _static_
- **ctor** `for(int x = minPoint.x; x <= maxPoint.x; x++)`
- **ctor** `for(int z = minPoint.z; z <= maxPoint.z; z++)`
- **ctor** `for(int y = top; y >= bottom; y--)`
- **ctor** `for(int cx = minChunkX; cx <= maxChunkX; cx++)`
- **ctor** `for(int cz = minChunkZ; cz <= maxChunkZ; cz++)`
- **ctor** `for(LongIterator<Long> longIterator = longOpenHashSet.iterator()`
- **ctor** `forEachCopyableInSelection(world, minPoint.x, minPoint.y, minPoint.z, width, height, depth, e -> { /* */ Holder<EntityStore> holder = store.copyEntity(e)`
- **ctor** `get(chunkIndex)`
- **ctor** `get(x, y, z)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockComponentHolder(x, y, z)`
- **ctor** `getBlockState(holder)`
- **ctor** `getChunkReferenceAsync(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getFluidId(x, y, z)`
- **ctor** `getFluidLevel(x, y, z)`
- **ctor** `getIndex("Editor_Block")`
- **ctor** `getIndex("Editor_Empty")`
- **ctor** `getIndex("Editor_Anchor")`
- **ctor** `getSection(sectionIndex)`
- **ctor** `getStore()`
- **ctor** `hasNext()`
- **ctor** `if(editorBlock == Integer.MIN_VALUE)`
- **ctor** `if(editorBlockPrefabAir == Integer.MIN_VALUE)`
- **ctor** `if(editorBlockPrefabAnchor == Integer.MIN_VALUE)`
- **ctor** `if(block == editorBlockPrefabAir)`
- **ctor** `if(holder != null)`
- **ctor** `if(blockState != null)`
- **ctor** `if(position != null)`
- **ctor** `indexChunkFromBlock(x, z)`
- **ctor** `indexSection(y)`
- **ctor** `join()`
- **ctor** `log("Exception saving prefab %s", saveFilePath)`
- **method** `new LongOpenHashSet()`
- **ctor** `longValue()`
- **ctor** `max(minPoint.y, maxPoint.y)`
- **ctor** `min(minPoint.y, maxPoint.y)`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `preloadChunksInSelection(world, chunkStore, minPoint, maxPoint)`
- **method** `Long2ObjectMap<Ref<ChunkStore>> preloadChunksInSelection(@Nonnull World world, @Nonnull ChunkStore chunkStore, @Nonnull Vector3i minPoint, @Nonnull Vector3i maxPoint)`  
  _static_
- **ctor** `put(chunkIndex, reference)`
- **method** `boolean save(@Nonnull CommandSender sender, @Nonnull BlockSelection copiedSelection, @Nonnull Path saveFilePath, @Nonnull PrefabSaverSettings settings)`  
  _static_
- **method** `CompletableFuture<Boolean> savePrefab(@Nonnull CommandSender sender, @Nonnull World world, @Nonnull Path pathToSave, @Nonnull Vector3i anchorPoint, @Nonnull Vector3i minPoint, @Nonnull Vector3i maxPoint, @Nonnull Vector3i pastePosition, @Nonnull Vector3i originalFileAnchor, @Nonnull PrefabSaverSettings settings)`  
  _static_
- **ctor** `setAnchor(newAnchorX, newAnchorY, newAnchorZ)`
- **ctor** `setPosition(pastePosition.x - originalFileAnchor.x, pastePosition.y - originalFileAnchor.y, pastePosition.z - originalFileAnchor.z)`
- **ctor** `setSelectionArea(minPoint, maxPoint)`

