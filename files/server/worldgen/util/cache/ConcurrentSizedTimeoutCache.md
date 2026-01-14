# server/worldgen/util/cache/ConcurrentSizedTimeoutCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/ConcurrentSizedTimeoutCache.java`

## Types

### class `ConcurrentSizedTimeoutCache`

```java
public class ConcurrentSizedTimeoutCache implements Cache<K, V> /* */
```

#### Fields

- `float BUCKET_LOAD_FACTOR`  
  _final_
- `int BUCKET_MIN_CAPACITY`  
  _final_
- `int bucketCapacity`
- `int bucketCount`
- `< bucketCount`
- `int bucketMask`  
  _final_
- `V>[] buckets`
- `int capacity`  
  _final_
- `Cleaner.Cleanable cleanable`  
  _final_
- `K> computeKey`
- `V> computeValue`
- `V> currentEntry`
- `V> destroyer`
- `V> entry`
- `V> entry`
- `V> entry`
- `long expireTimestamp`
- `ScheduledFuture<?> future`  
  _final_
- `int hash`
- `int i`
- `V>>> it`
- `V>>> it`
- `K key`  
  _public_
- `StampedLock lock`  
  _final_
- `V>> map`
- `boolean needsTrim`
- `V> newEntry`
- `K newKey`
- `V newValue`
- `V>> pool`
- `long readStamp`
- `V resultValue`
- `return resultValue`
- `long timeout_ns`
- `long timeout_ns`  
  _final_
- `long timestamp`
- `long timestamp`  
  _public_
- `VarHandle TIMESTAMP`  
  _final_
- `int trimThreshold`  
  _final_
- `V value`  
  _public_
- `long writeStamp`
- `long writeStamp`
- `long writeStamp`

#### Methods / Constructors

- **ctor** `accept(newKey, newValue)`
- **ctor** `accept(entry.key, entry.value)`
- **ctor** `accept(entry.key, entry.value)`
- **ctor** `apply(key)`
- **ctor** `apply(key)`
- **method** `public Bucket(int capacity, long timeout_ns)`
- **method** `private CacheEntry()`
- **ctor** `catch(ReflectiveOperationException e)`
- **ctor** `clean()`
- **method** `void cleanup()`  
  _public_
- **ctor** `cleanup(this.destroyer)`
- **method** `void cleanup(@Nullable BiConsumer<K, V> destroyer)`  
  _public_
- **ctor** `clear(this.destroyer)`
- **method** `void clear(@Nonnull BiConsumer<K, V> destroyer)`  
  _public_
- **ctor** `compute(key, this.computeKey, this.computeValue, this.destroyer)`
- **method** `V compute(@Nonnull K key, @Nonnull Function<K, K> computeKey, @Nonnull Function<K, V> computeValue, @Nonnull BiConsumer<K, V> destroyer)`  
  _public_
- **method** `public ConcurrentSizedTimeoutCache(int capacity, int concurrencyLevel, long timeout, @Nonnull TimeUnit timeoutUnit, @Nonnull Function<K, K> computeKey, @Nonnull Function<K, V> computeValue, @Nullable BiConsumer<K, V> destroyer)`
- **method** `new ExceptionInInitializerError(e)`
- **ctor** `fastFloor(capacity * 0.75F)`
- **ctor** `fastIterator()`
- **ctor** `fastIterator()`
- **ctor** `findVarHandle(CacheEntry.class, "timestamp", long.class)`
- **ctor** `for(int i = 0; i < bucketCount; i++)`
- **ctor** `for(Bucket<K, V> bucket : this.buckets)`
- **ctor** `for(Bucket<K, V> bucket : this.buckets)`
- **method** `V get(K key)`  
  _public_
- **ctor** `get(key)`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `if(currentEntry != null)`
- **ctor** `if(newValue != resultValue)`
- **ctor** `if(entry.timestamp < expireTimestamp)`
- **ctor** `if(destroyer != null)`
- **method** `new IllegalStateException("Cache has been shutdown!")`
- **ctor** `markAndGet(timestamp)`
- **method** `V markAndGet(long timestamp)`  
  _protected_
