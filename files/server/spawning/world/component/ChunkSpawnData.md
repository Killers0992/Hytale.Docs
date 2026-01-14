# server/spawning/world/component/ChunkSpawnData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/component/ChunkSpawnData.java`

## Types

### class `ChunkSpawnData`

```java
public class ChunkSpawnData implements Component<ChunkStore> /* */
```

#### Fields

- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `return chunkEnvironmentSpawnData`
- `Int2ObjectMap<ChunkEnvironmentSpawnData> chunkEnvironmentSpawnDataMap`  
  _final_
- `long lastSpawn`  
  _private_
- `boolean started`  
  _private_

#### Methods / Constructors

- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `get(environment)`
- **method** `Int2ObjectMap<ChunkEnvironmentSpawnData> getChunkEnvironmentSpawnDataMap()`  
  _public_
- **ctor** `getChunkSpawnDataComponentType()`
- **method** `ChunkSpawnData> getComponentType()`
- **method** `ChunkEnvironmentSpawnData getEnvironmentSpawnData(int environment)`  
  _public_
- **method** `long getLastSpawn()`  
  _public_
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isOnSpawnCooldown()`  
  _public_
- **method** `boolean isStarted()`  
  _public_
- **method** `new NullPointerException("Failed to get environment data for chunk")`
- **ctor** `return(this.lastSpawn != 0L)`
- **method** `void setLastSpawn(long lastSpawn)`  
  _public_
- **method** `void setStarted(boolean started)`  
  _public_
- **method** `new UnsupportedOperationException("Not implemented!")`

