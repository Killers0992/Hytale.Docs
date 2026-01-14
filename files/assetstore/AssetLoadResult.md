# assetstore/AssetLoadResult.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetLoadResult.java`

## Types

### class `AssetLoadResult`

```java
public class AssetLoadResult
```

#### Fields

- `AssetLoadResult> childAssetResults`
- `Set<K> failedToLoadKeys`  
  _final_
- `Set<Path> failedToLoadPaths`  
  _final_
- `return false`
- `T> loadedAssets`
- `Path> loadedKeyToPathMap`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public AssetLoadResult(Map<K, T> loadedAssets, Map<K, Path> loadedKeyToPathMap, Set<K> failedToLoadKeys, Set<Path> failedToLoadPaths, Map<Class<? extends JsonAssetWithMap>, AssetLoadResult> childAssetResults)`
- **method** `Set<K> getFailedToLoadKeys()`  
  _public_
- **method** `Set<Path> getFailedToLoadPaths()`  
  _public_
- **method** `T> getLoadedAssets()`
- **method** `Path> getLoadedKeyToPathMap()`
- **method** `boolean hasFailed()`  
  _public_

