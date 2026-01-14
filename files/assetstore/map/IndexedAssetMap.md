# assetstore/map/IndexedAssetMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/map/IndexedAssetMap.java`

## Types

### class `IndexedAssetMap`

```java
public class IndexedAssetMap extends JsonAssetWithMap<K, IndexedAssetMap<K, T>>> /* */ extends AssetMapWithIndexes<K, T> /* */
```

#### Fields

- `int index`
- `int index`
- `JsonAssetWithMap jsonAssetWithMap`
- `K key`
- `Object2IntMap<K> keyToIndex`  
  _final_
- `StampedLock keyToIndexLock`  
  _final_
- `AtomicInteger nextIndex`  
  _final_
- `Set<K> remove`
- `return remove`
- `Set<K> remove`
- `return remove`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `int value`
- `return value`
- `int value`
- `return value`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `void clear()`  
  _protected_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `for(K key : keys)`
- **ctor** `get()`
- **method** `int getIndex(K key)`  
  _public_
- **method** `int getIndexOrDefault(K key, int def)`  
  _public_
- **ctor** `getInt(key)`
- **ctor** `getInt(key)`
- **ctor** `getKey()`
- **method** `int getNextIndex()`  
  _public_
- **ctor** `getOrDefault(key, def)`
- **ctor** `getOrDefault(key, def)`
- **ctor** `getValue()`
- **method** `public IndexedAssetMap()`
- **method** `void putAll(@Nonnull String packKey, @Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets, @Nonnull Map<K, Path> loadedKeyToPathMap, @Nonnull Map<K, Set<K>> loadedAssetChildren)`  
  _protected_
- **ctor** `putAll(packKey, codec, loadedAssets, loadedKeyToPathMap, loadedAssetChildren)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **method** `Set<K> remove(@Nonnull Set<K> keys)`  
  _protected_
- **ctor** `remove(keys)`
- **method** `Set<K> remove(@Nonnull String packKey, @Nonnull Set<K> keys, @Nonnull List<Map.Entry<String, Object>> pathsToReload)`  
  _protected_
- **ctor** `remove(packKey, keys, pathsToReload)`
- **ctor** `remove0(keys)`
- **ctor** `remove0(keys)`
- **method** `void remove0(@Nonnull Set<K> keys)`  
  _private_
- **ctor** `removeInt(key)`
- **method** `new StampedLock()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

