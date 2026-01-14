# builtin/path/commands/PrefabPathHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathHelper.java`

## Types

### class `PrefabPathHelper`

```java
final class PrefabPathHelper
```

#### Fields

- `String displayName`
- `Message displayNameMessage`
- `Model model`
- `Vector3f playerBodyRotation`
- `Vector3d playerPosition`
- `TransformComponent transformComponent`
- `PatrolPathMarkerEntity waypoint`
- `PatrolPathMarkerEntity waypointEntity`
- `Ref<EntityStore> waypointRef`
- `Vector3f waypointRotation`
- `TransformComponent waypointTransformComponent`
- `World world`

#### Methods / Constructors

- **method** `void addMarker(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> playerRef, @Nonnull UUID pathId, @Nonnull String pathName, double pauseTime, float obsvAngleDegrees, short targetIndex, int worldgenId)`  
  _static_
- **ctor** `assign(playerBodyRotation)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `generateDisplayName(worldgenId, waypointEntity)`
- **ctor** `getPathMarkerModel()`
- **ctor** `getReference()`
- **ctor** `getRotation()`
- **ctor** `getWorld()`
- **method** `new PatrolPathMarkerEntity(world)`
- **ctor** `raw(displayName)`

