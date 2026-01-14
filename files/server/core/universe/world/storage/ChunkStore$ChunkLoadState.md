# server/core/universe/world/storage/ChunkStore$ChunkLoadState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/ChunkStore$ChunkLoadState.java`

## Types

### class `ChunkLoadState`

```java
class ChunkLoadState
```

#### Fields

- `int failedCounter`  
  _private_
- `long failedWhen`  
  _private_
- `int flags`  
  _private_
- `CompletableFuture<Ref<ChunkStore>> future`  
  _private_
- `StampedLock lock`  
  _final_
- `Ref<ChunkStore> reference`  
  _private_
- `long stamp`
- `Throwable throwable`  
  _private_

#### Methods / Constructors

- **method** `void fail(Throwable throwable)`  
  _private_
- **ctor** `nanoTime()`
- **method** `new StampedLock()`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`

