# server/worldgen/loader/container/LayerContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/LayerContainerJsonLoader.java`

## Types

### class `LayerContainerJsonLoader`

```java
public class LayerContainerJsonLoader extends JsonLoader<SeedStringResource, LayerContainer> /* */
```

#### Fields

- `JsonArray array`
- `JsonArray array`
- `JsonArray array`
- `JsonArray array`
- `IDoubleRange array`
- `IDoubleRange array`
- `IDoubleRange array`
- `IDoubleRange array`
- `String blockName`
- `DoubleRange.Constant constant`
- `LayerContainer.DynamicLayerEntry[] entries`
- `return entries`
- `LayerContainer.StaticLayerEntry[] entries`
- `return entries`
- `int environment`
- `return environment`
- `int environment`
- `return environment`
- `int environment`
- `return environment`
- `String environmentId`
- `String environmentId`
- `String environmentId`
- `String ERROR_DEFAULT_INVALID`  
  _final_
- `String ERROR_FAIL_DYNAMIC_ENTRY`  
  _final_
- `String ERROR_FAIL_DYNAMIC_LAYER`  
  _final_
- `String ERROR_FAIL_STATIC_ENTRY`  
  _final_
- `String ERROR_FAIL_STATIC_LAYER`  
  _final_
- `String ERROR_NO_BLOCKS`  
  _final_
- `String ERROR_NO_DEFAULT`  
  _final_
- `String ERROR_STATIC_NO_MAX`  
  _final_
- `String ERROR_STATIC_NO_MIN`  
  _final_
- `String ERROR_UNKOWN_DYNAMIC`  
  _final_
- `String ERROR_UNKOWN_STATIC`  
  _final_
- `int i`
- `int i`
- `int i`
- `int i`
- `IDoubleRange iDoubleRange`
- `int index`
- `return index`
- `String KEY_DEFAULT`  
  _final_
- `String KEY_DYNAMIC`  
  _final_
- `String KEY_ENTRY_BLOCKS`  
  _final_
- `String KEY_ENTRY_DYNAMIC_OFFSET`  
  _final_
- `String KEY_ENTRY_DYNAMIC_OFFSET_NOISE`  
  _final_
- `String KEY_ENTRY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_
- `String KEY_ENTRY_STATIC_MAX`  
  _final_
- `String KEY_ENTRY_STATIC_MAX_NOISE`  
  _final_
- `String KEY_ENTRY_STATIC_MIN`  
  _final_
- `String KEY_ENTRY_STATIC_MIN_NOISE`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_STATIC`  
  _final_
- `LayerContainer.StaticLayer[] layers`
- `return layers`
- `LayerContainer.DynamicLayer[] layers`
- `return layers`
- `NoiseProperty maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty maxNoise`
- `NoiseProperty minNoise`
- `NoiseProperty minNoise`
- `return minNoise`
- `NoiseProperty minNoise`
- `NoiseProperty minNoise`
- `return minNoise`
- `NoiseProperty offsetNoise`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **method** `new DoubleRangeNoiseSupplier(iDoubleRange, offsetNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `public DynamicLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public DynamicLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public DynamicLayerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `new Error("Unknown type for dynamic Layer")`
- **method** `new Error("Unknown type for static Layer")`
- **ctor** `for(int i = 0; i < layers.length; i++)`
- **ctor** `for(int i = 0; i < layers.length; i++)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(blockName)`
- **ctor** `getIndex(environmentId)`
- **ctor** `getIndex(environmentId)`
- **ctor** `getIndex(environmentId)`
- **method** `new IllegalArgumentException("Could not find default material. Keyword: Default")`
- **method** `new IllegalArgumentException("Could not find minimum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find maximum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find minimum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find maximum of static layer entry.")`
- **method** `public LayerContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public LayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `LayerContainer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `LayerContainer.DynamicLayer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `LayerContainer.DynamicLayerEntry load()`  
  _public_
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
- **ctor** `load()`
- **method** `LayerContainer.StaticLayerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `NoiseBlockArray loadBlocks()`  
  _protected_
- **method** `int loadDefault()`  
  _protected_
- **method** `int loadDefaultEnvironment()`  
  _protected_
- **method** `LayerContainer.DynamicLayer[] loadDynamicLayers()`  
  _protected_
- **method** `LayerContainer.DynamicLayerEntry[] loadEntries()`  
  _protected_
