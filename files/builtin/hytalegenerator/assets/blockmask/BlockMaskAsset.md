# builtin/hytalegenerator/assets/blockmask/BlockMaskAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/blockmask/BlockMaskAsset.java`

## Types

### class `BlockMaskAsset`

```java
public class BlockMaskAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, BlockMaskAsset>>, Cleanable
```

#### Fields

- `BlockMaskAsset asset`  
  _public_
- `BlockMask blockMask`
- `return blockMask`
- `BlockMaskEntryAsset[] blockMaskEntries`  
  _private_
- `BlockMaskAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `MaterialSet dontPlaceBlockSet`
- `MaterialSetAsset dontPlaceMaterialSetAsset`  
  _private_
- `MaterialSet dontReplaceBlockSet`
- `MaterialSetAsset dontReplaceMaterialSetAsset`  
  _private_
- `Exported exported`
- `Exported> exportedNodes`
- `String exportName`  
  _protected_
- `String id`  
  _private_
- `Exported importedAssetEntry`
- `String importName`  
  _protected_

#### Methods / Constructors

- **method** `new BlockMask()`
- **method** `new BlockMask()`
- **ctor** `build()`
- **method** `BlockMask build(@Nonnull MaterialCache materialCache)`  
  _public_
- **ctor** `build(materialCache)`
- **ctor** `build(materialCache)`
- **ctor** `build(materialCache)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new Exported()`
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `for(BlockMaskEntryAsset entry : this.blockMaskEntries)`
- **ctor** `get(this.importName)`
- **method** `String getId()`  
  _public_
- **ctor** `if(importedAssetEntry == null || importedAssetEntry.asset == null)`
- **method** `new MaterialSetAsset()`
- **method** `new MaterialSetAsset()`
- **ctor** `put(asset.exportName, exported)`
- **ctor** `setDefaultMask(dontReplaceBlockSet)`
- **ctor** `setSkippedBlocks(dontPlaceBlockSet)`
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`
- **ctor** `warning("Imported BlockMask asset with name '" + this.importName + "' not found")`

### class `Exported`

```java
static class Exported
```

#### Fields

- `BlockMaskAsset asset`  
  _public_

