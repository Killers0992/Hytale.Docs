# server/worldgen/util/cache/ConcurrentSizedTimeoutCache$CacheEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/cache/ConcurrentSizedTimeoutCache$CacheEntry.java`

## Types

### class `CacheEntry`

```java
class CacheEntry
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

- **ctor** `catch(ReflectiveOperationException e)`
- **method** `new ExceptionInInitializerError(e)`
- **ctor** `findVarHandle(CacheEntry.class, "timestamp", long.class)`
- **method** `V markAndGet(long timestamp)`  
  _protected_
- **ctor** `requireNonNull(this.value)`
- **ctor** `setVolatile(this, timestamp)`

