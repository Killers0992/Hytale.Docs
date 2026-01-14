# server/worldgen/loader/cave/CaveBiomeMaskJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveBiomeMaskJsonLoader.java`

## Types

### class `CaveBiomeMaskJsonLoader`

```java
public class CaveBiomeMaskJsonLoader extends JsonLoader<SeedStringResource, Int2FlagsCondition> /* */
```

#### Fields

- `ConstantIntCondition constantIntCondition`
- `boolean DEFAULT_TERMINATE_SETTING`  
  _final_
- `int defaultResult`
- `CompositeInt2Flags.FlagCondition[] flagConditions`
- `IIntCondition generate`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `String KEY_GENERATION`  
  _final_
- `String KEY_POPULATION`  
  _final_
- `String KEY_TERMINATE`  
  _final_
- `IIntCondition populate`
- `int result`
- `return result`
- `boolean result`
- `return result`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `canContinue(4)`
- **method** `public CaveBiomeMaskJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext)`
- **method** `new CompositeInt2Flags(defaultResult, flagConditions)`
- **ctor** `getAsBoolean()`
- **method** `Int2FlagsCondition load()`  
  _public_
- **ctor** `load()`
- **method** `return loadBiomeMask("Generate")`
- **method** `return loadBiomeMask("Populate")`
- **method** `IIntCondition loadBiomeMask(String maskName)`  
  _protected_
- **ctor** `loadDefaultResult()`
- **method** `int loadDefaultResult()`  
  _protected_
- **ctor** `loadFlagConditions(generate, populate)`
- **method** `CompositeInt2Flags.FlagCondition[] loadFlagConditions(IIntCondition generate, IIntCondition populate)`  
  _protected_
- **method** `boolean loadFlagSetting(String key, boolean defaultValue)`  
  _protected_
- **ctor** `loadGenerationMask()`
- **method** `IIntCondition loadGenerationMask()`  
  _protected_
- **ctor** `loadPopulationMask()`
- **method** `IIntCondition loadPopulationMask()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `boolean DEFAULT_TERMINATE_SETTING`  
  _final_
- `String KEY_GENERATION`  
  _final_
- `String KEY_POPULATION`  
  _final_
- `String KEY_TERMINATE`  
  _final_

#### Methods / Constructors

- **ctor** `canContinue(4)`

