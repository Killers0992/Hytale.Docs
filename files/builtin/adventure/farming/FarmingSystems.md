# builtin/adventure/farming/FarmingSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingSystems.java`

## Types

### class `FarmingSystems`

```java
public class FarmingSystems
```

#### Fields

- `Ref<ChunkStore> aboveBlockRef`
- `double baseDuration`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockChunk blockChunkComponent`
- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk blockComponentChunk`
- `int blockIndexColumn`
- `Vector3i blockPos`
- `Ref<ChunkStore> blockRef`
- `double blockRotation`
- `BlockSection blocks`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `BlockType blockType`
- `BlockType blockType`
- `float captureRange`
- `int checkIndex`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `ChunkSection chunkSection`
- `ChunkSection chunkSection`
- `Store<ChunkStore> chunkStore`
- `ChunkColumn column`
- `ChunkColumn column`
- `CoopResidentComponent> componentType`
- `CoopResidentComponent> componentType`
- `CoopBlock coop`
- `CoopBlock coop`
- `CoopBlock coop`
- `FarmingCoopAsset coopAsset`
- `CoopBlock coopBlock`
- `Ref<ChunkStore> coopEntityReference`
- `Vector3i coopLocation`
- `Vector3i coopPosition`
- `CoopResidentComponent coopResidentComponent`
- `CoopResidentComponent coopResidentComponent`
- `BlockType currentBlockType`
- `Instant currentTime`
- `Instant currentTime`
- `Instant decayTime`
- `Instant decayTime`
- `Instant endTime`
- `List<Ref<EntityStore>> entities`
- `Store<EntityStore> entityStore`
- `return false`
- `return false`
- `FarmingBlock farming`
- `FarmingBlock farming`
- `FarmingBlock farmingBlock`
- `boolean hasCrop`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `Instant nextTickInstant`
- `FarmingBlockState oldState`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Rangef range`
- `Ref<ChunkStore> ref`
- `int rotation`
- `int rotation`
- `ChunkSection section`
- `Ref<ChunkStore> sectionRef`
- `Ref<ChunkStore> sectionRef`
- `Ref<ChunkStore> sectionRef`
- `TilledSoilBlock soil`
- `TilledSoilBlock soil`
- `FarmingData.SoilConfig soilConfig`
- `FarmingData.SoilConfig soilConfig`
- `Vector3d spawnOffset`
- `Store<EntityStore> store`
- `String str`
- `String targetBlock`
- `int targetBlockId`
- `int targetBlockId`
- `BlockType targetBlockType`
- `BlockType targetBlockType`
- `return true`
- `boolean tryCapture`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `World world`
- `World world`
- `World world`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `int worldX`
- `int worldX`
- `int worldY`
- `int worldY`
- `int worldZ`
- `int worldZ`
- `int x`
- `int x`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `computeBlockType(currentTime, blockType)`
- **method** `new FarmingBlock()`
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `generateProduceToInventory(worldTimeResource)`
- **ctor** `getAsset(targetBlockId)`
- **ctor** `getAsset(targetBlockId)`
- **ctor** `getBlockType(blockPos)`
- **ctor** `getCaptureWildNPCsInRange()`
- **ctor** `getChunkIfLoaded(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getComponent(ref, componentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCoopAsset()`
- **ctor** `getCoopLocation()`
- **ctor** `getDecayTime()`
- **ctor** `getDecayTime()`
- **ctor** `getEntityReference(checkIndex)`
- **ctor** `getEntityReference(blockIndexColumn)`
- **ctor** `getFarmingBlockStateComponentType()`
- **ctor** `getGameTime()`
- **ctor** `getGameTime()`
- **ctor** `getIndex(str)`
- **ctor** `getIndex(targetBlock)`
- **ctor** `getLifetime()`
- **ctor** `getNextScheduledTick(worldTimeResource)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getRadians()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getRotationIndex(x, y, z)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getSoilConfig()`
- **ctor** `getSoilConfig()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getUuid()`
- **ctor** `getWildCaptureRadius()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `handleBlockBroken(world, worldTimeResource, entityStore, worldX, worldY, worldZ)`
- **ctor** `handleResidentDespawn(uuid)`
- **ctor** `if(decayTime == null)`
- **ctor** `if(decayTime == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(farming != null)`
- **ctor** `if(soil != null)`
- **ctor** `if(coop != null)`
- **ctor** `if(aboveBlockRef != null)`
- **ctor** `if(decayTime != null)`
- **method** `else if(hasCrop)`
- **ctor** `if(tryCapture && captureRange >= 0.0F)`
- **ctor** `if(nextTickInstant != null)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(coop == null)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(coopResidentComponent == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(chunkColumnComponent == null)`
- **ctor** `if(blockChunkComponent == null)`
- **ctor** `if(blockComponentChunk == null)`
- **ctor** `if(coopEntityReference == null)`
- **ctor** `if(coop == null)`
- **ctor** `if(coopResidentComponent == null)`
- **ctor** `indexBlockInColumn(x, y + 1, z)`
- **ctor** `indexBlockInColumn(coopPosition.x, coopPosition.y, coopPosition.z)`
- **ctor** `indexChunkFromBlock(coopPosition.x, coopPosition.z)`
- **ctor** `nextDouble()`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `setDecayTime(null)`
- **ctor** `setDecayTime(endTime)`
- **ctor** `setPlanted(hasCrop)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @NonNullDecl ArchetypeChunk<EntityStore> archetypeChunk, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickCoop(commandBuffer1, blockComponentChunk1, blockRef, coop)`
- **method** `void tickCoop(CommandBuffer<ChunkStore> commandBuffer, BlockComponentChunk blockComponentChunk, Ref<ChunkStore> blockRef, CoopBlock coopBlock)`  
  _static_
- **ctor** `tickFarming(commandBuffer1, blocks, ref, blockRef, farming, localX, localY, localZ, false)`
- **ctor** `tickSoil(commandBuffer1, blockComponentChunk1, blockRef, soil)`
- **method** `void tickSoil(CommandBuffer<ChunkStore> commandBuffer, BlockComponentChunk blockComponentChunk, Ref<ChunkStore> blockRef, TilledSoilBlock soilBlock)`  
  _static_
- **ctor** `tryPutWildResidentFromWild(store, entity, worldTimeResource, coopLocation)`
- **ctor** `updateSoilDecayTime(commandBuffer, soil, blockType)`
- **method** `boolean updateSoilDecayTime(CommandBuffer<ChunkStore> commandBuffer, TilledSoilBlock soilBlock, BlockType blockType)`  
  _static_
- **method** `new Vector3i(worldX, worldY, worldZ)`
- **method** `new Vector3i(worldX, worldY, worldZ)`

### class `OnSoilAdded`

```java
static class OnSoilAdded extends RefSystem<ChunkStore>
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

### class `OnFarmBlockAdded`

```java
static class OnFarmBlockAdded extends RefSystem<ChunkStore>
```

#### Fields

- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<ChunkStore>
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

### class `OnCoopAdded`

```java
static class OnCoopAdded extends RefSystem<ChunkStore>
```

#### Fields

- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `ChunkSection chunkSection`
- `ChunkColumn column`
- `CoopBlock coop`
- `CoopBlock coopBlock`
- `Store<EntityStore> entityStore`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<ChunkStore> sectionRef`
- `World world`
- `WorldTimeResource worldTimeResource`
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

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `handleBlockBroken(world, worldTimeResource, entityStore, worldX, worldY, worldZ)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(coop == null)`
- **method** `void onEntityAdded(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

### class `CoopResidentEntitySystem`

```java
static class CoopResidentEntitySystem extends RefSystem<EntityStore>
```

#### Fields

- `BlockChunk blockChunkComponent`
- `BlockComponentChunk blockComponentChunk`
- `int blockIndexColumn`
- `WorldChunk chunk`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `CoopResidentComponent> componentType`
- `CoopBlock coop`
- `Ref<ChunkStore> coopEntityReference`
- `Vector3i coopPosition`
- `CoopResidentComponent coopResidentComponent`
- `Ref<ChunkStore> sectionRef`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `getChunkIfLoaded(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getComponent(ref, componentType)`
- **ctor** `getComponentType()`
- **ctor** `getCoopLocation()`
- **ctor** `getEntityReference(blockIndexColumn)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `handleResidentDespawn(uuid)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(coopResidentComponent == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(chunkColumnComponent == null)`
- **ctor** `if(blockChunkComponent == null)`
- **ctor** `if(blockComponentChunk == null)`
- **ctor** `if(coopEntityReference == null)`
- **ctor** `if(coop == null)`
- **ctor** `indexBlockInColumn(coopPosition.x, coopPosition.y, coopPosition.z)`
- **ctor** `indexChunkFromBlock(coopPosition.x, coopPosition.z)`
- **method** `void onEntityAdded(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `CoopResidentTicking`

```java
static class CoopResidentTicking extends EntityTickingSystem<EntityStore>
```

#### Fields

- `CoopResidentComponent> componentType`
- `CoopResidentComponent coopResidentComponent`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(coopResidentComponent == null)`
- **method** `void tick(float dt, int index, @NonNullDecl ArchetypeChunk<EntityStore> archetypeChunk, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `MigrateFarming`

```java
static class MigrateFarming extends BlockModule.MigrationSystem /* */
```

#### Fields

- `FarmingBlock farming`
- `FarmingBlockState oldState`

#### Methods / Constructors

- **method** `new FarmingBlock()`
- **ctor** `getFarmingBlockStateComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_

