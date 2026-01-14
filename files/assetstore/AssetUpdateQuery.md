# assetstore/AssetUpdateQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetUpdateQuery.java`

## Types

### class `AssetUpdateQuery`

```java
public class AssetUpdateQuery
```

#### Fields

- `boolean blockTextures`  
  _final_
- `boolean blockTextures`  
  _private_
- `boolean commonAssetsRebuild`  
  _final_
- `boolean commonAssetsRebuild`  
  _private_
- `AssetUpdateQuery DEFAULT`  
  _final_
- `RebuildCache DEFAULT`  
  _final_
- `AssetUpdateQuery DEFAULT_NO_REBUILD`  
  _final_
- `boolean disableAssetCompare`  
  _final_
- `boolean itemIcons`  
  _final_
- `boolean itemIcons`  
  _private_
- `boolean mapGeometry`  
  _final_
- `boolean mapGeometry`  
  _private_
- `boolean models`  
  _final_
- `boolean models`  
  _private_
- `boolean modelTextures`  
  _final_
- `boolean modelTextures`  
  _private_
- `RebuildCache NO_REBUILD`  
  _final_
- `RebuildCache rebuildCache`  
  _final_

#### Methods / Constructors

- **method** `new AssetUpdateQuery(RebuildCache.DEFAULT)`
- **method** `new AssetUpdateQuery(RebuildCache.NO_REBUILD)`
- **method** `public AssetUpdateQuery(boolean disableAssetCompare, RebuildCache rebuildCache)`
- **method** `public AssetUpdateQuery(RebuildCache rebuildCache)`
- **method** `AssetUpdateQuery.RebuildCache build()`  
  _public_
- **method** `AssetUpdateQuery.RebuildCacheBuilder builder()`  
  _static_
- **method** `RebuildCache getRebuildCache()`  
  _public_
- **method** `boolean isBlockTextures()`  
  _public_
- **method** `boolean isCommonAssetsRebuild()`  
  _public_
- **method** `boolean isDisableAssetCompare()`  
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
- **ctor** `RebuildCache(this.blockTextures, this.models, this.modelTextures, this.mapGeometry, this.itemIcons, this.commonAssetsRebuild)`
- **ctor** `RebuildCacheBuilder(this.blockTextures, this.models, this.modelTextures, this.mapGeometry, this.itemIcons, this.commonAssetsRebuild)`
- **ctor** `RebuildCacheBuilder()`
- **ctor** `RebuildCacheBuilder()`
- **ctor** `RebuildCacheBuilder(boolean blockTextures, boolean models, boolean modelTextures, boolean mapGeometry, boolean itemIcons, boolean commonAssetsRebuild)`
- **method** `void setBlockTextures(boolean blockTextures)`  
  _public_
- **method** `void setCommonAssetsRebuild(boolean commonAssetsRebuild)`  
  _public_
- **method** `void setItemIcons(boolean itemIcons)`  
  _public_
- **method** `void setMapGeometry(boolean mapGeometry)`  
  _public_
- **method** `void setModels(boolean models)`  
  _public_
- **method** `void setModelTextures(boolean modelTextures)`  
  _public_
- **ctor** `this(AssetStore.DISABLE_ASSET_COMPARE, rebuildCache)`
- **method** `AssetUpdateQuery.RebuildCacheBuilder toBuilder()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `RebuildCache`

```java
static class RebuildCache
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

### class `RebuildCacheBuilder`

```java
static class RebuildCacheBuilder
```

#### Fields

- `boolean blockTextures`  
  _private_
- `boolean commonAssetsRebuild`  
  _private_
- `boolean itemIcons`  
  _private_
- `boolean mapGeometry`  
  _private_
- `boolean models`  
  _private_
- `boolean modelTextures`  
  _private_

#### Methods / Constructors

- **method** `AssetUpdateQuery.RebuildCache build()`  
  _public_
- **ctor** `RebuildCache(this.blockTextures, this.models, this.modelTextures, this.mapGeometry, this.itemIcons, this.commonAssetsRebuild)`
- **ctor** `RebuildCacheBuilder()`
- **ctor** `RebuildCacheBuilder(boolean blockTextures, boolean models, boolean modelTextures, boolean mapGeometry, boolean itemIcons, boolean commonAssetsRebuild)`
- **method** `void setBlockTextures(boolean blockTextures)`  
  _public_
- **method** `void setCommonAssetsRebuild(boolean commonAssetsRebuild)`  
  _public_
- **method** `void setItemIcons(boolean itemIcons)`  
  _public_
- **method** `void setMapGeometry(boolean mapGeometry)`  
  _public_
- **method** `void setModels(boolean models)`  
  _public_
- **method** `void setModelTextures(boolean modelTextures)`  
  _public_
- **method** `String toString()`  
  _public_

