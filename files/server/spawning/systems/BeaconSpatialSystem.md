# server/spawning/systems/BeaconSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/systems/BeaconSpatialSystem.java`

## Types

### class `BeaconSpatialSystem`

```java
public class BeaconSpatialSystem extends SpatialSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `public BeaconSpatialSystem(ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialResource)`
- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `super(spatialResource)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

