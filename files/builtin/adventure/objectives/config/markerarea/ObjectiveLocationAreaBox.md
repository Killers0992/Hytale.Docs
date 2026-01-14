# builtin/adventure/objectives/config/markerarea/ObjectiveLocationAreaBox.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/markerarea/ObjectiveLocationAreaBox.java`

## Types

### class `ObjectiveLocationAreaBox`

```java
public class ObjectiveLocationAreaBox extends ObjectiveLocationMarkerArea /* */
```

#### Fields

- `BuilderCodec<ObjectiveLocationAreaBox> CODEC`  
  _final_
- `Box DEFAULT_ENTRY_BOX`  
  _final_
- `Box DEFAULT_EXIT_BOX`  
  _final_
- `Box entry`
- `Box entryArea`  
  _private_
- `Box exit`
- `Box exitArea`  
  _private_
- `return false`
- `Ref<EntityStore> reference`
- `float snappedYaw`
- `return this`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new Box(-5.0D, -5.0D, -5.0D, 5.0D, 5.0D, 5.0D)`
- **method** `new Box(-10.0D, -10.0D, -10.0D, 10.0D, 10.0D, 10.0D)`
- **ctor** `build()`
- **ctor** `closest(markerPosition)`
- **ctor** `computeAreaBoxes()`
- **method** `void computeAreaBoxes()`  
  _protected_
- **ctor** `containsPosition(markerPosition, playerPosition)`
- **method** `Box getEntryArea()`  
  _public_
- **method** `Box getExitArea()`  
  _public_
- **ctor** `getPlayersInArea(spatialComponent, results, markerPosition, this.entryArea)`
- **ctor** `getPlayersInArea(spatialComponent, results, markerPosition, this.exitArea)`
- **method** `void getPlayersInArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition, @Nonnull Box box)`  
  _static_
- **method** `void getPlayersInEntryArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition)`  
  _public_
- **method** `void getPlayersInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull List<Ref<EntityStore>> results, @Nonnull Vector3d markerPosition)`  
  _public_
- **method** `ObjectiveLocationMarkerArea getRotatedArea(float yaw, float pitch)`  
  _public_
- **method** `boolean hasPlayerInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialComponent, @Nonnull ComponentType<EntityStore, PlayerRef> playerRefComponentType, @Nonnull Vector3d markerPosition, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `boolean isPlayerInEntryArea(@Nonnull Vector3d playerPosition, @Nonnull Vector3d markerPosition)`  
  _public_
- **ctor** `normalize()`
- **ctor** `normalize()`
- **method** `public ObjectiveLocationAreaBox(Box entryBox, Box exitBox)`
- **method** `protected ObjectiveLocationAreaBox()`
- **method** `new ObjectiveLocationAreaBox(entry, exit)`
- **ctor** `this(DEFAULT_ENTRY_BOX, DEFAULT_EXIT_BOX)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

