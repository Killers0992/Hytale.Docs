# assetstore/map/IndexedLookupTableAssetMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/map/IndexedLookupTableAssetMap.java`

## Types

### class `IndexedLookupTableAssetMap`

```java
public class IndexedLookupTableAssetMap extends JsonAssetWithMap<K, IndexedLookupTableAssetMap<K, T>>> /* */ extends AssetMapWithIndexes<K, T> /* */
```

#### Fields

- `T[] array`  
  _private_
- `ReentrantLock arrayLock`  
  _final_
- `JsonAssetWithMap[] arrayOfJsonAssetWithMap`
- `JsonAssetWithMap[] arrayOfJsonAssetWithMap`
- `IntFunction<T[]> arrayProvider`  
  _final_
- `int blockId`
- `return def`
- `int highestIndex`
- `int i`
- `int index`
- `int index`
- `JsonAssetWithMap jsonAssetWithMap`
- `K key`
- `Object2IntMap<K> keyToIndex`  
  _final_
- `StampedLock keyToIndexLock`  
  _final_
- `int length`
- `int length`
- `AtomicInteger nextIndex`  
  _final_
- `return null`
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

- **ctor** `apply(0)`
- **ctor** `apply(0)`
- **ctor** `apply(length)`
- **ctor** `apply(length)`
- **ctor** `arraycopy(this.array, 0, arrayOfJsonAssetWithMap, 0, this.array.length)`
- **ctor** `arraycopy(this.array, 0, arrayOfJsonAssetWithMap, 0, arrayOfJsonAssetWithMap.length)`
- **method** `new AtomicInteger()`
- **method** `void clear()`  
  _protected_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `for(K key : keys)`
- **ctor** `for(; i > 0 && /* 177 */ this.array[i] == null; i--)`
- **ctor** `get()`
- **method** `T getAsset(int index)`  
  _public_
- **method** `T getAssetOrDefault(int index, T def)`  
  _public_
- **method** `int getIndex(K key)`  
  _public_
- **method** `int getIndexOrDefault(K key, int def)`  
  _public_
- **ctor** `getInt(key)`
- **ctor** `getInt(key)`
- **ctor** `getInt(key)`
- **ctor** `getInt(key)`
- **ctor** `getInt(key)`
- **ctor** `getKey()`
- **method** `int getNextIndex()`  
  _public_
- **ctor** `getOrDefault(key, def)`
- **ctor** `getOrDefault(key, def)`
- **ctor** `getValue()`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(length > this.array.length)`
- **ctor** `if(blockId != Integer.MIN_VALUE)`
- **ctor** `if(length != this.array.length)`
- **method** `new IllegalArgumentException("Index can't be less than zero!")`
- **method** `new IllegalArgumentException("Highest index can't be less than zero!")`
- **method** `new IllegalArgumentException("Index can't be less than zero!")`
- **method** `public IndexedLookupTableAssetMap(@Nonnull IntFunction<T[]> arrayProvider)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `void putAll(@Nonnull String packKey, @Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets, @Nonnull Map<K, Path> loadedKeyToPathMap, @Nonnull Map<K, Set<K>> loadedAssetChildren)`  
  _protected_
- **ctor** `putAll(packKey, codec, loadedAssets, loadedKeyToPathMap, loadedAssetChildren)`
- **ctor** `putAll0(codec, loadedAssets)`
- **method** `void putAll0(@Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets)`  
  _private_
- **ctor** `readLock()`
- **ctor** `readLock()`
- **method** `new ReentrantLock()`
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
- **method** `new StampedLock()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

