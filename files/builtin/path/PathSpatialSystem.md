# builtin/path/PathSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/PathSpatialSystem.java`

## Types

### class `PathSpatialSystem`

```java
public class PathSpatialSystem extends SpatialSystem<EntityStore>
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
- **method** `public PathSpatialSystem(ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> resourceType)`
- **ctor** `super(resourceType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

