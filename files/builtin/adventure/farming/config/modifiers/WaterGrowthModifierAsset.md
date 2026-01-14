# builtin/adventure/farming/config/modifiers/WaterGrowthModifierAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/modifiers/WaterGrowthModifierAsset.java`

## Types

### class `WaterGrowthModifierAsset`

```java
public class WaterGrowthModifierAsset extends GrowthModifierAsset /* */
```

#### Fields

- `boolean active`
- `int block`
- `BlockChunk blockChunk`
- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> blockRefBelow`
- `Ref<ChunkStore> chunk`
- `Ref<ChunkStore> chunk`
- `ChunkSection chunkSection`
- `Ref<ChunkStore> chunkToUse`
- `int chunkX`
- `int chunkY`
- `int chunkZ`
- `BuilderCodec<WaterGrowthModifierAsset> CODEC`  
  _final_
- `int cropId`
- `int environment`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `IntOpenHashSet fluidIds`  
  _protected_
- `String[] fluids`  
  _protected_
- `int[] fluids`
- `boolean hasWaterBlock`
- `int i`
- `int i`
- `boolean isRaining`
- `Instant now`
- `return null`
- `int rainDuration`  
  _protected_
- `int searchY`
- `ChunkSection section`
- `ChunkSection section`
- `TilledSoilBlock soil`
- `TilledSoilBlock soil`
- `Store<EntityStore> store`
- `return true`
- `return true`
- `return true`
- `boolean unobstructed`
- `Instant until`
- `IntOpenHashSet waterBlocks`
- `int weatherId`
- `IntOpenHashSet weatherIds`  
  _protected_
- `WeatherResource weatherResource`
- `String[] weathers`  
  _protected_
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `afterDecode(asset -> { if (asset.fluids != null)`
- **ctor** `build()`
- **ctor** `checkIfRaining(commandBuffer, sectionRef, x, y, z)`
- **method** `boolean checkIfRaining(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, int x, int y, int z)`  
  _protected_
- **ctor** `checkIfWaterSource(commandBuffer, sectionRef, blockRef, x, y, z)`
- **method** `boolean checkIfWaterSource(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _protected_
- **ctor** `for(int block : fluids)`
- **ctor** `for(int searchY = y + 1; searchY < 320; searchY++)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, searchY, z)`
- **ctor** `getChunkColumnReference()`
- **ctor** `getChunkColumnReference()`
- **ctor** `getChunkSectionReference(chunkX, chunkY, chunkZ)`
- **method** `double getCurrentGrowthMultiplier(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, boolean initialTick)`  
  _public_
- **ctor** `getCurrentGrowthMultiplier(commandBuffer, sectionRef, blockRef, x, y, z, initialTick)`
- **ctor** `getEnvironment(x, y, z)`
- **method** `int getFluidAtPos(int posX, int posY, int posZ, Ref<ChunkStore> sectionRef, ChunkSection currentChunkSection, CommandBuffer<ChunkStore> commandBuffer)`  
  _private_
- **ctor** `getFluidId(posX, posY, posZ)`
- **method** `IntOpenHashSet getFluidIds()`  
  _public_
- **method** `String[] getFluids()`  
  _public_
- **ctor** `getForcedWeatherIndex()`
- **ctor** `getGameTime()`
- **ctor** `getNeighbourFluids(commandBuffer, sectionRef, x, y - 1, z)`
- **method** `int[] getNeighbourFluids(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, int x, int y, int z)`  
  _private_
- **method** `int getRainDuration()`  
  _public_
- **ctor** `getSoil(commandBuffer, sectionRef, x, y, z)`
- **method** `TilledSoilBlock getSoil(CommandBuffer<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, int x, int y, int z)`  
  _static_
- **ctor** `getSoil(commandBuffer, sectionRef, x, y, z)`
- **ctor** `getStore()`
- **ctor** `getWateredUntil()`
- **method** `IntOpenHashSet getWeatherIds()`  
  _public_
- **ctor** `getWeatherIndexForEnvironment(environment)`
- **method** `String[] getWeathers()`  
  _public_
- **ctor** `if(asset.weathers != null)`
- **ctor** `if(soil != null)`
- **ctor** `if(!active)`
- **ctor** `if(waterBlocks == null)`
- **ctor** `if(soil == null)`
- **ctor** `if(block != 0 && block != cropId)`
- **ctor** `if(unobstructed)`
- **ctor** `if(until == null)`
- **method** `new IntOpenHashSet()`
- **method** `new IntOpenHashSet()`
- **method** `boolean isSoilWaterExpiring(WorldTimeResource worldTimeResource, TilledSoilBlock soilBlock)`  
  _private_
- **ctor** `setExternalWater(active)`
- **ctor** `setTicking(x, y, z, true)`
- **ctor** `setWateredUntil(null)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

