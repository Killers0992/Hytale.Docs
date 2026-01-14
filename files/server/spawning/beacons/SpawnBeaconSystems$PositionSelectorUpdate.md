# server/spawning/beacons/SpawnBeaconSystems$PositionSelectorUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/beacons/SpawnBeaconSystems$PositionSelectorUpdate.java`

## Types

### class `PositionSelectorUpdate`

```java
public class PositionSelectorUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `FloodFillPositionSelector> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `FloodFillEntryPoolProviderSimple> floodFillEntryPoolProviderSimpleResourceType`
- `FloodFillEntryPoolProviderSimple poolProvider`
- `Vector3d position`
- `FloodFillPositionSelector positionSelectorComponent`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.floodFillEntryPoolProviderSimpleResourceType)`
- **ctor** `init()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public PositionSelectorUpdate(ComponentType<EntityStore, FloodFillPositionSelector> componentType, ResourceType<EntityStore, FloodFillEntryPoolProviderSimple> floodFillEntryPoolProviderSimpleResourceType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

