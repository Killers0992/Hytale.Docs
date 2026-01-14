# server/worldgen/loader/cave/FluidLevelJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/FluidLevelJsonLoader.java`

## Types

### class `FluidLevelJsonLoader`

```java
public class FluidLevelJsonLoader extends JsonLoader<SeedStringResource, CaveType.FluidLevel> /* */
```

#### Fields

- `int blockId`
- `String blockString`
- `BlockPattern.BlockEntry blockTypeKey`
- `String ERROR_NO_BLOCK`  
  _final_
- `String ERROR_UNKOWN_BLOCK`  
  _final_
- `String ERROR_UNKOWN_FLUID`  
  _final_
- `int fluidId`
- `String fluidKey`
- `String KEY_BLOCK`  
  _final_
- `String KEY_FLUID`  
  _final_
- `String KEY_HEIGHT`  
  _final_
- `int rotation`

#### Methods / Constructors

- **ctor** `decode(blockString)`
- **method** `public FluidLevelJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `getAsInt()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(fluidKey)`
- **method** `new IllegalArgumentException("Could not find block to use in FluidLevel container. Keyword: Block")`
- **method** `CaveType.FluidLevel load()`  
  _public_
- **method** `int loadHeight()`  
  _protected_
- **ctor** `rotation()`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_BLOCK`  
  _final_
- `String ERROR_UNKOWN_BLOCK`  
  _final_
- `String ERROR_UNKOWN_FLUID`  
  _final_
- `String KEY_BLOCK`  
  _final_
- `String KEY_FLUID`  
  _final_
- `String KEY_HEIGHT`  
  _final_

