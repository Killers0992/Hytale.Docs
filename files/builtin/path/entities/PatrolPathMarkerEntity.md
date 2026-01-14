# builtin/path/entities/PatrolPathMarkerEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/entities/PatrolPathMarkerEntity.java`

## Types

### class `PatrolPathMarkerEntity`

```java
public class PatrolPathMarkerEntity extends Entity /* */ implements IPrefabPathWaypoint /* */ implements IPrefabPathWaypoint /* */
```

#### Fields

- `BuilderCodec<PatrolPathMarkerEntity> CODEC`  
  _final_
- `return false`
- `float observationAngle`  
  _private_
- `int order`  
  _private_
- `IPrefabPath parentPath`  
  _private_
- `UUID pathId`  
  _private_
- `String pathName`  
  _private_
- `double pauseTime`  
  _private_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `short tempPathLength`  
  _private_
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `WorldPathData worldPathData`

#### Methods / Constructors

- **ctor** `build()`
- **method** `String generateDisplayName(int worldgenId, PatrolPathMarkerEntity patrolPathMarkerEntity)`  
  _static_
- **method** `PatrolPathMarkerEntity> getComponentType()`
- **ctor** `getComponentType(PatrolPathMarkerEntity.class)`
- **method** `float getObservationAngle()`  
  _public_
- **ctor** `getOrConstructPrefabPath(worldGenId, this.pathId, pathName, com.hypixel.hytale.builtin.path.path.PatrolPath::new)`
- **method** `int getOrder()`  
  _public_
- **method** `IPath<IPrefabPathWaypoint> getParentPath()`  
  _public_
- **method** `UUID getPathId()`  
  _public_
- **method** `String getPathName()`  
  _public_
- **method** `double getPauseTime()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRotation()`
- **method** `short getTempPathLength()`  
  _public_
- **method** `Vector3d getWaypointPosition(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Vector3f getWaypointRotation(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `if(index < 0)`
- **method** `void initialise(@Nonnull UUID id, @Nonnull String pathName, int index, double pauseTime, float observationAngle, int worldGenId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean isCollidable()`  
  _public_
- **method** `boolean isHiddenFromLivingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `length()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **ctor** `markNeedsSave()`
- **method** `void onReplaced()`  
  _public_
- **method** `public PatrolPathMarkerEntity()`
- **method** `public PatrolPathMarkerEntity(World world)`
- **ctor** `registerNewWaypoint(this, worldGenId)`
- **ctor** `registerNewWaypointAt(index, this, worldGenId)`
- **ctor** `remove()`
- **method** `void setObservationAngle(float observationAngle)`  
  _public_
- **method** `void setOrder(int order)`  
  _public_
- **method** `void setParentPath(IPrefabPath parentPath)`  
  _public_
- **method** `void setPathId(UUID pathId)`  
  _public_
- **method** `void setPathName(String pathName)`  
  _public_
- **method** `void setPauseTime(double pauseTime)`  
  _public_
- **ctor** `super(world)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

