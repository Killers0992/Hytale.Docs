# server/core/universe/world/spawn/ISpawnProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/spawn/ISpawnProvider.java`

## Types

### interface `ISpawnProvider`

```java
public interface ISpawnProvider
```

#### Fields

- `BuilderCodecMapCodec<ISpawnProvider> CODEC`  
  _final_
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **method** `new AssertionError()`
- **method** `new BuilderCodecMapCodec(true)`
- **method** `Transform getSpawnPoint(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `Transform getSpawnPoint(@Nonnull Entity entity)`  
  _default_
- **method** `Transform getSpawnPoint(@Nonnull World paramWorld, @Nonnull UUID paramUUID)`
- **method** `Transform[] getSpawnPoints()`
- **ctor** `getWorld()`
- **ctor** `if(null.$assertionsDisabled)`
- **method** `boolean isWithinSpawnDistance(@Nonnull Vector3d paramVector3d, double paramDouble)`

