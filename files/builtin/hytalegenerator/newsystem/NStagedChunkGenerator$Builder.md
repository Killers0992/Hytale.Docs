# builtin/hytalegenerator/newsystem/NStagedChunkGenerator$Builder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/NStagedChunkGenerator$Builder.java`

## Types

### class `Builder`

```java
public class Builder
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

