# server/worldgen/loader/container/LayerContainerJsonLoader$StaticLayerJsonLoader$StaticLayerEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/LayerContainerJsonLoader$StaticLayerJsonLoader$StaticLayerEntryJsonLoader.java`

## Types

### class `StaticLayerEntryJsonLoader`

```java
public class StaticLayerEntryJsonLoader extends LayerContainerJsonLoader.LayerEntryJsonLoader<LayerContainer.StaticLayerEntry> /* */
```

#### Fields

- `IDoubleRange array`
- `IDoubleRange array`
- `NoiseProperty maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty minNoise`
- `NoiseProperty minNoise`
- `return minNoise`

#### Methods / Constructors

- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new IllegalArgumentException("Could not find minimum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find maximum of static layer entry.")`
- **method** `LayerContainer.StaticLayerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _protected_
- **ctor** `loadMaxNoise()`
- **method** `NoiseProperty loadMaxNoise()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _protected_
- **ctor** `loadMinNoise()`
- **method** `NoiseProperty loadMinNoise()`  
  _protected_
- **method** `public StaticLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

