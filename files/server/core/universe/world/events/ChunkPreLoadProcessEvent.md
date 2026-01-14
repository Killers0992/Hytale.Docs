# server/core/universe/world/events/ChunkPreLoadProcessEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/events/ChunkPreLoadProcessEvent.java`

## Types

### class `ChunkPreLoadProcessEvent`

```java
public class ChunkPreLoadProcessEvent extends ChunkEvent /* */ implements IProcessedEvent /* */ implements IProcessedEvent /* */
```

#### Fields

- `boolean didLog`  
  _private_
- `long diff`
- `long end`
- `Holder<ChunkStore> holder`  
  _final_
- `long lastDispatchNanos`  
  _private_
- `boolean newlyGenerated`  
  _final_
- `World world`

#### Methods / Constructors

- **method** `public ChunkPreLoadProcessEvent(@Nonnull Holder<ChunkStore> holder, @Nonnull WorldChunk chunk, boolean newlyGenerated, long lastDispatchNanos)`
- **method** `boolean didLog()`  
  _public_
- **method** `Holder<ChunkStore> getHolder()`  
  _public_
- **ctor** `getWorld()`
- **method** `boolean isNewlyGenerated()`  
  _public_
- **ctor** `nanoTime()`
- **method** `void processEvent(@Nonnull String hookName)`  
  _public_
- **ctor** `super(chunk)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

