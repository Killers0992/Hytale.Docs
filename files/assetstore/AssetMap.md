# assetstore/AssetMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetMap.java`

## Types

### class `AssetMap`

```java
abstract class AssetMap extends JsonAsset<K>> /* */
```

#### Fields

- `return false`

#### Methods / Constructors

- **method** `void clear()`  
  _abstract_
- **method** `T getAsset(K paramK)`  
  _abstract_
- **method** `T getAsset(@Nonnull String paramString, K paramK)`  
  _abstract_
- **method** `int getAssetCount()`  
  _abstract_
- **method** `T> getAssetMap()`
- **method** `String getAssetPack(K paramK)`  
  _abstract_
- **method** `Set<K> getChildren(K paramK)`  
  _abstract_
- **method** `Set<K> getKeys(Path paramPath)`  
  _abstract_
- **method** `Set<K> getKeysForPack(@Nonnull String paramString)`  
  _abstract_
- **method** `Set<K> getKeysForTag(int paramInt)`  
  _abstract_
- **method** `Path getPath(K paramK)`  
  _abstract_
- **method** `Path> getPathMap(@Nonnull String paramString)`
- **method** `int getTagCount()`  
  _abstract_
- **method** `IntSet getTagIndexes()`  
  _abstract_
- **method** `void putAll(@Nonnull String paramString, AssetCodec<K, T> paramAssetCodec, Map<K, T> paramMap, Map<K, Path> paramMap1, Map<K, Set<K>> paramMap2)`  
  _abstract_
- **method** `Set<K> remove(Set<K> paramSet)`  
  _abstract_
- **method** `Set<K> remove(@Nonnull String paramString, Set<K> paramSet, List<Map.Entry<String, Object>> paramList)`  
  _abstract_
- **method** `boolean requireReplaceOnRemove()`  
  _public_

