# server/spawning/systems/SpawnMarkerSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/systems/SpawnMarkerSpatialSystem.java`

## Types

### class `SpawnMarkerSpatialSystem`

```java
public class SpawnMarkerSpatialSystem extends SpatialSystem<EntityStore>
```

#### Fields

- `Archetype<EntityStore> QUERY`  
  _final_

#### Methods / Constructors

- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public SpawnMarkerSpatialSystem(ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialResource)`
- **ctor** `super(spatialResource)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

