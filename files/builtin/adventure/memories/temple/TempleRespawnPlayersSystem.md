# builtin/adventure/memories/temple/TempleRespawnPlayersSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/temple/TempleRespawnPlayersSystem.java`

## Types

### class `TempleRespawnPlayersSystem`

```java
public class TempleRespawnPlayersSystem extends DelayedEntitySystem<EntityStore>
```

#### Fields

- `ForgottenTempleConfig config`
- `GameplayConfig gameplayConfig`
- `PlayerRef playerRef`
- `Vector3d position`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Transform spawnPoint`
- `ISpawnProvider spawnProvider`
- `World world`

#### Methods / Constructors

- **ctor** `get(ForgottenTempleConfig.class)`
- **ctor** `getGameplayConfig()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSpawnProvider()`
- **ctor** `getWorld()`
- **ctor** `super(1.0F)`
- **method** `public TempleRespawnPlayersSystem()`
- **method** `void tick(float dt, int index, @NonNullDecl ArchetypeChunk<EntityStore> archetypeChunk, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_

