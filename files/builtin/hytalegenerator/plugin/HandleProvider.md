# builtin/hytalegenerator/plugin/HandleProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/plugin/HandleProvider.java`

## Types

### class `HandleProvider`

```java
public class HandleProvider implements IWorldGenProvider
```

#### Fields

- `Transform DEFAULT_PLAYER_SPAWN`  
  _final_
- `String DEFAULT_WORLD_STRUCTURE_NAME`  
  _final_
- `String ID`  
  _final_
- `Transform playerSpawn`  
  _private_
- `HytaleGenerator plugin`  
  _final_
- `String worldStructureName`  
  _private_

#### Methods / Constructors

- **ctor** `clone()`
- **method** `IWorldGen getGenerator()`  
  _public_
- **method** `Transform getPlayerSpawn()`  
  _public_
- **method** `String getWorldStructureName()`  
  _public_
- **method** `public HandleProvider(@Nonnull HytaleGenerator plugin)`
- **ctor** `if(worldSpawn == null)`
- **method** `void setPlayerSpawn(@Nullable Transform worldSpawn)`  
  _public_
- **method** `void setWorldStructureName(@Nullable String worldStructureName)`  
  _public_
- **method** `new Transform(0.0D, 140.0D, 0.0D)`

