# server/worldgen/util/cache/TimeoutCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/TimeoutCache.java`

## Types

### class `TimeoutCache`

```java
public class TimeoutCache implements Cache<K, V> /* */
```

#### Fields

- `CacheEntry<V> cacheEntry`
- `CacheEntry<V> cacheEntry`
- `CacheEntry<V> cacheEntry`
- `Cleaner.Cleanable cleanable`  
  _final_
- `V> destroyer`
- `CacheEntry<V>> entry`
- `CacheEntry<V>> entry`
- `long expire`
- `V> func`
- `ScheduledFuture<?> future`  
  _final_
- `CacheEntry<V>>> iterator`
- `CacheEntry<V>>> iterator`
- `K key`
- `K key`
- `CacheEntry<V>> map`
- `long timeout`  
  _final_
- `long timestamp`  
  _private_
- `return v`
- `V value`  
  _final_

#### Methods / Constructors

- **ctor** `accept(key, cacheEntry.value)`
- **ctor** `accept(key, cacheEntry.value)`
- **method** `public CacheEntry(V value)`
- **ctor** `clean()`
- **method** `void cleanup()`  
  _public_
- **method** `V get(K key)`  
  _public_
- **ctor** `getKey()`
- **ctor** `getKey()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(cacheEntry.timestamp < expire)`
- **ctor** `if(v != null)`
- **method** `new IllegalStateException("Cache has been shutdown!")`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void shutdown()`  
  _public_
- **method** `public TimeoutCache(long expire, @Nonnull TimeUnit unit, @Nonnull Function<K, V> func, @Nullable BiConsumer<K, V> destroyer)`
- **ctor** `toNanos(expire)`

### class `CacheEntry`

```java
static class CacheEntry
```

#### Fields

- `long timestamp`  
  _private_
- `V value`  
  _final_

#### Methods / Constructors

- **method** `public CacheEntry(V value)`
- **ctor** `nanoTime()`

