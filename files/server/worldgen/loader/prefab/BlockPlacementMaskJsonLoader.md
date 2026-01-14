# server/worldgen/loader/prefab/BlockPlacementMaskJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/prefab/BlockPlacementMaskJsonLoader.java`

## Types

### class `BlockPlacementMaskJsonLoader`

```java
public class BlockPlacementMaskJsonLoader extends JsonLoader<SeedStringResource, BlockPlacementMask> /* */
```

#### Fields

- `JsonArray array`
- `BlockType> assetMap`
- `int beginIndex`
- `BlockPlacementMask blockPlacementMask`
- `return blockPlacementMask`
- `ResolvedBlockArray blocks`
- `ResolvedBlockArray blocks`
- `JsonElement blocksElement`
- `boolean bool`
- `BlockPlacementMask.IMask defaultMask`
- `BlockPlacementMask.IEntry[] entries`
- `return entries`
- `String ERROR_BLOCK_INVALID`  
  _final_
- `String ERROR_FAIL_SPECIFIC`  
  _final_
- `String fileName`  
  _private_
- `int head`
- `int i`
- `int index`
- `String key`
- `String KEY_BLOCK`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_RULE`  
  _final_
- `String KEY_SPECIFIC`  
  _final_
- `Long2ObjectOpenHashMap long2ObjectOpenHashMap`
- `BlockPlacementMask mask`
- `return mask`
- `BlockPlacementMask.Mask mask1`
- `JsonObject obj`
- `ObjectIterator<String> objectIterator`
- `BlockPlacementMaskRegistry registry`
- `boolean replace`
- `ResolvedBlockArray resolvedBlockArray`
- `JsonArray rule`
- `Long2ObjectMap<BlockPlacementMask.Mask> specificMasks`
- `JsonObject specificObject`
- `String string`
- `String variant`
- `BlockPlacementMask.IEntry WILDCARD_FALSE`  
  _final_
- `BlockPlacementMask.IEntry WILDCARD_TRUE`  
  _final_

#### Methods / Constructors

- **ctor** `arraycopy(entries, tail, entries, tail - 1, entries.length - tail)`
- **method** `public BlockPlacementMaskJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `catch(Throwable e)`
- **ctor** `for(int i = 0; i < array.size()`
- **ctor** `for(JsonElement element : jsonArray)`
- **ctor** `get("Block")`
- **ctor** `getAsBoolean()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray("Rule")`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAssetMap()`
- **ctor** `getAsString()`
- **ctor** `getBlockMaskRegistry()`
- **ctor** `getId()`
- **ctor** `getIfPresentFileMask(this.fileName)`
- **ctor** `getIndex(variant)`
- **ctor** `hasNext()`
- **ctor** `if(this.fileName != null)`
- **ctor** `if(this.fileName != null)`
- **method** `new IllegalArgumentException("Unknown key! " + variant)`
- **ctor** `iterator()`
- **method** `BlockPlacementMask load()`  
  _public_
- **ctor** `load()`
- **method** `BlockPlacementMask.IEntry[] loadEntries(@Nonnull JsonArray jsonArray)`  
  _protected_
- **method** `JsonElement loadFileConstructor(String filePath)`  
  _protected_
- **ctor** `loadSingleBlock(obj)`
- **ctor** `loadSingleBlock(string)`
- **method** `new Long2ObjectOpenHashMap()`
- **ctor** `next()`
- **ctor** `putFileMask(this.fileName, mask)`
- **ctor** `retainOrAllocateEntry(resolvedBlockArray, bool)`
- **ctor** `retainOrAllocateEntry(blocks, replace)`
- **ctor** `substring(beginIndex)`
- **ctor** `WildcardEntry(false)`
- **ctor** `WildcardEntry(true)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BLOCK_INVALID`  
  _final_
- `String ERROR_FAIL_SPECIFIC`  
  _final_
- `String KEY_BLOCK`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_RULE`  
  _final_
- `String KEY_SPECIFIC`  
  _final_

