# server/core/modules/entity/system/NetworkSendableSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/NetworkSendableSpatialSystem.java`

## Types

### class `NetworkSendableSpatialSystem`

```java
public class NetworkSendableSpatialSystem extends SpatialSystem<EntityStore>
```

#### Fields

- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public NetworkSendableSpatialSystem(ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialResource)`
- **ctor** `super(spatialResource)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

