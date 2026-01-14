# builtin/adventure/farming/FarmingSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `Ref<ChunkStore> aboveBlockRef`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockComponentChunk blockComponentChunk`
- `Vector3i blockPos`
- `Ref<ChunkStore> blockRef`
- `double blockRotation`
- `BlockSection blocks`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockType blockType`
- `float captureRange`
- `int checkIndex`
- `WorldChunk chunk`
- `ChunkSection chunkSection`
- `ChunkColumn column`
- `CoopBlock coop`
- `FarmingCoopAsset coopAsset`
- `Vector3i coopLocation`
- `BlockType currentBlockType`
- `Instant currentTime`
- `Instant decayTime`
- `List<Ref<EntityStore>> entities`
- `FarmingBlock farming`
- `FarmingBlock farmingBlock`
- `boolean hasCrop`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `Instant nextTickInstant`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<ChunkStore> ref`
- `int rotation`
- `int rotation`
- `ChunkSection section`
- `Ref<ChunkStore> sectionRef`
- `TilledSoilBlock soil`
- `FarmingData.SoilConfig soilConfig`
- `Vector3d spawnOffset`
- `Store<EntityStore> store`
- `String str`
- `String targetBlock`
- `int targetBlockId`
- `int targetBlockId`
- `BlockType targetBlockType`
- `BlockType targetBlockType`
- `boolean tryCapture`
- `World world`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldTimeResource worldTimeResource`
- `int worldX`
- `int worldY`
- `int worldZ`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `computeBlockType(currentTime, blockType)`
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `generateProduceToInventory(worldTimeResource)`
- **ctor** `getAsset(targetBlockId)`
- **ctor** `getAsset(targetBlockId)`
- **ctor** `getBlockType(blockPos)`
- **ctor** `getCaptureWildNPCsInRange()`
- **ctor** `getCoopAsset()`
- **ctor** `getDecayTime()`
- **ctor** `getEntityReference(checkIndex)`
- **ctor** `getGameTime()`
- **ctor** `getIndex(str)`
- **ctor** `getIndex(targetBlock)`
- **ctor** `getNextScheduledTick(worldTimeResource)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRadians()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSoilConfig()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWildCaptureRadius()`
- **ctor** `getWorld()`
- **ctor** `if(blockRef == null)`
- **ctor** `if(farming != null)`
- **ctor** `if(soil != null)`
- **ctor** `if(coop != null)`
- **ctor** `if(aboveBlockRef != null)`
- **ctor** `if(decayTime != null)`
- **method** `else if(hasCrop)`
- **ctor** `if(tryCapture && captureRange >= 0.0F)`
- **ctor** `if(nextTickInstant != null)`
- **ctor** `indexBlockInColumn(x, y + 1, z)`
- **ctor** `setDecayTime(null)`
- **ctor** `setPlanted(hasCrop)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `tickCoop(commandBuffer1, blockComponentChunk1, blockRef, coop)`
- **method** `void tickCoop(CommandBuffer<ChunkStore> commandBuffer, BlockComponentChunk blockComponentChunk, Ref<ChunkStore> blockRef, CoopBlock coopBlock)`  
  _static_
- **ctor** `tickFarming(commandBuffer1, blocks, ref, blockRef, farming, localX, localY, localZ, false)`
- **ctor** `tickSoil(commandBuffer1, blockComponentChunk1, blockRef, soil)`
- **method** `void tickSoil(CommandBuffer<ChunkStore> commandBuffer, BlockComponentChunk blockComponentChunk, Ref<ChunkStore> blockRef, TilledSoilBlock soilBlock)`  
  _static_
- **ctor** `tryPutWildResidentFromWild(store, entity, worldTimeResource, coopLocation)`
- **method** `new Vector3i(worldX, worldY, worldZ)`
- **method** `new Vector3i(worldX, worldY, worldZ)`

