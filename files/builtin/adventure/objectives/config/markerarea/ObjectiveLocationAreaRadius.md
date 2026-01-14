# builtin/adventure/objectives/config/markerarea/ObjectiveLocationAreaRadius.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/markerarea/ObjectiveLocationAreaRadius.java`

## Types

### class `ObjectiveLocationAreaRadius`

```java
public class ObjectiveLocationAreaRadius extends ObjectiveLocationMarkerArea /* */
```

#### Fields

- `BuilderCodec<ObjectiveLocationAreaRadius> CODEC`  
  _final_
- `int DEFAULT_ENTRY_RADIUS`  
  _final_
- `int DEFAULT_EXIT_RADIUS`  
  _final_
- `int entryArea`  
  _protected_
- `int exitArea`  
  _protected_
- `return false`
- `Ref<EntityStore> reference`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new Box(-this.entryArea, -this.entryArea, -this.entryArea, this.entryArea, this.entryArea, this.entryArea)`
- **method** `new Box(-this.exitArea, -this.exitArea, -this.exitArea, this.exitArea, this.exitArea, this.exitArea)`
- **ctor** `build()`
- **ctor** `closest(markerPosition)`
- **ctor** `collect(markerPosition, radius, results)`
- **ctor** `computeAreaBoxes()`
- **method** `void computeAreaBoxes()`  
  _protected_
- **ctor** `fail("ExitRadius needs to be greater than EntryRadius")`
- **method** `int getEntryArea()`  
  _public_
- **method** `int getExitArea()`  
  _public_
- **ctor** `getPlayersInArea(spatialComponent, results, markerPosition, this.entryArea)`
- **ctor** `getPlayersInArea(spatialComponent, results, markerPosition, this.exitArea)`
- **method** `void getPlayersInArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition, int radius)`  
  _static_
- **method** `void getPlayersInEntryArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition)`  
  _public_
- **method** `void getPlayersInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition)`  
  _public_
- **method** `boolean hasPlayerInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull ComponentType<EntityStore, PlayerRef> playerRefComponentType, @Nonnull Vector3d markerPosition, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `isInside(markerPosition.x, markerPosition.y, markerPosition.z, this.entryArea, playerPosition)`
- **method** `boolean isPlayerInEntryArea(@Nonnull Vector3d playerPosition, @Nonnull Vector3d markerPosition)`  
  _public_
- **method** `public ObjectiveLocationAreaRadius(int entryRadius, int exitRadius)`
- **method** `protected ObjectiveLocationAreaRadius()`
- **ctor** `this(5, 10)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

