# assetstore/AssetExtraInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetExtraInfo.java`

## Types

### class `AssetExtraInfo`

```java
public class AssetExtraInfo extends ExtraInfo
```

#### Fields

- `JsonAsset<?>> assetClass`
- `Path assetPath`  
  _final_
- `List<T> assets`
- `List<Object>> containedAssets`
- `List<RawAsset<Object>>> containedRawAssets`
- `Data containerData`  
  _private_
- `Data data`  
  _final_
- `IntSet expandedTagStorage`  
  _final_
- `return false`
- `int idx`
- `IntOpenHashSet intOpenHashSet`
- `Object key`  
  _private_
- `K> keyFunction`
- `return null`
- `Object parentKey`  
  _private_
- `List<RawAsset<T>> rawAssets`
- `String[]> rawTags`
- `String tag`
- `char TAG_VALUE_SEPARATOR`  
  _final_
- `IntSet tagIndexes`
- `Int2ObjectMap<IntSet> tagStorage`  
  _final_
- `Data temp`
- `return temp`
- `return true`
- `return true`
- `IntSet unmodifiableExpandedTagStorage`  
  _final_
- `Int2ObjectMap<IntSet> unmodifiableTagStorage`  
  _final_
- `String valueTag`

#### Methods / Constructors

- **ctor** `add(asset)`
- **ctor** `add(rawAsset)`
- **ctor** `add(idx)`
- **method** `void addContainedAsset(Class<T> assetClass, T asset)`
- **method** `void addContainedAsset(Class<T> assetClass, RawAsset<K> rawAsset)`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **method** `void appendDetailsTo(@Nonnull StringBuilder sb)`  
  _public_
- **method** `public AssetExtraInfo(Data data)`
- **method** `public AssetExtraInfo(Path assetPath, Data data)`
- **ctor** `computeIfAbsent(idx, k -> { /* */ IntOpenHashSet intOpenHashSet = new IntOpenHashSet(3)`
- **method** `boolean containsAsset(Class<T> tClass, K key)`
- **method** `<K> Data(Class<? extends JsonAsset<K>> assetClass, K key, K parentKey)`  
  _public_
- **method** `<K> Data(@Nullable Data containerData, Class<? extends JsonAsset<K>> aClass, K key, K parentKey, boolean inheritContainerTags)`  
  _public_
- **ctor** `ensureTag(tag)`
- **ctor** `ensureTag(value)`
- **ctor** `ensureTag(valueTag)`
- **method** `IntSet ensureTag(@Nonnull String tag)`  
  _private_
- **method** `void fetchContainedAssets(K key, @Nonnull Map<Class<? extends JsonAssetWithMap>, Map<K, List<Object>>> containedAssets)`
- **method** `void fetchContainedRawAssets(K key, @Nonnull Map<Class<? extends JsonAssetWithMap>, Map<K, List<RawAsset<Object>>>> containedAssets)`
- **ctor** `for(JsonAssetWithMap jsonAssetWithMap : assets)`
- **ctor** `for(RawAsset<T> rawAsset : rawAssets)`
- **method** `String generateKey()`  
  _public_
- **ctor** `get(tClass)`
- **ctor** `get(tClass)`
- **method** `JsonAsset<?>> getAssetClass()`
- **method** `Path getAssetPath()`  
  _public_
- **method** `Data getContainerData()`  
  _public_
- **method** `K getContainerKey(Class<? extends JsonAsset<K>> aClass)`
- **ctor** `getContainerKey(aClass)`
- **method** `Data getData()`  
  _public_
- **method** `IntSet getExpandedTagIndexes()`  
  _public_
- **method** `K getKey()`  
  _public_
- **ctor** `getKey()`
- **method** `Object getKey()`  
  _public_
- **ctor** `getKeyFunction()`
- **ctor** `getOrCreateTagIndex(tag)`
- **ctor** `getOrDefault(tagIndex, IntSets.EMPTY_SET)`
- **method** `Object getParentKey()`  
  _public_
- **method** `String[]> getRawTags()`
- **method** `Data getRootContainerData()`  
  _public_
- **method** `IntSet getTag(int tagIndex)`  
  _public_
- **method** `Int2ObjectMap<IntSet> getTags()`  
  _public_
- **method** `AssetValidationResults getValidationResults()`  
  _public_
- **ctor** `getValidationResults()`
- **ctor** `if(this.containerData == null)`
- **ctor** `if(this.containedAssets != null)`
- **ctor** `if(assets != null)`
- **ctor** `if(this.containedRawAssets != null)`
- **ctor** `if(this.containedAssets != null)`
- **ctor** `if(this.containedRawAssets != null)`
- **method** `new Int2ObjectOpenHashMap(0)`
- **method** `new Int2ObjectOpenHashMap(0)`
- **ctor** `intern()`
- **ctor** `intern()`
- **method** `new IntOpenHashSet(0)`
- **method** `void loadContainedAssets(boolean reloading)`  
  _public_
- **ctor** `peekKey('_')`
- **ctor** `putIfAbsent(value, ArrayUtil.EMPTY_STRING_ARRAY)`
- **ctor** `putIfAbsent(valueTag, ArrayUtil.EMPTY_STRING_ARRAY)`
- **ctor** `putTags(containerData.rawTags)`
- **method** `void putTags(@Nonnull Map<String, String[]> tags)`  
  _public_
