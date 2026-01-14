# builtin/adventure/farming/states/FarmingBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/states/FarmingBlock.java`

## Types

### class `FarmingBlock`

```java
public class FarmingBlock implements Component<ChunkStore>
```

#### Fields

- `BuilderCodec<FarmingBlock> CODEC`  
  _final_
- `String currentStageSet`  
  _private_
- `String DEFAULT_STAGE_SET`  
  _final_
- `int executions`  
  _private_
- `int generation`  
  _private_
- `float growthProgress`  
  _private_
- `Instant lastTickGameTime`  
  _private_
- `String previousBlockType`  
  _private_
- `float spreadRate`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `public FarmingBlock(String currentStageSet, float growthProgress, Instant lastTickGameTime, int generation, String previousBlockType, float spreadRate, int executions)`
- **method** `new FarmingBlock(this.currentStageSet, this.growthProgress, this.lastTickGameTime, this.generation, this.previousBlockType, this.spreadRate, this.executions)`
- **method** `public FarmingBlock()`
- **method** `FarmingBlock> getComponentType()`
- **method** `String getCurrentStageSet()`  
  _public_
- **method** `int getExecutions()`  
  _public_
- **ctor** `getFarmingBlockComponentType()`
- **method** `int getGeneration()`  
  _public_
- **method** `float getGrowthProgress()`  
  _public_
- **method** `Instant getLastTickGameTime()`  
  _public_
- **method** `String getPreviousBlockType()`  
  _public_
- **method** `float getSpreadRate()`  
  _public_
- **method** `void setCurrentStageSet(String currentStageSet)`  
  _public_
- **method** `void setExecutions(int executions)`  
  _public_
- **method** `void setGeneration(int generation)`  
  _public_
- **method** `void setGrowthProgress(float growthProgress)`  
  _public_
- **method** `void setLastTickGameTime(Instant lastTickGameTime)`  
  _public_
- **method** `void setPreviousBlockType(String previousBlockType)`  
  _public_
- **method** `void setSpreadRate(float spreadRate)`  
  _public_
- **method** `String toString()`  
  _public_

