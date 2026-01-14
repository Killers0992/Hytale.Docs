# server/worldgen/loader/util/ResolvedVariantsBlockArrayLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/util/ResolvedVariantsBlockArrayLoader.java`

## Types

### class `ResolvedVariantsBlockArrayLoader`

```java
public class ResolvedVariantsBlockArrayLoader extends JsonLoader<SeedStringResource, ResolvedBlockArray> /* */
```

#### Fields

- `BlockType> assetMap`
- `BlockType> assetMap`
- `BlockType> assetMap`
- `int blockId`
- `int blockId`
- `String blockName`
- `String blockName`
- `BlockFluidEntry[] blocks`
- `BlockFluidEntry[] blocks`
- `BlockFluidEntry[] blocks`
- `BlockFluidEntry[] blocks`
- `return blocks`
- `BlockFluidEntry[] blockVariantArray`
- `ResolvedBlockArray cachedResolvedBlockArray`
- `ResolvedBlockArray cachedResolvedBlockArray`
- `return cachedResolvedBlockArray`
- `ResolvedBlockArray cachedResolvedBlockArray`
- `return cachedResolvedBlockArray`
- `int fluidId`
- `String fluidName`
- `int i`
- `int index`
- `int index`
- `JsonArray jsonArray`
- `int k`
- `String key`
- `long mapIndex`
- `long mapIndex`
- `ResolvedBlockArray resolvedBlockArray`
- `return resolvedBlockArray`
- `ResolvedBlockArray resolvedBlockArray`
- `return resolvedBlockArray`
- `List<BlockFluidEntry[]> resolvedBlocksList`
- `int size`
- `List<String> variants`

#### Methods / Constructors

- **ctor** `add(blockVariantArray)`
- **method** `new BlockFluidEntry(index, 0, fluidId)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `for(int k = 0; k < jsonArray.size()`
- **ctor** `for(BlockFluidEntry[] blockArray : resolvedBlocksList)`
- **ctor** `for(BlockFluidEntry block : blockArray)`
- **ctor** `for(int i = 0; i < variants.size()`
- **ctor** `get(index)`
- **ctor** `get(mapIndex)`
- **ctor** `get(mapIndex)`
- **ctor** `get(i)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getEntries()`
- **ctor** `getIndex(blockName)`
- **ctor** `getIndex(blockName)`
- **ctor** `getIndex(blockName)`
- **ctor** `getIndex(fluidName)`
- **ctor** `getIndex(key)`
- **ctor** `if(cachedResolvedBlockArray != null)`
- **method** `new IllegalArgumentException("Unknown key! " + blockName)`
- **method** `new IllegalArgumentException("BlockLayer does not exist in BlockTypes", e)`
- **method** `new IllegalArgumentException("Unknown block! " + blockName)`
- **method** `new IllegalArgumentException("BlockLayer does not exist in BlockTypes", e)`
- **method** `new IllegalArgumentException("Unknown block! " + blockName)`
- **method** `new IllegalArgumentException("Unknown fluid! " + fluidName)`
- **method** `new IllegalArgumentException("Required either Block or Fluid key")`
- **method** `new IllegalArgumentException("BlockLayer does not exist in BlockTypes", e)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `ResolvedBlockArray load()`  
  _public_
- **method** `ResolvedBlockArray loadSingleBlock(@Nonnull String blockName)`  
  _static_
- **method** `ResolvedBlockArray loadSingleBlock(@Nonnull JsonObject object)`  
  _static_
- **ctor** `loadSingleBlock(object)`
- **ctor** `packLong(blockId, 0)`
- **ctor** `packLong(blockId, fluidId)`
- **ctor** `put(mapIndex, resolvedBlockArray)`
- **ctor** `put(mapIndex, resolvedBlockArray)`
- **ctor** `resolveBlockArrayWithVariants(blockName, assetMap, 0)`
- **ctor** `resolveBlockArrayWithVariants(blockName, assetMap, 0)`
- **ctor** `resolveBlockArrayWithVariants(blockName, assetMap, fluidId)`
- **method** `BlockFluidEntry[] resolveBlockArrayWithVariants(String baseKey, @Nonnull BlockTypeAssetMap<String, BlockType> assetMap, int fluidId)`  
  _static_
- **method** `new ResolvedBlockArray(blocks)`
- **method** `new ResolvedBlockArray(blocks)`
- **method** `new ResolvedBlockArray(blocks)`
- **method** `public ResolvedVariantsBlockArrayLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `super(seed, dataFolder, json)`

