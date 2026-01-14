# server/worldgen/util/cache/ConcurrentSizedTimeoutCache$Bucket.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/ConcurrentSizedTimeoutCache$Bucket.java`

## Types

### class `Bucket`

```java
class Bucket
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

