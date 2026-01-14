# builtin/hytalegenerator/newsystem/NStagedChunkGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/NStagedChunkGenerator.java`

## Types

### class `NStagedChunkGenerator`

```java
public class NStagedChunkGenerator implements ChunkGenerator
```

#### Fields

- `NBufferBundle.Access access`
- `NBufferBundle.Access access`
- `TimeInstrument.Probe accessInit_timeProbe`
- `NBufferBundle.Access> accessMap`
- `NBufferBundle.Access> accessMap`
- `return accessMap`
- `Set<NBufferType> allBufferTypes`
- `return allBufferTypes`
- `List<Bounds3i> allOutputBounds`
- `List<List<Runnable>> allTasks`
- `Set<NBufferType> allUsedBufferTypes`
- `CompletableFuture[] arrayOfCompletableFuture`
- `Holder[] arrayOfHolder`
- `Holder[] arrayOfHolder`
- `GeneratedBlockChunk blockChunk`
- `GeneratedBlockChunk blockChunk`
- `GeneratedBlockChunk blockChunk`
- `BlockType blockType`
- `Bounds3i bounds_bufferGrid`
- `Bounds3i bounds_bufferGrid`
- `NBufferBundle.Access.View bufferAccess`
- `NBufferBundle.Access.View bufferAccess`
- `int bufferAccessCount`
- `NBufferBundle bufferBundle`  
  _private_
- `double bufferCapacityFactor`  
  _private_
- `NBufferBundle.MemoryReport bufferMemoryReport`
- `Vector3i bufferPositionClone_bufferTileGrid`
- `NBufferType bufferType`
- `StringBuilder builder`
- `StringBuilder builder`
- `Bounds3i CHUNK_BOUNDS_BUFFER_GRID`  
  _final_
- `Bounds3i chunkBounds_bufferGrid`
- `Bounds3i chunkBounds_bufferGrid`
- `Bounds3i chunkBounds_bufferGrid`
- `Bounds3i chunkBounds_bufferGrid`
- `Bounds3i chunkBounds_bufferGrid`
- `Bounds3i chunkBounds_voxelGrid`
- `Bounds3i chunkBounds_voxelGrid`
- `Bounds3i chunkBounds_voxelGrid`
- `Bounds3i chunkBounds_voxelGrid`
- `Bounds3i columnBounds_bufferGrid`
- `ExecutorService concurrentExecutor`  
  _private_
- `ExecutorService concurrentExecutor`  
  _private_
- `TimeInstrument.Probe contentGeneration_timeProbe`
- `NStage.Context context`
- `Set<Integer>> dependencyMap`
- `return dependencyMap`
- `Bounds3i> dependentInputTypesAndBounds_bufferGrid`
- `NStage dependentStage`
- `NStage dependentStage`
- `int dependentStageIndex`
- `Bounds3i dependentStageInputBounds_bufferGrid`
- `double entireArea`
- `TimeInstrument.Probe entitesTransfer_timeProbe`
- `NBufferType ENTITY_OUTPUT_BUFFER_TYPE`  
  _final_
- `NBufferBundle.Access entityBufferAccess`
- `GeneratedEntityChunk entityChunk`
- `NBufferType entityOutput_bufferType`  
  _private_
- `NEntityBufferView entityView`
- `Integer environment`
- `NParametrizedBufferType ENVIRONMENT_OUTPUT_BUFFER_TYPE`  
  _final_
- `NBufferBundle.Access environmentBufferAccess`
- `NBufferType environmentOutput_bufferType`  
  _private_
- `double factoredArea`
- `FluidSection fluidSection`
- `FluidSection fluidSection`
- `FluidSection[] fluidSections`
- `CompletableFuture<Void> future`
- `List<CompletableFuture<Void>> futures`
- `int generatedChunkCount`  
  _private_
