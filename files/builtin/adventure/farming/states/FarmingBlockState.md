# builtin/adventure/farming/states/FarmingBlockState.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/states/FarmingBlockState.java`

## Types

### class `FarmingBlockState`

```java
public class FarmingBlockState implements Component<ChunkStore> /* */
```

#### Fields

- `String baseCrop`  
  _public_
- `BuilderCodec<FarmingBlockState> CODEC`  
  _static_
- `int currentFarmingStageIndex`  
  _public_
- `String currentFarmingStageSetName`  
  _public_
- `int DEFAULT`  
  _final_
- `double lastGrowthMultiplier`  
  _public_
- `boolean loaded`  
  _public_
- `int NONE`  
  _final_
- `int ON_LOADING`  
  _final_
- `int ON_UNLOADING`  
  _final_
- `int REFRESH_ALL_FLAG`  
  _final_
- `int RETROACTIVE_FLAG`  
  _final_
- `float spreadRate`  
  _public_
- `Instant[] stageCompletionTimes`  
  _public_
- `String stageSetAfterHarvest`  
  _public_
- `Instant stageStart`  
  _public_
- `return this`
- `int UNLOADING_FLAG`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `int getCurrentFarmingStageIndex()`  
  _public_
- **method** `String getCurrentFarmingStageSetName()`  
  _public_
- **method** `float getSpreadRate()`  
  _public_
- **method** `String getStageSetAfterHarvest()`  
  _public_
- **method** `void setCurrentFarmingStageIndex(int currentFarmingStageIndex)`  
  _public_
- **method** `void setCurrentFarmingStageSetName(String currentFarmingStageSetName)`  
  _public_
- **method** `void setSpreadRate(float spreadRate)`  
  _public_
- **method** `void setStageSetAfterHarvest(String stageSetAfterHarvest)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `RefreshFlags`

```java
static class RefreshFlags
```

#### Fields

- `int DEFAULT`  
  _final_
- `int NONE`  
  _final_
- `int ON_LOADING`  
  _final_
- `int ON_UNLOADING`  
  _final_
- `int REFRESH_ALL_FLAG`  
  _final_
- `int RETROACTIVE_FLAG`  
  _final_
- `int UNLOADING_FLAG`  
  _final_

