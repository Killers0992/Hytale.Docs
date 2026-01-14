# server/worldgen/util/cache/SizedTimeoutCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/SizedTimeoutCache.java`

## Types

### class `SizedTimeoutCache`

```java
public class SizedTimeoutCache implements Cache<K, V> /* */
```

#### Fields

- `Cleaner.Cleanable cleanable`  
  _final_
- `V> destroyer`
- `V> entry`
- `V> entry`
- `V> entry`
- `V> entry`
- `V> entry`
- `long expire`
- `V> func`
- `ScheduledFuture<?> future`  
  _final_
- `K key`
- `K key`
- `K key`  
  _private_
- `V>> map`
- `int maxSize`  
  _final_
- `K newKey`
- `return null`
- `return null`
- `V> oldEntry`
- `V>> pool`
- `V resultValue`
- `return resultValue`
- `V resultValue`
- `return resultValue`
- `long timeout`  
  _final_
- `long timestamp`
- `long timestamp`
- `long timestamp`
- `long timestamp`  
  _private_
- `V value`
- `V value`
- `V value`
- `V value`
- `V value`  
  _private_

#### Methods / Constructors

- **ctor** `accept(key, value)`
- **ctor** `accept(key, value)`
- **ctor** `accept(key, value)`
- **ctor** `accept(key, oldEntry.value)`
- **ctor** `accept(newKey, value)`
- **ctor** `addLast(entry)`
- **ctor** `addLast(entry)`
- **ctor** `apply(key)`
- **ctor** `apply(reusedKey)`
- **ctor** `apply(newKey)`
- **ctor** `clean()`
- **method** `void cleanup()`  
  _public_
- **ctor** `clear()`
- **ctor** `get(key)`
- **method** `V get(K key)`  
  _public_
- **ctor** `getAndMoveToFirst(key)`
- **ctor** `getAndMoveToFirst(key)`
- **ctor** `getAndMoveToFirst(reusedKey)`
- **ctor** `getAndMoveToFirst(newKey)`
- **method** `V getWithReusedKey(K reusedKey, @Nonnull Function<K, K> keyPool)`  
  _public_
- **ctor** `if(this.destroyer != null)`
- **ctor** `if(entry != null)`
- **ctor** `if(resultEntry != null)`
- **ctor** `if(resultEntry != newEntry && this.destroyer != null)`
- **ctor** `if(entry != null)`
- **ctor** `if(resultEntry != null)`
- **ctor** `if(resultEntry != newEntry && this.destroyer != null)`
- **method** `new IllegalStateException("Cache has been shutdown!")`
- **method** `new IllegalStateException("Cache has been shutdown!")`
- **method** `new IllegalStateException("Cache has been shutdown!")`
- **ctor** `lastKey()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **ctor** `put(key, resultEntry)`
- **method** `void put(K key, V value)`  
  _public_
- **ctor** `put(newKey, resultEntry)`
- **ctor** `putAndMoveToFirst(key, entry)`
- **ctor** `reduceLength(this.maxSize)`
- **method** `void reduceLength(int targetSize)`  
  _private_
- **ctor** `reduceLength(0)`
- **ctor** `remove(key)`
- **ctor** `removeLast()`
- **ctor** `removeLast()`
- **ctor** `removeLast()`
- **ctor** `removeLast()`
- **method** `void shutdown()`  
  _public_
- **method** `public SizedTimeoutCache(long expire, @Nonnull TimeUnit unit, int maxSize, @Nullable Function<K, V> func, @Nullable BiConsumer<K, V> destroyer)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `synchronized(this.map)`
- **ctor** `toNanos(expire)`
- **ctor** `while(true)`
- **ctor** `while(true)`

### class `CacheEntry`

```java
static class CacheEntry
```

#### Fields

- `K key`  
  _private_
- `long timestamp`  
  _private_
- `V value`  
  _private_