- `NBufferBundle.Grid grid`
- `double holeArea`
- `int i`
- `int i`
- `int i`
- `int i`
- `Bounds3i initialOutputBounds_bufferGrid`
- `Bounds3i> inputTypesAndBounds_tileGrid`
- `NStagedChunkGenerator instance`
- `return instance`
- `boolean isOutputCached`
- `int j`
- `int j`
- `Set<Integer>> laterToEalierStageMap`
- `List<CompletableFuture<Void>> list`
- `Bounds3i localChunkBounds_bufferGrid`
- `Bounds3i localInputBounds_bufferGrid`
- `Material material`
- `NParametrizedBufferType MATERIAL_OUTPUT_BUFFER_TYPE`  
  _final_
- `NBufferBundle.Access materialBufferAccess`
- `NBufferBundle.Access materialBufferAccess`
- `MaterialCache materialCache`  
  _private_
- `MaterialCache materialCache`  
  _private_
- `NBufferType materialOutput_bufferType`  
  _private_
- `int maxY_voxelGrid`
- `< maxY_voxelGrid`
- `int maxY_voxelGrid`
- `int minY_voxelGrid`
- `int minY_voxelGrid`
- `long missedCacheBufferRequests`  
  _private_
- `NPixelBufferView nPixelBufferView`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `NVoxelBufferView nVoxelBufferView`
- `NVoxelBufferView nVoxelBufferView`
- `NVoxelBufferView nVoxelBufferView`
- `Bounds3i out`
- `return out`
- `Bounds3i outputBounds`
- `GeneratedChunk outputChunk`
- `return outputChunk`
- `List<NBufferBundle.Grid> outputGrids`
- `NBufferType outputType`
- `List<NBufferType> outputTypes`
- `List<NBufferType> outputTypes`
- `List<NBufferType> outputTypes`
- `List<NBufferType> outputTypes`
- `Vector3i position_bufferGrid`
- `Vector3i position_voxelGrid`
- `List<Vector3i> positions_bufferGrid`
- `return r`
- `return r`
- `return r`
- `return r`
- `return r`
- `return r`
- `double ratio`
- `double ringArea`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `Holder<ChunkStore> section`
- `TimeInstrument.Probe section_timeProbe`
- `int sectionIndex`
- `int sectionIndexFinal`
- `int sectionY`
- `Bounds3i SINGLE_BUFFER_TILE_BOUNDS_BUFFER_GRID`  
  _final_
