# assetstore/AssetRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/assetstore/AssetRegistry.java`

## Types

### class `AssetRegistry`

```java
public class AssetRegistry
```

#### Fields

- `ReadWriteLock ASSET_LOCK`  
  _final_
- `return assetStore`
- `Object2IntMap<String> CLIENT_TAG_MAP`  
  _final_
- `RegisterAssetStoreEvent> dispatch`
- `RemoveAssetStoreEvent> dispatch`
- `boolean HAS_INIT`  
  _static_
- `AtomicInteger NEXT_TAG_INDEX`  
  _final_
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `?>> storeMap`
- `?>> storeMapUnmodifiable`
- `return storeMapUnmodifiable`
- `StampedLock TAG_LOCK`  
  _final_
- `Object2IntMap<String> TAG_MAP`  
  _final_
- `int TAG_NOT_FOUND`  
  _final_

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `dispatchFor(RegisterAssetStoreEvent.class)`
- **ctor** `dispatchFor(RemoveAssetStoreEvent.class)`
- **ctor** `get(tClass)`
- **method** `M> getAssetStore(Class<T> tClass)`
- **method** `Object2IntMap<String> getClientTags()`  
  _static_
- **ctor** `getInt(tag)`
- **method** `int getOrCreateTagIndex(@Nonnull String tag)`  
  _static_
- **method** `?>> getStoreMap()`
- **method** `int getTagIndex(@Nonnull String tag)`  
  _static_
- **method** `new IllegalArgumentException("tag can't be null!")`
- **method** `new IllegalArgumentException("tag can't be null!")`
- **method** `new IllegalArgumentException("tag can't be null!")`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap(CLIENT_TAG_MAP)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **method** `new ReentrantReadWriteLock()`
- **method** `S register(@Nonnull S assetStore)`
- **method** `boolean registerClientTag(@Nonnull String tag)`  
  _static_
- **method** `new StampedLock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unmodifiableMap(storeMap)`
- **method** `void unregister(@Nonnull S assetStore)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

