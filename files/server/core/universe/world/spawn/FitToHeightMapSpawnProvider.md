# server/core/universe/world/spawn/FitToHeightMapSpawnProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/spawn/FitToHeightMapSpawnProvider.java`

## Types

### class `FitToHeightMapSpawnProvider`

```java
public class FitToHeightMapSpawnProvider implements ISpawnProvider /* */
```

#### Fields

- `BuilderCodec<FitToHeightMapSpawnProvider> CODEC`  
  _static_
- `Vector3d position`
- `Transform spawnPoint`
- `return spawnPoint`
- `ISpawnProvider spawnProvider`  
  _private_
- `WorldChunk worldChunk`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **method** `protected FitToHeightMapSpawnProvider()`
- **method** `public FitToHeightMapSpawnProvider(ISpawnProvider spawnProvider)`
- **ctor** `getPosition()`
- **method** `Transform getSpawnPoint(@Nonnull World world, @Nonnull UUID uuid)`  
  _public_
- **ctor** `getSpawnPoint(world, uuid)`
- **method** `Transform[] getSpawnPoints()`  
  _public_
- **ctor** `getSpawnPoints()`
- **ctor** `if(worldChunk != null)`
- **method** `boolean isWithinSpawnDistance(@Nonnull Vector3d position, double distance)`  
  _public_
- **ctor** `isWithinSpawnDistance(position, distance)`