- `Vector3i size`
- `Vector3i size_bufferGrid`
- `Vector3d size_chunkGrid`
- `SolidMaterial solidMaterial`
- `List<List<Vector3i>> splitPositions_bufferGrid`
- `NStage stage`
- `NStage stage`
- `NStage stage`
- `NStage stage`
- `NStage stage`
- `NStage stage`
- `TimeInstrument.Probe stage_timeProbe`
- `Bounds3i stageChunkOutputBounds_bufferGrid`
- `TimeInstrument.Probe stageExecution_timeProbe`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndexConst`
- `TimeInstrument.Probe stagePrep_timeProbe`
- `NStage[] stages`  
  _private_
- `List<NStage> stages`  
  _private_
- `Bounds3i[] stagesOutputBounds_bufferGrid`  
  _private_
- `List<Integer> stagesThatReadFromThis`
- `return stagesThatReadFromThis`
- `List<Integer> stagesThatReadFromThis`
- `Set<Integer> statsCheckpoints`  
  _private_
- `Set<Integer> statsCheckpoints`  
  _private_
- `String statsHeader`  
  _private_
- `StringBuilder stringBuilder`
- `double targetPlayerCount`  
  _private_
- `double targetViewDistance`  
  _private_
- `CompletableFuture<Void> task`
- `TimeInstrument.Probe taskStart_timeProbe`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `Vector3i tilePos_bufferGrid`
- `Runnable tileTask`
- `TimeInstrument timeInstrument`  
  _private_
- `TimeInstrument.Probe timeProbe`
- `TimeInstrument.Probe timeProbe`
- `Integer tint`
- `NParametrizedBufferType TINT_OUTPUT_BUFFER_TYPE`  
  _final_
- `NBufferBundle.Access tintBufferAccess`
- `NBufferType tintOutput_bufferType`  
  _private_
- `TimeInstrument.Probe tintsTransfer_timeProbe`
- `TimeInstrument.Probe total_timeProbe`
- `long totalCacheBufferRequests`  
  _private_
- `Bounds3i totalDependentStageOutputBounds_bufferGrid`
- `Bounds3i totalOutputBounds_bufferGrid`
- `Bounds3i[] totalOutputBounds_bufferGrid`
- `return totalOutputBounds_bufferGrid`
- `double totalPlayersArea`
- `Bounds3i totalThisStageOutputBounds_bufferGrid`
- `double totalVolume`
- `NBufferBundle.Tracker tracker`
- `NBufferBundle.Tracker tracker`
- `TimeInstrument.Probe transfer_timeProbe`
- `double viewDistance_bufferGrid`
- `WorkerIndexer.Id workerId`
- `WorkerIndexer workerIndexer`  
  _private_
- `WorkerIndexer workerIndexer`  
  _private_
- `List<Vector3i> workerPositions_bufferGrid`
- `WorkerIndexer.Session workerSession`
- `List<Runnable> workerTasks`
- `int WORLD_HEIGHT_BUFFER_GRID`  
  _final_
- `int WORLD_MAX_Y_BUFFER_GRID`  
  _final_
- `int WORLD_MIN_Y_BUFFER_GRID`  
  _final_
- `int worldX_voxelGrid`
- `int worldX_voxelGrid`
- `int worldX_voxelGrid`
- `int worldY_voxelGrid`
- `int worldY_voxelGrid`
- `int worldY_voxelGrid`
- `int worldZ_voxelGrid`
- `int worldZ_voxelGrid`
- `int worldZ_voxelGrid`
- `int x_voxelGrid`
- `int x_voxelGrid`
- `int x_voxelGrid`
- `int y_voxelGrid`
- `int y_voxelGrid`
- `int z_voxelGrid`
- `int z_voxelGrid`
- `int z_voxelGrid`

#### Methods / Constructors

- **ctor** `add(grid)`
- **ctor** `add(tileTask)`
- **ctor** `add(workerTasks)`
- **ctor** `add(future)`
- **ctor** `add(3, 0, 3)`
- **ctor** `add(stage)`
- **ctor** `add(totalThisStageOutputBounds_bufferGrid)`
- **ctor** `append("Buffer Cache Report\n")`
- **ctor** `append("\n")`
- **ctor** `append("\n")`
- **ctor** `append("%\n")`
- **ctor** `append("Context Dependency Report\n")`
- **ctor** `append("}\n")`
- **ctor** `append("}\n")`
- **method** `Builder appendStage(@Nonnull NStage stage)`  
  _public_
- **method** `new Bounds3i(Vector3i.ZERO, Vector3i.ALL_ONES)`
- **method** `new Bounds3i()`
- **method** `NStagedChunkGenerator build()`  
  _public_
- **method** `public Builder()`
- **method** `return calculateCapacityFromBounds(outputBounds, this.bufferCapacityFactor, this.targetViewDistance, this.targetPlayerCount)`
- **method** `int calculateCapacityFromBounds(@Nonnull Bounds3i bounds, double factor, double viewDistance_voxelGrid, double playerCount)`  
  _static_
- **ctor** `clear(section, x, y, z)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `closeALlAccesses()`
- **ctor** `contains(bufferType)`
- **ctor** `containsKey(bufferType)`
- **ctor** `createAccesses(localChunkBounds_bufferGrid)`
- **method** `NBufferBundle.Access> createAccesses(@Nonnull Bounds3i localChunkBounds_bufferGrid)`
- **ctor** `createBufferAccess(bufferType, bounds_bufferGrid)`
- **ctor** `createBufferAccess(this.materialOutput_bufferType, chunkBounds_bufferGrid)`
- **ctor** `createBufferAccess(this.materialOutput_bufferType, chunkBounds_bufferGrid)`
- **ctor** `createBufferAccess(this.tintOutput_bufferType, chunkBounds_bufferGrid)`
- **ctor** `createBufferAccess(this.environmentOutput_bufferType, chunkBounds_bufferGrid)`
- **ctor** `createBufferAccess(this.entityOutput_bufferType, chunkBounds_bufferGrid)`
- **method** `String createBufferRequestCacheReport()`  
  _private_
