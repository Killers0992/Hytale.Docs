# assetstore/event/RemovedAssetsEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/event/RemovedAssetsEvent.java`

## Types

### class `RemovedAssetsEvent`

```java
public class RemovedAssetsEvent extends JsonAsset<K>, M extends AssetMap<K, T>> /* */ extends AssetsEvent<K, T> /* */
```

#### Fields

- `M assetMap`  
  _final_
- `Set<K> removedAssets`  
  _final_
- `boolean replaced`  
  _final_
- `Class<T> tClass`  
  _final_

#### Methods / Constructors

- **method** `Class<T> getAssetClass()`  
  _public_
- **method** `M getAssetMap()`  
  _public_
- **method** `Set<K> getRemovedAssets()`  
  _public_
- **method** `boolean isReplaced()`  
  _public_
- **method** `public RemovedAssetsEvent(Class<T> tClass, M assetMap, @Nonnull Set<K> removedAssets, boolean replaced)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `unmodifiableSet(removedAssets)`

