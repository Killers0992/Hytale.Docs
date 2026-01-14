# assetstore/event/GenerateAssetsEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/event/GenerateAssetsEvent.java`

## Types

### class `GenerateAssetsEvent`

```java
public class GenerateAssetsEvent extends JsonAssetWithMap<K, M>, M extends AssetMap<K, T>> /* */ extends AssetsEvent<K, T> /* */ implements IProcessedEvent /* */ implements IProcessedEvent /* */
```

#### Fields

- `Set<K>> addedAssetChildren`
- `T> addedAssets`
- `Set<K>>> addedChildAssetsMap`
- `Set<K>> assetChildren`
- `M assetMap`  
  _final_
- `M> assetStore`
- `M> assetStore`
- `M> assetStore`
- `M> assetStore`
- `AssetStore assetStore`
- `long before`  
  _private_
- `AssetExtraInfo<K> extraInfo`
- `AssetExtraInfo<K> extraInfo`
- `AssetExtraInfo<K> extraInfo`
- `AssetExtraInfo<K> extraInfo`
- `int i`
- `int i`
- `Class k`
- `Class<P> kc`
- `T> loadedAssets`
- `K parent`
- `?> parent`
- `K parent`
- `Class<P> parentAssetClass`  
  _final_
- `PK parentKey`  
  _final_
- `Class<T> tClass`  
  _final_
- `T> unmodifiableLoadedAssets`

#### Methods / Constructors

- **ctor** `add(childKey)`
- **ctor** `add(childKey)`
- **ctor** `add(childKey)`
- **ctor** `add(childKey)`
- **method** `void addChildAsset(K childKey, T asset, @Nonnull K parent)`  
  _public_
- **method** `void addChildAsset(K childKey, T asset, @Nonnull K... parents)`  
  _final_
- **method** `void addChildAssetWithReference(K childKey, T asset, Class<P> parentAssetClass, @Nonnull PK parentKey)`
- **method** `void addChildAssetWithReferences(K childKey, T asset, @Nonnull ParentReference<?, ?>... parents)`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(int i = 0; i < parents.length; i++)`
- **ctor** `for(K parent : parents)`
- **ctor** `for(int i = 0; i < parents.length; i++)`
- **method** `public GenerateAssetsEvent(Class<T> tClass, M assetMap, @Nonnull Map<K, T> loadedAssets, Map<K, Set<K>> assetChildren)`
- **method** `Class<T> getAssetClass()`  
  _public_
- **method** `M getAssetMap()`  
  _public_
- **ctor** `getAssetStore(this.tClass)`
- **ctor** `getAssetStore(this.tClass)`
- **ctor** `getAssetStore(this.tClass)`
- **ctor** `getAssetStore(this.tClass)`
- **ctor** `getAssetStore(k)`
- **ctor** `getKey()`
- **ctor** `getKey()`
- **method** `T> getLoadedAssets()`
- **method** `Class<P> getParentAssetClass()`  
  _public_
- **method** `PK getParentKey()`  
  _public_
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `public ParentReference(Class<P> parentAssetClass, PK parentKey)`
- **method** `void processEvent(@Nonnull String hookName)`  
  _public_
- **ctor** `put(childKey, asset)`
- **ctor** `put(childKey, asset)`
- **ctor** `put(childKey, asset)`
- **ctor** `put(childKey, asset)`
- **ctor** `putAll(this.addedAssets)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableMap(loadedAssets)`

### class `ParentReference`

```java
static class ParentReference extends JsonAssetWithMap<PK, ?>, PK>
```

#### Fields

- `Class<P> parentAssetClass`  
  _final_
- `PK parentKey`  
  _final_

#### Methods / Constructors

- **method** `Class<P> getParentAssetClass()`  
  _public_
- **method** `PK getParentKey()`  
  _public_
- **method** `public ParentReference(Class<P> parentAssetClass, PK parentKey)`
- **method** `String toString()`  
  _public_