- **ctor** `createColumnBounds_bufferGrid(position_bufferTileGrid, 0, 40)`
- **method** `String createContextDependencyReport(int indentation)`  
  _private_
- **ctor** `createListOfAllBufferTypes()`
- **method** `Set<NBufferType> createListOfAllBufferTypes()`  
  _private_
- **ctor** `createMemoryReport()`
- **ctor** `createProbe("Block States")`
- **ctor** `createProbe("Materials Section " + sectionIndexFinal)`
- **ctor** `createProbe("Tints")`
- **ctor** `createProbe("Environment")`
- **ctor** `createProbe("Entities")`
- **ctor** `createSession()`
- **ctor** `createStageDependencyMap()`
- **method** `Set<Integer>> createStageDependencyMap()`
- **method** `List<Integer> createStagesThatReadFrom(int stageIndex)`  
  _private_
- **ctor** `createStagesThatReadFrom(stageIndex)`
- **ctor** `createTileTask(stageIndexConst, position_bufferGrid, workerId, accessMap)`
- **method** `Runnable createTileTask(int stageIndex, @Nonnull Vector3i position_bufferTileGrid, @Nonnull WorkerIndexer.Id workerId, @Nonnull Map<NBufferType, NBufferBundle.Access> accessMap)`  
  _private_
- **ctor** `createTotalOutputBoundsArray(laterToEalierStageMap)`
- **method** `Bounds3i[] createTotalOutputBoundsArray(@Nonnull Map<Integer, Set<Integer>> stageDependencyMap)`  
  _private_
- **method** `void createTotalOutputBoundsForStage(int stageIndex, @Nonnull Map<Integer, Set<Integer>> stageDependencyMap, @Nonnull Bounds3i[] totalOutputBoundsPerStage_bufferGrid)`  
  _private_
- **ctor** `createTotalOutputBoundsForStage(stageIndex, stageDependencyMap, totalOutputBounds_bufferGrid)`
- **ctor** `createView(localInputBounds_bufferGrid)`
- **ctor** `createView(columnBounds_bufferGrid)`
- **ctor** `dropHash()`
- **ctor** `dropHash()`
- **ctor** `encompass(bounds)`
- **ctor** `for(int stageIndex = 0; stageIndex < this.stages.length; stageIndex++)`
- **ctor** `for(NBufferType type : outputTypes)`
- **ctor** `for(tilePos_bufferGrid.x = stageChunkOutputBounds_bufferGrid.min.x; tilePos_bufferGrid.x < stageChunkOutputBounds_bufferGrid.max.x; tilePos_bufferGrid.x++)`
- **ctor** `for(tilePos_bufferGrid.z = stageChunkOutputBounds_bufferGrid.min.z; tilePos_bufferGrid.z < stageChunkOutputBounds_bufferGrid.max.z; tilePos_bufferGrid.z++)`
- **ctor** `for(NBufferBundle.Grid grid : outputGrids)`
- **ctor** `for(int i = 0; i < splitPositions_bufferGrid.size()`
- **ctor** `for(int j = 0; j < workerPositions_bufferGrid.size()`
- **ctor** `for(List<Runnable> workerTasks : allTasks)`
- **ctor** `for(int stageIndex = 0; stageIndex < this.stages.length; stageIndex++)`
- **ctor** `for(NBufferType bufferType : outputTypes)`
- **ctor** `for(int sectionIndex = 0; sectionIndex < 10; sectionIndex++)`
- **ctor** `for(int i = 0; i < 10; i++)`
- **ctor** `for(int x_voxelGrid = 0; x_voxelGrid < 32; x_voxelGrid++)`
- **ctor** `for(int z_voxelGrid = 0; z_voxelGrid < 32; z_voxelGrid++)`
- **ctor** `for(int y_voxelGrid = minY_voxelGrid; y_voxelGrid < maxY_voxelGrid; y_voxelGrid++)`
- **ctor** `for(int x_voxelGrid = 0; x_voxelGrid < 32; x_voxelGrid++)`
- **ctor** `for(int z_voxelGrid = 0; z_voxelGrid < 32; z_voxelGrid++)`
- **ctor** `for(int x_voxelGrid = 0; x_voxelGrid < 32; x_voxelGrid++)`
- **ctor** `for(int z_voxelGrid = 0; z_voxelGrid < 32; z_voxelGrid++)`
- **ctor** `for(int y_voxelGrid = 0; y_voxelGrid < 320; y_voxelGrid++)`
- **ctor** `for(int stageIndex = 0; stageIndex < this.stages.length; stageIndex++)`
- **ctor** `for(position_bufferGrid.y = 0; position_bufferGrid.y < 40; position_bufferGrid.y++)`
- **ctor** `for(NBufferType bufferType : allUsedBufferTypes)`
- **ctor** `for(int i = 0; i < outputTypes.size()`
- **ctor** `for(int j = 0; j < this.stages.size()`
- **ctor** `for(stageIndex = 0; stageIndex < this.stages.size()`
- **ctor** `for(stageIndex = 0; stageIndex < this.stages.size()`
- **ctor** `for(Integer dependentStage : stagesThatReadFromThis)`
- **ctor** `for(int i = 1; i < allOutputBounds.size()`
- **ctor** `for(int stageIndex = 0; stageIndex < this.stages.size()`
- **method** `GeneratedChunk generate(@Nonnull ChunkRequest.Arguments arguments)`  
  _public_
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(stageIndex)`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(stageIndex)`
- **ctor** `get(dependentStageIndex)`
- **ctor** `get(thisStageOutputTypes)`
- **ctor** `get(stageIndex)`
- **ctor** `getAsset(blockId)`
- **ctor** `getBlockChunk()`
- **ctor** `getBlockChunk()`
- **ctor** `getBlockChunk()`
- **ctor** `getContent(worldX_voxelGrid, worldY_voxelGrid, worldZ_voxelGrid)`
- **ctor** `getContent(worldX_voxelGrid, 0, worldZ_voxelGrid)`
- **ctor** `getContent(worldX_voxelGrid, worldY_voxelGrid, worldZ_voxelGrid)`
- **method** `Bounds3i getEncompassingBounds(@Nonnull Collection<Bounds3i> set)`  
  _static_
