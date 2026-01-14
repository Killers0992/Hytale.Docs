# server/core/universe/world/spawn/GlobalSpawnProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/spawn/GlobalSpawnProvider.java`

## Types

### class `GlobalSpawnProvider`

```java
public class GlobalSpawnProvider implements ISpawnProvider /* */
```

#### Fields

- `BuilderCodec<GlobalSpawnProvider> CODEC`  
  _static_
- `Transform spawnPoint`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Transform getSpawnPoint(@Nonnull World world, @Nonnull UUID uuid)`  
  _public_
- **method** `Transform[] getSpawnPoints()`  
  _public_
- **method** `public GlobalSpawnProvider()`
- **method** `public GlobalSpawnProvider(Transform spawnPoint)`
- **method** `boolean isWithinSpawnDistance(@Nonnull Vector3d position, double distance)`  
  _public_

