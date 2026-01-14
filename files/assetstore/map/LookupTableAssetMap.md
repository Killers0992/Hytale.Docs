# assetstore/map/LookupTableAssetMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/map/LookupTableAssetMap.java`

## Types

### class `LookupTableAssetMap`

```java
public class LookupTableAssetMap extends JsonAssetWithMap<K, LookupTableAssetMap<K, T>>> /* */ extends AssetMapWithIndexes<K, T> /* */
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
- `return false`
- `int i`
- `int index`
- `ToIntFunction<K> indexGetter`  
  _final_
- `Iterator<K> iterator`
- `JsonAssetWithMap jsonAssetWithMap`
- `K key`
- `K key`
- `int length`
- `IntSupplier maxIndexGetter`  
  _final_
- `return null`
- `Set<K> remove`
- `return remove`
- `Set<K> remove`
- `return remove`

#### Methods / Constructors

- **ctor** `apply(0)`
- **ctor** `apply(0)`
- **ctor** `apply(length)`
- **ctor** `apply(length)`
- **ctor** `applyAsInt(key)`
- **ctor** `applyAsInt(key)`
- **ctor** `arraycopy(this.array, 0, arrayOfJsonAssetWithMap, 0, this.array.length)`
- **ctor** `arraycopy(this.array, 0, arrayOfJsonAssetWithMap, 0, arrayOfJsonAssetWithMap.length)`
- **method** `void clear()`  
  _protected_
- **ctor** `clear()`
- **ctor** `for(Iterator<K> iterator = keys.iterator()`
- **ctor** `for(int i = length; i < this.array.length; i++)`
- **ctor** `getAsInt()`
- **method** `T getAsset(int index)`  
  _public_
- **method** `T getAssetOrDefault(int index, T def)`  
  _public_
- **ctor** `getKey()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `if(blockId != Integer.MIN_VALUE)`
- **ctor** `if(length > this.array.length)`
- **method** `else if(length < this.array.length)`
- **method** `new IllegalArgumentException("Index can't be less than zero!")`
- **method** `new IllegalArgumentException("Index can't be higher than the max index!")`
- **method** `new IllegalArgumentException("max index can't be less than zero!")`
- **method** `new IllegalArgumentException("Assets exist in the array outside of the max index!")`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `public LookupTableAssetMap(@Nonnull IntFunction<T[]> arrayProvider, ToIntFunction<K> indexGetter, IntSupplier maxIndexGetter)`
- **ctor** `next()`
- **method** `void putAll(@Nonnull String packKey, @Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets, @Nonnull Map<K, Path> loadedKeyToPathMap, @Nonnull Map<K, Set<K>> loadedAssetChildren)`  
  _protected_
- **ctor** `putAll(packKey, codec, loadedAssets, loadedKeyToPathMap, loadedAssetChildren)`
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
- **method** `boolean requireReplaceOnRemove()`  
  _public_
- **ctor** `resize()`
- **ctor** `resize()`
- **method** `void resize()`  
  _private_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`

