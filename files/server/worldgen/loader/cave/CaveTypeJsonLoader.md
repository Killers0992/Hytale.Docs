# server/worldgen/loader/cave/CaveTypeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveTypeJsonLoader.java`

## Types

### class `CaveTypeJsonLoader`

```java
public class CaveTypeJsonLoader extends JsonLoader<SeedStringResource, CaveType>
```

#### Fields

- `BlockPlacementMask blockPlacementMask`
- `Path caveFolder`  
  _final_
- `CaveNodeTypeStorage caveNodeTypeStorage`
- `ZoneFileContext context`
- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `DefaultBlockMaskCondition defaultBlockMaskCondition`
- `DefaultCoordinateCondition defaultCoordinateCondition`
- `String entryNodeTypeString`
- `int environment`
- `return environment`
- `String environmentId`
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_NO_ENTRY`  
  _final_
- `String ERROR_NO_ENTRY_POINTS`  
  _final_
- `IDoubleRange fixedEntryHeight`
- `return fixedEntryHeight`
- `CaveType.FluidLevel fluidLevel`
- `return fluidLevel`
- `HeightThresholdCoordinateCondition heightThresholdCoordinateCondition`
- `IHeightThresholdInterpreter interpreter`
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BLOCK_MASK`  
  _final_
- `String KEY_DEPTH`  
  _final_
- `String KEY_ENTRY`  
  _final_
- `String KEY_ENTRY_POINTS`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FIXED_ENTRY_HEIGHT`  
  _final_
- `String KEY_FIXED_ENTRY_HEIGHT_NOISE`  
  _final_
- `String KEY_FLUID_LEVEL`  
  _final_
- `String KEY_HEIGHT_RADIUS_FACTOR`  
  _final_
- `String KEY_HEIGHT_THRESHOLDS`  
  _final_
- `String KEY_MAXIMUM_SIZE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PITCH`  
  _final_
- `String KEY_SUBMERGE`  
  _final_
- `String KEY_SURFACE_LIMITTED`  
  _final_
- `String KEY_YAW`  
  _final_
- `Int2FlagsCondition mask`
- `return mask`
- `NoiseProperty maxNoise`
- `return maxNoise`
- `String name`  
  _final_
- `IPointGenerator pointGenerator`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `booleanValue()`
- **method** `new CaveNodeTypeStorage(this.seed, this.dataFolder, this.caveFolder, this.zoneContext)`
- **method** `public CaveTypeJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, Path caveFolder, String name, ZoneFileContext zoneContext)`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `new HeightThresholdCoordinateCondition(interpreter)`
- **method** `new IllegalArgumentException("\"Entry\" is not defined. Define an entry node type")`
- **method** `new IllegalArgumentException("\"EntryPoints\" is not defined, no spawn information for caves available")`
- **method** `CaveType load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `Int2FlagsCondition loadBiomeMask()`  
  _protected_
- **method** `BlockMaskCondition loadBlockMask()`  
  _protected_
- **ctor** `loadCaveNodeType(entryNodeTypeString)`
- **method** `IFloatRange loadDepth()`  
  _protected_
- **method** `CaveNodeType loadEntryNodeType()`  
  _protected_
- **ctor** `loadEntryPointGenerator()`
- **method** `IPointGenerator loadEntryPointGenerator()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `IDoubleRange loadFixedEntryHeight()`  
  _protected_
- **method** `NoiseProperty loadFixedEntryHeightNoise()`  
  _protected_
- **method** `CaveType.FluidLevel loadFluidLevel()`  
  _protected_
- **method** `ICoordinateCondition loadHeightCondition()`  
  _protected_
- **method** `IHeightThresholdInterpreter loadHeightFactors()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `double loadMaximumSize(@Nonnull IPointGenerator pointGenerator)`  
  _protected_
- **method** `IFloatRange loadPitch()`  
  _protected_
- **method** `boolean loadSubmerge()`  
  _protected_
- **method** `boolean loadSurfaceLimited()`  
  _protected_
- **method** `IFloatRange loadYaw()`  
  _protected_
- **ctor** `matchContext(this.json, "BiomeMask")`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `Boolean DEFAULT_SUBMERGE`  
  _final_
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_NO_ENTRY`  
  _final_
- `String ERROR_NO_ENTRY_POINTS`  
  _final_
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_BLOCK_MASK`  
  _final_
- `String KEY_DEPTH`  
  _final_
- `String KEY_ENTRY`  
  _final_
- `String KEY_ENTRY_POINTS`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FIXED_ENTRY_HEIGHT`  
  _final_
- `String KEY_FIXED_ENTRY_HEIGHT_NOISE`  
  _final_
- `String KEY_FLUID_LEVEL`  
  _final_
- `String KEY_HEIGHT_RADIUS_FACTOR`  
  _final_
- `String KEY_HEIGHT_THRESHOLDS`  
  _final_
- `String KEY_MAXIMUM_SIZE`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PITCH`  
  _final_
- `String KEY_SUBMERGE`  
  _final_
- `String KEY_SURFACE_LIMITTED`  
  _final_
- `String KEY_YAW`  
  _final_

