# server/worldgen/loader/container/LayerContainerJsonLoader$StaticLayerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/LayerContainerJsonLoader$StaticLayerJsonLoader.java`

## Types

### class `StaticLayerJsonLoader`

```java
public class StaticLayerJsonLoader extends JsonLoader<SeedStringResource, LayerContainer.StaticLayer> /* */
```

#### Fields

- `JsonArray array`
- `IDoubleRange array`
- `IDoubleRange array`
- `LayerContainer.StaticLayerEntry[] entries`
- `return entries`
- `int environment`
- `return environment`
- `String environmentId`
- `int i`
- `NoiseProperty maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty minNoise`
- `NoiseProperty minNoise`
- `return minNoise`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new Error("Unknown type for static Layer")`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `new IllegalArgumentException("Could not find minimum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find maximum of static layer entry.")`
- **method** `LayerContainer.StaticLayer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `LayerContainer.StaticLayerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `LayerContainer.StaticLayerEntry[] loadEntries()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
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
- **method** `public StaticLayerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### class `StaticLayerEntryJsonLoader`

```java
static class StaticLayerEntryJsonLoader extends LayerContainerJsonLoader.LayerEntryJsonLoader<LayerContainer.StaticLayerEntry>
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

