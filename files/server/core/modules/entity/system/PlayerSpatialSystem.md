# server/core/modules/entity/system/PlayerSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/PlayerSpatialSystem.java`

## Types

### class `PlayerSpatialSystem`

```java
public class PlayerSpatialSystem extends SpatialSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public PlayerSpatialSystem(@Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialResource)`
- **ctor** `super(spatialResource)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

