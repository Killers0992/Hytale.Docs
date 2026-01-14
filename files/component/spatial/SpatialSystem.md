# component/spatial/SpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/SpatialSystem.java`

## Types

### class `SpatialSystem`

```java
abstract class SpatialSystem extends TickingSystem<ECS_TYPE> /* */ implements QuerySystem<ECS_TYPE> /* */ implements QuerySystem<ECS_TYPE> /* */
```

#### Fields

- `int index`
- `Vector3d position`
- `Ref<ECS_TYPE> ref`
- `ECS_TYPE>> resourceType`
- `int size`
- `< size`
- `SpatialData<Ref<ECS_TYPE>> spatialData`
- `ECS_TYPE> spatialResource`

#### Methods / Constructors

- **ctor** `addCapacity(size)`
- **ctor** `append(position, ref)`
- **ctor** `clear()`
- **ctor** `for(int index = 0; index < size; index++)`
- **ctor** `getPosition(archetypeChunk, index)`
- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<ECS_TYPE> paramArchetypeChunk, int paramInt)`  
  _abstract_
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.resourceType)`
- **ctor** `getSpatialData()`
- **ctor** `if(position != null)`
- **ctor** `rebuild(spatialData)`
- **ctor** `size()`
- **method** `public SpatialSystem(@Nonnull ResourceType<ECS_TYPE, SpatialResource<Ref<ECS_TYPE>, ECS_TYPE>> resourceType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ECS_TYPE> store)`  
  _public_