- **method** `LayerContainer.StaticLayerEntry[] loadEntries()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _protected_
- **ctor** `loadMaxNoise()`
- **method** `NoiseProperty loadMaxNoise()`  
  _protected_
- **method** `NoiseProperty loadMaxNoise()`  
  _protected_
- **ctor** `loadMaxNoise()`
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _protected_
- **ctor** `loadMinNoise()`
- **method** `NoiseProperty loadMinNoise()`  
  _protected_
- **ctor** `loadMinNoise()`
- **method** `NoiseProperty loadMinNoise()`  
  _protected_
- **method** `IDoubleCoordinateSupplier loadOffset()`  
  _protected_
- **method** `LayerContainer.StaticLayer[] loadStaticLayers()`  
  _protected_
- **method** `public StaticLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public StaticLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public StaticLayerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `super(seed, dataFolder, json)`

### class `LayerEntryJsonLoader`

```java
abstract class LayerEntryJsonLoader extends LayerContainer.LayerEntry> /* */ extends JsonLoader<SeedStringResource, T> /* */
```

#### Methods / Constructors

- **method** `public LayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `load()`
- **ctor** `load()`
- **method** `NoiseBlockArray loadBlocks()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_

### class `DynamicLayerJsonLoader`

```java
static class DynamicLayerJsonLoader extends JsonLoader<SeedStringResource, LayerContainer.DynamicLayer> /* */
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
- **ctor** `super(seed, dataFolder, json)`

### class `DynamicLayerEntryJsonLoader`

```java
static class DynamicLayerEntryJsonLoader extends LayerEntryJsonLoader<LayerContainer.DynamicLayerEntry>
```

#### Methods / Constructors

- **method** `public DynamicLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `LayerContainer.DynamicLayerEntry load()`  
  _public_
- **ctor** `super(seed, dataFolder, json)`

### class `StaticLayerJsonLoader`

```java
static class StaticLayerJsonLoader extends JsonLoader<SeedStringResource, LayerContainer.StaticLayer>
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

### class `StaticLayerEntryJsonLoader`

```java
static class StaticLayerEntryJsonLoader extends LayerEntryJsonLoader<LayerContainer.StaticLayerEntry>
```

#### Fields

- `IDoubleRange array`
- `IDoubleRange array`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `NoiseProperty maxNoise`
- `NoiseProperty minNoise`
- `NoiseProperty minNoise`
- `return minNoise`

#### Methods / Constructors

- **method** `new DoubleRangeNoiseSupplier(array, minNoise)`
- **method** `new DoubleRangeNoiseSupplier(array, maxNoise)`
- **method** `new IllegalArgumentException("Could not find minimum of static layer entry.")`
- **method** `new IllegalArgumentException("Could not find maximum of static layer entry.")`
- **ctor** `load()`
- **method** `LayerContainer.StaticLayerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IDoubleCoordinateSupplier loadMax()`  
  _protected_
- **method** `NoiseProperty loadMaxNoise()`  
  _protected_
- **ctor** `loadMaxNoise()`
- **method** `IDoubleCoordinateSupplier loadMin()`  
  _protected_
- **ctor** `loadMinNoise()`
- **method** `NoiseProperty loadMinNoise()`  
  _protected_
- **method** `public StaticLayerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_DEFAULT_INVALID`  
  _final_
- `String ERROR_FAIL_DYNAMIC_ENTRY`  
  _final_
- `String ERROR_FAIL_DYNAMIC_LAYER`  
  _final_
- `String ERROR_FAIL_STATIC_ENTRY`  
  _final_
- `String ERROR_FAIL_STATIC_LAYER`  
  _final_
- `String ERROR_NO_BLOCKS`  
  _final_
- `String ERROR_NO_DEFAULT`  
  _final_
- `String ERROR_STATIC_NO_MAX`  
  _final_
- `String ERROR_STATIC_NO_MIN`  
  _final_
- `String ERROR_UNKOWN_DYNAMIC`  
  _final_
- `String ERROR_UNKOWN_STATIC`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_DYNAMIC`  
  _final_
- `String KEY_ENTRY_BLOCKS`  
  _final_
- `String KEY_ENTRY_DYNAMIC_OFFSET`  
  _final_
- `String KEY_ENTRY_DYNAMIC_OFFSET_NOISE`  
  _final_
- `String KEY_ENTRY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_
- `String KEY_ENTRY_STATIC_MAX`  
  _final_
- `String KEY_ENTRY_STATIC_MAX_NOISE`  
  _final_
- `String KEY_ENTRY_STATIC_MIN`  
  _final_
- `String KEY_ENTRY_STATIC_MIN_NOISE`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_STATIC`  
  _final_

