# server/core/asset/type/gameplay/respawn/WorldSpawnPoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/respawn/WorldSpawnPoint.java`

## Types

### class `WorldSpawnPoint`

```java
public class WorldSpawnPoint implements RespawnController
```

#### Fields

- `BuilderCodec<WorldSpawnPoint> CODEC`  
  _final_
- `WorldSpawnPoint INSTANCE`  
  _final_
- `Transform spawnPoint`
- `ISpawnProvider spawnProvider`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getSpawnProvider()`
- **method** `void respawnPlayer(@NonNullDecl World world, @NonNullDecl Ref<EntityStore> playerReference, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `new WorldSpawnPoint()`

