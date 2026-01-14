# server/worldgen/loader/util/ResolvedBlockArrayJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/util/ResolvedBlockArrayJsonLoader.java`

## Types

### class `ResolvedBlockArrayJsonLoader`

```java
public class ResolvedBlockArrayJsonLoader extends JsonLoader<SeedStringResource, ResolvedBlockArray> /* */
```

#### Fields

- `BlockType> assetMap`
- `BlockType> assetMap`
- `BlockType> assetMap`
- `int blockIndex`
- `int blockIndex`
- `String blockName`
- `BlockFluidEntry[] blocks`
- `ResolvedBlockArray cachedResolvedBlockArray`
- `return cachedResolvedBlockArray`
- `ResolvedBlockArray cachedResolvedBlockArray`
- `return cachedResolvedBlockArray`
- `JsonElement elm`
- `int fluidIndex`
- `int fluidIndex`
- `Fluid> fluidMap`
- `Fluid> fluidMap`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `JsonArray jsonArray`
- `int k`
- `BlockPattern.BlockEntry key`
- `String key`
- `BlockPattern.BlockEntry key`
- `BlockPattern.BlockEntry key`
- `BlockPattern.BlockEntry key`
- `String key`
- `long mapIndex`
- `long mapIndex`
- `JsonObject obj`
- `ResolvedBlockArray resolvedBlockArray`
- `return resolvedBlockArray`
- `ResolvedBlockArray resolvedBlockArray`
- `return resolvedBlockArray`
- `int rotation`
- `int rotation`

#### Methods / Constructors

- **method** `new BlockFluidEntry(blockIndex, rotation, fluidIndex)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `decode(blockName)`
- **ctor** `decode(blockName)`
- **ctor** `for(int k = 0; k < blocks.length; k++)`
- **ctor** `get(k)`
- **ctor** `get(mapIndex)`
- **ctor** `get(mapIndex)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getFluidIdOrUnknown(key, "Failed to find fluid '%s' in resolved block array!", new Object[] { key })`
- **ctor** `getIndex(key)`
- **ctor** `if(rotation == 0)`
- **ctor** `if(rotation == 0)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("BlockLayer " + blockName + " does not exist in BlockTypes", e)`
- **method** `new IllegalArgumentException("BlockLayer does not exist in BlockTypes", e)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("BlockLayer does not exist in BlockTypes", e)`
- **method** `ResolvedBlockArray load()`  
  _public_
- **method** `ResolvedBlockArray loadSingleBlock(@Nonnull String blockName)`  
  _public_
- **method** `ResolvedBlockArray loadSingleBlock(@Nonnull JsonObject obj)`  
  _static_
- **ctor** `packLong(index, 0)`
- **ctor** `packLong(blockIndex, fluidIndex)`
- **ctor** `put(mapIndex, resolvedBlockArray)`
- **ctor** `put(mapIndex, resolvedBlockArray)`
- **method** `new ResolvedBlockArray(blocks)`
- **method** `public ResolvedBlockArrayJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `rotation()`
- **ctor** `rotation()`