- **ctor** `getEntityChunk()`
- **ctor** `getGrid(type)`
- **ctor** `getInputTypesAndBounds_bufferGrid()`
- **ctor** `getInputTypesAndBounds_bufferGrid()`
- **ctor** `getKey()`
- **ctor** `getOutputTypes()`
- **ctor** `getOutputTypes()`
- **ctor** `getOutputTypes()`
- **ctor** `getOutputTypes()`
- **ctor** `getSections()`
- **ctor** `getSections()`
- **ctor** `getSize()`
- **ctor** `if(!isOutputCached)`
- **ctor** `if(e == null)`
- **ctor** `if(material == null)`
- **ctor** `if(e == null)`
- **ctor** `if(tint == null)`
- **ctor** `if(e == null)`
- **ctor** `if(e == null)`
- **ctor** `if(e == null)`
- **ctor** `if(supportValue >= 0)`
- **ctor** `if(stageIndex >= stagesOutputBounds.length)`
- **ctor** `if(size.x == 1 && size.z == 1)`
- **ctor** `if(size.x > viewDistance_bufferGrid || size.z > viewDistance_bufferGrid)`
- **ctor** `if(dependentStageInputBounds_bufferGrid == null)`
- **method** `boolean isColumnCached(@Nonnull NBufferBundle.Access access, @Nonnull Vector3i position_bufferGrid, int stageIndex)`  
  _static_
- **method** `boolean isGeneratorOutputBufferType(@Nonnull NBufferType bufferType)`  
  _private_
