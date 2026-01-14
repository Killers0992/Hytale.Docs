# server/worldgen/loader/container/EnvironmentContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/EnvironmentContainerJsonLoader.java`

## Types

### class `EnvironmentContainerJsonLoader`

```java
public class EnvironmentContainerJsonLoader extends JsonLoader<SeedStringResource, EnvironmentContainer> /* */
```

#### Fields

- `JsonArray arr`
- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `IWeightedMap<Integer> colorMapping`
- `IWeightedMap<Integer> colorMapping`
- `JsonElement colorsElement`
- `JsonElement element`
- `EnvironmentContainer.EnvironmentContainerEntry[] entries`
- `return entries`
- `String ERROR_LOADING_ENTRY`  
  _final_
- `String ERROR_NAMES_NOT_FOUND`  
  _final_
- `String ERROR_NO_VALUE_NOISE`  
  _final_
- `String ERROR_WEIGHT_SIZE`  
  _final_
- `int i`
- `int i`
- `int index`
- `int index`
- `int index`
- `int index`
- `String key`
- `String key`
- `String key`
- `String key`
- `String KEY_DEFAULT`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE`  
  _final_
- `String KEY_NAMES`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `JsonArray names`
- `String SEED_INDEX_SUFFIX`  
  _final_
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(Throwable e)`
- **method** `public DefaultEnvironmentContainerEntryLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public EnvironmentContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public EnvironmentContainerJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `for(int i = 0; i < arr.size()`
- **ctor** `for(int i = 0; i < names.size()`
- **ctor** `get("Default")`
- **ctor** `get("Names")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **method** `new IllegalArgumentException("Could not find names. Keyword: Names")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `EnvironmentContainer load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `EnvironmentContainer.EnvironmentContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `EnvironmentContainer.DefaultEnvironmentContainerEntry load()`  
  _public_
- **method** `EnvironmentContainer.DefaultEnvironmentContainerEntry loadDefault()`  
  _protected_
- **method** `EnvironmentContainer.EnvironmentContainerEntry[] loadEntries()`  
  _protected_
- **ctor** `loadIdMapping()`
- **method** `IWeightedMap<Integer> loadIdMapping()`  
  _protected_
- **ctor** `loadIdMapping()`
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `super(seed, dataFolder, json)`

### class `EnvironmentContainerEntryJsonLoader`

```java
static class EnvironmentContainerEntryJsonLoader extends JsonLoader<SeedStringResource, EnvironmentContainer.EnvironmentContainerEntry> /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `IWeightedMap<Integer> colorMapping`
- `JsonElement colorsElement`
- `int i`
- `int index`
- `int index`
- `int index`
- `String key`
- `String key`
- `String key`
- `JsonArray names`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EnvironmentContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `for(int i = 0; i < names.size()`
- **ctor** `get("Names")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **method** `new IllegalArgumentException("Could not find names. Keyword: Names")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `EnvironmentContainer.EnvironmentContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadIdMapping()`
- **method** `IWeightedMap<Integer> loadIdMapping()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_

### class `DefaultEnvironmentContainerEntryLoader`

```java
static class DefaultEnvironmentContainerEntryLoader extends EnvironmentContainerEntryJsonLoader /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `IWeightedMap<Integer> colorMapping`
- `int index`
- `String key`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `public DefaultEnvironmentContainerEntryLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `getAsString()`
- **ctor** `getIndex(key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `EnvironmentContainer.DefaultEnvironmentContainerEntry load()`  
  _public_
- **ctor** `loadIdMapping()`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_LOADING_ENTRY`  
  _final_
- `String ERROR_NAMES_NOT_FOUND`  
  _final_
- `String ERROR_NO_VALUE_NOISE`  
  _final_
- `String ERROR_WEIGHT_SIZE`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE`  
  _final_
- `String KEY_NAMES`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String SEED_INDEX_SUFFIX`  
  _final_

