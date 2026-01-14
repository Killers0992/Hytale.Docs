# assetstore/map/AssetMapWithIndexes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/map/AssetMapWithIndexes.java`

## Types

### class `AssetMapWithIndexes`

```java
abstract class AssetMapWithIndexes extends JsonAsset<K>> /* */
```

#### Fields

- `AssetExtraInfo.Data data`
- `Int2ObjectConcurrentHashMap<IntSet> indexedTagStorage`  
  _final_
- `IntIterator iterator`
- `Int2ObjectConcurrentHashMap.KeySetView keySetView`
- `int NOT_FOUND`  
  _final_
- `int tag`
- `return true`
- `Int2ObjectConcurrentHashMap<IntSet> unmodifiableIndexedTagStorage`  
  _final_

#### Methods / Constructors

- **ctor** `add(index)`
- **method** `void clear()`  
  _protected_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `computeIfAbsent(tag, k -> { /* */ Int2ObjectConcurrentHashMap.KeySetView keySetView = Int2ObjectConcurrentHashMap.newKeySet(3)`
- **method** `IntSet getIndexesForTag(int index)`  
  _public_
- **ctor** `getOrDefault(index, IntSets.EMPTY_SET)`
- **method** `new Int2ObjectConcurrentHashMap()`
- **method** `new Int2ObjectConcurrentHashMap()`
- **ctor** `iterator()`
- **ctor** `nextInt()`
- **method** `void putAssetTag(@Nonnull AssetCodec<K, T> codec, K key, int index, T value)`  
  _protected_
- **ctor** `putAssetTag(key, index, tag)`
- **method** `void putAssetTag(K key, int index, int tag)`  
  _protected_
- **ctor** `putAssetTag(key, tag)`
- **method** `void putAssetTags(AssetCodec<K, T> codec, Map<K, T> loadedAssets)`  
  _protected_
- **method** `boolean requireReplaceOnRemove()`  
  _public_