- **ctor** `nanoTime()`
- **ctor** `nextPowerOfTwo(concurrencyLevel)`
- **method** `void noopDestroy(K key, V value)`
- **method** `new Object2ObjectOpenHashMap(capacity, 0.75F)`
- **ctor** `offer(newEntry)`
- **ctor** `offer(entry)`
- **ctor** `poll()`
- **ctor** `putIfAbsent(newKey, newEntry)`
- **ctor** `readLock()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `requireNonNull(currentEntry.value)`
- **ctor** `requireNonNull(this.value)`
- **ctor** `setVolatile(this, timestamp)`
- **method** `void shutdown()`  
  _public_
- **method** `new StampedLock()`
- **ctor** `toNanos(timeout)`
- **ctor** `trim(this.capacity)`
- **ctor** `unlockRead(readStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `Bucket`

```java
static class Bucket
```

#### Fields

- `int capacity`  
  _final_
- `V> currentEntry`
- `V> entry`
- `V> entry`
- `V> entry`
- `long expireTimestamp`
- `V>>> it`
- `V>>> it`
- `StampedLock lock`  
  _final_
- `V>> map`
- `boolean needsTrim`
- `V> newEntry`
- `K newKey`
- `V newValue`
- `V>> pool`
- `long readStamp`
- `V resultValue`
- `return resultValue`
- `long timeout_ns`  
  _final_
- `long timestamp`
- `int trimThreshold`  
  _final_
- `long writeStamp`
- `long writeStamp`
- `long writeStamp`

#### Methods / Constructors

- **ctor** `accept(newKey, newValue)`
- **ctor** `accept(entry.key, entry.value)`
- **ctor** `accept(entry.key, entry.value)`
- **ctor** `apply(key)`
- **ctor** `apply(key)`
- **method** `public Bucket(int capacity, long timeout_ns)`
- **method** `void cleanup(@Nullable BiConsumer<K, V> destroyer)`  
  _public_
- **method** `void clear(@Nonnull BiConsumer<K, V> destroyer)`  
  _public_
- **method** `V compute(@Nonnull K key, @Nonnull Function<K, K> computeKey, @Nonnull Function<K, V> computeValue, @Nonnull BiConsumer<K, V> destroyer)`  
  _public_
- **ctor** `fastFloor(capacity * 0.75F)`
- **ctor** `fastIterator()`
- **ctor** `fastIterator()`
- **ctor** `get(key)`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `if(currentEntry != null)`
- **ctor** `if(newValue != resultValue)`
- **ctor** `if(entry.timestamp < expireTimestamp)`
- **ctor** `if(destroyer != null)`
- **ctor** `markAndGet(timestamp)`
- **ctor** `nanoTime()`
- **method** `new Object2ObjectOpenHashMap(capacity, 0.75F)`
- **ctor** `offer(newEntry)`
- **ctor** `offer(entry)`
- **ctor** `poll()`
- **ctor** `putIfAbsent(newKey, newEntry)`
- **ctor** `readLock()`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `requireNonNull(currentEntry.value)`
- **method** `new StampedLock()`
- **ctor** `trim(this.capacity)`
- **ctor** `unlockRead(readStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `unlockWrite(writeStamp)`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`

### class `CacheEntry`

```java
static class CacheEntry
```

#### Fields

- `K key`  
  _public_
- `long timestamp`  
  _public_
- `VarHandle TIMESTAMP`  
  _final_
- `V value`  
  _public_

#### Methods / Constructors

- **method** `private CacheEntry()`
- **ctor** `catch(ReflectiveOperationException e)`
- **method** `new ExceptionInInitializerError(e)`
- **ctor** `findVarHandle(CacheEntry.class, "timestamp", long.class)`
- **method** `V markAndGet(long timestamp)`  
  _protected_
- **ctor** `requireNonNull(this.value)`
- **ctor** `setVolatile(this, timestamp)`

