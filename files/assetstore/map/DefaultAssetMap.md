# assetstore/map/DefaultAssetMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/map/DefaultAssetMap.java`

## Types

### class `DefaultAssetMap`

```java
public class DefaultAssetMap extends JsonAsset<K>>
```

#### Fields

- `AssetRef[] arrayOfAssetRef`
- `AssetRef[] arrayOfAssetRef`
- `AssetRef[] arrayOfAssetRef`
- `AssetRef[] arrayOfAssetRef`
- `AssetRef[] arrayOfAssetRef1`
- `AssetRef[] arrayOfAssetRef2`
- `AssetRef<T>[]> assetChainMap`
- `ObjectSet<K>> assetChildren`
- `T> assetMap`
- `StampedLock assetMapLock`  
  _final_
- `ObjectSet<K> child`
- `ObjectSet<K> child`
- `ObjectSet<K> children`
- `Set<K> children`
- `return children`
- `Set<K> children`
- `return children`
- `AssetExtraInfo.Data data`
- `String DEFAULT_PACK_KEY`  
  _final_
- `AssetRef[] EMPTY_PAIR_ARRAY`  
  _final_
- `boolean found`
- `int i`
- `int i`
- `AssetRef<T> info`
- `AssetRef<T> info`
- `IntIterator iterator`
- `Iterator<K> iterator`
- `JsonAsset jsonAsset`
- `JsonAsset jsonAsset`
- `K key`
- `K key`
- `K key`
- `AssetRef<T> newAsset`
- `return null`
- `return null`
- `return null`
- `ObjectSet objectSet`
- `int offset`
- `String pack`  
  _final_
- `ObjectSet<K>> packAssetKeys`
- `ObjectSet<K> packKeys`
- `AssetRef<T> pair`
- `AssetRef<T> pair`
- `Path path`  
  _final_
- `ObjectSet<K>> pathToKeyMap`
- `T result`
- `return result`
- `Path result`
- `return result`
- `String result`
- `return result`
- `AssetRef<T> result`
- `AssetRef<T> result`
- `ObjectSet<K> set`
- `ObjectOpenHashSet<K> set`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `int tag`
- `Int2ObjectConcurrentHashMap<Set<K>> tagStorage`  
  _final_
- `IntSet unmodifiableTagKeys`  
  _final_
- `Int2ObjectConcurrentHashMap<Set<K>> unmodifiableTagStorage`  
  _final_
- `T value`  
  _protected_

#### Methods / Constructors

- **ctor** `add(key)`
- **ctor** `add(key)`
- **ctor** `add(key)`
- **method** `protected AssetRef(String pack, Path path, T value)`
- **method** `void clear()`  
  _protected_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `computeIfAbsent(tag, k -> { /* */ ObjectOpenHashSet<K> set = new ObjectOpenHashSet(3)`
- **ctor** `copyOf(arrayOfAssetRef, arrayOfAssetRef.length + 1)`
- **method** `public DefaultAssetMap()`
- **method** `public DefaultAssetMap(@Nonnull Map<K, T> assetMap)`
- **ctor** `emptySet()`
- **ctor** `for(int i = 0; i < arrayOfAssetRef.length; i++)`
- **ctor** `for(AssetRef<T> pair : arrayOfAssetRef)`
- **ctor** `for(K key : keys)`
- **ctor** `for(AssetRef<T> c : arrayOfAssetRef)`
- **ctor** `for(Iterator<K> iterator = keys.iterator()`
- **ctor** `for(int i = 0; i < arrayOfAssetRef1.length; i++)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(path)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(key)`
- **ctor** `get(name)`
- **method** `T getAsset(K key)`  
  _public_
- **method** `T getAsset(@Nonnull String packKey, K key)`  
  _public_
- **method** `int getAssetCount()`  
  _public_
- **ctor** `getAssetForPack0(packKey, key)`
- **method** `return getAssetForPack0(packKey, key)`
- **method** `T getAssetForPack0(@Nonnull String packKey, K key)`  
  _private_
- **method** `T> getAssetMap()`
- **method** `String getAssetPack(K key)`  
  _public_
- **ctor** `getAssetPack0(key)`
- **method** `return getAssetPack0(key)`
- **method** `String getAssetPack0(K key)`  
  _private_
- **ctor** `getAssetRef(key)`
- **ctor** `getAssetRef(key)`
- **method** `AssetRef<T> getAssetRef(K key)`  
  _private_
- **method** `Set<K> getChildren(K key)`  
  _public_
- **ctor** `getKey()`
- **ctor** `getKey()`
- **method** `Set<K> getKeys(@Nonnull Path path)`  
  _public_
- **method** `Set<K> getKeysForPack(@Nonnull String name)`  
  _public_
- **method** `Set<K> getKeysForTag(int tagIndex)`  
  _public_
- **method** `Path getPath(K key)`  
  _public_
- **ctor** `getPath0(key)`
- **method** `return getPath0(key)`
- **method** `Path getPath0(K key)`  
  _private_
- **method** `Path> getPathMap(@Nonnull String packKey)`
- **method** `int getTagCount()`  
  _public_
- **method** `IntSet getTagIndexes()`  
  _public_
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `if(arrayOfAssetRef == null)`
- **ctor** `if(!found)`
- **ctor** `if(info.path != null)`
- **ctor** `if(arrayOfAssetRef1.length == 1)`
- **ctor** `if(info.path != null)`
- **ctor** `if(pair.path != null)`
- **ctor** `if(pair.path != null)`
- **ctor** `if(newAsset.path != null)`
- **method** `new Int2ObjectConcurrentHashMap()`
- **method** `new Int2ObjectConcurrentHashMap()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `nextInt()`
- **ctor** `put(key, arrayOfAssetRef)`
- **ctor** `put(key, arrayOfAssetRef1)`
- **ctor** `put(key, arrayOfAssetRef2)`
- **ctor** `put(key, newAsset.value)`
- **method** `void putAll(@Nonnull String packKey, @Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets, @Nonnull Map<K, Path> loadedKeyToPathMap, @Nonnull Map<K, Set<K>> loadedAssetChildren)`  
  _protected_
- **ctor** `putAssetTag(key, tag)`
- **method** `void putAssetTag(K key, int tag)`  
  _protected_
- **ctor** `putAssetTags(codec, loadedAssets)`
- **method** `void putAssetTags(@Nonnull AssetCodec<K, T> codec, @Nonnull Map<K, T> loadedAssets)`  
  _protected_
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **method** `Set<K> remove(@Nonnull Set<K> keys)`  
  _protected_
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **method** `Set<K> remove(@Nonnull String packKey, @Nonnull Set<K> keys, @Nonnull List<Map.Entry<String, Object>> pathsToReload)`  
  _protected_
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove()`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove(key)`
- **ctor** `remove()`
- **ctor** `remove(key)`
- **ctor** `removeAll(keys)`
- **ctor** `removeAll(keys)`
- **ctor** `size()`
- **ctor** `size()`
- **method** `new StampedLock()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unmodifiable(set)`
- **ctor** `unmodifiable(children)`
- **ctor** `unmodifiableMap(this.assetMap)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `AssetRef`

```java
static class AssetRef
```

#### Fields

- `String pack`  
  _final_
- `Path path`  
  _final_
- `T value`  
  _protected_

#### Methods / Constructors

- **method** `protected AssetRef(String pack, Path path, T value)`

