# builtin/adventure/farming/FarmingSystems$OnSoilAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingSystems$OnSoilAdded.java`

## Types

### class `OnSoilAdded`

```java
public class OnSoilAdded extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockChunk blockChunk`
- `BlockSection blockSection`
- `BlockType blockType`
- `Instant decayTime`
- `BlockModule.BlockStateInfo info`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `TilledSoilBlock soil`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `getDecayTime()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `if(decayTime == null)`
- **ctor** `if(decayTime == null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `updateSoilDecayTime(commandBuffer, soil, blockType)`

