# builtin/adventure/farming/config/stages/spread/SpreadFarmingStageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/stages/spread/SpreadFarmingStageData.java`

## Types

### class `SpreadFarmingStageData`

```java
public class SpreadFarmingStageData extends FarmingStageData /* */
```

#### Fields

- `BuilderCodec<SpreadFarmingStageData> CODEC`  
  _static_
- `float decayRate`
- `int executed`
- `int executed`
- `IntRange executions`  
  _protected_
- `float executions`
- `double executions`
- `FarmingBlock farming`
- `FarmingBlock farming`
- `int i`
- `ChunkSection section`
- `ChunkSection section`
- `IntRange spreadDecayPercent`  
  _protected_
- `SpreadGrowthBehaviour spreadGrowthBehaviour`
- `SpreadGrowthBehaviour[] spreadGrowthBehaviours`  
  _protected_
- `float spreadRate`
- `float spreadRate`
- `return true`
- `int worldX`
- `int worldX`
- `int worldY`
- `int worldY`
- `int worldZ`
- `int worldZ`

#### Methods / Constructors

- **method** `void apply(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, @Nullable FarmingStageData previousStage)`  
  _public_
- **ctor** `apply(commandBuffer, sectionRef, blockRef, x, y, z, previousStage)`
- **ctor** `build()`
- **ctor** `execute(commandBuffer, sectionRef, blockRef, worldX, worldY, worldZ, spreadRate - decayRate)`
- **ctor** `for(int i = 0; i < this.spreadGrowthBehaviours.length; i++)`
- **method** `IntRange getExecutions()`  
  _public_
- **ctor** `getExecutions()`
- **ctor** `getExecutions()`
- **method** `IntRange getSpreadDecayPercent()`  
  _public_
- **method** `SpreadGrowthBehaviour[] getSpreadGrowthBehaviours()`  
  _public_
- **ctor** `getSpreadRate()`
- **ctor** `getSpreadRate()`
- **ctor** `if(spreadRate <= 0.0F || executed >= executions)`
- **method** `boolean implementsShouldStop()`  
  _public_
- **method** `void remove(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _public_
- **ctor** `remove(commandBuffer, sectionRef, blockRef, x, y, z)`
- **ctor** `return(spreadRate <= 0.0F || executed >= executions)`
- **ctor** `setExecutions(executed)`
- **method** `boolean shouldStop(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