- **ctor** `join()`
- **ctor** `join()`
- **method** `new NBufferBundle()`
- **method** `new NBufferType("EntityResult", -5, NEntityBuffer.class, NEntityBuffer::new)`
- **ctor** `next()`
- **method** `new NStagedChunkGenerator()`
- **ctor** `offset(localChunkBounds_bufferGrid.min)`
- **ctor** `offset(localChunkBounds_bufferGrid.min)`
- **ctor** `offset(position_bufferTileGrid)`
- **ctor** `put(bufferType, access)`
- **ctor** `put(bufferType, bufferAccess)`
- **ctor** `put(bufferType, bufferAccess)`
- **ctor** `requireNonNull(blockChunk)`
- **ctor** `reset(section, x, y, z)`
- **method** `int resolveBufferCapacity(@Nonnull NBufferType bufferType, @Nonnull Bounds3i[] stagesOutputBounds)`  
  _private_
- **ctor** `return(tracker.stageIndex == stageIndex)`
- **ctor** `run()`
- **ctor** `run(context)`
- **ctor** `scale(0.25D)`
- **ctor** `setBlock(x_voxelGrid, y_voxelGrid, z_voxelGrid, 0, 0, 0)`
- **method** `void setBoundsToWorldHeight_bufferGrid(@Nonnull Bounds3i bounds_bufferGrid)`  
  _static_
- **ctor** `setBoundsToWorldHeight_bufferGrid(initialOutputBounds_bufferGrid)`
- **ctor** `setBoundsToWorldHeight_bufferGrid(totalOutputBounds_bufferGrid)`
- **ctor** `setFluid(x_voxelGrid, sectionY, z_voxelGrid, this.materialCache.EMPTY_FLUID.fluidId, this.materialCache.EMPTY_FLUID.fluidLevel)`
- **ctor** `setState(position_voxelGrid.x, position_voxelGrid.y, position_voxelGrid.z, solidMaterial.holder)`
- **method** `void setSupport(@Nonnull GeneratedChunk chunk, int x, int y, int z, int blockId, int supportValue)`  
  _static_
- **ctor** `setSupportValue(section, x, y, z, supportValue)`
- **ctor** `setTint(x_voxelGrid, z_voxelGrid, 0)`
- **ctor** `setY(0)`
- **ctor** `setY(40)`
- **ctor** `size()`
- **ctor** `solid()`
- **ctor** `stack(CHUNK_BOUNDS_BUFFER_GRID)`
- **ctor** `stack(CHUNK_BOUNDS_BUFFER_GRID)`
- **ctor** `stack(dependentStageInputBounds_bufferGrid)`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `start()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **ctor** `stop()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **ctor** `takeSample(total_timeProbe)`
- **ctor** `thenRun(blockChunk::generateHeight)`
- **method** `new TimeInstrument(this.statsHeader)`
- **ctor** `toArray(instance.stages)`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `tracker()`
- **ctor** `tracker()`
- **method** `CompletableFuture<Void> transferBlockStates(@Nonnull ChunkRequest.Arguments arguments, @Nonnull GeneratedBlockStateChunk blockStateChunk, @Nonnull TimeInstrument.Probe transfer_timeProbe)`  
  _private_
- **method** `CompletableFuture<Void> transferEntities(@Nonnull ChunkRequest.Arguments arguments, @Nonnull GeneratedChunk generatedChunk, @Nonnull TimeInstrument.Probe transfer_timeProbe)`  
  _private_
- **method** `CompletableFuture<Void> transferEnvironments(@Nonnull ChunkRequest.Arguments arguments, @Nonnull GeneratedChunk generatedChunk, @Nonnull TimeInstrument.Probe transfer_timeProbe)`  
  _private_
- **method** `CompletableFuture<Void> transferMaterials(@Nonnull ChunkRequest.Arguments arguments, @Nonnull GeneratedChunk generatedChunk, @Nonnull TimeInstrument.Probe transfer_timeProbe)`  
  _private_
- **method** `CompletableFuture<Void> transferTints(@Nonnull ChunkRequest.Arguments arguments, @Nonnull GeneratedChunk generatedChunk, @Nonnull TimeInstrument.Probe transfer_timeProbe)`  
  _private_
- **method** `void updateTrackersForColumn(int stageIndex, @Nonnull NBufferBundle.Access.View access, @Nonnull Vector3i position_bufferGrid)`  
  _static_
