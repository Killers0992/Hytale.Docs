# server/core/universe/world/lighting/FullBrightLightCalculation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/lighting/FullBrightLightCalculation.java`

## Types

### class `FullBrightLightCalculation`

```java
public class FullBrightLightCalculation implements LightCalculation /* */
```

#### Fields

- `ChunkLightingManager chunkLightingManager`  
  _final_
- `LightCalculation delegate`  
  _private_
- `boolean handled`
- `return handled`
- `boolean handled`
- `return handled`
- `int i`
- `ChunkLightDataBuilder light`
- `CalculationResult result`
- `return result`
- `BlockSection section`
- `WorldChunk worldChunk`
- `int y`

#### Methods / Constructors

- **method** `CalculationResult calculateLight(@Nonnull Vector3i chunkPosition)`  
  _public_
- **ctor** `calculateLight(chunkPosition)`
- **ctor** `for(int y = sectionIndexTo - 1; y >= sectionIndexFrom; y--)`
- **ctor** `for(int i = 0; i < 32768; i++)`
- **method** `public FullBrightLightCalculation(ChunkLightingManager chunkLightingManager, LightCalculation delegate)`
- **ctor** `getSectionAtIndex(chunkY)`
- **ctor** `if(result == CalculationResult.DONE)`
- **ctor** `if(handled)`
- **method** `void init(@Nonnull WorldChunk worldChunk)`  
  _public_
- **ctor** `init(worldChunk)`
- **ctor** `invalidateChunkSection(chunkY)`
- **method** `boolean invalidateLightAtBlock(@Nonnull WorldChunk worldChunk, int blockX, int blockY, int blockZ, @Nonnull BlockType blockType, int oldHeight, int newHeight)`  
  _public_
- **ctor** `invalidateLightAtBlock(worldChunk, blockX, blockY, blockZ, blockType, oldHeight, newHeight)`
- **method** `boolean invalidateLightInChunkSections(@Nonnull WorldChunk worldChunk, int sectionIndexFrom, int sectionIndexTo)`  
  _public_
- **ctor** `invalidateLightInChunkSections(worldChunk, sectionIndexFrom, sectionIndexTo)`
- **ctor** `setFullBright(worldChunk, chunkPosition.y)`
- **ctor** `setFullBright(worldChunk, blockY >> 5)`
- **ctor** `setFullBright(worldChunk, y)`
- **method** `void setFullBright(@Nonnull WorldChunk worldChunk, int chunkY)`  
  _public_
- **ctor** `setGlobalLight(light)`

