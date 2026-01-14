# builtin/adventure/objectives/config/markerarea/ObjectiveLocationMarkerArea.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/config/markerarea/ObjectiveLocationMarkerArea.java`

## Types

### class `ObjectiveLocationMarkerArea`

```java
abstract class ObjectiveLocationMarkerArea
```

#### Fields

- `CodecMapCodec<ObjectiveLocationMarkerArea> CODEC`  
  _final_
- `Box entryAreaBox`  
  _protected_
- `Box exitAreaBox`  
  _protected_
- `return this`

#### Methods / Constructors

- **method** `new CodecMapCodec("Type")`
- **method** `void computeAreaBoxes()`  
  _abstract_
- **method** `Box getBoxForEntryArea()`  
  _public_
- **method** `Box getBoxForExitArea()`  
  _public_
- **method** `void getPlayersInEntryArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> paramSpatialResource, @Nonnull List<Ref<EntityStore>> paramList, @Nonnull Vector3d paramVector3d)`  
  _abstract_
- **method** `void getPlayersInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> paramSpatialResource, @Nonnull List<Ref<EntityStore>> paramList, @Nonnull Vector3d paramVector3d)`  
  _abstract_
- **method** `ObjectiveLocationMarkerArea getRotatedArea(float yaw, float pitch)`  
  _public_
- **method** `boolean hasPlayerInExitArea(@Nonnull SpatialResource<Ref<EntityStore>, EntityStore> paramSpatialResource, @Nonnull ComponentType<EntityStore, PlayerRef> paramComponentType, @Nonnull Vector3d paramVector3d, @Nonnull CommandBuffer<EntityStore> paramCommandBuffer)`  
  _abstract_
- **method** `boolean isPlayerInEntryArea(@Nonnull Vector3d paramVector3d1, @Nonnull Vector3d paramVector3d2)`  
  _abstract_
- **method** `String toString()`  
  _public_

