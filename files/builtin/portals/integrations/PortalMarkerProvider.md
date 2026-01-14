# builtin/portals/integrations/PortalMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/integrations/PortalMarkerProvider.java`

## Types

### class `PortalMarkerProvider`

```java
public class PortalMarkerProvider implements WorldMapManager.MarkerProvider
```

#### Fields

- `IndividualSpawnProvider individualSpawnProvider`
- `PortalMarkerProvider INSTANCE`  
  _final_
- `Transform spawnPoint`
- `ISpawnProvider spawnProvider`

#### Methods / Constructors

- **ctor** `addSpawn(world, tracker, chunkViewRadius, playerChunkX, playerChunkZ)`
- **method** `void addSpawn(World world, WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _static_
- **ctor** `getFirstSpawnPoint()`
- **ctor** `getSpawnProvider()`
- **ctor** `if(spawnProvider instanceof IndividualSpawnProvider)`
- **method** `new PortalMarkerProvider()`
- **method** `void update(World world, GameplayConfig gameplayConfig, WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

