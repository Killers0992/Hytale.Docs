# server/spawning/wrappers/BeaconSpawnWrapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/wrappers/BeaconSpawnWrapper.java`

## Types

### class `BeaconSpawnWrapper`

```java
public class BeaconSpawnWrapper extends SpawnWrapper<BeaconNPCSpawn> /* */
```

#### Fields

- `WeightedMap.Builder<RoleSpawnParameters> mapBuilder`
- `double minDistance`
- `double minDistanceFromPlayerSquared`  
  _final_
- `return null`
- `double targetDistance`
- `double targetDistanceFromPlayerSquared`  
  _final_
- `IWeightedMap<RoleSpawnParameters> weightedRoles`  
  _final_

#### Methods / Constructors

- **method** `public BeaconSpawnWrapper(@Nonnull BeaconNPCSpawn spawn)`
- **ctor** `build()`
- **ctor** `get(chanceProvider)`
- **method** `double getBeaconRadius()`  
  _public_
- **ctor** `getBeaconRadius()`
- **ctor** `getMinDistanceFromPlayer()`
- **method** `double getMinDistanceFromPlayerSquared()`  
  _public_
- **method** `double getSpawnRadius()`  
  _public_
- **ctor** `getSpawnRadius()`
- **ctor** `getTargetDistanceFromPlayer()`
- **method** `double getTargetDistanceFromPlayerSquared()`  
  _public_
- **method** `RoleSpawnParameters pickRole(Random chanceProvider)`  
  _public_

