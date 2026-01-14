# builtin/adventure/farming/interactions/ChangeFarmingStageInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/ChangeFarmingStageInteraction.java`

## Types

### class `ChangeFarmingStageInteraction`

```java
public class ChangeFarmingStageInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `Holder<ChunkStore> blockEntity`
- `int blockIndexColumn`
- `Ref<ChunkStore> blockRef`
- `BlockType blockType`
- `stages. blockType`
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<ChangeFarmingStageInteraction> CODEC`  
  _final_
- `int currentStage`
- `FarmingStageData[] currentStages`
- `Integer decreaseBy`  
  _protected_
- `FarmingBlock farmingBlock`
- `FarmingData farmingConfig`
- `boolean hadExistingBlockRef`
- `boolean hadExistingFarmingBlock`
- `Integer increaseBy`  
  _protected_
- `String initialStageSetLookup`
- `int initStage`
- `HytaleLogger LOGGER`  
  _final_
- `[ChangeFarmingStage] Mode`
- `[ChangeFarmingStage] Mode`
- `[ChangeFarmingStage] Mode`
- `Instant now`
- `int originalCurrentStage`
- `at pos`
- `at pos`
- `at pos`
- `at pos`
- `at pos`
- `at pos`
- `int preClampStageIndex`
- `FarmingStageData previousStage`
- `int previousStageIndex`
- `BlockSection section`
- `Ref<ChunkStore> sectionRef`
- `FarmingStageData[] stages`
- `for stageSet`
- `with stageSet`
- `Using stageSet`
- `String stageSetName`
- `found. StartingStageSet`
- `int targetStage`  
  _protected_
- `String targetStageSet`  
  _protected_
- `WorldChunk worldChunk`
- `WorldTimeResource worldTimeResource`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `addEntity(blockEntity, AddReason.SPAWN)`
- **ctor** `build()`
- **method** `new FarmingBlock()`
- **method** `new FarmingBlock()`
- **ctor** `forEnclosingClass()`
- **ctor** `get(initialStageSetLookup)`
- **ctor** `get(stageSetName)`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getCurrentStageSet()`
- **ctor** `getEntityReference(blockIndexColumn)`
- **ctor** `getFarming()`
- **ctor** `getGameTime()`
- **ctor** `getGrowthProgress()`
- **ctor** `getGrowthProgress()`
- **ctor** `getStartingStageSet()`
- **ctor** `getStore()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `if(worldChunk == null)`
- **ctor** `if(blockType == null)`
- **ctor** `if(chunkRef == null)`
- **ctor** `if(blockComponentChunk == null)`
- **ctor** `if(stages == null || stages.length == 0)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(blockRef != null)`
- **ctor** `if(farmingBlock == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(stages == null || stages.length == 0)`
- **ctor** `if(currentStage >= stages.length)`
- **ctor** `if(this.increaseBy != null)`
- **method** `else if(this.decreaseBy != null)`
- **ctor** `if(stageIndex < 0)`
- **ctor** `if(stageIndex >= stages.length)`
- **ctor** `if(preClampStageIndex != stageIndex)`
- **ctor** `if(currentStages != null && previousStageIndex >= 0 && previousStageIndex < currentStages.length)`
- **ctor** `if(sectionRef != null)`
- **ctor** `if(section != null)`
- **ctor** `indexBlockInColumn(x, y, z)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `log("[ChangeFarmingStage] Initial blockRef from getEntityReference: %s", hadExistingBlockRef ? "exists" : "null")`
- **ctor** `log("[ChangeFarmingStage] FAILED: stages is null or empty for stageSet=%s", initialStageSetLookup)`
- **ctor** `log("[ChangeFarmingStage] Initial stages lookup: stageSet=%s, stageCount=%d", initialStageSetLookup, stages.length)`
- **ctor** `log("[ChangeFarmingStage] Block entity exists, FarmingBlock component: %s", hadExistingFarmingBlock ? "exists" : "null")`
- **ctor** `log("[ChangeFarmingStage] FAILED: blockRef is still null after entity creation")`
- **ctor** `log("[ChangeFarmingStage] FAILED: stages null/empty after re-fetch with stageSet=%s", stageSetName)`
- **ctor** `log("[ChangeFarmingStage] Using stageSet=%s with %d stages", stageSetName, stages.length)`
- **ctor** `log("[ChangeFarmingStage] Mode=ABSOLUTE: targetStage=%d, resolved=%d", this.targetStage, stageIndex)`
- **ctor** `log("[ChangeFarmingStage] Clamped stageIndex from %d to %d", preClampStageIndex, stageIndex)`
- **ctor** `log("[ChangeFarmingStage] sectionRef was null - could not apply stage!")`
- **ctor** `max(0, stages.length - 2)`
- **ctor** `newHolder()`
- **ctor** `setCurrentStageSet(stageSetName)`
- **ctor** `setExecutions(0)`
- **ctor** `setGrowthProgress(initStage)`
- **ctor** `setGrowthProgress(stageIndex)`
- **ctor** `setLastTickGameTime(now)`
- **ctor** `setLastTickGameTime(now)`
- **ctor** `setLastTickGameTime(now)`
- **ctor** `setTicking(x, y, z, true)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

