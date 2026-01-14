# server/spawning/assets/spawns/config/NPCSpawn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/assets/spawns/config/NPCSpawn.java`

## Types

### class `NPCSpawn`

```java
abstract class NPCSpawn
```

#### Fields

- `double[] array`
- `return array`
- `BuilderCodec<NPCSpawn> BASE_CODEC`  
  _final_
- `BuilderCodec<DespawnParameters> CODEC`  
  _final_
- `AssetExtraInfo.Data data`  
  _protected_
- `double[] dayTimeRange`
- `double[] dayTimeRange`  
  _protected_
- `double[] dayTimeRange`  
  _protected_
- `double[] DEFAULT_DAY_TIME_RANGE`  
  _final_
- `int[] DEFAULT_MOON_PHASE_RANGE`  
  _final_
- `DespawnParameters despawnParameters`
- `DespawnParameters despawnParameters`  
  _protected_
- `IntSet environmentIds`  
  _protected_
- `Environment> environments`
- `String[] environments`  
  _protected_
- `IntOpenHashSet environmentSet`
- `double[] FULL_LIGHT_RANGE`  
  _final_
- `return FULL_LIGHT_RANGE`
- `float HOURS_PER_DAY`  
  _final_
- `int i`
- `String id`  
  _protected_
- `int index`
- `double[]> lightTypeMap`
- `int[] moonPhaseRange`
- `int[] moonPhaseRange`  
  _protected_
- `int[] moonPhaseRange`  
  _protected_
- `RoleSpawnParameters[] npcs`  
  _protected_
- `boolean scaleDayTimeRange`  
  _protected_
- `double value`

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `afterDecode(spawn -> { if (spawn.environments == null || spawn.environments.length == 0)`
- **ctor** `build()`
- **ctor** `build()`
- **method** `public DespawnParameters(double[] dayTimeRange, int[] moonPhaseRange)`
- **method** `protected DespawnParameters()`
- **ctor** `fail("DayTimeRange values must be >=0")`
- **ctor** `fail("MoonPhaseRange values must be >=0")`
- **ctor** `fail("Despawn DayTimeRange values must be >=0")`
- **ctor** `fail("Despawn MoonPhaseRange values must be >=0")`
- **ctor** `for(String environment : spawn.environments)`
- **ctor** `for(int i = 0; i < lightRange.length; i++)`
- **ctor** `get(lightType)`
- **ctor** `getAssetMap()`
- **ctor** `getDayTimeRange()`
- **ctor** `getDayTimeRange()`
- **method** `double[] getDayTimeRange()`  
  _public_
- **method** `double[] getDayTimeRange()`  
  _public_
- **ctor** `getDespawnParameters()`
- **method** `DespawnParameters getDespawnParameters()`  
  _public_
- **method** `IntSet getEnvironmentIds()`  
  _public_
- **method** `String[] getEnvironments()`  
  _public_
- **method** `String getId()`  
  _abstract_
- **ctor** `getIndex(environment)`
- **method** `double[] getLightRange(LightType lightType)`  
  _public_
- **ctor** `getMoonPhaseRange()`
- **ctor** `getMoonPhaseRange()`
- **method** `int[] getMoonPhaseRange()`  
  _public_
- **method** `int[] getMoonPhaseRange()`  
  _public_
- **method** `RoleSpawnParameters[] getNPCs()`  
  _public_
- **ctor** `if(despawnParameters != null)`
- **ctor** `if(value < 0.0D || value > 100.0D)`
- **ctor** `if(i > 0 && value < lightRange[i - 1])`
- **method** `new IntOpenHashSet()`
- **method** `boolean isScaleDayTimeRange()`  
  _public_
- **method** `public NPCSpawn(String id, RoleSpawnParameters[] npcs, DespawnParameters despawnParameters, String[] environments, IntSet environmentIds, double[] dayTimeRange, int[] moonPhaseRange, Map<LightType, double[]> lightTypeMap, boolean scaleDayTimeRange)`
- **method** `protected NPCSpawn(String id)`
- **method** `protected NPCSpawn()`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `trim()`
- **method** `void validateLightRange(@Nonnull ValidationResults results, String parameter, @Nonnull double[] lightRange)`  
  _static_

### class `DespawnParameters`

```java
static class DespawnParameters
```

#### Fields

- `BuilderCodec<DespawnParameters> CODEC`  
  _final_
- `double[] dayTimeRange`  
  _protected_
- `int[] moonPhaseRange`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public DespawnParameters(double[] dayTimeRange, int[] moonPhaseRange)`
- **method** `protected DespawnParameters()`
- **method** `double[] getDayTimeRange()`  
  _public_
- **method** `int[] getMoonPhaseRange()`  
  _public_
- **method** `String toString()`  
  _public_

