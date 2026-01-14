# server/core/universe/world/storage/component/ChunkUnloadingSystem$Data.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkUnloadingSystem$Data.java`

## Types

### class `Data`

```java
public class Data implements Resource<ChunkStore> /* */
```

#### Fields

- `List<ChunkTracker> chunkTrackers`  
  _final_
- `return false`
- `int pollCount`  
  _private_
- `float time`  
  _private_
- `return true`
- `float UNLOAD_INTERVAL`  
  _final_

#### Methods / Constructors

- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `if(this.time <= 0.0F)`
- **method** `new ObjectArrayList()`
- **method** `boolean tick(float dt)`  
  _public_

