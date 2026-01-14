# server/npc/role/SpawnEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/SpawnEffect.java`

## Types

### interface `SpawnEffect`

```java
public interface SpawnEffect
```

#### Fields

- `String particles`
- `EntityStore> playerSpatialResource`
- `ObjectList<Ref<EntityStore>> results`
- `Vector3d spawnPosition`

#### Methods / Constructors

- **ctor** `add(position)`
- **method** `Vector3d getSpawnParticleOffset()`
- **method** `String getSpawnParticles()`
- **ctor** `getSpawnParticles()`
- **method** `double getSpawnViewDistance()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `void spawnEffect(@Nonnull Vector3d position, @Nonnull Vector3f rotation, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _default_
- **method** `new Vector3d(0.0D, 0.0D, 0.0D)`

