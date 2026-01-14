# builtin/adventure/farming/FarmingUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingUtil.java`

## Types

### class `FarmingUtil`

```java
public class FarmingUtil
```

#### Fields

- `double baseDuration`
- `int BETWEEN_RANDOM`  
  _final_
- `BlockComponentChunk blockComponentChunk`
- `Holder<ChunkStore> blockEntity`
- `int blockIndexColumn`
- `Ref<ChunkStore> blockRef`
- `BlockType blockType`
- `long cappedNextGrowthInNanos`
- `Vector3d centerPosition`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `float currentProgress`
- `int currentStage`
- `int currentStageIndex`
- `String currentStageSet`
- `Instant currentTime`
- `String dropListId`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `FarmingBlock farmingBlock`
- `FarmingData farmingConfig`
- `FarmingData farmingConfig`
- `double growthMultiplier`
- `HarvestingDropType harvest`
- `String itemId`
- `int MAX_SECONDS_BETWEEN_TICKS`  
  _final_
- `CapturedNPCMetadata meta`
- `return meta`
- `ModelAsset modelAsset`
- `GrowthModifierAsset modifier`
- `FarmingStageData[] newStages`
- `String newStageSet`
- `long nextGrowthInNanos`
- `Instant now`
- `return null`
- `PersistentModel persistentModel`
- `FarmingStageData previousStage`
- `double rand`
- `long randCap`
- `Rangef range`
- `long remainingDurationSeconds`
- `long remainingTimeSeconds`
- `ChunkSection section`
- `BlockSection section`
- `Ref<ChunkStore> sectionRef`
- `FarmingStageData stage`
- `FarmingStageData[] stages`
- `FarmingStageData[] stages`
- `FarmingStageData[]> stageSets`
- `return true`
- `return true`
- `World world`
- `World world`
- `WorldTimeResource worldTimeResource`
- `int worldX`
- `int worldY`
- `int worldZ`

#### Methods / Constructors

- **ctor** `add(blockPosition)`
- **ctor** `addEntity(blockEntity, AddReason.SPAWN)`
- **ctor** `breakBlock(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `breakBlock(blockPosition.x, blockPosition.y, blockPosition.z)`
- **method** `new CapturedNPCMetadata()`
- **method** `new FarmingBlock()`
- **method** `CapturedNPCMetadata generateCapturedNPCMetadata(ComponentAccessor<EntityStore> componentAccessor, Ref<EntityStore> entityRef, int roleIndex)`  
  _static_
- **ctor** `get(currentStageSet)`
- **ctor** `get(newStageSet)`
- **ctor** `getAsset(modifierName)`
- **ctor** `getBlockCenter(rotationIndex, centerPosition)`
- **ctor** `getCurrentGrowthMultiplier(commandBuffer, sectionRef, blockRef, x, y, z, initialTick)`
- **ctor** `getCurrentStageSet()`
- **ctor** `getDropListId()`
- **ctor** `getDuration()`
- **ctor** `getEntityReference(blockIndexColumn)`
- **ctor** `getEpochSecond()`
- **ctor** `getFarming()`
- **ctor** `getFarming()`
- **ctor** `getGameTime()`
- **ctor** `getGameTime()`
- **ctor** `getGrowthProgress()`
- **ctor** `getHarvest()`
- **ctor** `getItemId()`
- **ctor** `getStages()`
- **ctor** `getStageSetAfterHarvest()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `giveDrops(store, ref, centerPosition, blockType)`
- **ctor** `giveDrops(store, ref, centerPosition, blockType)`
- **method** `void giveDrops(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Vector3d origin, @Nonnull BlockType blockType)`  
  _static_
- **method** `void harvest(@Nonnull World world, @Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull BlockType blockType, int rotationIndex, @Nonnull Vector3i blockPosition)`  
  _static_
- **ctor** `harvest0(store, ref, blockType, rotationIndex, blockPosition)`
- **method** `boolean harvest0(@Nonnull ComponentAccessor<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull BlockType blockType, int rotationIndex, @Nonnull Vector3i blockPosition)`  
  _static_
- **ctor** `if(currentStage < 0)`
- **ctor** `if(currentStage >= stages.length)`
- **ctor** `if(range == null)`
- **ctor** `if(modifier != null)`
- **ctor** `if(remainingTimeSeconds < remainingDurationSeconds)`
- **ctor** `if(currentStage >= stages.length)`
- **ctor** `if(persistentModel == null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(stages == null)`
- **ctor** `if(newStages == null || newStages.length == 0)`
- **ctor** `if(chunk != null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(sectionRef == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(section != null)`
- **ctor** `indexBlockInColumn(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `min(nextGrowthInNanos, randCap)`
- **ctor** `newHolder()`
- **ctor** `removeEntity(blockRef, RemoveReason.REMOVE)`
- **ctor** `removeEntity(blockRef, RemoveReason.REMOVE)`
- **ctor** `removeEntity(blockRef, RemoveReason.REMOVE)`
- **ctor** `removeEntity(blockRef, RemoveReason.REMOVE)`
- **ctor** `round(remainingDurationSeconds / growthMultiplier)`
- **ctor** `setCurrentStageSet(newStageSet)`
- **ctor** `setCurrentStageSet(newStageSet)`
- **ctor** `setExecutions(0)`
- **ctor** `setExecutions(0)`
- **ctor** `setGrowthProgress(0.0F)`
- **ctor** `setGrowthProgress(stages.length)`
- **ctor** `setGrowthProgress(currentProgress)`
- **ctor** `setGrowthProgress(currentProgress)`
- **ctor** `setGrowthProgress(currentStage)`
- **ctor** `setGrowthProgress(stages.length)`
- **ctor** `setGrowthProgress(0.0F)`
- **ctor** `setLastTickGameTime(currentTime)`
- **ctor** `setLastTickGameTime(now)`
- **ctor** `setLastTickGameTime(now)`
- **ctor** `setRoleIndex(roleIndex)`
- **method** `void tickFarming(CommandBuffer<ChunkStore> commandBuffer, BlockSection blockSection, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, FarmingBlock farmingBlock, int x, int y, int z, boolean initialTick)`  
  _static_
- **method** `new Vector3d()`
- **ctor** `while(currentStage < stages.length)`

