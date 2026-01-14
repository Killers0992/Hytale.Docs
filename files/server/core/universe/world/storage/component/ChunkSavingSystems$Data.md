# server/core/universe/world/storage/component/ChunkSavingSystems$Data.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkSavingSystems$Data.java`

## Types

### class `Data`

```java
public class Data implements Resource<ChunkStore> /* */
```

#### Fields

- `List<CompletableFuture<Void>> chunkSavingFutures`  
  _final_
- `return false`
- `boolean isSaving`  
  _public_
- `return null`
- `Deque<Ref<ChunkStore>> queue`  
  _final_
- `float QUEUE_UPDATE_INTERVAL`  
  _final_
- `Ref<ChunkStore> reference`
- `return reference`
- `AtomicInteger savedCount`  
  _final_
- `Set<Ref<ChunkStore>> set`  
  _final_
- `float time`  
  _private_
- `AtomicInteger toSaveTotal`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `boolean checkTimer(float dt)`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearSaveQueue()`  
  _public_
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `if(this.time <= 0.0F)`
- **ctor** `newKeySet()`
- **method** `new ObjectArrayList()`
- **method** `Ref<ChunkStore> poll()`  
  _public_
- **ctor** `poll()`
- **method** `void push(@Nonnull Ref<ChunkStore> reference)`  
  _public_
- **ctor** `push(reference)`
- **ctor** `remove(reference)`
- **method** `CompletableFuture<Void> waitForSavingChunks()`  
  _public_

