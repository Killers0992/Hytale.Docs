# server/core/universe/world/spawn/IndividualSpawnProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/spawn/IndividualSpawnProvider.java`

## Types

### class `IndividualSpawnProvider`

```java
public class IndividualSpawnProvider implements ISpawnProvider /* */
```

#### Fields

- `BuilderCodec<IndividualSpawnProvider> CODEC`  
  _static_
- `double distanceSquared`
- `return false`
- `Transform[] spawnPoints`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(Transform point : this.spawnPoints)`
- **method** `Transform getFirstSpawnPoint()`  
  _public_
- **method** `Transform getSpawnPoint(@Nonnull World world, @Nonnull UUID uuid)`  
  _public_
- **method** `Transform[] getSpawnPoints()`  
  _public_
- **method** `public IndividualSpawnProvider()`
- **method** `public IndividualSpawnProvider(Transform spawnPoint)`
- **method** `public IndividualSpawnProvider(Transform[] spawnPoints)`
- **method** `boolean isWithinSpawnDistance(@Nonnull Vector3d position, double distance)`  
  _public_

