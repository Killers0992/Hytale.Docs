# server/spawning/systems/LegacyBeaconSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/systems/LegacyBeaconSpatialSystem.java`

## Types

### class `LegacyBeaconSpatialSystem`

```java
public class LegacyBeaconSpatialSystem extends SpatialSystem<EntityStore>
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
- **method** `public LegacyBeaconSpatialSystem(ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialResource)`
- **ctor** `super(spatialResource)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`

