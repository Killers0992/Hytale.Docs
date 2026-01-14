# server/worldgen/loader/container/TintContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/TintContainerJsonLoader.java`

## Types

### class `TintContainerJsonLoader`

```java
public class TintContainerJsonLoader extends JsonLoader<SeedStringResource, TintContainer> /* */
```

#### Fields

- `JsonArray arr`
- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `int color`
- `int color`
- `IWeightedMap<Integer> colorMapping`
- `IWeightedMap<Integer> colorMapping`
- `JsonArray colors`
- `JsonElement colorsElement`
- `int DEFAULT_TINT_COLOR`  
  _final_
- `JsonElement element`
- `List<TintContainer.TintContainerEntry> entries`
- `return entries`
- `String ERROR_COLORS_NOT_FOUND`  
  _final_
- `String ERROR_LOADING_ENTRY`  
  _final_
- `String ERROR_NO_VALUE_NOISE`  
  _final_
- `String ERROR_WEIGHT_SIZE`  
  _final_
- `int i`
- `int i`
- `String KEY_COLORS`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String SEED_INDEX_SUFFIX`  
  _final_
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(Throwable e)`
- **method** `public DefaultTintContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `emptyList()`
- **ctor** `for(int i = 0; i < arr.size()`
- **ctor** `for(int i = 0; i < colors.size()`
- **ctor** `get("Default")`
- **ctor** `get("Colors")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalArgumentException("Could not find colors. Keyword: Colors")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `TintContainer load()`  
  _public_
- **ctor** `load()`
- **method** `TintContainer.TintContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `TintContainer.DefaultTintContainerEntry load()`  
  _public_
- **ctor** `loadColorMapping()`
- **method** `IWeightedMap<Integer> loadColorMapping()`  
  _protected_
- **ctor** `loadColorMapping()`
- **method** `TintContainer.DefaultTintContainerEntry loadDefault()`  
  _protected_
- **method** `List<TintContainer.TintContainerEntry> loadEntries()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_
- **method** `public TintContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `public TintContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### class `TintContainerEntryJsonLoader`

```java
static class TintContainerEntryJsonLoader extends JsonLoader<SeedStringResource, TintContainer.TintContainerEntry> /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `int color`
- `int color`
- `IWeightedMap<Integer> colorMapping`
- `JsonArray colors`
- `JsonElement colorsElement`
- `int i`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < colors.size()`
- **ctor** `get("Colors")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalArgumentException("Could not find colors. Keyword: Colors")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `TintContainer.TintContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadColorMapping()`
- **method** `IWeightedMap<Integer> loadColorMapping()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_
- **method** `public TintContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

### class `DefaultTintContainerEntryJsonLoader`

```java
static class DefaultTintContainerEntryJsonLoader extends TintContainerEntryJsonLoader /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `WeightedMap.Builder<Integer> builder`
- `IWeightedMap<Integer> colorMapping`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `public DefaultTintContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `TintContainer.DefaultTintContainerEntry load()`  
  _public_
- **ctor** `loadColorMapping()`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `int DEFAULT_TINT_COLOR`  
  _final_
- `String ERROR_COLORS_NOT_FOUND`  
  _final_
- `String ERROR_LOADING_ENTRY`  
  _final_
- `String ERROR_NO_VALUE_NOISE`  
  _final_
- `String ERROR_WEIGHT_SIZE`  
  _final_
- `String KEY_COLORS`  
  _final_
- `String KEY_DEFAULT`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_NOISE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_WEIGHTS`  
  _final_
- `String SEED_INDEX_SUFFIX`  
  _final_

