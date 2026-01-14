# server/worldgen/loader/container/LayerContainerJsonLoader$DynamicLayerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/LayerContainerJsonLoader$DynamicLayerJsonLoader.java`

## Types

### class `DynamicLayerJsonLoader`

```java
public class DynamicLayerJsonLoader extends JsonLoader<SeedStringResource, LayerContainer.DynamicLayer> /* */
```

#### Fields

- `JsonArray array`
- `DoubleRange.Constant constant`
- `LayerContainer.DynamicLayerEntry[] entries`
- `return entries`
- `int environment`
- `return environment`
- `String environmentId`
- `int i`
- `IDoubleRange iDoubleRange`
- `NoiseProperty offsetNoise`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **method** `new DoubleRangeNoiseSupplier(iDoubleRange, offsetNoise)`
- **method** `public DynamicLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public DynamicLayerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `new Error("Unknown type for dynamic Layer")`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `LayerContainer.DynamicLayer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `LayerContainer.DynamicLayerEntry load()`  
  _public_
- **method** `LayerContainer.DynamicLayerEntry[] loadEntries()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadOffset()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`

### class `DynamicLayerEntryJsonLoader`

```java
static class DynamicLayerEntryJsonLoader extends LayerContainerJsonLoader.LayerEntryJsonLoader<LayerContainer.DynamicLayerEntry>
```

#### Methods / Constructors

- **method** `public DynamicLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `LayerContainer.DynamicLayerEntry load()`  
  _public_
- **ctor** `super(seed, dataFolder, json)`

