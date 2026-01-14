# server/core/universe/world/events/ecs/ChunkUnloadEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/events/ecs/ChunkUnloadEvent.java`

## Types

### class `ChunkUnloadEvent`

```java
public class ChunkUnloadEvent extends CancellableEcsEvent /* */
```

#### Fields

- `WorldChunk chunk`  
  _final_
- `boolean resetKeepAlive`  
  _private_

#### Methods / Constructors

- **method** `public ChunkUnloadEvent(@Nonnull WorldChunk chunk)`
- **method** `WorldChunk getChunk()`  
  _public_
- **method** `void setResetKeepAlive(boolean willResetKeepAlive)`  
  _public_
- **method** `boolean willResetKeepAlive()`  
  _public_

