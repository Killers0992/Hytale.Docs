# server/core/asset/type/blocktype/config/farming/FarmingStageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/farming/FarmingStageData.java`

## Types

### class `FarmingStageData`

```java
abstract class FarmingStageData
```

#### Fields

- `BuilderCodec<FarmingStageData> BASE_CODEC`  
  _static_
- `CodecMapCodec<FarmingStageData> CODEC`  
  _static_
- `Rangef duration`  
  _protected_
- `return false`
- `return false`
- `ChunkSection section`
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `int worldX`
- `int worldY`
- `int worldZ`

#### Methods / Constructors

- **method** `void apply(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, @Nullable FarmingStageData previousStage)`  
  _public_
- **ctor** `build()`
- **method** `new CodecMapCodec("Type")`
- **method** `Rangef getDuration()`  
  _public_
- **ctor** `getIndex(farmingStage.soundEventId)`
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `if(previousStage != null)`
- **method** `boolean implementsShouldStop()`  
  _public_
- **ctor** `remove(commandBuffer, sectionRef, blockRef, x, y, z)`
- **method** `void remove(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _public_
- **method** `boolean shouldStop(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _public_
- **method** `String toString()`  
  _public_

