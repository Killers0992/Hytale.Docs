# assetstore/AssetUpdateQuery$RebuildCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetUpdateQuery$RebuildCache.java`

## Types

### class `RebuildCache`

```java
public class RebuildCache
```

#### Fields

- `boolean blockTextures`  
  _final_
- `boolean commonAssetsRebuild`  
  _final_
- `RebuildCache DEFAULT`  
  _final_
- `boolean itemIcons`  
  _final_
- `boolean mapGeometry`  
  _final_
- `boolean models`  
  _final_
- `boolean modelTextures`  
  _final_
- `RebuildCache NO_REBUILD`  
  _final_

#### Methods / Constructors

- **method** `AssetUpdateQuery.RebuildCacheBuilder builder()`  
  _static_
- **method** `boolean isBlockTextures()`  
  _public_
- **method** `boolean isCommonAssetsRebuild()`  
  _public_
- **method** `boolean isItemIcons()`  
  _public_
- **method** `boolean isMapGeometry()`  
  _public_
- **method** `boolean isModels()`  
  _public_
- **method** `boolean isModelTextures()`  
  _public_
- **method** `new RebuildCache(true, true, true, true, true, true)`
- **method** `new RebuildCache(false, false, false, false, false, false)`
- **method** `public RebuildCache(boolean blockTextures, boolean models, boolean modelTextures, boolean mapGeometry, boolean itemIcons, boolean commonAssetsRebuild)`
- **ctor** `RebuildCacheBuilder(this.blockTextures, this.models, this.modelTextures, this.mapGeometry, this.itemIcons, this.commonAssetsRebuild)`
- **ctor** `RebuildCacheBuilder()`
- **method** `AssetUpdateQuery.RebuildCacheBuilder toBuilder()`  
  _public_
- **method** `String toString()`  
  _public_

