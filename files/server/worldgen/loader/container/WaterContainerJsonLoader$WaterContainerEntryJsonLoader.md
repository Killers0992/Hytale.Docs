# server/worldgen/loader/container/WaterContainerJsonLoader$WaterContainerEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/WaterContainerJsonLoader$WaterContainerEntryJsonLoader.java`

## Types

### class `WaterContainerEntryJsonLoader`

```java
class WaterContainerEntryJsonLoader extends JsonLoader<SeedStringResource, WaterContainer.Entry> /* */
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

