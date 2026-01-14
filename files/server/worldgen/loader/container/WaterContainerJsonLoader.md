# server/worldgen/loader/container/WaterContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/WaterContainerJsonLoader.java`

## Types

### class `WaterContainerJsonLoader`

```java
public class WaterContainerJsonLoader extends JsonLoader<SeedStringResource, WaterContainer> /* */
```

#### Fields

- `JsonArray arr`
- `IDoubleRange array`
- `IDoubleRange array`
- `IDoubleRange array`
- `IDoubleRange array`
- `String blockString`
- `String blockString`
- `String blockTypeKey`
- `String blockTypeKey`
- `DefaultCoordinateCondition defaultCoordinateCondition`
- `WaterContainer.Entry[] entries`
- `return entries`
- `String ERROR_ENTRY_FLUID_BLOCK`  
  _final_
- `String ERROR_ENTRY_FLUID_TYPE`  
  _final_
- `String ERROR_ENTRY_NO_BLOCK`  
  _final_
- `String ERROR_ENTRY_NO_FLUID`  
  _final_
- `String ERROR_ENTRY_NO_MAX`  
  _final_
- `String fluidString`
- `String fluidString`
- `DoubleRangeNoiseSupplier height`
- `DoubleRangeNoiseSupplier height`
- `NoiseProperty heightmapNoise`
- `NoiseProperty heightmapNoise`
- `int i`
- `ICoordinateCondition iCoordinateCondition`
- `return iCoordinateCondition`
- `int index`
- `int index`
- `int index`
- `int index`
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_BLOCK`  
  _final_
- `String KEY_ENTRY_FLUID`  
  _final_
- `String KEY_ENTRY_MAX`  
  _final_
- `String KEY_ENTRY_MAX_NOISE`  
  _final_
- `String KEY_ENTRY_MIN`  
  _final_
- `String KEY_ENTRY_MIN_NOISE`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_
- `NoiseProperty maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty minNoise`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Error e)`
- **method** `new DoubleRangeNoiseSupplier(array, heightmapNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, heightmapNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new Error("Failed to load water container.", e)`
- **ctor** `for(int i = 0; i < arr.size()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(blockTypeKey)`
- **ctor** `getIndex(fluidString)`
- **ctor** `getIndex(fluidString)`
- **ctor** `getIndex(blockTypeKey)`
- **method** `new IllegalArgumentException("Could not find fluid information. Keyword: Fluid")`
- **method** `new IllegalArgumentException("Could not find maximum of water container entry.")`
- **method** `WaterContainer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `WaterContainer.Entry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `WaterContainer.Entry[] loadEntries()`  
  _private_
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _private_
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _private_
- **ctor** `loadNoise("MinNoise")`
- **ctor** `loadNoise("MaxNoise")`
- **method** `NoiseProperty loadNoise(String key)`  
  _private_
- **method** `ICoordinateCondition loadNoiseMask()`  
  _private_
- **method** `public WaterContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public WaterContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ENTRY_FLUID_BLOCK`  
  _final_
- `String ERROR_ENTRY_FLUID_TYPE`  
  _final_
- `String ERROR_ENTRY_NO_BLOCK`  
  _final_
- `String ERROR_ENTRY_NO_FLUID`  
  _final_
- `String ERROR_ENTRY_NO_MAX`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_BLOCK`  
  _final_
- `String KEY_ENTRY_FLUID`  
  _final_
- `String KEY_ENTRY_MAX`  
  _final_
- `String KEY_ENTRY_MAX_NOISE`  
  _final_
- `String KEY_ENTRY_MIN`  
  _final_
- `String KEY_ENTRY_MIN_NOISE`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_

### class `WaterContainerEntryJsonLoader`

```java
static class WaterContainerEntryJsonLoader extends JsonLoader<SeedStringResource, WaterContainer.Entry>
```

#### Fields

- `IDoubleRange array`
- `IDoubleRange array`
- `String blockString`
- `String blockTypeKey`
- `DefaultCoordinateCondition defaultCoordinateCondition`
- `String fluidString`
- `ICoordinateCondition iCoordinateCondition`
- `return iCoordinateCondition`
- `int index`
- `int index`
- `NoiseProperty maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty minNoise`

#### Methods / Constructors

- **ctor** `catch(Error e)`
- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new Error("Failed to load water container.", e)`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(fluidString)`
- **ctor** `getIndex(blockTypeKey)`
- **method** `new IllegalArgumentException("Could not find fluid information. Keyword: Fluid")`
- **method** `new IllegalArgumentException("Could not find maximum of water container entry.")`
- **method** `WaterContainer.Entry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _private_
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _private_
- **ctor** `loadNoise("MinNoise")`
- **ctor** `loadNoise("MaxNoise")`
- **method** `NoiseProperty loadNoise(String key)`  
  _private_
- **method** `ICoordinateCondition loadNoiseMask()`  
  _private_
- **method** `public WaterContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