- **method** `new Vector3d(size_bufferGrid)`
- **method** `new Vector3i(0, 0, 0)`
- **method** `new Vector3i()`
- **ctor** `while(position_voxelGrid.x < chunkBounds_voxelGrid.max.x)`
- **ctor** `while(position_voxelGrid.z < chunkBounds_voxelGrid.max.z)`
- **ctor** `while(position_voxelGrid.y < chunkBounds_voxelGrid.max.y)`
- **method** `Builder withBufferCapacity(double factor, double targetViewDistance, double targetPlayerCount)`  
  _public_
- **method** `Builder withConcurrentExecutor(@Nonnull ExecutorService executor, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **method** `Builder withMaterialCache(@Nonnull MaterialCache materialCache)`  
  _public_
- **method** `Builder withStats(@Nonnull String statsHeader, @Nonnull Set<Integer> statsCheckpoints)`  
  _public_

### class `Builder`

```java
static class Builder
```

#### Fields

- `Set<NBufferType> allBufferTypes`
- `return allBufferTypes`
- `List<Bounds3i> allOutputBounds`
- `Set<NBufferType> allUsedBufferTypes`
- `double bufferCapacityFactor`  
  _private_
- `ExecutorService concurrentExecutor`  
  _private_
- `Set<Integer>> dependencyMap`
- `return dependencyMap`
- `Bounds3i> dependentInputTypesAndBounds_bufferGrid`
- `NStage dependentStage`
- `NStage dependentStage`
- `int dependentStageIndex`
- `Bounds3i dependentStageInputBounds_bufferGrid`
- `double entireArea`
- `NBufferType ENTITY_OUTPUT_BUFFER_TYPE`  
  _final_
- `NParametrizedBufferType ENVIRONMENT_OUTPUT_BUFFER_TYPE`  
  _final_
- `double factoredArea`
- `double holeArea`
- `int i`
- `int i`
- `Bounds3i initialOutputBounds_bufferGrid`
- `NStagedChunkGenerator instance`
- `return instance`
- `int j`
- `Set<Integer>> laterToEalierStageMap`
- `NParametrizedBufferType MATERIAL_OUTPUT_BUFFER_TYPE`  
  _final_
- `MaterialCache materialCache`  
  _private_
- `Bounds3i out`
- `return out`
- `Bounds3i outputBounds`
- `NBufferType outputType`
- `List<NBufferType> outputTypes`
- `double ringArea`
- `Vector3i size`
- `NStage stage`
- `NStage stage`
- `NStage stage`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `int stageIndex`
- `List<NStage> stages`  
  _private_
- `List<Integer> stagesThatReadFromThis`
- `return stagesThatReadFromThis`
- `List<Integer> stagesThatReadFromThis`
- `Set<Integer> statsCheckpoints`  
  _private_
- `String statsHeader`  
  _private_
- `double targetPlayerCount`  
  _private_
- `double targetViewDistance`  
  _private_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `NParametrizedBufferType TINT_OUTPUT_BUFFER_TYPE`  
  _final_
- `Bounds3i totalDependentStageOutputBounds_bufferGrid`
- `Bounds3i totalOutputBounds_bufferGrid`
- `Bounds3i[] totalOutputBounds_bufferGrid`
- `return totalOutputBounds_bufferGrid`
- `double totalPlayersArea`
- `Bounds3i totalThisStageOutputBounds_bufferGrid`
- `double totalVolume`
- `double viewDistance_bufferGrid`
- `WorkerIndexer workerIndexer`  
  _private_

#### Methods / Constructors

- **ctor** `add(stage)`
- **ctor** `add(totalThisStageOutputBounds_bufferGrid)`
- **method** `Builder appendStage(@Nonnull NStage stage)`  
  _public_
- **method** `new Bounds3i(Vector3i.ZERO, Vector3i.ALL_ONES)`
- **method** `new Bounds3i()`
- **method** `NStagedChunkGenerator build()`  
  _public_
- **method** `public Builder()`
- **method** `return calculateCapacityFromBounds(outputBounds, this.bufferCapacityFactor, this.targetViewDistance, this.targetPlayerCount)`
- **method** `int calculateCapacityFromBounds(@Nonnull Bounds3i bounds, double factor, double viewDistance_voxelGrid, double playerCount)`  
  _static_
- **ctor** `clone()`
- **ctor** `contains(bufferType)`
- **ctor** `createListOfAllBufferTypes()`
- **method** `Set<NBufferType> createListOfAllBufferTypes()`  
  _private_
- **ctor** `createStageDependencyMap()`
- **method** `Set<Integer>> createStageDependencyMap()`
- **method** `List<Integer> createStagesThatReadFrom(int stageIndex)`  
  _private_
- **ctor** `createStagesThatReadFrom(stageIndex)`
- **ctor** `createTotalOutputBoundsArray(laterToEalierStageMap)`
- **method** `Bounds3i[] createTotalOutputBoundsArray(@Nonnull Map<Integer, Set<Integer>> stageDependencyMap)`  
  _private_
- **method** `void createTotalOutputBoundsForStage(int stageIndex, @Nonnull Map<Integer, Set<Integer>> stageDependencyMap, @Nonnull Bounds3i[] totalOutputBoundsPerStage_bufferGrid)`  
  _private_
- **ctor** `createTotalOutputBoundsForStage(stageIndex, stageDependencyMap, totalOutputBounds_bufferGrid)`
- **ctor** `encompass(bounds)`
- **ctor** `for(NBufferType bufferType : allUsedBufferTypes)`
- **ctor** `for(int i = 0; i < outputTypes.size()`
- **ctor** `for(int j = 0; j < this.stages.size()`
- **ctor** `for(stageIndex = 0; stageIndex < this.stages.size()`
- **ctor** `for(stageIndex = 0; stageIndex < this.stages.size()`
- **ctor** `for(Integer dependentStage : stagesThatReadFromThis)`
- **ctor** `for(int i = 1; i < allOutputBounds.size()`
- **ctor** `for(int stageIndex = 0; stageIndex < this.stages.size()`
- **ctor** `get(stageIndex)`
- **ctor** `get(i)`
- **ctor** `get(j)`
- **ctor** `get(stageIndex)`
- **ctor** `get(dependentStageIndex)`
- **ctor** `get(thisStageOutputTypes)`
- **ctor** `get(stageIndex)`
- **method** `Bounds3i getEncompassingBounds(@Nonnull Collection<Bounds3i> set)`  
  _static_
- **ctor** `getInputTypesAndBounds_bufferGrid()`
- **ctor** `getOutputTypes()`
- **ctor** `getSize()`
- **ctor** `if(stageIndex >= stagesOutputBounds.length)`
- **ctor** `if(size.x == 1 && size.z == 1)`
- **ctor** `if(size.x > viewDistance_bufferGrid || size.z > viewDistance_bufferGrid)`
- **ctor** `if(dependentStageInputBounds_bufferGrid == null)`
- **method** `boolean isGeneratorOutputBufferType(@Nonnull NBufferType bufferType)`  
  _private_
- **method** `new NBufferBundle()`
- **method** `new NBufferType("EntityResult", -5, NEntityBuffer.class, NEntityBuffer::new)`
- **method** `new NStagedChunkGenerator()`
- **method** `int resolveBufferCapacity(@Nonnull NBufferType bufferType, @Nonnull Bounds3i[] stagesOutputBounds)`  
  _private_
- **ctor** `setBoundsToWorldHeight_bufferGrid(initialOutputBounds_bufferGrid)`
- **ctor** `setBoundsToWorldHeight_bufferGrid(totalOutputBounds_bufferGrid)`
- **ctor** `stack(dependentStageInputBounds_bufferGrid)`
- **method** `new TimeInstrument(this.statsHeader)`
- **ctor** `toArray(instance.stages)`
- **method** `Builder withBufferCapacity(double factor, double targetViewDistance, double targetPlayerCount)`  
  _public_
- **method** `Builder withConcurrentExecutor(@Nonnull ExecutorService executor, @Nonnull WorkerIndexer workerIndexer)`  
  _public_
- **method** `Builder withMaterialCache(@Nonnull MaterialCache materialCache)`  
  _public_
- **method** `Builder withStats(@Nonnull String statsHeader, @Nonnull Set<Integer> statsCheckpoints)`  
  _public_

