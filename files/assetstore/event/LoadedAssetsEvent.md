# assetstore/event/LoadedAssetsEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/event/LoadedAssetsEvent.java`

## Types

### class `LoadedAssetsEvent`

```java
public class LoadedAssetsEvent extends JsonAsset<K>, M extends AssetMap<K, T>> /* */ extends AssetsEvent<K, T> /* */
```

#### Fields

- `M assetMap`  
  _final_
- `boolean initial`  
  _final_
- `T> loadedAssets`
- `AssetUpdateQuery query`  
  _final_
- `Class<T> tClass`  
  _final_

#### Methods / Constructors

- **method** `Class<T> getAssetClass()`  
  _public_
- **method** `M getAssetMap()`  
  _public_
- **method** `T> getLoadedAssets()`
- **method** `AssetUpdateQuery getQuery()`  
  _public_
- **method** `boolean isInitial()`  
  _public_
- **method** `public LoadedAssetsEvent(@Nonnull Class<T> tClass, @Nonnull M assetMap, @Nonnull Map<K, T> loadedAssets, boolean initial, @Nonnull AssetUpdateQuery query)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `unmodifiableMap(loadedAssets)`

