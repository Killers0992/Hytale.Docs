# server/core/asset/type/blocktype/config/farming/FarmingData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/farming/FarmingData.java`

## Types

### class `FarmingData`

```java
public class FarmingData
```

#### Fields

- `Codec<FarmingData> CODEC`  
  _static_
- `BuilderCodec<SoilConfig> CODEC`  
  _final_
- `String[] growthModifiers`  
  _protected_
- `Rangef lifetime`  
  _protected_
- `SoilConfig soilConfig`  
  _protected_
- `FarmingStageData[]> stages`
- `String stageSetAfterHarvest`  
  _protected_
- `String startingStageSet`  
  _protected_
- `String targetBlock`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `String[] getGrowthModifiers()`  
  _public_
- **method** `Rangef getLifetime()`  
  _public_
- **method** `SoilConfig getSoilConfig()`  
  _public_
- **method** `FarmingStageData[]> getStages()`
- **method** `String getStageSetAfterHarvest()`  
  _public_
- **method** `String getStartingStageSet()`  
  _public_
- **method** `String getTargetBlock()`  
  _public_
- **method** `new IllegalArgumentException("Invalid StartingStageSet " + farmingData.startingStageSet)`
- **method** `new IllegalArgumentException("Invalid StageSetAfterHarvest " + farmingData.startingStageSet)`
- **method** `String toString()`  
  _public_

### class `SoilConfig`

```java
static class SoilConfig
```

#### Fields

- `BuilderCodec<SoilConfig> CODEC`  
  _final_
- `Rangef lifetime`  
  _protected_
- `String targetBlock`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Rangef getLifetime()`  
  _public_
- **method** `String getTargetBlock()`  
  _public_