- **ctor** `super(2147483647, AssetValidationResults::new)`
- **ctor** `super(2147483647, AssetValidationResults::new)`
- **ctor** `this(aClass, key, parentKey)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiable(this.expandedTagStorage)`
- **ctor** `unmodifiable(this.unmodifiableTagStorage)`
- **ctor** `while(temp.containerData != null)`

### class `Data`

```java
static class Data
```

#### Fields

- `JsonAsset<?>> assetClass`
- `List<T> assets`
- `List<Object>> containedAssets`
- `List<RawAsset<Object>>> containedRawAssets`
- `Data containerData`  
  _private_
- `IntSet expandedTagStorage`  
  _final_
- `return false`
- `int idx`
- `IntOpenHashSet intOpenHashSet`
- `Object key`  
  _private_
- `K> keyFunction`
- `return null`
- `Object parentKey`  
  _private_
- `List<RawAsset<T>> rawAssets`
- `String[]> rawTags`
- `String tag`
- `char TAG_VALUE_SEPARATOR`  
  _final_
- `IntSet tagIndexes`
- `Int2ObjectMap<IntSet> tagStorage`  
  _final_
- `Data temp`
- `return temp`
- `return true`
- `return true`
- `IntSet unmodifiableExpandedTagStorage`  
  _final_
- `Int2ObjectMap<IntSet> unmodifiableTagStorage`  
  _final_
- `String valueTag`

#### Methods / Constructors

- **ctor** `add(asset)`
- **ctor** `add(rawAsset)`
- **ctor** `add(idx)`
- **method** `void addContainedAsset(Class<T> assetClass, T asset)`
- **method** `void addContainedAsset(Class<T> assetClass, RawAsset<K> rawAsset)`
- **ctor** `computeIfAbsent(idx, k -> { /* */ IntOpenHashSet intOpenHashSet = new IntOpenHashSet(3)`
- **method** `boolean containsAsset(Class<T> tClass, K key)`
- **method** `<K> Data(Class<? extends JsonAsset<K>> assetClass, K key, K parentKey)`  
  _public_
- **method** `<K> Data(@Nullable Data containerData, Class<? extends JsonAsset<K>> aClass, K key, K parentKey, boolean inheritContainerTags)`  
  _public_
- **ctor** `ensureTag(tag)`
- **ctor** `ensureTag(value)`
- **ctor** `ensureTag(valueTag)`
- **method** `IntSet ensureTag(@Nonnull String tag)`  
  _private_
- **method** `void fetchContainedAssets(K key, @Nonnull Map<Class<? extends JsonAssetWithMap>, Map<K, List<Object>>> containedAssets)`
- **method** `void fetchContainedRawAssets(K key, @Nonnull Map<Class<? extends JsonAssetWithMap>, Map<K, List<RawAsset<Object>>>> containedAssets)`
- **ctor** `for(JsonAssetWithMap jsonAssetWithMap : assets)`
- **ctor** `for(RawAsset<T> rawAsset : rawAssets)`
- **ctor** `get(tClass)`
- **ctor** `get(tClass)`
- **method** `JsonAsset<?>> getAssetClass()`
- **method** `Data getContainerData()`  
  _public_
- **method** `K getContainerKey(Class<? extends JsonAsset<K>> aClass)`
- **ctor** `getContainerKey(aClass)`
- **method** `IntSet getExpandedTagIndexes()`  
  _public_
- **method** `Object getKey()`  
  _public_
- **ctor** `getKeyFunction()`
- **ctor** `getOrCreateTagIndex(tag)`
- **ctor** `getOrDefault(tagIndex, IntSets.EMPTY_SET)`
- **method** `Object getParentKey()`  
  _public_
- **method** `String[]> getRawTags()`
- **method** `Data getRootContainerData()`  
  _public_
- **method** `IntSet getTag(int tagIndex)`  
  _public_
- **method** `Int2ObjectMap<IntSet> getTags()`  
  _public_
- **ctor** `if(this.containerData == null)`
- **ctor** `if(this.containedAssets != null)`
- **ctor** `if(assets != null)`
- **ctor** `if(this.containedRawAssets != null)`
- **ctor** `if(this.containedAssets != null)`
- **ctor** `if(this.containedRawAssets != null)`
- **method** `new Int2ObjectOpenHashMap(0)`
- **method** `new Int2ObjectOpenHashMap(0)`
- **ctor** `intern()`
- **ctor** `intern()`
- **method** `new IntOpenHashSet(0)`
- **method** `void loadContainedAssets(boolean reloading)`  
  _public_
- **ctor** `putIfAbsent(value, ArrayUtil.EMPTY_STRING_ARRAY)`
- **ctor** `putIfAbsent(valueTag, ArrayUtil.EMPTY_STRING_ARRAY)`
- **ctor** `putTags(containerData.rawTags)`
- **method** `void putTags(@Nonnull Map<String, String[]> tags)`  
  _public_
- **ctor** `this(aClass, key, parentKey)`
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiable(this.expandedTagStorage)`
- **ctor** `unmodifiable(this.unmodifiableTagStorage)`
- **ctor** `while(temp.containerData != null)`

