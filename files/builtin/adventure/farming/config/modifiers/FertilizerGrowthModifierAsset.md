# builtin/adventure/farming/config/modifiers/FertilizerGrowthModifierAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/modifiers/FertilizerGrowthModifierAsset.java`

## Types

### class `FertilizerGrowthModifierAsset`

```java
public class FertilizerGrowthModifierAsset extends GrowthModifierAsset
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> blockRefBelow`
- `Ref<ChunkStore> chunk`
- `ChunkSection chunkSection`
- `BuilderCodec<FertilizerGrowthModifierAsset> CODEC`  
  _final_
- `TilledSoilBlock soil`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getChunkColumnReference()`
- **method** `double getCurrentGrowthMultiplier(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, boolean initialTick)`  
  _public_
- **ctor** `getCurrentGrowthMultiplier(commandBuffer, sectionRef, blockRef, x, y, z, initialTick)`

