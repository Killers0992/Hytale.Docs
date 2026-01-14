# server/spawning/suppression/component/SpawnSuppressionController.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/component/SpawnSuppressionController.java`

## Types

### class `SpawnSuppressionController`

```java
public class SpawnSuppressionController implements Resource<EntityStore> /* */
```

#### Fields

- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`  
  _final_
- `BuilderCodec<SpawnSuppressionController> CODEC`  
  _final_
- `SpawnSuppressionController controller`
- `return controller`
- `SpawnSuppressorEntry> spawnSuppressorMap`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> getChunkSuppressionMap()`  
  _public_
- **method** `SpawnSuppressionController> getResourceType()`
- **ctor** `getSpawnSuppressionControllerResourceType()`
- **method** `SpawnSuppressorEntry> getSpawnSuppressorMap()`
- **ctor** `putAll(this.chunkSuppressionMap)`
- **ctor** `putAll(this.spawnSuppressorMap)`
- **method** `new SpawnSuppressionController()`

